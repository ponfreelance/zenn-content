---
title: "逆指値が無い取引所の疑似ロスカット実装と、運用で潰す5つの故障"
emoji: "🔧"
type: "tech"
topics:
  - "Python"
  - "FastAPI"
  - "個人開発"
published: true
---
取引所のAPIに逆指値注文が無く、自前で損切りを組もうとしている人向けの記事です。価格を監視して条件を満たしたら成行で売る、という実装自体は数十行で書けます。問題はその後で、本番では想定外の動きが次々に出てきます。この記事では、疑似ロスカットで先に潰しておくべき故障モードを整理します。

## 結論

疑似ロスカットは、監視ロジックよりも故障時の振る舞いの設計で品質が決まります。

要点は3つです。

- ポジションに状態を持たせ、二重発火を防ぐ
- 価格が途切れたら、止まっていることを検知する
- 注文結果を取引所の返り値だけで信用しない

以降、この3点を順に実装します。

## 問題の深掘り：なぜ監視だけでは足りないのか

逆指値がある取引所なら、損切りは取引所側のマッチングエンジンが実行してくれます。自分のサーバーが落ちていても、ネットワークが切れていても、条件に達すれば約定します。

疑似ロスカットでは、この責任がすべて自分のプロセスに移ります。つまり、監視しているプロセスが生きていて、価格が正しく届き、注文が通ることが前提になります。この3つのどれかが崩れた瞬間、損切りは無いのと同じになります。

組み込みの世界で言えば、ウォッチドッグの無いファームウェアでアクチュエータを制御しているのに近い状態です。正常系は動くので気づきにくく、異常系で初めて問題が表に出ます。

自分もこの手の外部API連携で、取引所ごとのクセに実装を止められてきました。たとえばZaifには注文IDが0で返るケースがあり、返り値を素直に信じると注文を追跡できなくなります。bitFlyerはRate Limitがあり、監視のたびに注文状況を問い合わせると上限に当たります。こうした取引所固有の挙動を吸収する設計を、[AutoTrader 実装学習キット](https://autotrader.ponfreelance.com/sales/?utm_source=zenn&utm_medium=article&utm_campaign=autotrader&utm_content=affiliflow)にまとめています。以降は、そこで扱っている考え方のうち疑似ロスカットに関係する部分を、コードで説明します。

## 解決手順

### ステップ1：ポジションを状態機械にする

最初にやるのは、ポジションに状態を持たせることです。監視中、発火済み、決済注文中、決済完了の4状態があれば足ります。

状態を持たせないと、価格が閾値を下回っている間、毎ティックで売り注文を出してしまいます。これが二重発火です。状態遷移を一方向にして、発火した瞬間に永続化するのがポイントになります。

### ステップ2：価格データの鮮度を監視する

価格が更新されなくなったとき、ロジックは何も起こさず、損切りも発火しません。そこで最終受信時刻を持ち、一定時間更新が無ければ異常として扱います。閾値は通貨ペアの約定頻度に合わせて決めます。板が薄い銘柄で短すぎる閾値を置くと、誤検知が増えます。

### ステップ3：注文IDを信用しすぎない

取引所の返り値が正常でも、注文IDが空やゼロで返ることがあります。IDで約定を追跡している設計だと、ここで追跡不能になります。IDが怪しいときは、直近の注文一覧から時刻と数量で突き合わせるフォールバックを用意します。

### ステップ4：問い合わせ頻度を設計する

状態確認を毎ティックでやると、Rate Limitに当たります。価格の監視は軽い経路（WebSocketや軽量なティッカー取得）で行い、注文状況の確認は発火後だけ、間隔を空けて行います。

### ステップ5：再起動に耐える

プロセスが再起動したとき、メモリ上の状態は消えます。発火済みのポジションを監視中として復元すると、もう一度売ろうとします。状態は都度DBに書き、起動時に読み戻してから監視を再開します。

## コード

状態と監視の最小構成です。説明用に簡略化していて、本番にはリトライや例外処理が要ります。

```python
from dataclasses import dataclass
from enum import Enum
import time


class State(Enum):
    WATCHING = "watching"
    TRIGGERED = "triggered"
    CLOSING = "closing"
    CLOSED = "closed"


@dataclass
class Position:
    pair: str
    qty: float
    stop: float
    state: State = State.WATCHING
    last_price_ts: float = 0.0
    close_order_id: str | None = None


STALE_SEC = 10


def on_tick(pos: Position, price: float, client, repo) -> None:
    pos.last_price_ts = time.time()
    if pos.state is not State.WATCHING:
        return
    if price > pos.stop:
        return

    # 発火したら先に状態を永続化してから注文する
    pos.state = State.TRIGGERED
    repo.save(pos)

    raw = client.sell_market(pos.pair, pos.qty)
    pos.close_order_id = resolve_order_id(raw, client, pos)
    pos.state = State.CLOSING
    repo.save(pos)


def resolve_order_id(raw, client, pos: Position) -> str | None:
    oid = raw.get("order_id")
    if oid not in (None, "", 0, "0"):
        return str(oid)
    # IDが取れないときは直近の注文から突き合わせる
    return client.find_recent_order(pos.pair, pos.qty)


def watchdog(pos: Position, alert) -> None:
    if pos.state is State.WATCHING:
        if time.time() - pos.last_price_ts > STALE_SEC:
            alert("価格データが更新されていません")
```

ポイントは、状態を保存してから注文を出す順序です。逆にすると、注文は通ったのに保存前にプロセスが落ち、再起動後にもう一度売る経路が残ります。

## 落とし穴と対処

疑似ロスカットで潰しておくべき故障モードは、大きく5つあります。

**1. 二重発火。** 状態管理が無いと、閾値を下回っている間じゅう売り注文が出ます。発火時に状態を遷移させ、永続化してから注文します。

**2. 価格途絶による無音の停止。** データが来なくなってもロジックは動き続けているように見えます。鮮度の監視と、異常時の通知を入れます。

**3. 注文IDの欠損。** 前述のZaifのように、取引所の仕様で注文IDが使えないケースがあります。IDだけに依存せず、時刻と数量での突き合わせを用意します。

**4. Rate Limit超過。** 監視のたびに問い合わせると、肝心の決済注文が弾かれるおそれがあります。監視と注文状況の確認は経路を分け、確認は発火後に限定します。

**5. 再起動時の状態喪失。** メモリだけで状態を持つと、再起動で整合が崩れます。状態は永続化し、起動時に復元してから監視を始めます。

もう1つ、個別の対処ではなく全体の防御として、損失リミット、異常検知、連敗停止のような上位の安全装置を重ねる考え方があります。疑似ロスカットは個々のポジションの守りで、その外側に口座全体を止める仕組みが無いと、想定外の連鎖を止められません。AutoTraderでは、この外側の層を8層の安全装置として実装しています。

## 関連ツール

取引所ごとのクセの吸収や、状態管理と異常検知の実装例を一式まとめたものが、FastAPI × React Native で作る外部API連携アプリ実装学習キットです。

→ [AutoTrader 実装学習キット](https://autotrader.ponfreelance.com/sales/?utm_source=zenn&utm_medium=article&utm_campaign=autotrader&utm_content=affiliflow)

## まとめ

逆指値が無い取引所では、損切りの責任が自分のプロセスに移ります。監視ロジックそのものより、二重発火、価格途絶、注文ID欠損、Rate Limit、再起動の5つをどう扱うかが品質を決めます。

まずは状態機械と永続化から入れるのがいいと思います。そこが固まると、残りの対策も同じ土台の上に足していけます。

---

**著者**：ぽん（@pon_freelance）
C言語実務23年、組み込み／制御系。
副業で技術記事販売と自作ツール販売をやっている。

書いているもの：
- AutoTrader 実装学習キット - FastAPI × React Native で作る外部 API 連携アプリ実装学習キット
（その他：（なし））

**開発の裏側を購読できます** — AutoTrader のリリースごとに「何を・なぜ・どう変えたか」を 2,000〜4,000 字で書き残しています。バグの原因、取引所 API 変更への追従、設計判断のトレードオフまで。
→ [AutoTrader開発ログ（月500円・いつでも解約可）](https://note.com/clab_jp/membership)

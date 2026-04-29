---
marp: true
theme: default
paginate: true
size: 16:9
title: Fluid Priorities and Roles in Splatoon 2
description: Splatoon 2におけるFluid Priorities and Rolesの解説スライド
style: |
  @import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css');

  section {
    font-family: 'Avenir Next', 'Hiragino Sans', sans-serif;
    background: linear-gradient(135deg, #f8fbff 0%, #eef6ff 45%, #fff7ef 100%);
    color: #1b1f24;
    padding: 48px 56px;
  }

  h1, h2, h3 {
    color: #0f3d57;
    margin-bottom: 0.4em;
  }

  h1 {
    font-size: 1.7em;
  }

  h2 {
    font-size: 1.35em;
    border-bottom: 3px solid #ff7a18;
    padding-bottom: 0.15em;
  }

  strong {
    color: #d9480f;
  }

  table {
    font-size: 0.75em;
  }

  th {
    background: #0f3d57;
    color: white;
  }

  td, th {
    border: 1px solid #9dc3d6;
    padding: 8px 10px;
  }

  .small {
    font-size: 0.7em;
  }

  .tiny {
    font-size: 0.58em;
  }

  .accent {
    color: #ff7a18;
  }

  .pill {
    display: inline-block;
    padding: 4px 10px;
    margin: 4px 6px 0 0;
    border-radius: 999px;
    background: #0f3d57;
    color: white;
    font-size: 0.72em;
  }

  .note {
    font-size: 0.62em;
    color: #4c5b66;
  }

  .fa-solid, .fa-regular, .fa-brands {
    color: #ff7a18;
    margin-right: 0.2em;
  }

  mermaid {
    display: block;
    margin-top: 0.4em;
  }
---

# <i class="fa-solid fa-water"></i> Fluid Priorities and Roles in Splatoon 2

### 固定ロールではなく、優先順位の再配分として試合を見る

<span class="pill"><i class="fa-solid fa-shield-halved"></i> Don’t team wipe</span>
<span class="pill"><i class="fa-solid fa-hand-fist"></i> Engage</span>
<span class="pill"><i class="fa-solid fa-crosshairs"></i> Win fights</span>
<span class="pill"><i class="fa-solid fa-forward"></i> Accelerate</span>

- 原文の主張: ロールは本質ではなく、**チームが今何を優先するか**を言い表す shorthand
- 対象: 中級者以上の競技寄りプレイヤー、編成理解と連携改善をしたいチーム
- 注意: 原文は2018年のSplatoon 2向け。Splatoon 3へは**基礎概念として**読む

<div class="note">Mermaid図を含むため、表示には marp-mermaid などの対応環境が必要です。</div>

---

## <i class="fa-solid fa-map"></i> なぜ固定ロールでは足りないのか

- front-line / mid-line / back-line は**位置**を表すが、崩れたときの役割再編までは説明しにくい
- この文書は、武器を固定分類するのではなく、**不足した優先順位を誰が埋めるか**で試合を読む
- 重要なのは「私は何役か」より、**今この瞬間にチームが何を欠いているか**

| 見方 | 分かること | 分かりにくいこと |
| --- | --- | --- |
| 前線 / 中衛 / 後衛 | どこに立ちやすいか | 誰が崩れを埋めるか、何を優先すべきか |
| Priorityベース | 今の勝ち筋、不足、shift先 | 各武器の細かな機械的差は別途理解が必要 |

---

## <i class="fa-solid fa-list-ol"></i> 4つの優先順位

- **Priority 1: Don’t team wipe**  全滅を避け、常に誰かがマップに存在する
- **Priority 2: Engage the enemy**  敵に自由を与えず、持続的な抵抗を与える
- **Priority 3: Win fights**  relevant killを取って戦闘を勝ち切る
- **Priority 4: Accelerate**  コアメンバーが得意な仕事に集中できるよう流れを速める

```mermaid
flowchart LR
    A[<i class='fa-solid fa-shield-halved'></i> P1<br/>Don't team wipe<br/>存在を残す] --> B[<i class='fa-solid fa-hand-fist'></i> P2<br/>Engage<br/>敵に自由を与えない]
    B --> C[<i class='fa-solid fa-crosshairs'></i> P3<br/>Win fights<br/>キルで面を奪う]
    C --> D[<i class='fa-solid fa-forward'></i> P4<br/>Accelerate<br/>次の戦闘へ速く移る]
```

<div class="small">順番に意味がある。下位 priority は、上位が満たせない状況では維持しにくい。</div>

---

## <i class="fa-solid fa-tower-observation"></i> objectiveは独立 priority ではない

- objective は5番目の priority ではない
- objective は、**4つの priority が各ルールでどう具体化されるか**を決める文脈
- 例: Tower Controlでは「Win fights」はタワー前を制圧し、チェックポイントを抜ける形で現れる

| Priority | Splat Zones | Tower Control | Rainmaker | Clam Blitz |
| --- | --- | --- | --- | --- |
| P1 | ゾーン周辺の存在維持 | タワー周辺の生存維持 | ルート制圧中の人数維持 | カウント防衛時の崩壊回避 |
| P2 | 塗り返しと圧で自由を消す | タワー前後に抵抗を出す | 進路に圧をかける | 侵入や回収を妨害する |
| P3 | キルでゾーン面を奪う | タワー前の敵を落とす | ルートの敵を排除 | ゴール前防衛を崩す |
| P4 | 塗りとSPで次に繋ぐ | 乗り手以外の負担を除去 | ルート整備と補助 | 小物処理や塗りで展開高速化 |

---

## <i class="fa-solid fa-triangle-exclamation"></i> Golden Rule

### 「試合中、すべては常に少しずつ壊れている」

- このシステムは理想の形を固定するためではなく、**悪い状況を最善に処理するため**のもの
- 強いチームは「うまく行っている時」ではなく、**崩れた時の再編速度**で差が出る
- 役割理解の価値は、綺麗な4v4よりも、ぐちゃついた局面で大きい

```mermaid
flowchart LR
    A[理想状態] --> B[乱れ発生<br/>1落ち・位置ずれ・孤立]
    B --> C[priorityを再判定]
    C --> D[shiftして立て直す]
    D --> A
```

---

## <i class="fa-solid fa-people-group"></i> 4 roles は4 priorities の shorthand

| Priority | Role | 中心任務 | 欠けた時に起きやすいこと |
| --- | --- | --- | --- |
| P1 | <i class="fa-solid fa-anchor"></i> Anchor | 安全を確保しつつ存在を残す | 崩れた瞬間に team wipe しやすい |
| P2 | <i class="fa-solid fa-shield"></i> Skirmisher | 敵に kill threat を押し付け続ける | engage できず feed になりやすい |
| P3 | <i class="fa-solid fa-burst"></i> Slayer | distraction をキルへ変換する | 仕掛けても勝ち切れない |
| P4 | <i class="fa-solid fa-screwdriver-wrench"></i> Utility | 障害を除去し展開を速める | 最初に切ってよいが、流れが鈍る |

- 原文の重要点: **試合中ずっと同じ role をやるわけではない**
- role は固定職ではなく、priority を説明しやすくするラベル

---

## <i class="fa-solid fa-anchor"></i> Anchor: 生き残ることでチームを残す

- Anchorは「後ろでSPを回す人」ではなく、**安全を保ちながら最前寄りで圧を出す人**
- 重要なのは最大射程ではなく、**安全の範囲でどこまで前に出られるか**
- mechanical skill が高いほど、同じ安全度でもより前で anchoring できる

```mermaid
flowchart LR
    A[安全すぎる位置<br/>影響が小さい] --> B[理想位置<br/>できるだけ前で安全]
    B --> C[危険すぎる位置<br/>rushdownで崩れる]
```

| 観点 | Anchorの要点 |
| --- | --- |
| 目的 | 生存しつつ map control に影響を出す |
| 良い立ち位置 | 敵を常に脅かせるが、即死しない距離 |
| 誤解 | ただ後ろにいればよい、ではない |

---

## <i class="fa-solid fa-shield"></i> Skirmisher: 負けない形で仕掛ける

- 役目は kill を取ることそのものではなく、**kill threat を持続させること**
- 1v3に突っ込んで死ぬのは engage ではなく feed
- Slayer が入りやすいように、相手の視線と構えを歪めるのが仕事

| 型 | 生存手段 | 代表的な説明 | 向く局面 |
| --- | --- | --- | --- |
| Tank | Wall / Brella | 撃たれても崩れにくい | 正面から圧を押しつける |
| Evade | Roll / Mobility | 射程と回避で threat を維持 | 速い展開、攪乱 |
| Trick | 地形・爆風・曲射 | 地形有利で安全に圧を出す | 特定エリアで非常に強い |

```mermaid
flowchart LR
    A[Skirmisherが前へ出る] --> B[敵が対応を強いられる]
    B --> C[視線と位置が乱れる]
    C --> D[Slayerが取り切る]
```

---

## <i class="fa-solid fa-crosshairs"></i> Slayer と <i class="fa-solid fa-screwdriver-wrench"></i> Utility

| Role | 何をするか | 重要な見方 | 典型的な誤解 |
| --- | --- | --- | --- |
| Slayer | 味方が作ったズレを最も簡単かつ確実にキルへ変える | 良い slayer は「味方を何人死なせなかったか」で見る | flank 量が多いほど偉い |
| Utility | fighting pair を妨げる要素を除去し、次の戦闘に繋げる | flank処理、塗り、オブジェクト、SP、crossfire が主戦場 | support = 後ろで便利なことをする人 |

- Slayerは 1v1 をしたいのではなく、**1v0 を量産したい**
- Utilityは「支援役」より、**障害除去と展開高速化の担当**と見た方が正確
- 原文では Utility は最初に落としてよい priority でもある

---

## <i class="fa-solid fa-arrows-rotate"></i> Shifting: 1人落ちたら役割を組み替える

- 基本原則: **足りなくなった人数で、より高い priority から埋め直す**
- 3人になったら、通常は Utility から切る
- 2人なら P1 と P2 を重視し、1人なら生存が最優先になる

```mermaid
flowchart TB
    A[4人: Anchor / Skirmisher / Slayer / Utility] --> B[1落ち]
    B --> C[3人: Utilityを切り<br/>Anchor / Skirmisher / Slayerを再配置]
    C --> D[さらに1落ち]
    D --> E[2人: Anchor + Skirmisher中心]
    E --> F[さらに1落ち]
    F --> G[1人: Anchorとして生存]
```

<div class="small">例: Skirmisherが落ちたら、Slayerが一時的にskirmisher寄りへ、残りがslayer/utilityを補う。</div>

---

## <i class="fa-solid fa-gears"></i> 応用: Inertia / Isolation / Splitting

| 概念 | 一言定義 | 実戦で何が難しくなるか |
| --- | --- | --- |
| Inertia | shiftが必要だと分かってから実行できるまでの遅れ | 反応が遅いと、崩れに対して常に一歩遅れる |
| Isolation | 味方から切り離され、局所的な小さな priority system が生まれる | 4人チームとしての機能が失われ、局地戦化する |
| Splitting | 1人が複数 priority を半分ずつ持つ | 誰かが落ちた時の再配置が急に難しくなる |

- 上級者向けの論点だが、なぜ「理論上強い編成」が崩れやすいかを説明できる
- 特に Splitting は**尖らせる代わりに耐久性を落とす**という理解が重要

---

## <i class="fa-solid fa-bullseye"></i> 勝ち方は Win Condition から逆算する

- 相手を見たら、まず **role gap** を探す
- 次に自分たちの **synergy** を探す
- その2つが重なる地点が、その試合の現実的な win condition

```mermaid
flowchart LR
    A[相手の穴を探す<br/>No skirmisher?<br/>Utilityが不適切?] --> C[勝ち筋を定義]
    B[自分の強みを探す<br/>Damage combo?<br/>Playstyle synergy?] --> C
    C --> D[その勝ち筋に沿って<br/>priorityを配分]
```

| 見る項目 | 具体例 |
| --- | --- |
| 相手の不足 | skirmisher不在、遅すぎる編成、マップに合わないutility |
| 自分の強み | damage combo、塗り相性、initiationと回収の噛み合い |
| 良い勝ち筋 | 再現しやすく、崩れても立て直しやすい |

---

## <i class="fa-solid fa-chart-line"></i> メタゲームと武器評価の見方

- meta は「従うもの」ではなく、**皆が何をしているか**という環境情報
- 勝つには meta の内側に収まることではなく、**meta が作る弱点を突くこと**が必要
- 「ほぼ全武器に仕事はある」が、常時重要な priority に触れにくい武器は utility 側へ寄りやすい

| 誤解 | 原文の立場 |
| --- | --- |
| metaだから正しい | metaは exploit の対象でもある |
| 全武器が同格 | 役割はあるが、優先順位への触れやすさに差がある |
| 低tierは無価値 | nicheだが刺さる局面はある |

---

## <i class="fa-solid fa-flag-checkered"></i> まとめ

- この文書の中心は **固定ロール論ではなく priority 管理**
- role は label、試合の本体は **shift と win condition の判断**
- 上達の鍵は「自分の役」を守ることではなく、**今チームに足りない priority を埋めること**

```mermaid
mindmap
  root((Fluid System))
    Priorities
      Don't team wipe
      Engage
      Win fights
      Accelerate
    Roles
      Anchor
      Skirmisher
      Slayer
      Utility
    Dynamic Play
      Shifting
      Inertia
      Isolation
      Splitting
    Winning
      Win Condition
      Meta Reading
```

### <i class="fa-solid fa-key"></i> 一言で言えば

**「何を持つ武器か」より、「今この局面で何を満たすべきか」でチームを見る」**
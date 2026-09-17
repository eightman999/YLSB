# Local LLM / YLSB — 2026-09-17 イベントまとめ

## 位置づけ

イベント中のローカルLLM、JEV、高速推論、GPU構成、コミュニティに関する会話を
Local LLM / YLSB の観点で整理する。

---

## 1. JEV / System-One系への関心

イベント中、JEVについて複数人で話があり、

- 高速
- 安価
- 選択問題に向く
- 音声対話 / ゲーム等の低レイテンシ用途
- API利用は安いが、スケールすると費用が増える
- local版があれば面白い

という期待が共有されていた。

**Transcript:** 1:00:59–1:04:18

重要なのは、LLMのように長文生成させるのではなく、

> 状態 → 選択

に特化した高速モデルの需要が実際にあること。

---

## 2. YLSBへの示唆

YLSBは単なる `tok/s` leaderboard だけでなく、

### latency class を分ける

- long-form generation
- coding
- realtime dialogue
- decision / classification
- agent action selection

で評価を分けた方がよい。

JEVのような非生成/短出力系は、
通常の `tg128` だけで比較すると特徴が見えにくい。

---

## 3. ローカルLLM構成の会話

イベントでは、

- P100 + RTX 3060
- layer split
- 27B級モデル
- DGX Spark
- B100系
- multi-GPU
- V100購入
- 電力問題
- 200V化したmulti-GPUユーザー

など、かなり実運用寄りの話が出た。

**Transcript:** 1:22:34–1:28:42

これは、ローカルLLMの関心が
「モデルを動かした」から、

> throughput / memory bandwidth / VRAM / power / cost

へ移っていることを示している。

---

## 4. YLSBで追加したい指標

### Hardware
- GPU count
- VRAM total
- memory bandwidth
- PCIe topology
- CPU RAM
- storage
- power draw

### Inference
- cold load
- warm load
- pp512
- tg128
- TTFT
- inter-token latency
- context length
- offload ratio

### Cost
- hardware acquisition cost
- W / token
- ¥ / million generated tokens equivalent
- performance / ¥

### Architecture
- single GPU
- homogeneous multi-GPU
- heterogeneous multi-GPU
- CPU+GPU
- NVMe assisted

---

## 5. Communityの価値

イベントでは、ローカルLLM・AIエージェント・MCP等のコミュニティを横断して、
ベンダーに縛られず知見交換する価値が話されていた。

**Transcript:** 1:18:26–1:32:35

特に、

> 自分で全部検証することはできないので、人の実験結果を共有する

という考え方はYLSBと非常に相性がよい。

YLSBを個人ベンチから、

> community reproducible benchmark / hardware knowledge base

へ伸ばす余地がある。

---

## 6. 次アクション

1. JEVを「System-1 / decision model」カテゴリとして測る
2. normal LLM と同一指標で比較しすぎない
3. TTFT / decision latencyを重視
4. local-JEV系OSSの再調査
5. YLSBに電力・取得価格を追加
6. hetero GPU splitの再現可能なテンプレート化
7. community result submission形式を検討

---

## 7. 現時点の結論

イベントから見えた需要は、

> **巨大モデルを最高精度で動かすことだけでなく、安く・速く・常時動かすこと。**

YLSBはここを明確に押し出せる。

特に今後は、

**quality × latency × cost × power**

の4軸で見るべき。

![Banner](./.github/banner.svg)

# YLSB v0.4-rc3 — Your Local LLM 標準試験「松竹梅」

**Engine: `v0.4-rc3`（prerelease） · 評価policy: `YLSB-v0.4-rc1` · v0.4 fixture: `fixtures/v0.4-rc1/`**

v0.3の観測データと松竹梅profileは歴史的基準として保持します。engineの更新と評価基準の改訂は別々に管理します。

検証結果は [GitHub Actions](https://github.com/eightman999/YLSB/actions/workflows/verify.yml) とRelease添付のレポートで確認できます。[検証手順と証跡の読み方](docs/VERIFICATION.md)には、対象コミット・検証環境・ログの確認方法を記載しています。

YLSBは、ローカルLLMのモデル単体ではなく、`model / quant / runtime / GPU / split / MTP / KV / context` を含む**実運用構成全体**を比較するためのベンチマークです。

「最も賢いモデル」を1つ決めるのではなく、次のような実際の構成選定に使います。

- この新しいGPU・モデル・runtimeを詳しく試す価値があるか
- 量子化や高速化によって、品質や安定性を損なっていないか
- このマシンで普段使うなら、どの構成が最適か
- runtime更新や構成変更による回帰がないか
- 結果を研究・公開比較に使えるだけの再現性があるか

## 松竹梅の選び方

松竹梅はモデルの格付けではなく、**試験の深さ**を表します。迷ったら梅から始め、有望な構成だけ竹、松へ進めます。CoreとHard Sentinelは上位コースへ累積するため、段階を上げても比較基準を維持できます。

| コース | 試験ID | 所要 | 主な内容 | 判断できること |
|---|---|---:|---|---|
| [梅](ume/README.md) | YLSB-UME | 約2時間 | 速度、Core 28問、Hard Sentinel 4問、API smoke | 詳しく測る価値があるか |
| [竹](take/README.md) | YLSB-TAKE | 半日 | 梅 + Core 50問、実用Coding、32K長文、API mixed | 日常採用する構成はどれか |
| [松](matsu/README.md) | YLSB-MATSU | 半日×5日 | 竹 + Core 230問、Coding、日英比較、耐久、再現監査 | 研究・公開比較に使えるか |

包含関係は `梅 ⊂ 竹 ⊂ 松` です。

## 📖 詳細ドキュメント / Full documentation

この README は要約版です。詳細仕様・履歴・実験記録などの全文は [docs/README-full.md](docs/README-full.md) に移動しました。

- [松竹梅の選び方](docs/README-full.md#松竹梅の選び方)
- [何を測るか](docs/README-full.md#何を測るか)
- [比較する構成スロット](docs/README-full.md#比較する構成スロット)
- [比較Lane](docs/README-full.md#比較lane)
- [AI・runner向け必須記録契約](docs/README-full.md#airunner向け必須記録契約)
- [重要な測定ルール](docs/README-full.md#重要な測定ルール)
- [始め方](docs/README-full.md#始め方)
- [公開結果とnormalized corpus](docs/README-full.md#公開結果とnormalized-corpus)
- [ディレクトリ構成](docs/README-full.md#ディレクトリ構成)
- [Legacy Inverse Challenge](docs/README-full.md#legacy-inverse-challenge)
- [Scrapbox要項](docs/README-full.md#scrapbox要項)
- [v0.3](docs/README-full.md#v03)
- [v0.4-rc3（再生成版）](docs/README-full.md#v04-rc3再生成版)

---

**Sponsor:** If this project is useful to you, consider [sponsoring @eightman999](https://github.com/sponsors/eightman999).

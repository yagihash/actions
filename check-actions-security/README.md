# check-actions-security

リポジトリの GitHub Actions のワークフローと action を検査する composite action。[ghalint](https://github.com/suzuki-shunsuke/ghalint)（`ghalint run` と `ghalint act`）と [arbitre](https://github.com/jdx/arbitre)（既定のプロファイル。jactionlint から v3 で改名）を実行する。

各リポジトリの CI から、ツールのダウンロード・検証・実行の手順を書かずに呼べるようにするための action。検査に使うツールの入れ替えやバージョンの更新は、この action だけを直せば全リポジトリに反映される。

- 各ツールは GitHub Release からダウンロードし、`gh attestation verify` で、リリースのワークフローが署名したものだと確かめてから使う。
- 3 つの検査は、途中のものが失敗しても最後まで実行する（1 回の実行ですべての指摘が見える）。どれかが失敗したら、この action は失敗する。
- ランナーは Linux（X64 / ARM64）のみ。
- arbitre の設定ファイルは `.github/arbitre.yaml`、baseline は `.github/arbitre-baseline.json`。jactionlint のときの `.github/jactionlint.yaml` は v3 の間は警告付きで読まれるが、`.github/jactionlint-baseline.json` は読まれない（名前を変えないと、baseline で抑えていた指摘が出る）。

## Inputs

| 名前 | 必須 | 説明 |
| --- | --- | --- |
| `token` | no | ツールの Release のダウンロードと attestation の検証に使うトークン。既定は `github.token` |

## Usage

先に `actions/checkout` で検査対象を取得しておく。attestation の検証に `attestations: read` が要る。

```yaml
jobs:
  check-actions-security:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
      attestations: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - uses: yagihash/actions/check-actions-security@9f208d1c7c8bdccc9fb897307a18b15375ee5000 # v0.2.0
```

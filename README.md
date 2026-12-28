# ピアノ採譜

音源を楽譜にするブラウザ用ソフトです。処理はすべてパソコンの中で行い、音源は外部に送信しません。

## できること
- **ピアノを採譜**：ピアノだけの演奏を楽譜にします。
- **ピアノ用に編曲**：バンドやオーケストラの曲を、ピアノ独奏またはピアノ伴奏にします（初級・中級・上級）。
- **特定のパートを採譜**：ボーカル、ピアノ、ギター、ベース、その他の楽器、伴奏まとめ（ピアノ＋ギター＋その他）から1つを選んで楽譜にします。

## 使い方
- **パソコンで使う**：`index.html` と `data` フォルダを同じ場所に置き、`index.html` をChromeかEdgeで開きます。インターネット接続は不要です。
- **GitHub Pagesで公開する**：このフォルダの中身をすべてリポジトリに入れ、Settings → Pages で公開します。どのファイルも25MB以下です。

GPUが使えるパソコンでは自動でGPUを使います。

## 利用しているモデル・ライブラリ
| 名前 | 用途 | ライセンス |
|---|---|---|
| Transkun V2 | ピアノ音の採譜 | MIT |
| Hybrid Transformer Demucs（htdemucs_6s, Meta） | パート分け | MIT |
| Kim Vocal 2（Kimberley Jensen / Ultimate Vocal Remover, MDX-Net） | 歌の抜き出し | UVRの案内に従いクレジットを表示（モデル単体のライセンス表記は確認できず） |
| SwiftF0（Lars Nieradzik） | 歌の音程の照合 | MIT |
| Salamander Grand Piano V3（Alexander Holm） | 再生用のグランドピアノ音源 | CC BY 3.0 |
| Basic Pitch（Spotify） | 楽器を問わない採譜 | Apache-2.0 |
| GAME 1.0 small（openvpi） | 歌の音符化 | コードはMIT、学習済みモデルはCC BY-NC-SA 4.0 |
| ONNX Runtime Web（Microsoft） | AIモデルの実行 | MIT |
| OpenSheetMusicDisplay | 楽譜の表示 | BSD-3-Clause |

拍の推定モデルの学習にはASAPデータセット（CC BY-NC-SA 4.0）を使っています。

**非営利で使ってください。** 上記のうち2つが非営利限定の条件を含みます。市販曲などから作った楽譜を公開・配布する場合は、元の曲の権利者の許可が必要になることがあります。

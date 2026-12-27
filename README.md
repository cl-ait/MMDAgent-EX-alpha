# MMDAgent-EX-alpha：ユキの対話システム用の MMDAgent-EX

[MMDAgent-EX](https://github.com/mmdagent-ex/MMDAgent-EX)（CG キャラクターを使った音声対話システムのプラットフォーム）に、[remdis-alpha](https://github.com/cl-ait/remdis-alpha)（ユキの傾聴・自己開示の対話システム）から 48kHz の音声を受け取って再生するための変更を加えたものです。

この README は、新しい Mac でこのリポジトリをビルドするための手順です。ビルドしたら、[remdis-alpha の README](https://github.com/cl-ait/remdis-alpha) の「6. MMDAgent-EX で CG のユキを出す」に戻って、CG のユキを表示します。

> 2026-12-27 に、Remdis が入っていない Mac（M1、macOS 27.3.1）でこの手順を実行し、remdis-alpha と連携した音声対話まで動くことを確かめました。

## 0. 必要なもの

- **Apple Silicon（M1 以降）の Mac、macOS 15 Sequoia 以降。** 古い macOS だと、Homebrew がライブラリを1つずつソースからビルドするので、何時間もかかり、途中で失敗しやすくなります
- **Xcode Command Line Tools と Homebrew。** remdis-alpha の README の「1. 基本のツールを入れる」で入れたもので構いません
- **空き容量 3GB 以上**（ソースとビルド、ビルドに使うライブラリ）

## 1. ビルドに使うライブラリを入れる

```bash
brew install git-lfs cmake glew libjpeg jpeg-turbo re2 minizip libsndfile libsamplerate sox rabbitmq-c libomp librdkafka pcre2 openssl@3
brew link --force libomp
git lfs install
```

5分ほどかかります。git-lfs は、大きなファイルを Git で扱う仕組みです。このリポジトリの一部（Open JTalk の辞書など）がこれで管理されています。

MMDAgent-EX の公式の一覧には `poco` も入っていますが、**brew の poco は入れないでください。** brew の poco は新しすぎて（1.14 以降）、MMDAgent-EX のビルドが失敗します。代わりに、次の手順で古い版（1.12.4）を自分でビルドして入れます。

> **OpenSSL 3 を使う理由：** brew は sox などの依存として OpenSSL 4 も入れます。ところが Poco 1.12.4 は OpenSSL 3 までにしか対応していないので、OpenSSL 4 でビルドすると `X509Certificate.cpp` でエラーになります。そこで、下の 2・3 では **OpenSSL 3 を使うよう明示して**ビルドします（`OSSL=...` の行と、`-DOPENSSL_ROOT_DIR`・`-DCMAKE_C_FLAGS`・`-DCMAKE_CXX_FLAGS` の3つ）。ライブラリだけでなくヘッダーも OpenSSL 3 にするため、3つとも必要です。

## 2. Poco 1.12.4 をビルドして入れる

Poco は、MMDAgent-EX が RabbitMQ との通信などに使う C++ のライブラリです。ビルドに2分ほどかかります。

```bash
cd ~/work
curl -L --retry 5 -o poco-1.12.4.tar.gz https://github.com/pocoproject/poco/archive/refs/tags/poco-1.12.4-release.tar.gz
tar xzf poco-1.12.4.tar.gz
cd poco-poco-1.12.4-release
mkdir -p cmake-build && cd cmake-build
OSSL="$(brew --prefix openssl@3)"
cmake .. -DPOCO_UNBUNDLED=ON -DOPENSSL_ROOT_DIR="$OSSL" -DCMAKE_C_FLAGS="-I$OSSL/include" -DCMAKE_CXX_FLAGS="-I$OSSL/include"
make -s -j
sudo make install      # /usr/local に入れる。Mac のログインパスワードを聞かれる
```

`ls /usr/local/lib | grep Poco` で `libPocoFoundation.94.dylib` などが出れば OK です。

## 3. MMDAgent-EX をビルドする

```bash
cd ~/work
git clone https://github.com/cl-ait/MMDAgent-EX-alpha.git MMDAgent-EX
cd MMDAgent-EX
git lfs pull        # Git LFS で管理しているファイル（Open JTalk の辞書など）の中身を取ってくる
OSSL="$(brew --prefix openssl@3)"
cmake -S. -Bbuild -DCMAKE_BUILD_TYPE=Release -DOPENSSL_ROOT_DIR="$OSSL" -DCMAKE_C_FLAGS="-I$OSSL/include" -DCMAKE_CXX_FLAGS="-I$OSSL/include"
cmake --build build -j
```

1分ほどで終わります。`~/work/MMDAgent-EX/Release/MMDAgent-EX` と `Release/Plugins/` の下の `.so` ファイルができていれば成功です。

- `git lfs pull` でエラーが出ても、remdis-alpha で使うぶんには困りません（Open JTalk の辞書は MMDAgent-EX に内蔵の音声合成用で、remdis-alpha ではユキの声を remdis-alpha 側で作るため）
- ビルド中に `ld: warning: search path ... not found` という警告が出ることがありますが、無視して構いません

ビルドできたら、[remdis-alpha の README](https://github.com/cl-ait/remdis-alpha) の「6. MMDAgent-EX で CG のユキを出す」に戻ってください。

## 4. 48kHz と 16kHz の切り替え

remdis-alpha の音声合成（Irodori-TTS）は 48kHz の音声を送ります。そのため、このリポジトリの `Release/AppData/Julius/jconf_phone.txt` の最後に `-48` を足してあります（48kHz で再生し、口の動きを決める音声認識には 16kHz に下げて渡す）。

remdis-alpha の元の Remdis の構成（`tts.py`、16kHz）を使うときは、この `-48` の行を消してください。消さないと声が3倍速になります。48kHz に戻すときは、行を戻します。

## 5. うまくいかないとき

| 症状 | 原因と対処 |
|---|---|
| `brew install` が「Building from source」で長い時間止まる | macOS が古い。macOS 15 以降にする |
| MMDAgent-EX のビルドで `Utf8Proc` などのエラー | brew の poco が入っている。`brew uninstall poco` をしてから 2 をやり直す |
| Poco のビルドで `X509Certificate.cpp` の `_X509_NAME_oneline_utf8` などのエラー | OpenSSL 4 を使ってしまっている。`cmake-build` を消して、2 の `OSSL=...` を含む手順どおりにやり直す |
| MMDAgent-EX のビルドで libomp のエラー | `brew link --force libomp` |
| 起動時に `objc[...]: Class GLFW... is implemented in both` が大量に出る | 無視してよい警告 |
| 声が3倍速・低すぎる | 音声合成の周波数と `jconf_phone.txt` の `-48` が合っていない。Irodori（48kHz）なら `-48` あり、`tts.py`（16kHz）なら `-48` なし |

---

## ライセンスと著作権

このリポジトリは、[MMDAgent-EX](https://github.com/mmdagent-ex/MMDAgent-EX)（Apache License 2.0）を改変したものです。改変した部分も含めて、[Apache License 2.0](LICENSE) で公開します。

```
Original work: MMDAgent-EX (https://github.com/mmdagent-ex/MMDAgent-EX)
Copyright 2022-2023 Nagoya Institute of Technology

Modifications Copyright 2026 MMD-Lucky

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

### 元の MMDAgent-EX からの変更

もとにしたのは、MMDAgent-EX の 6c0e54e（fix: remove unused AGL framework from macOS link options (#27)）です。それまでの履歴は、元のリポジトリのものをそのまま残しています。

| ファイル | 変更 |
|---|---|
| `Release/AppData/Julius/jconf_phone.txt` | 48kHz の音声を受け取るための `-48` を足した（ファイルの中にも、改変したことを書いている） |
| `README.md` | この文書に書き換えた。元の README の Citation 以降は、下にそのまま残している。元の README の全体は [MMDAgent-EX のリポジトリ](https://github.com/mmdagent-ex/MMDAgent-EX) を、日本語版は `README.ja.md`（変更していない）を見てください |

---

## 元の MMDAgent-EX の README より

以下は、元の MMDAgent-EX の README の Citation 以降を、そのまま載せたものです。同梱しているライブラリのライセンスと、利用のガイドライン（ELSI Guidelines）も含まれます。

## Citation

If you use MMDAgent-EX in academic work, please cite like this:

**APA**

```text
Lee, A. (2023). MMDAgent-EX (Version 1.0.0) [Computer software]. https://doi.org/10.5281/zenodo.10427369
```

**BibTeX**

```text
@software{Lee_MMDAgent-EX_2023,
  author = {Lee, Akinobu},
  doi = {10.5281/zenodo.10427369},
  license = {Apache-2.0},
  month = dec,
  title = {{MMDAgent-EX}},
  url = {https://github.com/mmdagent-ex/MMDAgent-EX},
  version = {1.0.0},
  year = {2023}
}
```

## License

MMDAgent-EX is distributed under the Apache License, Version 2.0.

MMDAgent-EX depends on various open-source softwares and libraries. Some of them are also included in this repository.  For licensing issues, please consult each license of the software:

- MMDAgent
- Bullet Physics
- FreeType
- GLFW
- GLEW
- libjpeg
- libpng
- librdkafka
- libsndfile
- libsamplerate
- UTF8-CPP
- google/re2
- zlib
- PortAudio
- Open JTalk
- Julius
- POCO C++ Libraries
- RabbitMQ
- cpp-httplib

When using materials in this system, i.e. MMD 3D model, music, motions etc., please take care of their licenses.

## ELSI Guidelines

These guidelines outline the ethical, legal and social issues to be observed when using MMDAgent-EX.

Disallowed usage of our software:

- Illegal activity
- Child Sexual Abuse Material or any content that exploits or harms children
- Promotion of hateful, harassing, or violent content
- Activity that has high risk of physical harm, including:
  - Weapons development
  - Military and warfare
  - Management or operation of critical infrastructure in energy, transportation, and water
  - Content that promotes, encourages, or depicts acts of self-harm, such as suicide, cutting, and eating disorders
- Fraudulent or deceptive activity, including:
  - Scams
  - Coordinated inauthentic behavior
  - Plagiarism
  - Disinformation
  - Impersonation or misrepresentation of an actual person, group, or organization for the purpose of deceiving others
- Actions harmful to the MikuMikuDance related community and its fun society:
  - Creation and disribution of contents that violates the rights of copyright holders of models, motions, music, etc.
  - Ignoring guidelines set by the copyright holders.
  - Unauthorized redistribution, plagiarism, and impersonation of the original creators.

## Contacts

-  [Lee Laboratory, Nagoya Institute of Technology](https://www.slp.nitech.ac.jp/en/)

## Acknowledgments

MMDAgent-EX:

- Akinobu Lee (Nagoya Institute of Technology, Japan)

MMDAgent:

- Keiichi Tokuda (Nagoya Institute of Technology, Japan)
- Akinobu Lee (Nagoya Institute of Technology, Japan)
- Keiichiro Oura (Nagoya Institute of Technology, Japan)
- Daisuke Yamamoto (Nagoya Institute of Technology, Japan)


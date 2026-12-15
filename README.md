# ヒビツムグ — HIBITSUMUGU

**「ただいま」と「おかえり」から、日々を紡ぐ。**

## 作品概要

ヒビツムグは、生活リズムの異なる家族のコミュニケーションを支援するIoTプロダクトです。玄関での何気ない挨拶や伝言を活用し、互いの日常を知るきっかけを生み出すことを目指しています。

新たな行動を求めるのではなく、すでにある暮らしの中からコミュニケーションを生み出すことを大切にしています。

## システム構成

```mermaid
flowchart LR
    A[M5Stack Core2] -->|HTTP POST / PCM音声| B[Python・Flask]
    B --> C[faster-whisper / 音声認識]
    C --> D[挨拶判定・伝言抽出]
    A -->|登録用音声| E[SpeechBrain / 特徴量抽出]
    E --> F[(SQLite)]
    D --> G[本人による確認]
    G --> F
    F --> H[Webアプリ]
    E -.-> I[話者識別スコア計算]
    D -.-> J[挨拶の音声応答]
```

破線は、通常利用への統合・動作確認が必要な機能を示します。

## 主な機能と開発状況

| 機能 | 内容・状況 |
| --- | --- |
| 音声取得・受信 | デバイスから16 kHz・16 bit・モノラルのPCM音声をHTTPで受信し、WAVに変換 |
| 音声認識 | faster-whisperのbaseモデルで日本語を文字起こし |
| 挨拶判定 | 正規表現で文頭の挨拶を判定し、IN・OUTと伝言を抽出 |
| 家族登録 | 本人の同意を得て、10種類の音声特徴量を登録 |
| 話者識別 | ECAPA-TDNNで特徴量を抽出し、登録音声とのコサイン類似度の上位3件の平均を計算する機能を実装。通常モードへの統合は未完了 |
| 行動記録 | チェックイン画面で本人が内容を確認した後、SQLiteに記録 |
| Web UI | 家族情報、在宅・外出状況、伝言等を扱う画面を実装。現行版はサーバーを動かすMacからのアクセスに制限 |
| 音声応答 | サーバー側で返答内容を判定・表示。M5Stackでの音声再生との統合は公開ソースのみでは確認できない |

## 使用技術

- デバイス：M5Stack Core2（内蔵マイク・スピーカー）
- 通信：Wi-Fi、HTTP
- サーバー：Python、Flask
- 音声認識：faster-whisper（Whisper base、CPU・INT8）
- 話者識別：SpeechBrain（spkrec-ecapa-voxceleb）、PyTorch、NumPy
- データ管理：SQLite
- Web UI：HTML、CSS、JavaScript

## ファイル構成

```text
hibitsumugu/
├── README.md
├── server/
│   ├── server.py          # サーバー・音声受信・チェックイン処理
│   ├── registration.py    # 家族・音声登録、照合処理
│   ├── members.py         # 家族情報管理
│   ├── database.py        # 行動記録の保存・取得
│   ├── greeting.py        # 挨拶判定・伝言抽出
│   ├── transcribe.py      # 音声認識
│   ├── speaker.py         # 特徴量抽出・類似度計算
│   ├── test_accuracy.py   # 精度検証
│   ├── static/            # CSS・JavaScript・画像等
│   └── templates/         # Web画面のHTML
└── tests/                 # 検証用Pythonプログラム
```

デバイス側のArduinoスケッチは確認対象のZIPには含まれていないため、別途追加が必要です。

## サーバーの起動方法（Mac）

Python環境を用意し、リポジトリのルートディレクトリで以下を実行します。

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install flask faster-whisper speechbrain torch torchaudio numpy
export OMIOKURI_DEVICE_TOKEN="任意の十分に長い秘密のトークン"
python3 server/server.py
```

ブラウザで `http://127.0.0.1:5001` を開きます。初回起動時はモデルの取得にインターネット接続が必要になる場合があります。デバイスとの通信には、サーバーと同じデバイストークンの設定が必要です。

上記はソースコードに基づく起動手順です。依存ライブラリのバージョン固定や、新規環境での再現性検証は未実施です。

## プライバシーへの配慮

- 音声登録時に本人の同意を確認します。
- プロフィール管理や行動記録の閲覧はローカルアクセスに制限しています。
- デバイスからの音声送信にはトークンによる認証を使用します。
- 通常の音声解析で生成する一時WAVファイルは処理後に削除します。
- 家族の実音声、音声特徴量、個人データベース、認証情報は公開リポジトリに含めません。

## 今後の開発

通常モードでの自動話者識別、行動記録、音声応答の統合と、誤認識時の処理、利用者の意思に基づく情報共有の設計を進めます。

## 使用モデル・ライブラリ

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [SpeechBrain](https://github.com/speechbrain/speechbrain)
- [ECAPA-TDNN 音声識別モデル](https://huggingface.co/speechbrain/spkrec-ecapa-voxceleb)
- [Flask](https://flask.palletsprojects.com/)

各ライブラリ・モデル・素材の利用条件はそれぞれの配布元を参照してください。

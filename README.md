# mt4-TickRecorder

MetaTrader 4 で受信したティック（Ask / Bid）を、そのまま CSV ファイルに記録する EA です。
MT4 が標準では保存しないティックデータを、自分の環境で集めたいときに使います。

A MetaTrader 4 Expert Advisor that writes every incoming tick (time, Ask, Bid) to a daily CSV file.

## 出力

- 保存先：MT4 のデータフォルダ内の `MQL4/Files/`
- ファイル名：`<通貨ペア>_<日付>.csv`（例：`USDJPY_2022.10.21.csv`）。日付が変わると新しいファイルに切り替わります。
- 内容（ヘッダーなし）：

```
2022.10.21 08:00:01,149.123,149.120
時刻（サーバー時間）,Ask,Bid
```

- 同じ日に EA を再起動した場合は、既存のファイルの末尾に追記します。
- 時刻は秒単位のため、同じ秒に複数のティックが来ると同じ時刻の行が並びます。

## 導入方法

1. MT4 の「ファイル」→「データフォルダを開く」を選び、`MQL4/Experts/` に `TickRecorder.mq4` を置きます。
2. MetaEditor で開いてコンパイルします（またはMT4を再起動）。
3. 記録したい通貨ペアのチャートに設定します。通貨ペアごとにチャートを開いて設定してください。

発注は一切しません。

## ライセンス

[MIT](LICENSE)

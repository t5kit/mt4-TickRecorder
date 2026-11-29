# mt4-TickRecorder

A MetaTrader 4 Expert Advisor that writes every incoming tick (time, Ask, Bid) to a CSV file.
Use it to collect tick data, which MT4 does not store by default.

## Output

- Location: `MQL4/Files/` in the MT4 data folder
- File name: `<Symbol>_<Date>.csv` (e.g. `USDJPY_2022.10.21.csv`). A new file is started each day.
- Format (no header):

```
2022.10.21 08:00:01,149.123,149.120
time (server time),Ask,Bid
```

- If the EA is restarted on the same day, it appends to the existing file.
- Timestamps have one-second resolution, so several ticks in the same second share the same time.

## Installation

1. In MT4, choose **File → Open Data Folder** and copy `TickRecorder.mq4` into `MQL4/Experts/`.
2. Open it in MetaEditor and compile (or restart MT4).
3. Attach it to a chart of each symbol you want to record (one chart per symbol).

It never places orders.

## License

[MIT](LICENSE)

# Trading Data

V5.1 均线密集突破交易系统 — 原始行情数据

## 目录结构

```
backtest/    — 回测用原始K线数据（M15/H1/H4，6-6.5年）
  BTC_M15.json   BTC_H1.json   BTC_H4.json
  ETH_M15.json   ETH_H1.json   ETH_H4.json
  SOL_M15.json   SOL_H1.json   SOL_H4.json
  BNB_M15.json   BNB_H1.json   BNB_H4.json
  DOGE_M15.json  DOGE_H1.json  DOGE_H4.json
  XRP_M15.json   XRP_H1.json   XRP_H4.json
```

## 数据格式

每条K线: `{ t: unix_ms, o: open, h: high, l: low, c: close, v: volume }`

## 策略

20/60/120 均线密集突破交易系统。M15 8根密集 + M15方向 + H1一致。

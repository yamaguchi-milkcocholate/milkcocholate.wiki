### 20181002時点

```Scheduler``` : 定期実行の設定を行うクラス

定期実行で行う処理は、○○Runnerクラスのprocessingメソッド。

Schedulerには、
1. Runnerクラスのインスタンス
2. 開始時刻
3. 終了時刻
4. 2回目の実行時刻

を渡し、3回目以降の実行は等間隔に行う。

```python
# 引数を準備
runner = realtimerunner.RealTimeRunner('btc_jpy')
now = datetime.datetime.now()
start = (now.year, now.month, now.day, now.hour, 30, 0)
end = (now.year, now.month, now.day, now.hour + 1, 30, 0)
second = (now.year, now.month, now.day, now.hour, 35, 0)

# インスタンス化
sche = scheduler.Scheduler(runner, start, end, second)

# 定期実行開始　戻り値は引数に渡したrunner
# runnerがプロパティなどにデータを持てば、受け取れる
runner = shce()  

# 実行終了
# データを参照
runner.show_ticker_list()
runner.show_depth_list()

```

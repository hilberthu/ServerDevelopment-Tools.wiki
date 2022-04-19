# 利用perf输出火焰图
# 思路
* 先数据统计，然后可视化
* 统计工具：perf linux系统一般默认安装
* 火焰图工具：有好几个工具，选的这个https://github.com/brendangregg/FlameGraph
# 操作
## 1. 第一步
perf record -e cpu-clock -p [pid] -g
说明：
record：默认在当前目录下生成数据文件：perf.data
-e：指定性能事件
-p：指定分析进程的PID
-g：额外记录函数的调用关系
Ctrl+C终止统计后，会在本地生成文件perf.data
perf report -i perf.data
文档格式参看，不直观

## 2. 第二步
perf script -i perf.data > perf.unfold
解析perf.data

## 3. 第三步
./stackcollapse-perf.pl perf.unfold > perf.folded
格式化perf.unfold，导出为新的格式

## 4. 第四步
./flamegraph.pl perf.folded > perf.svg
输出svg图
stackcollapse-perf.pl、flamegraph.pl 这两个脚本从上面的地址直接下载就可以。

## 快捷操作：
perf script | FlameGraph/stackcollapse-perf.pl | FlameGraph/flamegraph.pl > process.svg

perf record -F 99 -p 3887 -g -- sleep 30
perf record 表示采集系统事件, 没有使用 -e 指定采集事件, 则默认采集 cycles(即 CPU clock 周期), -F 99 表示每秒 99 次, -p 13204 是进程号, 即对哪个进程进行分析, -g 表示记录调用栈, sleep 30 则是持续 30 秒.

样例

![perf](https://user-images.githubusercontent.com/5734402/163978812-8682cac4-1ad7-4a35-8ee6-103a6153a9ee.svg)

用浏览器打开
参考
https://blog.csdn.net/iamzhongyong/article/details/84459305
https://www.cnblogs.com/happyliu/p/6142929.html
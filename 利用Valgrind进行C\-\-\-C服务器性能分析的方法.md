# 利用Valgrind进行C++/C服务器性能分析的方法
## step1
安装valgrind，centos系统可以用yum install -y valgrind 命令安装
## step2
安装QCachegrind,可以到http://kcachegrind.sourceforge.net/html/Home.html下载最新的安装包进行安装，是免费的
## step3
以valgrind启动C++/C进程：valgrind --tool=callgrind --separate-threads=yes  /usr/local/app/tars/tarsnode/data/ForGameALian.GameLogicServer/bin/GameLogicServer --config=/usr/local/app/tars/tarsnode/data/ForGameALian.GameLogicServer/conf/ForGameALian.GameLogicServer.config.conf
参数--separate-threads=yes表明把不同的线程分开统计到多个文件中。
## step4
启动压力测试脚本，让进程处于较大负载的状态

## step5
ctrl+c，终止进程，此时性能采集文件已经生成：
![image](https://user-images.githubusercontent.com/5734402/163980088-c557e065-03a6-42e2-a8e8-2d38a445be12.png)

每个线程都有一个对应文件
## step6
在windows下，利用QCachegrind打开上面的文件，就会呈现对应线程每个函数的cpu消耗比，从而就可以进行热点分析了
![image](https://user-images.githubusercontent.com/5734402/163980134-3fe0eaaf-3a6f-40c8-a2d4-a1dd7cf49e6a.png)


valgrind与其他性能分析工具对比
优势：相比perf，gprof而言，valgrind最大的优势是可以分线程进行分析。当线程较多，调用栈比较深的时候，perf生成的火焰图会丢失很多函数名，从而不能很好的定位性能热点。
缺点：valgrind的实现原理是侵入式的，会对每个函数调用进行打点计数，从而会造成进程的执行效率变得很慢（约降为原始进程的20%）。

参考链接：
https://zhuanlan.zhihu.com/p/34629489
GoTask通过[Swoole进程管理功能](https://wiki.swoole.com/#/process)启动Go进程作为Swoole主进程边车(Sidecar)，利用[高速进程通讯](https://wiki.swoole.com/#/learn?id=%e4%bb%80%e4%b9%88%e6%98%afipc)将任务投递给边车处理后接收返回值。

## 特性 Feature

* 超高速低消耗
* Co/Socket实现，100%协程化
* 支持Unix Socket、TCP、stdin/stdout管道
* 边车自动启停
* 支持远程异常捕获
* 支持结构化数据、二进制数据投递
* go边车兼容[net/rpc](https://cloud.tencent.com/developer/section/1143675)
* 自带连接池支持
* 可独立使用，也可深度融合Hyperf

## 使用场景 Perfect For
* 执行阻塞函数，如MongoDB查询
* 执行CPU密集操作，如机器学习
* 接入Go语言生态，如Kubernetes
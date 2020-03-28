## 哲学

> 在php-fpm的应用中，经常会将一个任务异步投递到Redis等队列中，并在后台启动一些php进程异步地处理这些任务。Swoole提供的TaskWorker是一套更完整的方案，将任务的投递、队列、php任务处理进程管理合为一体。通过底层提供的API可以非常简单地实现异步任务的处理。另外TaskWorker还可以在任务执行完成后，再返回一个结果反馈到Worker。

在Swoole协程普及后，Swoole的TaskWorker一般来说承担三个责任：

1. 遇到CPU密集型的操作，扔进来。
2. 遇到暂时无法协程化的IO操作（如MongoDB），扔进来。
3. 遇到某些组件不支持协程，扔进来。

前两条TaskWorker能做的，Go都可以做的更好。第三条嘛，虽然放弃了PHP生态比较遗憾，但是可以接入Go生态也不错。

GoTask提供了与Swoole TaskWorker非常接近的使用体验，目标是在一些场景下取代TaskWorker，直接用Go做Swoole的有力补充。
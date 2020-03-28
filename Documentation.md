## 原理
PHP将数据用json序列化后传递给Go。Go将json反序列化成指定方法中约束的类型。Go运算完成后，通过同样的方式将结果序列化投递给PHP，PHP反序列化拿到数组。

通过添加`PAYLOAD_RAW` flag，也可以不序列化，直接投递字节。

## 创建一个GoTask
PHP侧一共有四种GoTask实现，具有共同的interface，可以根据情况选择。
```php
interface GoTask
{
    function call($method, $payload = null, $flag = 0);
}
```
|  | 限单协程使用 | 跨协程使用 | 
|--|--| -- |
| 通过Socket投递 | SocketIPC | SocketGoTask |
| 通过标准输入输出投递 | PipeIPC | PipeGoTask |

在Hyperf中，通过容器注入GoTask，注入的实例是SocketGoTask，当做单例使用即可。

```php
$socketIPC = new SocketIPC('127.0.0.1:6001');
$pipeIPC = new PipeIPC($process); //Swoole\Process
$socketGoTask = new SocketGoTask($connectionPool); //Reasno\GoTask\GoTaskConnectionPool
$pipeGoTask = new PipeGoTask($process); //Swoole\Process
```

go侧需要至少一个[net/rpc](https://golang.org/pkg/net/rpc/)风格的Struct作为服务容器，

```go
type T struct {}
// net/rpc structs must have method like this:
func (t *T) MethodName(argType T1, replyType *T2) error
```

调用`gotask.Register(new(T))`将其注册，然后执行`gotast.Run()`启动服务。
```go
// Register a net/rpc compatible service
func Register(receiver interface{}) error
```
```go
// Run the sidecar, receive any fatal errors.
func Run() error
```

## 函数定义
```php
interface GoTask
{
    function call($method, $payload = null, $flag = 0);
}
```
* $method: IPC函数名，形如'Struct.Func'。
* $payload: 需要传递的信息。任何可以JSON序列化的值均可。
* $flag: IPC协议的Flag。
  * Reasno\GoTask\GoTask::PAYLOAD_RAW：不自动序列化payload，作为[]bytes传递给Go

```go
func (app *App) HelloString(payload interface{}, result *interface{}) err error
```

* app: go注册的服务struct
* payload：接收的信息。可以约束类型。
* result：返回的信息。
* err: 如果不为nil，则会转化为PHP侧的异常抛出
* 服务interface与net/rpc兼容。

### 结构化投递示例

```php
$task->call('App.HelloStruct', [
        'firstName' => 'LeBron',
        'lastName' => 'James',
        'id' => 23,
    ]));
```

```go
type Name struct {
	Id        int    `json:"id"`
	FirstName string `json:"firstName"`
	LastName  string `json:"lastName"`
}

func (a *App) HelloStruct(name Name, r *interface{}) error {
	*r = map[string]Name{
		"hello": name,
	}
	return nil
}
```

### 二进制投递示例
```php
$task->call('App.HelloBytes', base64_encode('My Bytes'), GoTask::PAYLOAD_RAW);
```

```go
func (a *App) HelloBytes(name []byte, r *[]byte) error {
	reader := base64.NewDecoder(base64.StdEncoding, bytes.NewReader(name))
	*r, _ = ioutil.ReadAll(reader)
	return nil
}
```
## 边车进程启动参数

```bash
  -address string
    	must be a unix socket or tcp address:port like 127.0.0.1:6001
  -standalone
    	ignore parent process status
```
* 如果缺少address参数，则使用stdin/stdout管道通讯。
* 如设置standalone参数则边车独立Swoole进程运行。

PHP将数据用json序列化后传递给Go。Go将json反序列化成指定方法中约束的类型。yun

## 函数定义
```php
function call($method, $payload = null, $flag = 0);
```
* $method: IPC函数名，形如'Struct.Func'。
* $payload: 需要传递的信息。任何可以JSON序列化的值均可。
* $flag: IPC协议的Flag。
** Spiral\Goridge\RelayInterface::PAYLOAD_RAW：不自动序列化payload，作为[]bytes传递给Go

```go
func (app *App) HelloString(payload interface{}, result *interface{}) error
```

* app: go注册的服务struct
* payload：接收的信息。可以约束类型。
* result：返回的信息。


# Grpc

Чтобы запустить grpc сервер на macos нужно добавить в appsettings.json

```json
"Kestrel": {
    "Endpoints": {
      "gRpcEndpoint": {
        "Url": "http://localhost:5000",
        "Protocols": "Http2"
      }
    }
}
```

А также намапить grpc reflexion 
```csharp
public static void UsePresentationGrpc(this WebApplication application)
{
  application.MapGrpcService<SessionController>();
  application.MapGrpcReflectionService();
}
```

Протестировать можно с помощью grpcui
``` bash
grpcui -plaintext localhost:5000
```

## Передача данных
Цель Grpc -- сделать передачу данных максимально похожей на простой вызов метода.

Поэтому когда кидается исключение в одном сервисе, вызванном с помощью Grpc, в другом сервисе тоже кидается исключение

Фомально:
- gRPC-фреймворк перехватывает это исключение.
- Он не превращает его в JSON или HTML (как делает REST), а упаковывает информацию в HTTP/2 trailers — специальные заголовки, которые отправляются в самом конце HTTP-ответа.
- По сети передается только код возврата и сообщение
- на стороне клиента это исключение превращается в новый экземпляр RpcException

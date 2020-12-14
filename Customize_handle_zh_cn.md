### 说明
`HttpClient`开放了底层的接口，支持用户自定义响应信息处理逻辑，用于处理接收到的响应头，响应body(分块的)，trailers等数据。

### 使用方式
#### 方式一：自定义Handler
```java
public class FileHandler extends Handler {
    private static final String PATH = "xxxx";

    private RandomAccessFile file;

    @Override
    public void onStart() {
        String fileName = response().headers().get("fileName");
        try {
            file = new RandomAccessFile(new File(PATH, fileName), "rw");
        } catch (FileNotFoundException e) {
            // Handle execption
        }
    }

    @Override
    public void onData(Buffer content) {
        if (file != null) {
            byte[] data = new byte[content.readableBytes()];
            content.readBytes(data);
            try {
                file.write(data);
            } catch (IOException e) {
                // Handle exception
            }
        } else {
            throw new IllegalStateException("file is null");
        }
    }

    @Override
    public void onEnd() {
        IOUtils.closeQuietly(file);
    }

    @Override
    public void onError(Throwable cause) {
        IOUtils.closeQuietly(file);
    }
}

```
如上所示，自定义一个用于文件下载的Handler，并在构建`HttpClient`时传入该`FileHandler`。如下：
```java
final HttpClient client = HttpClient.create()
        .handler(new FileHandler())
        .readTimeout(5000).build();
final HttpRequest request = HttpRequest.get("http://127.0.0.1:8080/abc").build();

CompletableFuture<HttpResponse> response =  client.execute(request);

response.whenComplete((rsp, th) -> System.out.println(rsp.status()));

// Wait for complete
System.in.read();
```
需要注意地是，当需要使用自定义的`Handler`来处理响应数据时必须使用`execute()`相关方法来执行请求。

#### 方式二：自定义Handle

除了自定义上述`Handler`之外，`HttpClient`提供了一种更优雅的流式写法来处理响应数据，使用示例如下：
```java
final HttpClient client = HttpClient.create()
        .handle((Handle h) -> {
            h.onData((Buffer buf) -> {
                System.out.println("Received response data: " + buf.readableBytes());
            })
            .onTrailer((HttpHeaders trailers) -> h.trailers().add(trailers))
            .onEnd((Void v) -> {
                System.out.println("Response end");
            })
            .onError((Throwable t) -> System.out.println("Unexpected error: " + t.getMessage()));
        })
        .readTimeout(5000).build();
final HttpRequest request = HttpRequest.get("http://127.0.0.1:8080/abc").build();

CompletableFuture<HttpResponse> response =  client.execute(request);

response.whenComplete((rsp, th) -> System.out.println(rsp.status()));

// Wait for complete
System.in.read();

```
如上所示，当接收到请求数据时会调用用户自定义的`Handle`来处理。
需要注意地是，当需要使用自定义的`Handler`来处理响应数据时必须使用`execute()`相关方法来执行请求。
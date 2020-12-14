### About
ESA HttpClient is an asynchronous event-driven http client based on netty which supports:
- Http1/H2/H2cUpgrade
- Https
- HAProxy
- Epoll/NIO
- Interceptor
- Filter
- Retry, Redirect, 100-expect-continue
- Chunked read/write
- Multipart
- Metrics

### Quick Start
It's so easy to get start with `ESA HttpClient`.

#### Step one: Add dependency
```xml
<dependency>
    <groupId>com.github.esastack</groupId>
    <artifactId>httpclient</artifactId>
    <version>${esa-httpclient.version}</version>
</dependency>
```
#### Step two: Send a request and handle it's response
```java
final HttpClient client = HttpClient.create()
        .version(HttpVersion.HTTP_2)
        .h2ClearTextUpgrade(true)
        .build();

final HttpResponse response = client.async(HttpRequest.get("http://127.0.0.1:8081/").build()).get();
logger.info(response.body().string(StandardCharsets.UTF_8));
```

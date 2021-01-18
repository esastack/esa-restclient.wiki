### 说明
`Filter`与实际网络请求有关，每次将完整的请求写入channel之前，`RequestFilter`都会执行；每次从channel读取到完整的响应数据之后，`ResponseFilter`都会执行。

>**特别地，1.`RequestFilter`和`ResponseFilter`相关功能通过优先级最低的`Interceptor`实现。**

>**2.多个`Filter`之间通过`getOrder()`方法返回值区分执行顺序，值越小，优先级越高。**

### 使用方式
#### 方式一：主动配置
```java
final HttpClient client = HttpClient.create().addRequestFilter((request, ctx) -> {  // 仅处理Request
    System.out.println("Request Filter");
    return CompletableFuture.completedFuture(null);
}).addResponseFilter((request, response, ctx) -> {   // 仅处理Response
    System.out.println("Response Filter");
    return CompletableFuture.completedFuture(null);
}).addFilter(new DuplexFilter() {   // 同时处理Request和Response
    @Override
    public CompletableFuture<Void> doFilter(HttpRequest request, FilterContext ctx) {
        System.out.println("Request Filter(Duplex)");
        return CompletableFuture.completedFuture(null);
    }

    @Override
    public CompletableFuture<Void> doFilter(HttpRequest request, HttpResponse response, FilterContext ctx) {
        System.out.println("Response Filter(Duplex)");
        return CompletableFuture.completedFuture(null);
    }
}).build();
```

#### 方式二：Spi记载
`HttpClient`支持通过Spi的方式加载`Filter`，使用时，只需要按照Spi的加载规则将自定义的`Filter`放入指定的目录下即可。
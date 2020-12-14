### 说明
`Interceptor`与用户行为相关，在每次主动调用execute()、async()等方法之后，Filter和实际网络请求发送之前，`Interceptor`的`proceed()`方法将会执行。

>**特别地，1.使用时可以通过`Interceptor`替换原始的`HttpRequest`和`HttpResponse`; 2.`HttpClient`内置的重试、重定向、100-expect-continue协商等功能通过`Interceptor`实现.**

>**2.多个拦截器之间通过`getOrder()`方法返回值区分执行顺序，值越小，优先级越高。**

### 使用方式
#### 方式一：主动配置
在构造`HttpClient`时传入自定义的`Interceptor`实例，如：
```java

final HttpClient client = HttpClient.create().addInterceptor((request, next) -> {
    System.out.println("Interceptor");
    return next.proceed(request);
}).build();

```

#### 方式二：Spi加载
`HttpClient`支持通过Spi的方式加载`Interceptor`接口的实现类，使用时只需要按照Spi的加载规则将自定义的`Interceptor`放入指定的目录下即可。

### 内置拦截器说明
#### 1. 100-expect-continue
`HttpClient`内置了对100("expect-continue")响应码的支持，使用时只需要设置Client或者Request级别的expectContinueEnabled参数为false即可。

#### 2. 重试
`HttpClient`使用内置的`RetryInterceptor`实现重试功能。默认情况下，会对所有抛出连接异常的请求进行重试，其中：最大重试次数为3（不包括原始请求），重试间隔时间为0。使用时，可以通过自定义`RetryOptions`参数更改重试次数、重试条件、重试间隔时间等。

#### 3. 重定向
默认情况下，`HttpClient`会对响应状态码为301，302，303，307，308的请求重定向，其中：最大重定向次数为5（不包含原始请求）。使用时，可以通过maxRedirects更新重定向次数或者禁用重定向功能(maxRedirects=0)。

#### 4. 覆盖内置拦截器
当内置拦截器的功能不能满足用户需求时，可重写对应的内置拦截器的相关方法并通过主动配置或者Spi加载的机制传入，此时，对应的内置拦截器将自动失效。

#### 5. 执行顺序
内置拦截器默认执行顺序如下： 100-expect-continue > 重试 > 重定向
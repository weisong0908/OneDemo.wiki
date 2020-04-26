# Objectives
This project demonstrates using normal HTTP cache in response.

# Getting Started
1. In the `StartUp` class, add and use the Response Caching Middleware.
```c#
services.AddResponseCaching()
```

```c#
app.UseResponseCaching();

app.Use(async (context, next) =>
{
    context.Response.GetTypedHeaders().CacheControl = new Microsoft.Net.Http.Headers.CacheControlHeaderValue()
    {
        Public = true,
        MaxAge = TimeSpan.FromMinutes(10)
    };

    context.Response.Headers[Microsoft.Net.Http.Headers.HeaderNames.Vary] = new string[] { "Accept-Encoding" };

    await next();
});
```
2. From now onwards, `GET` response will have the `cache-control` header.
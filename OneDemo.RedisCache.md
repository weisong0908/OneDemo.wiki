# Objectives
This project demonstrates using Redis to realise distributed caching.

# Getting Started
1. Create a new razor page application
```bash
dotnet new webapp
```
2. Install package for Redis
```bash
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```
3. Run Redis on Docker
```bash
docker pull redis
docker run -d -p 6379:6379 redis
```
4. Add Redis service in `StartUp` class
```c#
services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = "localhost";
});
```
5. Use `IDistributedCache` in code-behind by injecting it to constructor.

# Using Redis Cache
The cache can be read and written by using `_distributedCache.GetAsync("key");` and `_distributedCache.SetAsync("key", value, options);`

*Note: the value read from and written to Redis has to be byte[]. So it has to be encoded by using `Encoding.UTF8.GetString(valueFromRedisInBytes)` and `Encoding.UTF8.GetBytes(valueInWebAppInString)`
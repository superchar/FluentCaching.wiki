Before start using the library, the target Nuget packages should be installed. 
Use .NET CLI to install the target packages (or search _VLobyntsev.FluentCaching_ in IDE package manager)

If the caching data needs to be stored in memory, install 
```
dotnet add package VLobyntsev.FluentCaching.Memory
```

If the caching data needs to be stored in Redis, install 

```
dotnet add package VLobyntsev.FluentCaching.DistributedCache
```

To be able to inject _ICache_ instance though ASP.NET Core DI, install

```
dotnet add package VLobyntsev.FluentCaching.DependencyInjection
``` 
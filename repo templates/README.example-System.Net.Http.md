[![.NET nanoFramework, supported by the .NET Foundation](https://raw.githubusercontent.com/nanoframework/Home/main/resources/readme/nf-readme-header.png)](https://nanoframework.net/?ref=readme)

# nanoFramework.System.Net.Http

Call REST APIs, download files and serve HTTP straight from a microcontroller with `HttpClient`, `HttpListener` and friends, the same APIs you know from .NET.

[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=nanoframework_lib-nanoFramework.System.Net.Http&metric=alert_status)](https://sonarcloud.io/dashboard?id=nanoframework_lib-nanoFramework.System.Net.Http) [![Reliability](https://sonarcloud.io/api/project_badges/measure?project=nanoframework_lib-nanoFramework.System.Net.Http&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=nanoframework_lib-nanoFramework.System.Net.Http) [![NuGet downloads](https://img.shields.io/nuget/dt/nanoFramework.System.Net.Http?label=downloads)](https://www.nuget.org/packages/nanoFramework.System.Net.Http/) [![Discord](https://img.shields.io/discord/478725473862549535?logo=discord&logoColor=white&label=discord&color=7289DA)](https://discord.gg/gCyBu8T)

**[Documentation](https://docs.nanoframework.net/)** · [Report an issue](https://github.com/nanoframework/Home/issues/new/choose)

## Packages

| Package | What it's for | Stable (main) | Preview (develop) |
|:--|:--|:--|:--|
| [nanoFramework.System.Net.Http](https://www.nuget.org/packages/nanoFramework.System.Net.Http/) | Client and server in one package | [![NuGet](https://img.shields.io/nuget/v/nanoFramework.System.Net.Http?label=)](https://www.nuget.org/packages/nanoFramework.System.Net.Http/) [![Build](https://dev.azure.com/nanoframework/System.Net.Http/_apis/build/status/System.Net.Http?repoName=nanoframework%2FSystem.Net.Http&branchName=main)](https://dev.azure.com/nanoframework/System.Net.Http/_build/latest?definitionId=12&repoName=nanoframework%2FSystem.Net.Http&branchName=main) | [![NuGet](https://img.shields.io/nuget/vpre/nanoFramework.System.Net.Http?label=&color=orange)](https://www.nuget.org/packages/nanoFramework.System.Net.Http/absoluteLatest) [![Build](https://dev.azure.com/nanoframework/System.Net.Http/_apis/build/status/{{DevPipeline}}?repoName=nanoframework%2FSystem.Net.Http&branchName=develop)](https://dev.azure.com/nanoframework/System.Net.Http/_build/latest?definitionId={{DevDefId}}&repoName=nanoframework%2FSystem.Net.Http&branchName=develop) |
| [nanoFramework.System.Net.Http.Client](https://www.nuget.org/packages/nanoFramework.System.Net.Http.Client/) | HttpClient only, smaller footprint | [![NuGet](https://img.shields.io/nuget/v/nanoFramework.System.Net.Http.Client?label=)](https://www.nuget.org/packages/nanoFramework.System.Net.Http.Client/) [![Build](https://dev.azure.com/nanoframework/System.Net.Http/_apis/build/status/System.Net.Http?repoName=nanoframework%2FSystem.Net.Http&branchName=main)](https://dev.azure.com/nanoframework/System.Net.Http/_build/latest?definitionId=12&repoName=nanoframework%2FSystem.Net.Http&branchName=main) | [![NuGet](https://img.shields.io/nuget/vpre/nanoFramework.System.Net.Http.Client?label=&color=orange)](https://www.nuget.org/packages/nanoFramework.System.Net.Http.Client/absoluteLatest) [![Build](https://dev.azure.com/nanoframework/System.Net.Http/_apis/build/status/{{DevPipeline}}?repoName=nanoframework%2FSystem.Net.Http&branchName=develop)](https://dev.azure.com/nanoframework/System.Net.Http/_build/latest?definitionId={{DevDefId}}&repoName=nanoframework%2FSystem.Net.Http&branchName=develop) |
| [nanoFramework.System.Net.Http.Server](https://www.nuget.org/packages/nanoFramework.System.Net.Http.Server/) | HttpListener only, smaller footprint | [![NuGet](https://img.shields.io/nuget/v/nanoFramework.System.Net.Http.Server?label=)](https://www.nuget.org/packages/nanoFramework.System.Net.Http.Server/) [![Build](https://dev.azure.com/nanoframework/System.Net.Http/_apis/build/status/System.Net.Http?repoName=nanoframework%2FSystem.Net.Http&branchName=main)](https://dev.azure.com/nanoframework/System.Net.Http/_build/latest?definitionId=12&repoName=nanoframework%2FSystem.Net.Http&branchName=main) | [![NuGet](https://img.shields.io/nuget/vpre/nanoFramework.System.Net.Http.Server?label=&color=orange)](https://www.nuget.org/packages/nanoFramework.System.Net.Http.Server/absoluteLatest) [![Build](https://dev.azure.com/nanoframework/System.Net.Http/_apis/build/status/{{DevPipeline}}?repoName=nanoframework%2FSystem.Net.Http&branchName=develop)](https://dev.azure.com/nanoframework/System.Net.Http/_build/latest?definitionId={{DevDefId}}&repoName=nanoframework%2FSystem.Net.Http&branchName=develop) |

## Quick start

```csharp
using System.Net.Http;

// Reuse one HttpClient for the lifetime of the app.
static readonly HttpClient _httpClient = new HttpClient();

// Once the device is connected to the network:
using (HttpResponseMessage response = _httpClient.Get("http://httpbin.org/get"))
{
    response.EnsureSuccessStatusCode();
    Debug.WriteLine(response.Content.ReadAsString());
}
```

## Usage

### Secure connections

Pass the CA root certificate so the client can validate the server certificate:

```csharp
_httpClient.HttpsAuthentCert = new X509Certificate(rootCaPem);
```

### Default request headers

```csharp
_httpClient.DefaultRequestHeaders.Add("x-ms-blob-type", "BlockBlob");
```

More examples (POST, downloading to a file, disposing responses, debugging through a reverse proxy) are in the [HTTP documentation](https://docs.nanoframework.net/).

## Differences from .NET

The API follows .NET as closely as possible. Calls are synchronous: there are no `Async` methods, `Task` or `CancellationToken` overloads, so names drop the `Async` suffix.

[//]: # (BEGIN nf-footer: managed centrally, do not edit in this repo)
---

## Feedback and support

Ask questions and share what you're building on [Discord](https://discord.gg/gCyBu8T). Report bugs and request features in the [issue tracker](https://github.com/nanoframework/Home/issues/new/choose). For commercial support, talk to one of our [engineering partners](https://nanoframework.net/partner-program/?ref=readme).

## Contributing

Contributions are welcome, including first-timers. Start with the [contributing guide](https://docs.nanoframework.net/content/contributing/index.html). Everyone who has contributed is listed in [CONTRIBUTORS](https://github.com/nanoframework/Home/blob/main/CONTRIBUTORS.md).

## Support the project

.NET nanoFramework is maintained by a small team and its community. If it helps you or your company, please consider [sponsoring the project](https://nanoframework.net/support-nanoframework/?ref=readme).

## License

Licensed under the [MIT license](https://github.com/nanoframework/System.Net.Http/blob/main/LICENSE.md).

## .NET Foundation and Code of Conduct

This project is supported by the [.NET Foundation](https://dotnetfoundation.org) and follows its [Code of Conduct](https://dotnetfoundation.org/code-of-conduct), based on the Contributor Covenant.

[//]: # (END nf-footer)

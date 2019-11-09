# New Features of .NET Core 3.0

## C# 8.0

* Nullable Reference Types
* Async Streams
* Range and Index types
* Default Interface Implementation
* More patterns(switch, Property, Tuple and Positional)
* Readonly Modifiers to Struct Members
* Using declarations
* Static Local Functions
* Disposable ref Structs
* Null Coalesing assignment
* Unmanaged constructed types
* Stackalloc in nested expressions
* Interpolated verbatim string improvements

## ASP.NET Core 3.0
* Blazor
* HTTP/2 by default
* Generic Host instead of WebHostBuilder
[x] Host Configuration Changes from ASPNETCORE_ to DOTNET_
[x] Startup Constructor Injection can onl accept IHostEnvironment, IConfiguration and IWebHostEnvironment
* Kestrel configuration has been updated for the Generic Host migration
* New JSON Serialisation
* Worker Service and Worker SDK
[x] new app template for long running services in .net
* gRPC
* IdentityServer4 Support
* Certificate and Kerberos Authentication
* Health Checks
health checks use endpoint routing
* Endpoint Routing improved
* Pipes on HttpContext
* Improved IIS Error reporting
* Forwarded Headers Middleware improvements
* Performance Improvements 
[x] Memory usage reduction in DI, WebSocket Connection, Https Connecction, JSON Serialization and Form Parsing
* NetwonSoft.Json and Entity Framework Core libs are removd from shared framework

## Entity Framework Core 3.0

## .NET Standard 2.1

## Other Notable Improvements
* Performance is improved

* .NET Core apps now have executables by default

* High Performance JSON APIs

* Garbage collection uses less memory

* Hardened for Docker

* HTTP/2 support

* Cryptographic Key Import/Export 
[x] RSA, DSA, ECDsa and ECDiffieHellman support more formats x.509, PKCS#8 and PKCS#1
[x] Support for AES-GCM and AES-CCM cipher supports are added

* .NET Platform Dependent Intrinsics 
[x] APIs have been added to allow acces to Perf oriented CPU instructions like SIMD

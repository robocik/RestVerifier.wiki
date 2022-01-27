# ![RestVerifier logo](https://github.com/robocik/RestVerifier/blob/main/docs/logoRV.png) RestVerifier

[![.NET](https://github.com/robocik/RestVerifier/actions/workflows/dotnet.yml/badge.svg)](https://github.com/robocik/RestVerifier/actions/workflows/dotnet.yml)
[![.NET](https://img.shields.io/nuget/v/RestVerifier)](https://www.nuget.org/packages/RestVerifier)

**RestVerifier** makes it very easy for developers to test and verify entire communication between Client application and the Server, especially you can easly check if all objects sent between Client &lt;--&gt; Server are serialized/deserialized correctly.

For now **RestVerifier** has an extension for **ASP.NET Core** therefore if you have in your project server application created in this technology, you can easy create integration tests to ensure that communication is handled correctly.

Of course if you use other communication technology (WCF, ASP.NET MVC etc), you can also use **RestVerifier** and create integration tests.
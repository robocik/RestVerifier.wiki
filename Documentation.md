## How RestVerifier determine Type of the returned value from the WebAPI
**RestVerifier** can also check if data returned from our WebAPI, are tranferred correctly to the client. To do this, it needs to first generate a test data which will be sent from ASP.NET Action method.
There are three ways, how return type is discovered:
1. Returns transformation method
2. Action method in Controller
3. Return type of client method

Let's see some examples:

1. If we configure **Returns** transformation method, the generic parameter will be used to determine type of return value:
```cs
_builder.ConfigureVerify(x =>
{
   x.Verify(b => b.GetPersonNameAction(Behavior.Verify<Guid>())).Returns<PersonDTO>(v => v.Name);
});
```
In this case _PersonDTO_ will be used as return value type.

2. If there is no Returns method, defined, **RestVerifier** will check return type of Action method from Controller. If Action method used specify data type, then it will be used to generate return value:

```cs
[HttpGet("GetPerson")]
public PersonInfo GetPerson(Guid id)
{
   return null;
}
```
In this case Action method returns _PersonInfo_ object, so this type will be used.

3. If Action method returns **IActionResult** type, then **RestVerifier** will check return type of Client method

```cs
public async Task<string> GetPersonNameAction(Guid id)
{
    var url = GetUrl($"weatherforecast/GetPersonAction?id={id}");

    return await Execute(async httpClient =>
    {
        var res = await httpClient.GetFromJsonAsync<PersonDTO>(url, CreateOptions()).ConfigureAwait(false);
        return res!.Name;
    }).ConfigureAwait(false);
}
```
In this case, return type for test data returned from WebAPI will be string

## Specify methods to tests
By default **RestVerifier** will check every public method in your class. Methods from base classes will be skipped. You can change this scope with **GetMethods**

```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<FileDataService> builder)
{
   builder.GetMethods(type =>
   {
        return type.GetMethods(BindingFlags.Public);
   });
}
```
## Skip method
If you don't want to verify (invoke) specific method you can do this:
```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<FileDataService> builder)
{
    builder.ConfigureSetup(x =>
    {
        x.Setup(g => g.DeleteFile(Behavior.Generate<Guid>())).Skip();
    });
}
```
In this case **RestVerifier** will check all methods returned by **GetMethods** except _DeleteFile_.

## Specify test values
By default, **RestVerifier** generates random (test) data for every method parameters. If you want to invoke a method with specific values, you can:

```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<FileDataService> builder)
{
   builder.ConfigureSetup(x =>
   {
        x.Setup(g => g.UploadAvatarFull(Behavior.Generate<UploadFileParam>(), new MemoryStream()));
   });
}
```
In this example first value will be generated but second is specified as an empty **MemoryStream**;

## Ignore parameter
**RestVerifier** assumes that every client method parameter will be sent to the WebAPI and therefore generate a value for every parameter and register it for verification. Then on the ASP.NET side it will verify if all transfered parameters are equals. Basically if your client method has 2 parameters, then **RestVerifier** expects that in your controller you will also have two parameters. But sometimes this is not the case. You can inform **RestVerifier** that specific parameter should be ignore (it will not be verified on the server side):

For example:
**Client side**
```cs
Task UploadAvatarFull(UploadFileParam fileParam, Stream fileContent);
```

**ASP.NET**
```cs
[HttpPost("uploadAvatarFull")]
public async Task<IActionResult> UploadAvatarFull([FromBody]UploadFileParam? meta )
```

Only first parameter is send to the server and should be check. Second (**Stream**) should be ignored. Here is a configuration:
    
**Configuration**
```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<FileDataService> builder)
{
    builder.ConfigureVerify(x =>
    {
        x.Verify(g => g.UploadAvatarFull(Behavior.Verify<UploadFileParam>(), Behavior.Ignore<Stream>()));
    });
}
```
## Simple parameter transformation
In many cases in client code we use complex type as a parameter value, but we send a single value to the Server (for example ID).

**Client side**
```cs
Task DeletePerson(PersonDTO person);
```

**ASP.NET**
```cs
[HttpDelete("deletePerson")]
public async Task<IActionResult> DeletePerson(Guid id )
```

**Configuration**
```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<NoteDataService> builder)
{
   builder.ConfigureVerify(x =>
   {
       x.Verify(v => v.DeletePerson(Behavior.Transform<PersonDTO>(o => o.Id)));
   });
}
```

## Complex parameters transformation
Sometimes on the client side we have a few parameters but on the Server side we have one class with properties representing all those parameters.

**Client side**
```cs
Task UploadAvatarFull(UploadFileParam fileParam, Stream fileContent)
```

**ASP.NET**
```cs
public class UploadAvatarParameter
{
    public Stream? File { get; set; }
    public UploadFileParam? Meta { get; set; }
}
    
[HttpPost("uploadAvatarFull")]
public async Task<IActionResult> UploadAvatarFull(UploadAvatarParameter uploadParam)
```

**Configuration**
```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<FileDataService> builder)
{
    builder.ConfigureVerify(cons =>
    {
        cons.Verify(g => g.UploadAvatarFull(Behavior.Verify<UploadFileParam>(), Behavior.Verify<Stream>()))
        .Transform<UploadFileParam,Stream>((p1, p2) =>
              {
                var param = new UploadAvatarParameter()
                {
                   Meta = p1,
                   File = p2
              };
              return new[] { param };
         });

    });
 }
```
In this example we inform **RestVerifier** to create an instance of _UploadAvatarParameter_ class and fill it with the client parameters;

## Transform return value
There are cases when your WebAPI return some value and than your client code convert it to another type. In this case, we need to inform RestVerify, how to deal with this:

**Client side**
```cs
Task<Guid> UploadFile(FileMetaData fileParam, Stream fileContent);
```

**ASP.NET**
```cs
[HttpPost]
public async Task<IActionResult> UploadFile([FromBody] FileMetaData? uploadParam)
{
     return new FileAccessToken("url", "token", Guid.NewGuid());
}
```

**Configuration**
```cs
builder.ConfigureVerify(cons =>
{
    cons.Verify(g => g.UploadFile(Behavior.Verify<FileMetaData>(), Behavior.Ignore<Stream>()))
        .Returns<Guid>(g =>
    {
        var token = new FileAccessToken("blob url", "test token",g);
        return token;
    });
});
```

**WebAPI** returns type _FileAccessToken_ but client code **Guid** only. In the configuration, we define, how to convert one type to another.

## Global parameters transformation
If you have many client methods where we should ignore the same parameter type, we can configure this globaly.

**Client side**
```cs
Task<Guid> TestMethod1(ManualDTO manual,FileMetaData fileParam);

Task<string> TestMethod2(ManualDTO manual,PersonDTO person,DateTime date);
```

**ASP.NET**
```cs
[HttpPost]
public async Task<IActionResult> TestMethod1([FromBody] FileMetaData? uploadParam)
{
     ...
}
[HttpPost]
public async Task<IActionResult> TestMethod2([FromBody] PersonDTO person,[FromQuery]DateTime date)
{
     ...
}
```

**Configuration**
```cs
builder.ConfigureVerify(cons =>
{
    config.Transform((paramInfo, paramValue) =>
    {
         if (paramValue.Value is ManualDTO)
         {
              paramValue.Ignore = true;
         }
    });
});
```
In this example we have two methods with _ManualDTO_ parameter. Do need to ignore them in verification process. We can do this globally (per value Type)

## Global return value transformations

If we have many **WebAPI** controllers which returns a value with specific type and then on the client code we convert this value to another type, we can inform RestVerifier globally how to deal with this situation

**Client side**
```cs
Task<Stream> TestMethod1(Guid id);

Task<Stream> TestMethod2(Guid id,DateTime date);
```

**ASP.NET**
```cs
[HttpGet]
public async Task<IActionResult> TestMethod1(Guid id)
{
    ...
     return File(retValue.Content, retValue.MimeType,retValue.FileName);
}
[HttpGet]
public async Task<IActionResult> TestMethod2(Guid id,DateTime date)
{
    ...
     return File(retValue.Content, retValue.MimeType,retValue.FileName);
}
```

**Configuration**
```cs
builder.ConfigureVerify(cons =>
{
    config.ReturnTransform<Stream>(b =>
    {
        var memory = (MemoryStream)b.Content;
        var newMemory = new MemoryStream();
        memory.CopyTo(newMemory);
        newMemory.Position = 0;
        memory.Position = 0;
        return new FileStreamResult(memory, b.MimeType)
        {
            FileDownloadName = b.FileName
        };
    });
});
```
In this case, our controller methods return **FileStreamResult** but client methods return Stream. In configuration we add a transformation for this situation and it will be used automatically for every method returns **Stream**

## Customize test data creator (AutoFixture)
By default, **RestVerifier** uses [AutoFixture](https://github.com/AutoFixture/AutoFixture/) library for creating test data. For most types, it works great without any additional configuration. But for some types, we need to provide more information, how to create test values.
One approach is to create your own **Object Creator** class inherits from the standard one and override **Configure** method. There you have an access to **AutoFixture**
```cs
public class NoteBookAppObjectCreator:AutoFixtureObjectCreator
{
    protected override void Configure(Fixture fixture)
    {
        base.Configure(fixture);
        fixture.Register<byte[], Stream>((byte[] data) => new MemoryStream(data));
        fixture.Register<byte[], MemoryStream>((byte[] data) => new MemoryStream(data));
        fixture.Customizations.Add(
            new TypeRelay(
                typeof(System.IO.Stream),
                typeof(MemoryStream)));
    }
}
```
Next step is to configure **RestVerifier** to use this class
```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<FileDataService> builder)
{
   builder.UseObjectCreator<NoteBookAppObjectCreator>();
}
```
Detailed info about **AutoFixture** configuration you can find [here](https://autofixture.github.io/docs/quick-start/)

## Customize objects comparison (FluentAssertions)
By default, **RestVerifier** uses [FluentAssertions](https://fluentassertions.com/) library for objects comparision. For most types, default implementation works great, but of course sometimes our WebAPI uses special types which we should compare differently.
To override a way how **RestVerifier** compares objects, you can create your own **Comparer Class** inherits from **FluentAssertionComparer** and override **Compare** method.
```cs
public class NoteBookAppAssertionComparer : FluentAssertionComparer
{
    public override void Compare(object obj1, object obj2)
    {
        if (obj1 is UploadAvatarParameter fc1)
        {
            obj1 = fc1.Meta;
        }
        base.Compare(obj1, obj2);
    }
}
```
The last step is to configure **RestVerifier** to use this class
```cs
protected override void ConfigureVerifier(IGlobalSetupStarter<FileDataService> builder)
{
   builder.UseComparer<NoteBookAppAssertionComparer>();
}
```
Detailed info about **FluentAssertions** configuration you can find [here](https://fluentassertions.com/introduction)

## Parameters matching strategies

By default RestVerifier use a position of every parameter to determine which client parameter compare to specific WebAPI param. For example:

**Client**
```cs
public async Task<string> ParametersOrder(string address,string name)
{
   var url = GetUrl($"weatherforecast/ParametersOrder?address={address}&name={name}");

   return await Execute(async httpClient =>
   {
       var res = await httpClient.GetFromJsonAsync<string>(url, CreateOptions()).ConfigureAwait(false);
       return res!;
   }).ConfigureAwait(false);
}
```

**ASP.NET**
```cs
[HttpGet("ParametersOrder")]
[Produces("text/json")]
public string ParametersOrder(string shortName,string newAddress)
{
    return null;
}
```
In the default RestVerifier configuration, position of both parameters will be used to match (names are not important). So in this case

_name=shortName_

_address=newAddress_

Of course sometimes this is incorrect, because parameters are places in different order:

**Client**
```cs
public async Task<string> ParametersOrder(string address,string name)
{
   var url = GetUrl($"weatherforecast/ParametersOrder?address={address}&name={name}");

   return await Execute(async httpClient =>
   {
       var res = await httpClient.GetFromJsonAsync<string>(url, CreateOptions()).ConfigureAwait(false);
       return res!;
   }).ConfigureAwait(false);
}
```

**ASP.NET**
```cs
[HttpGet("ParametersOrder")]
[Produces("text/json")]
public string ParametersOrder(string address,string name)
{
    return null;
}
```

In this case first parameter on the client is name, but WebAPI on this position has address. If we use position rule than RestVerifier throw exception.
To fix this problem, we can use Name matching strategy, where parameters are compared by names.
To set names matching strategy you can use this code:

```cs
_builder.UseNameMatchingStrategy();
```

To be sure that position matching strategy is enabled, use this:
```cs
_builder.UsePositionMatchingStrategy();
```






#




## Return Value

### How RestVerifier return value from the WebAPI
**RestVerifier** can also check if data returned from our WebAPI, are transferred correctly to the client. To do this, it needs to first generate a test data which will be sent from ASP.NET Action method. 
There are three steps in this action
1. RestVerifier generate a test return value of type taken from the Client method return type
2. This generated value is directly pass as a result of tested WebAPI method
3. If your action method returns different type than Client method, you can use **Returns** transformation method to provide a convertion mechanism.

**RestVerifier** checks also potential problems:
* **Action method returns value but client code not:**

**Client side**
```cs
async Task GetPerson(Guid id)
```
**ASP.NET**
```cs
[HttpGet("GetPerson")]
public PersonDTO GetPerson(Guid id)
```
In this example RestVerifier throws exception. If this is not a bug, you can use **NoReturn**.

**Configuration**
```cs
_builder.ConfigureVerify(x =>
{
   x.Verify(b => b.GetPerson()).NoReturn();
});
```
* **Return type of Action method and client method are different**

**Client side**
```cs
Task<string> GetPersonName(Guid id)
```
**ASP.NET**
```cs
[HttpGet("GetPerson")]
public PersonDTO GetPerson(Guid id)
```
In this example **RestVerifier** throws exception. To handle this situation, you need to use Returns method and tell **RestVerifier** how to convert client return type to server return type

**Configuration**
```cs
_builder.ConfigureVerify(x =>
{
  x.Verify(b => b.GetPersonName(Behavior.Verify<Guid>())).Returns<string>(v=>new PersonDTO{Name=v});
});
```

* **Exception has been thrown on the server side but client didn't throw exception**

In this situation we assume that if any exception is throw on the server, client should react on this and also throw exception (type of the exception is not relevant). 

### Transform return value
There are cases when your WebAPI return some value and than your client code convert it to another type. In this case, we need to inform **RestVerify**, how to deal with this:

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

### Global parameters transformation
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

### Global return value transformations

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

## Exceptions

### Enable checking exception handling
RestVerifier by default, checks a normal scenarios which is returning invoking WebAPI method without exceptions and return value. In this mode, RestVerifier instead of returning a value from WebAPI, it will throw exception. On the client side, it will check if client method also throw any exception. If not, this will be reported as a bug.

**Configuration**
```cs
_builder.CheckExceptionHandling<InvalidOperationException>();
_builder.CheckExceptionHandling<ArgumentNullException>();
```
By turning on checking exception handling, **RestVerifier** first perform a standard test (normal scenario) and then throw and check every configured exception.
Exception type provided in this method informs **RestVerifier**, what exception should be thrown.

### Suppressing checking exception handling for specified method

If you want to skip testing exception handling for specify method, use this configuration:

**Configuration**
```cs
_builder.ConfigureVerify(x =>
{
   x.Verify(b => b.WrongExceptionHandling(Behavior.Transform<PersonDTO>(h => h.Id))).SuppressCheckExceptionHandling();
});
```
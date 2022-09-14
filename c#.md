[c#取整、四舍五入、向上/下取整](http://www.luofenming.com/show.aspx?id=ART2018071100001)

一个static的例子，下列a、b、c的值各不同，静态属性Id的值随着当前线程ID值改变

```
public class Demo
{
    public static string Id => System.Threading.Thread.CurrentThread.ManagedThreadId.ToString();
    private readonly HttpClient client;

    public Demo()
    {
        client = new HttpClient();
    }

    public async Task Test2()
    {
        string a = Id;
        await Task.Delay(100);
        string b = Id;
        var txt = await client.GetStringAsync("https://docs.microsoft.com/zh-cn/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0");
        string c = Id;
    }
}
```

HttpClient
下述get携带请求头和head请求都是用SendAsync方法实现的
```
//head请求
client.SendAsync(new HttpRequestMessage(HttpMethod.Head, url))

//get请求携带请求头或者直接client.DefaultRequestHeaders.Add("ApiKey", key)
var requestMessage = new HttpRequestMessage
{
   Method = System.Net.Http.HttpMethod.Get,
   RequestUri = new Uri($"{BaseServerUrl.dataCenterServer}Db/SwitchingDb?DbName={db.Name}&DbUuid={db.Uuid}")
};
 requestMessage.Headers.Add("OAUTH-A-HEADER", token);
var responseMessage = await client.SendAsync(requestMessage);
```

泛型
还能这样，名字一样。换成class也一样  `Task和Task<T>`也一样，不过之前以为是同一个类
```
public interface IBaseEntity<TKey> : IBaseEntity
{
    TKey Id { get; set; }
}

public interface IBaseEntity
{

}
```


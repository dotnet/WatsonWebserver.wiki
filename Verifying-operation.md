Several options exist to verify that Watson Webserver is operational.

## From Within Your Code
Use the ```Server.IsListening``` property.
```
Server s = new Server("127.0.0.1", 9000, false, DefaultRequestHandler);
Console.WriteLine(s.IsListening);
```

## Using Netstat
From Windows Command Prompt, Linux Terminal, or Mac OSX terminal, use one of the following.  In this example, Watson was started on port 9000.  
```
Windows
C:\>netstat -ano | findstr ":9000"
  TCP    127.0.0.1:9000         0.0.0.0:0              LISTENING       4

Linux/Mac
$ netstat -ano | grep ":9000"
```

## Using a Pre-Defined Request Handler
It is often helpful to define a static route for a well-known URL such as ```/loopback``` that will always return status 200 in the event that the server is running.  This is often needed in environments with front-end loadbalancers which will use such an API for a healthcheck.
```
Server s = new Server("127.0.0.1", 9000, false, DefaultRequestHandler);
s.StaticRoutes.Add(HttpMethod.GET, "/loopback", LoopbackRoute);
            
static HttpResponse LoopbackRoute(HttpRequest req)
{
  return new HttpResponse(req, 200, null);
}
```

Then you can access the URL using the browser, cURL, Postman, or a variety of other tools.
```
C:\>curl -i http://127.0.0.1:9000/loopback
HTTP/1.1 200 OK
Content-Length: 0
Content-Type: application/octet-stream
Server: Microsoft-HTTPAPI/2.0
Access-Control-Allow-Origin: *
Date: Sat, 03 Aug 2019 02:45:17 GMT
```
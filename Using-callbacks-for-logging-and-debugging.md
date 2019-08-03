Watson includes a series of callbacks that can be added for logging and debugging purposes.  Refer to the ```Test.Events``` package for an example implementation.

## List of Callbacks

All callbacks must return ```true```.

- ConnectionReceived(string ip, int port) - specifies that a connection was established with the specified peer by IP and port
- RequestReceived(string ip, int port, string method, string url) - specifies that a connection was established and an HTTP request was received from the specified peer by IP and port, and that the request was for a given URL with the specified method/verb
- AccessControlDenied(string ip, int port, string method, string url) - specifies that a request was denied due to access control (whitelisting, blacklisting, etc)
- ResponseSent(string ip, int port, string method, string url, int status) - specifies that a response of a specific status was sent to a requestor
- ExceptionEncountered(string msg, int port, Exception e) - specifies that an exception was encountered while processing a request from a requestor
- ServerStopped() - specifies that the server was stopped
- ServerDisposed() - specifies that the server was disposed

## Defining your Callbacks

Define your callbacks as method within your code.  For example:

```
public bool ResponseSent(string ip, int port, string method, string url, int status)
{
  Console.WriteLine("Sent status code " + status + " to " + ip + ":" + port + " for " + method + " " + url);
  return true;
}
```

## Assigning your Callbacks

Assign the callbacks to your method.

```
using WatsonWebserver;
Server server = new Server("127.0.0.1", 9000, false, RequestReceived);
server.Events.ResponseSent = ResponseSent; 
```
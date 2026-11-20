> **Documentation Snapshot:** Published for **Solix v1.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.7.0/docs/spec/libraries/solixlib/net.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Standard Library: Networking (`solix.net`)

The `solix.net` package provides cross-platform network socket primitives and HTTP client functionality backed by the host operating system's native network stack via `std::net`.

## 1. Class Hierarchy & Types

* **`TcpListener`**: Server socket listening on a specified `host:port` address.
* **`TcpStream`**: Stream-oriented TCP network connection.
* **`UdpSocket`**: Datagram socket for connectionless UDP packet transmission.
* **`HttpClient`**: Lightweight HTTP request client supporting GET and POST operations.
* **`NetworkException`**: Thrown on socket binding, connection, or I/O failure (`[E0333]`).

## 2. API Reference

```solix
namespace solix.net;

public class TcpListener {
    public static TcpListener bind(string host_port);
    public TcpStream accept();
    public void close();
}

public class TcpStream {
    public static TcpStream connect(string host_port);
    public int32 send(char[] buffer, int32 count);
    public int32 receive(char[] buffer, int32 count);
    public void close();
}

public class UdpSocket {
    public static UdpSocket bind(string host_port);
    public int32 send_to(char[] buffer, int32 count, string target_host_port);
    public int32 receive_from(char[] buffer, int32 count);
    public void close();
}

public class HttpClient {
    public static string get(string url);
    public static string post(string url, string payload, string content_type);
}
```

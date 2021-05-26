# ZIO-HTTP, Proxy Specification Proposal

## Proxy Usage 

```
  val proxyUrl = "http://localhost:8080/"
  val program = for {
    res <- Client.request("https://api.github.com/users/zio/repos").withProxy(proxyUrl)
    _   <- console.putStrLn {
      res.content match {
        case HttpData.CompleteData(data) => data.map(_.toChar).mkString
        case HttpData.StreamData(_)      => "<Chunked>"
        case HttpData.Empty              => ""
      }
    }
  } yield ()
```

## Reuse STTP Proxy pattern

https://sttp.softwaremill.com/en/latest/conf/proxy.html:
* System proxy properties: https://docs.oracle.com/javase/8/docs/api/java/net/doc-files/net-properties.html
* Backend proxy configuration
* Ignore and allow specific hosts

## ZIO-HTTP Proxy  

Supported proxy technology:
* HTTP Proxy
* SOCKS Proxy

## Proxy Servers Tests

Use the provided proxy feature with:
* https://github.com/chimurai/http-proxy-middleware
* https://httpd.apache.org/docs/2.4/mod/mod_proxy.html
* https://nginx.org/en/
* https://www.envoyproxy.io/docs/envoy/latest/


# Introduction
The following Sections applies to `AppSettings.json` file bundled with SecureDNS **Terminal Edition** releases started from **v0.2 Alpha** (*aka Alpha 2*).

***

## Table Of Sections
1. [Seq](#Seq)
2. [Proxy Server](#Proxy-Server)
3. [DNS-Over-HTTPs Protocol](#DNS-Over-HTTPs-Protocol)
4. [DNS-Over-TLS Protocol](#DNS-Over-TLS-Protocol)
5. [Platforms](#Platforms)
6. [Chips](#Chips)
7. [Launch](#Launch)
8. [Technology](#Technology)
9. [Dependencies](#Dependencies)
10. [Donations](#Donations)
11. [Supported-By](#Supported-By)

***

### Seq
Support for Seq comes from [Serilog](https://serilog.net/)'s [Seq Sink](https://github.com/serilog/serilog-sinks-seq). Accordingly, under `Serilog`'s `WriteTo` object you can find `Seq`'s `Args` of `serverUrl`:

| Object    | Default Value         | Description              |
|-----------|-----------------------|--------------------------|
| serverUrl | http://127.0.0.1:5341 | Seq Server HTTP EndPoint |

| `Note`                                                                         |
|------------------------------------------------------------------------------------|
| Check this [Wiki Page](https://github.com/Texnomic/SecureDNS/wiki/Datalust's-Seq) For Detailed Seq Installation Instructions. |

```json
"Serilog": {
    "WriteTo": [
      {
        "Name": "Seq",
        "Args": {
          "serverUrl": "http://127.0.0.1:5341",
          "compact": true
        }
      }
    ]
```

***

### Proxy Server
SecureDNS built-in `DoU` to `DoH` or `DoT` Proxy Server.

| Object  | Default Value     | Description                         |
|---------|-------------------|-------------------------------------|
| Address | 127.0.0.1         | UDP Lisenter Binded IP Address      |
| Port    | 53                | UDP Lisenter Binded Port            |
| Threads | Logical CPU Count | Number of Concurrent Server Threads |

```json
  "Proxy Server": {
    "Address": "127.0.0.1",
    "Port": 53,
    "Threads": 8
  }
```

***

### DNS-Over-HTTPs Protocol
SecureDNS built-in DNS-Over-HTTPs Protocol module.

| Object         | Default Value       | Description                                                  |
|----------------|---------------------|--------------------------------------------------------------|
| Uri            | https://dns.google/ | Public Resolver Uri EndPoint                                 |
| PublicKey      | null                | SSL Certificate Public Key                                   |
| AllowRedirects | FALSE               | Enable or Disable HTTP Redirection                           |
| Retries        | 3                   | Number of HTTP Request Retries Before DNS Resolution Failure |
| WebProxy       | null                | HTTP Web Proxy Uri EndPoint                                  |

| `Note`                                                                               |
|--------------------------------------------------------------------------------------|
| Setting `PublicKey` value will automatically enable SSL Certificate Pinning Feature. |

```json
  "HTTPs Protocol": {
    "Uri": "https://dns.google/",
    "PublicKey": null,
    "AllowRedirects": false,
    "Retries": 3,
    "WebProxy": null
  }
```

***

### DNS-Over-TLS Protocol
SecureDNS built-in DNS-Over-TLS Protocol module.

| Object    | Default Value | Description                                         |
|-----------|---------------|-----------------------------------------------------|
| Host      | dns.google    | Public Resolver FQDN                                |
| Port      | 853           | DoT Port                                            |
| Timeout   | 2000          | Number of Miliseconds Before DNS Resolution Failure |
| PublicKey | null          | SSL Certificate Public Key                          |

| `Note`                                                                               |
|--------------------------------------------------------------------------------------|
| Setting `PublicKey` value will automatically enable SSL Certificate Pinning Feature. |

```json
  "TLS Protocol": {
    "Host": "dns.google",
    "Port": 853,
    "Timeout": 2000,
    "PublicKey": null
  }
```
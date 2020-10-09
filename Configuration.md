# Example

## Client

```toml
[client]
port = 1080
http_port = 1088
redir_port = 1090
server = "example.com"
username = "username"
password = "password"
proxy_all = true

[dns]
type = "doh"
server = "cloudflare-dns.com"
addr = "1.1.1.1"

[log]
file = "./log.xml"
level = "trace"

```

## Server


```toml
[server]
port = 80
admin_password = "password"

[db]
type = "sqlite3"
username = "root"
password = "password"
host = "localhost"
port = 1433
database = "relaybaton.db"

[dns]
type = "doh"
server = "cloudflare-dns.com"
addr = "1.1.1.1"

[log]
file = "./log.xml"
level = "trace"

```

# Description of the fields

|         Field         | TOML Type |                      Go Type                      |             Description             |
| :-------------------: | :-------: | :-----------------------------------------------: | :---------------------------------: |
|      client.port      |  Integer  |                      uint16                       |  SOCKS5 port that client listen to  |
|   client.http_port    |  Integer  |                      uint16                       |   HTTP port that client listen to   |
|   client.redir_port   |  Integer  |                      uint16                       | Redirect port that client listen to |
|     client.server     |  String   |                      string                       |      domain name of the server      |
|    client.username    |  String   |                      string                       |       username of the client        |
|    client.password    |  String   |                      string                       |       password of the client        |
|   client.proxy_all    |  Boolean  |                       bool                        |        if proxy all traffic         |
|      server.port      |  Integer  |                      uint16                       |     port that server listen to      |
| server.admin_password |  String   |                      string                       |     password of account "admin"     |
|        db.type        |  String   | github.com/iyouport-org/relaybaton config.dbType  |        type of the database         |
|      db.username      |  String   |                      string                       |  username for database connection   |
|      db.password      |  String   |                      string                       |  password for database connection   |
|        db.host        |  String   |                      string                       |  hostname for database connection   |
|        db.port        |  Integer  |                      uint16                       |    port for database connection     |
|      db.database      |  String   |                      string                       |          name of database           |
|       dns.type        |  String   | github.com/iyouport-org/relaybaton config.DNSType |        type of DNS resolver         |
|      dns.server       |  String   |                      string                       |    server name of the DNS server    |
|       dns.addr        |  String   |                     net.Addr                      |    IP address of the DNS server     |
|       log.file        |  String   |                      os.File                      |        filename of log file         |
|       log.level       |  String   |      github.com/sirupsen/logrus logrus.Level      |     minimum log level to write      |

## Client

## Server

## DB

## DNS

## Log
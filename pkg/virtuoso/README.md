# virtuoso

A Virtuoso client for [Blood](https://github.com/anomalyco/blood), speaking the
Virtuoso wire protocol. No driver to install and no C code. It is the protocol client under the
`sql.virtuoso` adapter for `pkg/sql`.

**Draft. Do not use in production.** [MIT licensed](LICENSE). The wire protocol
was implemented by following OpenLink's Virtuoso JDBC driver (published under
GPLv2); OpenLink Software, as that driver's copyright holder, releases this
client under MIT.

## Use

```blood
pub fn main() fails { virtuoso.Error, std.sys.IoError } {
    provide { std.sys.SystemStdio, std.sys.Net.Live, std.sys.Poll.Live, std.sys.Clock.Live, std.sys.Random.Live, std.sys.Dns.Live, std.sys.TlsRoots.Live, tls.Unaudited } {
        let c = virtuoso.connect(virtuoso.Config {
            host: "localhost", port: 1112, user: "demo", password: "demo",
            security: .Tls { ca_pem: "-----BEGIN CERTIFICATE----- ...", server_name: "" },
        })?
        defer c.close()

        let found = c.query("SELECT ? + 1", [virtuoso.Param.Int(41)])?
        std.sys.Stdio.write_out("rows: ${found.rows.len()}\n")?

        c.begin()?
        let _ = c.query("UPDATE DB.DBA.t SET n = n + 1", [])?
        c.commit()?
    }
}
```

`host` is an IP address or a host name. A name with several addresses is tried
address by address.

### Try it

`examples/spasql` runs a query and prints the rows. With no query it lists Spike
Lee's films, which the server fetches from DBpedia:

    VIRTUOSO_PASSWORD=... blood run spasql_example.main
    VIRTUOSO_PASSWORD=... blood run spasql_example.main -- "SELECT TOP 3 U_NAME FROM DB.DBA.SYS_USERS"

`VIRTUOSO_PORT` defaults to 1111, `VIRTUOSO_USER` and `VIRTUOSO_PASSWORD` to `dba`.

## TLS

`security` has no default.

| Setting | Meaning |
|---|---|
| `.Plain` | Nothing is encrypted or checked. For `localhost` or a tunnel |
| `.Tls { ca_pem, server_name }` | TLS 1.3 to the server's SSL port. The certificate must chain to `ca_pem` and name `server_name`, or `host` when empty |
| `.TlsSystem { server_name }` | The same, trusting the certificate authorities of this machine |

No setting skips verification. Client certificates are not supported.

The application chooses the TLS code by the layer it provides:

| Layer | What it is |
|---|---|
| `tls.awslc.Sys, tls.awslc.Live` | AWS-LC, a native library linked into the program. **Prefer this.** Tested |
| `tls.Unaudited` | Blood's own TLS. Unaudited, not for production. Tested |
| `tls.Disabled` | For programs that only use `.Plain` |

AWS-LC needs `Dep { name: "tls.awslc", allow_ffi: true, caps: [.Fs, .Random] }`
in the application's package; the build downloads the pinned archive. See
`pkg/virtuoso_awslc` for a working example.  With AWS-LC the handshake and
certificate checks run in AWS-LC; the Blood code around it (`tls`, `tls.io`) is
still marked pre-alpha and unaudited.

On the server, set `SSLServerPort`, `SSLCertificate` and `SSLPrivateKey` under
`[Parameters]` in `virtuoso.ini`.

`Conn` is linear: the compiler rejects code that can leave it open, so follow
`connect` with `defer c.close()`.

| Call | Does |
|---|---|
| `query`, `query_limited` | Run one statement; rows are collected, all or up to a limit |
| `prepare`, `run`, `drop_statement` | Run one statement many times |
| `execute_many` | Run one statement for many sets of parameters in one request, inside a transaction |
| `stop_when` | Let another thread stop the running statement |
| `begin`, `commit`, `rollback` | Transactions; isolation is repeatable read |

## Values

Long values (`LONG VARCHAR`, `LONG NVARCHAR`, `LONG VARBINARY`) are fetched
whole, up to 64 MiB; a larger one arrives as `Value.Long`.

An RDF literal with a language or a datatype arrives as `Value.Literal`; a
plain one as `Value.Text`, and numbers and dates as themselves.

The quad table holds numbers in place of IRIs and most literals. The client asks
the server for what they stand for, 64 to a request, so `SELECT S, O FROM
DB.DBA.RDF_QUAD` gives IRIs and literals. For large results
`SELECT id_to_iri(S), __ro2sq(O)` saves those requests. A number that stands for
nothing stays one (`Value.IriId`); inside a transaction Virtuoso 8 makes it an
error.

| Virtuoso value | Arrives as |
|---|---|
| Geometry | `Value.Text`, as WKT |
| XML | `Value.Text` |
| `vector` | `Value.List` |
| User-defined type | `Value.Object`: the members in order, and the type's number |
| `SELF AS REF` type | `Value.Reference`: the object stays on the server, so select its members |

## Timeouts

`timeout_ms` (30 s unless set, 0 for none) is the longest one call may wait for
the server: `connect`, a statement with all its rows, `commit` and so on. Raise
it for large results. Looking up a host name is not covered.

## Passwords

The server says which form it wants, and the client sends that one.

| `virtuoso.ini`, `[Client]` `SQL_ENCRYPTION_ON_PASSWORD` | What is sent |
|---|---|
| 2, or not set | An MD5 digest of the session name, user and password |
| 1 | The password scrambled; anyone who knows the user name can reverse it |
| 0 | The password as it is |

The last two are refused over `.Plain` unless `allow_cleartext_password` is set.

## Things Virtuoso does that you should know

- **No savepoints**, so no nested transactions.
- **A schema change commits the open transaction.** So `CREATE`, `ALTER` and
  `DROP` are refused between `begin` and `commit`. (Only `CREATE` was tested on
  a server; a procedure that commits cannot be detected.)
- **Errors:** test `code` (`SR175` unique, `SR306` foreign key); `state` alone
  is not enough.

## Limits

- A procedure that returns more than one result set gives an error, after it has
  run. Procedure return values and output parameters are not returned.
- `stop_when` cannot end a statement before the server looks, which a few, such as
  `delay ()`, do only when they are done.

## Test

Codec tests need no server:

    blood test .

The live test runs when a port is given. **Use a disposable database**: it logs
in as `dba`, and creates and drops `DB.DBA.blood_*` tables.

    VIRT_TEST_PORT=12111 VIRT_TEST_PASSWORD=... blood test .

The password test needs `VIRT_TEST_PASSWORD_PORT`: a server with
`SQL_ENCRYPTION_ON_PASSWORD` set to 0 or 1.

The TLS test also needs `VIRT_TEST_TLS_PORT`, `VIRT_TEST_CA_PEM` and
`VIRT_TEST_OTHER_CA_PEM` (a CA that did not sign the server's certificate).

The DBpedia test runs when `VIRT_TEST_DBPEDIA=1` is set, by default against port
1111 as `dba` with password `dba`; it only reads. It asks the server
for Spike Lee's films with SPASQL: SPARQL as a statement, then as a table inside
SQL. The server fetches them from dbpedia.org, so it needs internet access.

Run one at a time against a server; parallel table creation deadlocks.

## Tested

On macOS arm64, with Blood `dev` at `0e6cc81e` and compiler `v0.0.28`, against:

- Virtuoso Open Source 7.2.18-dev (07.20.3243), built from `develop/7` at
  `d166f17`
- commercial Virtuoso 08.03.3335

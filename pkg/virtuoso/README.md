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
    provide { std.sys.Net.Live, std.sys.Poll.Live, std.sys.Clock.Live, std.sys.Random.Live, tls.Unaudited } {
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

`host` must be an IP address or `localhost`. For a named server, give its
address as `host` and its name as `server_name`.

## TLS

`security` has no default.

| Setting | Meaning |
|---|---|
| `.Plain` | Nothing is encrypted or checked. For `localhost` or a tunnel |
| `.Tls { ca_pem, server_name }` | TLS 1.3 to the server's SSL port. The certificate must chain to `ca_pem` and name `server_name`, or `host` when empty |

No setting skips verification. The system's root store is not used: give the CA
certificate. Client certificates are not supported.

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
| `begin`, `commit`, `rollback` | Transactions; isolation is repeatable read |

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

- IP addresses and `localhost` only; no host name lookup.
- Long values too large to come inline arrive as `Value.Long` and cannot be read.
- IRI values arrive as numbers; RDF boxed values are refused and close the
  connection, so SPARQL results are not usable yet.
- One result set per statement; no cancel.
- `timeout_ms` bounds each wait for the server, not a whole call.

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

Run one at a time against a server; parallel table creation deadlocks.

## Tested

Against commercial Virtuoso 08.03.3335 on macOS arm64, with Blood `dev` at
`0e6cc81e` and compiler `v0.0.28`. Not tested against the open-source server.

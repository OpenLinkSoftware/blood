# sql.virtuoso

Virtuoso for Blood's [`pkg/sql`](https://github.com/anomalyco/blood/tree/dev/pkg/sql),
over `pkg/virtuoso`. Draft. Do not use in production. TLS is described in `pkg/virtuoso`.

```blood
pub fn main() fails { sql.Error } {
    let config = sql.virtuoso.PoolConfig {
        server: virtuoso.Config { host: "localhost", user: "demo", password: "demo", security: .Plain },
    }
    provide { sql.virtuoso.Open(config), std.sys.Net.Live, std.sys.Poll.Live, std.sys.Clock.Live, std.sys.Random.Live, std.sys.Dns.Live, std.sys.TlsRoots.Live, tls.Disabled } {
        let _n = sql"SELECT ${1i64} + 1".scalar<i64>()?
    }
}
```

## Works

`sql"..."` queries, `?` and `?1` placeholders, row decoding, `sql.asc`,
`sql.desc` and `sql.order`, `sql.Table` including `create_table_sql`,
`patch_one` and `patch_opt`, `insert_many`, transactions (`Exclusive` is
serializable), batches, `exec_script`, a bounded pool and a per-connection
statement cache.

## Differs from `sql.pg`

| Area | Behaviour |
|---|---|
| Nested transactions | Fail with `Usage`: no savepoints |
| `TxMode.ReadOnly` | Fails with `Usage`: the server is not known to enforce it |
| A failed statement in a transaction | Only rollback is possible |
| `CREATE`, `ALTER`, `DROP` in a transaction | Fail with `Usage`: they would commit it |
| `returning_*`, `Update.returning_*` | Not available: no `RETURNING` |
| `patch_one`, `patch_opt` | Update then read, in one transaction. A patch may change the primary key |
| `sql.migrate` | Fails with `Usage`: a migration could not be applied atomically |
| `insert_many` | One-row inserts, up to 500 in each request |
| `asc` / `desc` with `NULL`s placed against Virtuoso's order | The expression is evaluated twice |
| Batches | Run one at a time; outside a transaction, earlier writes stay |
| Table column types | `bool` is `SMALLINT`, `str` is `NVARCHAR`, bytes are `VARBINARY` |
| RDF literals | Read as their text; the language and datatype are dropped |
| Unsupported values | `sql.Ext`, vectors, user-defined types and long values over 64 MiB |

## Test

    VIRT_TEST_PORT=12111 VIRT_TEST_PASSWORD=... blood test pkg/sql/virtuoso

Use a disposable database. Tested on Virtuoso Open Source
7.2.18-dev (`d166f17`) and commercial Virtuoso 08.03.3335.

## Core changes

This adapter needs the `Virtuoso` dialect added to `pkg/sql` on this branch.
Copyright OpenLink Software; MIT licensed, like Blood.

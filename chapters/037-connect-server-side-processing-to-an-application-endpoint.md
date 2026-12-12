# Chapter 037 - Connect Server-Side Processing to an Application Endpoint

## In this chapter

We will connect a DataTable to a server endpoint and outline how the server validates paging, search, and ordering. The example uses Node.js, Express, and a PostgreSQL-style parameterized query; adapt the database driver to your application.

## Configure the browser to request a page

Use a POST request so the table parameters are sent in the request body:

```js
new DataTable('#orders', {
  processing: true,
  serverSide: true,
  ajax: {
    url: '/api/orders/table',
    type: 'POST'
  },
  columns: [
    { data: 'number' },
    { data: 'customer' },
    { data: 'createdAt' },
    { data: 'total' }
  ]
});
```

The DataTables request describes the current page. The endpoint responds with the protocol fields from Chapter 036.

## Validate request values before querying

Never trust `draw`, `start`, `length`, search text, or sort direction simply because the table library created them. Validate ranges and types. Map the requested column index to a fixed list of database columns; do not insert a client-provided identifier into SQL.

Illustrative Express route:

```js
app.post('/api/orders/table', requireLogin, async (req, res, next) => {
  try {
    const body = req.body ?? {};
    const drawValue = Number.parseInt(body.draw, 10);
    const draw = Number.isInteger(drawValue) && drawValue >= 0 ? drawValue : 0;

    const startValue = Number.parseInt(body.start, 10);
    const start = Number.isInteger(startValue) && startValue >= 0
      ? Math.min(startValue, 1_000_000)
      : 0;

    const lengthValue = Number.parseInt(body.length, 10);
    const length = Number.isInteger(lengthValue) && lengthValue > 0
      ? Math.min(lengthValue, 100)
      : 10;

    const orderColumns = ['number', 'customer', 'created_at', 'total'];
    const requestedIndex = Number.parseInt(body.order?.[0]?.column, 10);
    const orderColumn = orderColumns[requestedIndex] ?? 'created_at';
    const orderDirection = body.order?.[0]?.dir === 'asc' ? 'ASC' : 'DESC';
    const search = String(body.search?.value ?? '').trim().slice(0, 100);

    // req.user.tenantId comes from trusted authentication middleware.
    const tenantId = req.user.tenantId;
    const totalResult = await db.query(
      'SELECT COUNT(*)::int AS count FROM orders WHERE tenant_id = $1',
      [tenantId]
    );

    const where = ['tenant_id = $1'];
    const parameters = [tenantId];
    if (search) {
      parameters.push(`%${search}%`);
      const searchParameter = `$${parameters.length}`;
      where.push(`(number ILIKE ${searchParameter} OR customer ILIKE ${searchParameter})`);
    }
    const whereSql = where.join(' AND ');

    const filteredResult = await db.query(
      `SELECT COUNT(*)::int AS count FROM orders WHERE ${whereSql}`,
      parameters
    );

    const pageParameters = [...parameters, length, start];
    const limitParameter = `$${pageParameters.length - 1}`;
    const offsetParameter = `$${pageParameters.length}`;
    const rowsResult = await db.query(
      `SELECT number, customer, created_at AS "createdAt", total
       FROM orders WHERE ${whereSql}
       ORDER BY ${orderColumn} ${orderDirection}
       LIMIT ${limitParameter} OFFSET ${offsetParameter}`,
      pageParameters
    );

    res.json({
      draw,
      recordsTotal: totalResult.rows[0].count,
      recordsFiltered: filteredResult.rows[0].count,
      data: rowsResult.rows
    });
  } catch (error) {
    next(error);
  }
});
```

The `orderColumn` is selected from a constant allow-list, and `orderDirection` is selected from two fixed strings. Search, tenant, limit, and offset values are query parameters. The tenant condition scopes counts and rows to the signed-in user's data. `requireLogin` and error handling are application-specific and must be implemented.

This illustrative route assumes Express has parsed JSON request bodies and that `db.query` uses PostgreSQL placeholders. Other drivers use different placeholder syntax. If `%` or `_` should be literal search characters, escape them according to the database's `LIKE` rules.

## Test the endpoint in small steps

1. Send a request with no search and verify the first page.
2. Change `start` and confirm a different page is returned.
3. Search for a known customer and check `recordsFiltered`.
4. Order by each allowed column and verify the direction.
5. Try invalid column indexes, negative lengths, and oversized page sizes.
6. Sign in as a different test user and confirm the tenant filter prevents cross-account results.

## Exercises with answers

### 1. Why use an allow-list for `orderColumn`?

**Answer:** SQL identifiers generally cannot be safely treated as ordinary parameter values. A fixed allow-list ensures only known column names enter the query.

### 2. Why limit `length` to 100 in the example?

**Answer:** It prevents a client from requesting an unreasonably large page and burdening the server.

### 3. Where does `tenantId` come from?

**Answer:** Trusted authentication middleware, not a client-supplied table parameter.

### 4. Why should `recordsTotal` use the tenant condition too?

**Answer:** Returning a global count could disclose information about other tenants even if their rows are not returned.

## Coding challenge - validate a requested sort

Given a client column index, choose a safe SQL identifier from `['name', 'created_at', 'status']` and choose only `ASC` or `DESC`.

### Solved challenge

```js
const allowedColumns = ['name', 'created_at', 'status'];
const index = Number.parseInt(req.body.order?.[0]?.column, 10);
const sortColumn = allowedColumns[index] ?? 'created_at';
const sortDirection = req.body.order?.[0]?.dir === 'asc' ? 'ASC' : 'DESC';

const sql = `SELECT id, name, created_at, status
             FROM tasks
             ORDER BY ${sortColumn} ${sortDirection}
             LIMIT $1 OFFSET $2`;
```

Only the fixed allow-list and fixed direction strings are interpolated. Parameterize `LIMIT` and `OFFSET` values using the database driver's supported placeholder syntax, and include the current user's authorization scope in the query.

## Key takeaways

- Connect the DataTable to an endpoint that returns the expected counts and page rows.
- Validate every request value and cap page sizes.
- Allow-list SQL sort columns and directions.
- Scope queries and counts to the authenticated user's authorized records.

## References

- [Server-side processing protocol](https://datatables.net/manual/server-side), [ajax option](https://datatables.net/reference/option/ajax)

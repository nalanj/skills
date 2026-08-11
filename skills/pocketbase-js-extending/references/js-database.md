# Database

> Source: https://pocketbase.io/docs/js-database/ (PocketBase JSVM / "Extend with JavaScript" docs)

<a href="/jsvm/modules/_app.html" target="_blank"><code>$app</code></a> is the main interface to interact with your database.

`$app.db()` returns a `dbx.Builder` that can run all kinds of SQL statements, including raw queries.

<div class="alert alert-info" svelte-h="svelte-1kqkm8o">

<div class="icon">

</div>

<div class="content">

For more details and examples how to interact with Record and Collection models programmatically you could also check [Collection operations](/docs/js-collections) and [Record operations](/docs/js-records) sections.

</div>

</div>

<div class="toc">

</div>

### Executing queries

To execute DB queries you can start with the `newQuery("...")` statement and then call one of:

-   ` execute() ` - for any query statement that is not meant to retrieve data:

    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `$app.db()     .newQuery("DELETE FROM articles WHERE status = 'archived'")     .execute() // throw an error on db failure`

    </div>

-   ` one() ` - to populate a single row into <a href="/jsvm/classes/DynamicModel.html" target="_blank" data-svelte-h="svelte-1uhmhts"><code>DynamicModel</code></a> object:

    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `const result = new DynamicModel({     // describe the shape of the data (used also as initial values)     // the keys cannot start with underscore and must be a valid Go struct field name     "id":         ""     // or nullString() if nullable     "status":     false, // or nullBool() if nullable     "age":        0,     // or nullInt() if nullable     "totalSpent": -0,    // or nullFloat() if nullable     "roles":      [],    // or nullArray() if nullable;     "meta":       {},    // or nullObject() if nullable })  $app.db()     .newQuery("SELECT id, status, age, totalSpent, roles, meta FROM users WHERE id=1")     .one(result) // throw an error on db failure or missing row  console.log(result.id)`

    </div>

-   ` all() ` - to populate multiple rows into an array of objects (note that the array must be created with `arrayOf`):

    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `const result = arrayOf(new DynamicModel({     // describe the shape of the data (used also as initial values)     // the keys cannot start with underscore and must be a valid Go struct field name     "id":         ""     // or nullString() if nullable     "status":     false, // or nullBool() if nullable     "age":        0,     // or nullInt() if nullable     "totalSpent": -0,    // or nullFloat() if nullable     "roles":      [],    // or nullArray() if nullable     "meta":       {},    // or nullObject() if nullable }))  $app.db()     .newQuery("SELECT id, status, age, totalSpent, Roles, meta FROM users LIMIT 100")     .all(result) // throw an error on db failure  if (result.length > 0) {     console.log(result[0].id) }`

    </div>

### Binding parameters

To prevent SQL injection attacks, you should use named parameters for any expression value that comes from user input. This could be done using the named `{:paramName}` placeholders in your SQL statement and then define the parameter values for the query with `bind(params)`. For example:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`const result = arrayOf(new DynamicModel({     "name":    "",     "created": "", }))  $app.db()     .newQuery("SELECT name, created FROM posts WHERE created >= {:from} and created <= {:to}")     .bind({         "from": "2023-06-25 00:00:00.000Z",         "to":   "2023-06-28 23:59:59.999Z",     })     .all(result)  console.log(result.length)`

</div>

### Query builder

Instead of writing plain SQLs, you can also compose SQL statements programmatically using the db query builder.  
Every SQL keyword has a corresponding query building method. For example, `SELECT` corresponds to `select()`, `FROM` corresponds to `from()`, `WHERE` corresponds to `where()`, and so on.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`const result = arrayOf(new DynamicModel({     "id":    "",     "email": "", }))  $app.db()     .select("id", "email")     .from("users")     .andWhere($dbx.like("email", "example.com"))     .limit(100)     .orderBy("created ASC")     .all(result)`

</div>

##### select(), andSelect(), distinct()

The `select(...cols)` method initializes a `SELECT` query builder. It accepts a list of the column names to be selected.  
To add additional columns to an existing select query, you can call `andSelect()`.  
To select distinct rows, you can call `distinct(true)`.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("id", "avatar as image")     .andSelect("(firstName || ' ' || lastName) as fullName")     .distinct(true)     ...`

</div>

##### from()

The `from(...tables)` method specifies which tables to select from (plain table names are automatically quoted).

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("table1.id", "table2.name")     .from("table1", "table2")     ...`

</div>

##### join()

The `join(type, table, on)` method specifies a `JOIN` clause. It takes 3 parameters:

-   `type` - join type string like `INNER JOIN`, `LEFT JOIN`, etc.
-   `table` - the name of the table to be joined
-   `on` - optional `dbx.Expression` as an `ON` clause

For convenience, you can also use the shortcuts `innerJoin(table, on)`, `leftJoin(table, on)`, `rightJoin(table, on)` to specify `INNER JOIN`, `LEFT JOIN` and `RIGHT JOIN`, respectively.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("users.*")     .from("users")     .innerJoin("profiles", $dbx.exp("profiles.user_id = users.id"))     .join("FULL OUTER JOIN", "department", $dbx.exp("department.id = {:id}", {id: "someId"}))     ...`

</div>

##### where(), andWhere(), orWhere()

The `where(exp)` method specifies the `WHERE` condition of the query.  
You can also use `andWhere(exp)` or `orWhere(exp)` to append additional one or more conditions to an existing `WHERE` clause.  
Each where condition accepts a single `dbx.Expression` (see below for full list).

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`/* SELECT users.* FROM users WHERE id = "someId" AND     status = "public" AND     name like "%john%" OR     (         role = "manager" AND         fullTime IS TRUE AND         experience > 10     ) */ $app.db()     .select("users.*")     .from("users")     .where($dbx.exp("id = {:id}", { id: "someId" }))     .andWhere($dbx.hashExp({ status: "public" }))     .andWhere($dbx.like("name", "john"))     .orWhere($dbx.and(         $dbx.hashExp({             role:     "manager",             fullTime: true,         }),         $dbx.exp("experience > {:exp}", { exp: 10 })     ))     ...`

</div>

The following `dbx.Expression` methods are available:

-   ` $dbx.exp(raw, optParams) `  
    Generates an expression with the specified raw query fragment. Use the `optParams` to bind parameters to the expression.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `$dbx.exp("status = 'public'") $dbx.exp("total > {:min} AND total < {:max}", { min: 10, max: 30 })`

    </div>
-   ` $dbx.hashExp(pairs) `  
    Generates a hash expression from a map whose keys are DB column names which need to be filtered according to the corresponding values.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// slug = "example" AND active IS TRUE AND tags in ("tag1", "tag2", "tag3") AND parent IS NULL $dbx.hashExp({     slug:   "example",     active: true,     tags:   ["tag1", "tag2", "tag3"],     parent: null, })`

    </div>
-   ` $dbx.not(exp) `  
    Negates a single expression by wrapping it with `NOT()`.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// NOT(status = 1) $dbx.not($dbx.exp("status = 1"))`

    </div>
-   ` $dbx.and(...exps) `  
    Creates a new expression by concatenating the specified ones with `AND`.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// (status = 1 AND username like "%john%") $dbx.and($dbx.exp("status = 1"), $dbx.like("username", "john"))`

    </div>
-   ` $dbx.or(...exps) `  
    Creates a new expression by concatenating the specified ones with `OR`.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// (status = 1 OR username like "%john%") $dbx.or($dbx.exp("status = 1"), $dbx.like("username", "john"))`

    </div>
-   ` $dbx.in(col, ...values) `  
    Generates an `IN` expression for the specified column and the list of allowed values.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// status IN ("public", "reviewed") $dbx.in("status", "public", "reviewed")`

    </div>
-   ` $dbx.notIn(col, ...values) `  
    Generates an `NOT IN` expression for the specified column and the list of allowed values.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// status NOT IN ("public", "reviewed") $dbx.notIn("status", "public", "reviewed")`

    </div>
-   ` $dbx.like(col, ...values) `  
    Generates a `LIKE` expression for the specified column and the possible strings that the column should be like. If multiple values are present, the column should be like **all** of them.  
    By default, each value will be surrounded by *"%"* to enable partial matching. Special characters like *"%"*, *"\\"*, *"\_"* will also be properly escaped. You may call `escape(...pairs)` and/or `match(left, right)` to change the default behavior.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// name LIKE "%test1%" AND name LIKE "%test2%" $dbx.like("name", "test1", "test2")  // name LIKE "test1%" $dbx.like("name", "test1").match(false, true)`

    </div>
-   ` $dbx.notLike(col, ...values) `  
    Generates a `NOT LIKE` expression in similar manner as `like()`.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// name NOT LIKE "%test1%" AND name NOT LIKE "%test2%" $dbx.notLike("name", "test1", "test2")  // name NOT LIKE "test1%" $dbx.notLike("name", "test1").match(false, true)`

    </div>
-   ` $dbx.orLike(col, ...values) `  
    This is similar to `like()` except that the column must be one of the provided values, aka. multiple values are concatenated with `OR` instead of `AND`.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// name LIKE "%test1%" OR name LIKE "%test2%" $dbx.orLike("name", "test1", "test2")  // name LIKE "test1%" OR name LIKE "test2%" $dbx.orLike("name", "test1", "test2").match(false, true)`

    </div>
-   ` $dbx.orNotLike(col, ...values) `  
    This is similar to `notLike()` except that the column must not be one of the provided values, aka. multiple values are concatenated with `OR` instead of `AND`.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// name NOT LIKE "%test1%" OR name NOT LIKE "%test2%" $dbx.orNotLike("name", "test1", "test2")  // name NOT LIKE "test1%" OR name NOT LIKE "test2%" $dbx.orNotLike("name", "test1", "test2").match(false, true)`

    </div>
-   ` $dbx.exists(exp) `  
    Prefix with `EXISTS` the specified expression (usually a subquery).
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// EXISTS (SELECT 1 FROM users WHERE status = 'active') $dbx.exists(dbx.exp("SELECT 1 FROM users WHERE status = 'active'"))`

    </div>
-   ` $dbx.notExists(exp) `  
    Prefix with `NOT EXISTS` the specified expression (usually a subquery).
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// NOT EXISTS (SELECT 1 FROM users WHERE status = 'active') $dbx.notExists(dbx.exp("SELECT 1 FROM users WHERE status = 'active'"))`

    </div>
-   ` $dbx.between(col, from, to) `  
    Generates a `BETWEEN` expression with the specified range.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// age BETWEEN 3 and 99 $dbx.between("age", 3, 99)`

    </div>
-   ` $dbx.notBetween(col, from, to) `  
    Generates a `NOT BETWEEN` expression with the specified range.
    <div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

    `// age NOT BETWEEN 3 and 99 $dbx.notBetween("age", 3, 99)`

    </div>

##### orderBy(), andOrderBy()

The `orderBy(...cols)` specifies the `ORDER BY` clause of the query.  
A column name can contain *"ASC"* or *"DESC"* to indicate its ordering direction.  
You can also use `andOrderBy(...cols)` to append additional columns to an existing `ORDER BY` clause.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("users.*")     .from("users")     .orderBy("created ASC", "updated DESC")     .andOrderBy("title ASC")     ...`

</div>

##### groupBy(), andGroupBy()

The `groupBy(...cols)` specifies the `GROUP BY` clause of the query.  
You can also use `andGroupBy(...cols)` to append additional columns to an existing `GROUP BY` clause.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("users.*")     .from("users")     .groupBy("department", "level")     ...`

</div>

##### having(), andHaving(), orHaving()

The `having(exp)` specifies the `HAVING` clause of the query.  
Similarly to `where(exp)`, it accept a single `dbx.Expression` (see all available expressions listed above).  
You can also use `andHaving(exp)` or `orHaving(exp)` to append additional one or more conditions to an existing `HAVING` clause.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("users.*")     .from("users")     .groupBy("department", "level")     .having($dbx.exp("sum(level) > {:sum}", { sum: 10 }))     ...`

</div>

##### limit()

The `limit(number)` method specifies the `LIMIT` clause of the query.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("users.*")     .from("users")     .limit(30)     ...`

</div>

##### offset()

The `offset(number)` method specifies the `OFFSET` clause of the query. Usually used together with `limit(number)`.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.db()     .select("users.*")     .from("users")     .offset(5)     .limit(30)     ...`

</div>

### Transaction

To execute multiple queries in a transaction you can use <a href="/jsvm/functions/_app.runInTransaction.html" target="_blank" rel="noopener noreferrer"><code>$app.runInTransaction(fn)</code></a> .

The DB operations are persisted only if the transaction completes without throwing an error.

It is safe to nest `runInTransaction` calls as long as you use the callback's `txApp` argument.

<div class="alert alert-info m-b-xs" svelte-h="svelte-17rq841">

<div class="icon">

</div>

<div class="content">

Inside the transaction function always use its `txApp` argument and not the original `$app` instance because we allow only a single writer/transaction at a time and it could result in a deadlock.

To avoid performance issues, try to minimize slow/long running tasks such as sending emails, connecting to external services, etc. as part of the transaction.

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.runInTransaction((txApp) => {     // update a record     const record = txApp.findRecordById("articles", "RECORD_ID")     record.set("status", "active")     txApp.save(record)      // run a custom raw query (doesn't fire event hooks)     txApp.db().newQuery("DELETE FROM articles WHERE status = 'pending'").execute() })`

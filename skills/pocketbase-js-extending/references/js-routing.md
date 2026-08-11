# Routing

> Source: https://pocketbase.io/docs/js-routing/ (PocketBase JSVM / "Extend with JavaScript" docs)

You can register custom routes and middlewares by using the top-level <a href="/jsvm/functions/routerAdd.html" target="_blank" rel="noopener noreferrer"><code>routerAdd()</code></a> and <a href="/jsvm/functions/routerUse.html" target="_blank" rel="noopener noreferrer"><code>routerUse()</code></a> functions.

<div class="toc">

</div>

### Routes

##### Registering new routes

Every route has a path, handler function and eventually middlewares attached to it. For example:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// register "GET /hello/{name}" route (allowed for everyone) routerAdd("GET", "/hello/{name}", (e) => {     let name = e.request.pathValue("name")      return e.json(200, { "message": "Hello " + name }) })  // register "POST /api/myapp/settings" route (allowed only for authenticated users) routerAdd("POST", "/api/myapp/settings", (e) => {     // do something ...     return e.json(200, {"success": true}) }, $apis.requireAuth())`

</div>

##### Path parameters and matching rules

Because PocketBase routing is based on top of the Go standard router mux, we follow the same pattern matching rules. Below you could find a short overview but for more details please refer to <a href="https://pkg.go.dev/net/http#ServeMux" target="_blank" rel="noopener noreferrer"><code>net/http.ServeMux</code></a>.

In general, a route pattern looks like `[METHOD ][HOST]/[PATH]`.

Route paths can include parameters in the format `{paramName}`.  
You can also use `{paramName...}` format to specify a parameter that targets more than one path segment.

A pattern ending with a trailing slash `/` acts as anonymous wildcard and matches any requests that begins with the defined route. If you want to have a trailing slash but to indicate the end of the URL then you need to end the path with the special `{$}` parameter.

<div class="alert alert-info m-t-sm m-b-sm" svelte-h="svelte-qme45x">

<div class="icon">

</div>

<div class="content">

If your route path starts with `/api/` consider combining it with your unique app name like `/api/myapp/...` to avoid collisions with system routes.

</div>

</div>

Here are some examples:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// match "GET example.com/index.html" routerAdd("GET", "example.com/index.html", ...)   // match "GET /index.html" (for any host) routerAdd("GET", "/index.html", ...)   // match "GET /static/", "GET /static/a/b/c", etc. routerAdd("GET", "/static/", ...)   // match "GET /static/", "GET /static/a/b/c", etc.  // (similar to the above but with a named wildcard parameter) routerAdd("GET", "/static/{path...}", ...)   // match only "GET /static/" (if no "/static" is registered, it is 301 redirected) routerAdd("GET", "/static/{$}", ...)   // match "GET /customers/john", "GET /customers/jane", etc. routerAdd("GET", "/customers/{name}", ...)`

</div>

------------------------------------------------------------------------

In the following examples `e` is usually <a href="/jsvm/interfaces/core.RequestEvent.html" target="_blank" rel="noopener noreferrer"><code>core.RequestEvent</code></a> value.

------------------------------------------------------------------------

##### Reading path parameters

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let id = e.request.pathValue("id")`

</div>

##### Retrieving the current auth state

The request auth state can be accessed (or set) via the `RequestEvent.auth` field.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let authRecord = e.auth  let isGuest = !e.auth  // the same as "e.auth?.isSuperuser()" let isSuperuser = e.hasSuperuserAuth()`

</div>

Alternatively you could also access the request data from the summarized request info instance *(usually used in hooks like the `onRecordEnrich` where there is no direct access to the request)* .

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let info = e.requestInfo()  let authRecord = info.auth  let isGuest = !info.auth  // the same as "info.auth?.isSuperuser()" let isSuperuser = info.hasSuperuserAuth()`

</div>

##### Reading query parameters

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// retrieve the first value of the "search" query param let search = e.request.url.query().get("search")  // or via the parsed request info let search = e.requestInfo().query["search"]  // in case of array query params (e.g. search=123&search=456) let query = JSON.parse(toString(e.request.url.query())) || {}; let arr = query.search; // ["123", "456"]`

</div>

##### Reading request headers

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`let token = e.request.header.get("Some-Header")  // or via the parsed request info // (the header value is always normalized per the @request.headers.* API rules format) let token = e.requestInfo().headers["some_header"]`

</div>

##### Writing response headers

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`e.response.header().set("Some-Header", "123")`

</div>

##### Retrieving uploaded files

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// retrieve the uploaded files and parse the found multipart data into a ready-to-use []*filesystem.File let files = e.findUploadedFiles("document")  // or retrieve the raw single multipart/form-data file and header let [mf, mh] = e.request.formFile("document")`

</div>

##### Reading request body

Body parameters can be read either via <a href="/jsvm/interfaces/core.RequestEvent.html#bindBody" target="_blank" rel="noopener noreferrer"><code>e.bindBody</code></a> OR through the parsed request info.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// retrieve the entire raw body as string console.log(toString(e.request.body))  // read the body fields via the parsed request object let body = e.requestInfo().body console.log(body.title)  // OR read/scan the request body fields into a typed object const data = new DynamicModel({     // describe the fields to read (used also as initial values)     someTextField:   "",     someIntValue:    0,     someFloatValue:  -0,     someBoolField:   false,     someArrayField:  [],     someObjectField: {}, // object props are accessible via .get(key) }) e.bindBody(data) console.log(data.sometextField)`

</div>

##### Writing response body

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// send response with JSON body // (it also provides a generic response fields picker/filter if the "fields" query parameter is set) e.json(200, {"name": "John"})  // send response with string body e.string(200, "Lorem ipsum...")  // send response with HTML body // (check also the "Rendering templates" section) e.html(200, "<h1>Hello!</h1>")  // redirect e.redirect(307, "https://example.com")  // send response with no body e.noContent(204)  // serve a single file e.fileFS($os.dirFS("..."), "example.txt")  // stream the specified reader e.stream(200, "application/octet-stream", reader)  // send response with blob (bytes array) body e.blob(200, "application/octet-stream", [ ... ])`

</div>

##### Reading the client IP

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// The IP of the last client connecting to your server. // The returned IP is safe and can be always trusted. // When behind a reverse proxy (e.g. nginx) this method returns the IP of the proxy. // (/jsvm/interfaces/core.RequestEvent.html#remoteIP) let ip = e.remoteIP()  // The "real" IP of the client based on the configured Settings.trustedProxy header(s). // If such headers are not set, it fallbacks to e.remoteIP(). // (/jsvm/interfaces/core.RequestEvent.html#realIP) let ip = e.realIP()`

</div>

##### Request store

The `core.RequestEvent` comes with a local store that you can use to share custom data between [middlewares](#middlewares) and the route action.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// store for the duration of the request e.set("someKey", 123)  // retrieve later let val = e.get("someKey") // 123`

</div>

### Middlewares

Middlewares allow inspecting, intercepting and filtering route requests.  
Middlewares can be registered both to a single route (by passing them after the handler) and globally usually by using `routerUse(middleware)`.

##### Registering middlewares

Here is a minimal example of what a global middleware looks like:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// register a global middleware routerUse((e) => {     if (e.request.header.get("Something") == "") {         throw new BadRequestError("Something header value is missing!")     }      return e.next() })`

</div>

Middleware can be either registered as simple functions (`function(e){}` ) or if you want to specify a custom priority and id - as a <a href="/jsvm/classes/Middleware.html" target="_blank" rel="noopener noreferrer" data-svelte-h="svelte-ed31t2"><code>Middleware</code></a> class instance.

Below is a slightly more advanced example showing all options and the execution sequence:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// attach global middleware routerUse((e) => {     console.log(1)     return e.next() })  // attach global middleware with a custom priority routerUse(new Middleware((e) => {   console.log(2)   return e.next() }, -1))  // attach middleware to a single route // // "GET /hello" should print the sequence: 2,1,3,4 routerAdd("GET", "/hello", (e) => {     console.log(4)     return e.string(200, "Hello!") }, (e) => {     console.log(3)     return e.next() })`

</div>

##### Builtin middlewares

The global <a href="/jsvm/modules/_apis.html" target="_blank" rel="noopener noreferrer"><code>$apis.*</code></a> object exposes several middlewares that you can use as part of your application.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// Require the request client to be unauthenticated (aka. guest). $apis.requireGuestOnly()  // Require the request client to be authenticated // (optionally specify a list of allowed auth collection names, default to any). $apis.requireAuth(optCollectionNames...)  // Require the request client to be authenticated as superuser // (this is an alias for $apis.requireAuth("_superusers")). $apis.requireSuperuserAuth()  // Require the request client to be authenticated as superuser OR // regular auth record with id matching the specified route parameter (default to "id"). $apis.requireSuperuserOrOwnerAuth(ownerIdParam)  // Changes the global 32MB default request body size limit (set it to 0 for no limit). // Note that system record routes have dynamic body size limit based on their collection field types. $apis.bodyLimit(limitBytes)  // Compresses the HTTP response using Gzip compression scheme. $apis.gzip()  // Instructs the activity logger to log only requests that have failed/returned an error. $apis.skipSuccessActivityLog()`

</div>

##### Default globally registered middlewares

<span class="small">The below list is mostly useful for users that may want to plug their own custom middlewares before/after the priority of the default global ones, for example: registering a custom auth loader before the rate limiter with `-1001` so that the rate limit can be applied properly based on the loaded auth state.</span>

All PocketBase applications have the below internal middlewares registered out of the box (*sorted by their priority*):  

-   **WWW redirect** <span class="small">(id: pbWWWRedirect, priority: -99999)</span>  
    *Performs www -\> non-www redirect(s) if the request host matches with one of the values in certificate host policy.*
-   **CORS** <span class="small">(id: pbCors, priority: -1041)</span>  
    *By default all origins are allowed (PocketBase is stateless and doesn't rely on cookies) but this can be configured with the `--origins` flag.*
-   **Activity logger** <span class="small">(id: pbActivityLogger, priority: -1040)</span>  
    *Saves request information into the logs auxiliary database.*
-   **Auto panic recover** <span class="small">(id: pbPanicRecover, priority: -1030)</span>  
    *Default panic-recover handler.*
-   **Auth token loader** <span class="small">(id: pbLoadAuthToken, priority: -1020)</span>  
    *Loads the auth token from the `Authorization` header and populates the related auth record into the request event (aka. `e.auth`).*
-   **Superuser IPs whitelist check** <span class="small">(id: pbSuperuserIPsWhitelist, priority: -1015)</span>  
    *Ensures that the current authenticated superuser IP exists in a predifined IPs/subnets list.  
    This middleware does nothing if no whitelisted IPs/subnets are configured in the application settings.*
-   **Security response headers** <span class="small">(id: pbSecurityHeaders, priority: -1010)</span>  
    *Adds default common security headers (`X-XSS-Protection`, `X-Content-Type-Options`, `X-Frame-Options`) to the response (can be overwritten by other middlewares or from inside the route action).*
-   **Rate limit** <span class="small">(id: pbRateLimit, priority: -1000)</span>  
    *Rate limits client requests based on the configured app settings (it does nothing if the rate limit option is not enabled).*
-   **Body limit** <span class="small">(id: pbBodyLimit, priority: -990)</span>  
    *Applies a default max \~32MB request body limit for all custom routes ( system record routes have dynamic body size limit based on their collection field types). Can be overwritten on group/route level by simply rebinding the `$apis.bodyLimit(limitBytes)` middleware.*

### Error response

PocketBase has a global error handler and every returned or thrown `Error` from a route or middleware will be safely converted by default to a generic API error to avoid accidentally leaking sensitive information (the original error will be visible only in the *Dashboard \> Logs* or when in `--dev` mode).

To make it easier returning formatted json error responses, PocketBase provides `ApiError` constructor that can be instantiated directly or using the builtin factories.  
`ApiError.data` will be returned in the response only if it is a map of `ValidationError` items.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// construct ApiError with custom status code and validation data error throw new ApiError(500, "something went wrong", {     "title": new ValidationError("invalid_title", "Invalid or missing title"), })  // if message is empty string, a default one will be set throw new BadRequestError(optMessage, optData)      // 400 ApiError throw new UnauthorizedError(optMessage, optData)    // 401 ApiError throw new ForbiddenError(optMessage, optData)       // 403 ApiError throw new NotFoundError(optMessage, optData)        // 404 ApiError throw new TooManyrequestsError(optMessage, optData) // 429 ApiError throw new InternalServerError(optMessage, optData)  // 500 ApiError`

</div>

### Helpers

##### Serving static directory

<a href="/jsvm/functions/_apis.static.html" target="_blank" rel="noopener noreferrer"><code>$apis.static()</code></a> serves static directory content from the specified dir path or `fs.FS` value.

Expects the route to have a `{path...}` wildcard parameter.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// serves static files from the provided dir (if exists) routerAdd("GET", "/{path...}", $apis.static("/path/to/public", false))`

</div>

##### Auth response

<a href="/jsvm/functions/_apis.recordAuthResponse.html" target="_blank" rel="noopener noreferrer"><code>$apis.recordAuthResponse()</code></a> writes standardized JSON record auth response (aka. token + record data) into the specified request body. Could be used as a return result from a custom auth route.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`routerAdd("POST", "/phone-login", (e) => {     const data = new DynamicModel({         phone:    "",         password: "",     })     e.bindBody(data)      let record = e.app.findFirstRecordByData("users", "phone", data.phone)     if !record.validatePassword(data.password) {         // return generic 400 error as a basic enumeration protection         throw new BadRequestError("Invalid credentials")     }      return $apis.recordAuthResponse(e, record, "phone") })`

</div>

##### Enrich record(s)

<a href="/jsvm/functions/_apis.enrichRecord.html" target="_blank" rel="noopener noreferrer"><code>$apis.enrichRecord()</code></a> and <a href="/jsvm/functions/_apis.enrichRecords.html" target="_blank" rel="noopener noreferrer"><code>$apis.enrichRecords()</code></a> helpers parses the request context and enrich the provided record(s) by:

-   expands relations (if `defaultExpands` and/or `?expand` query parameter is set)
-   ensures that the emails of the auth record and its expanded auth relations are visible only for the current logged superuser, record owner or record with manage access

These helpers are also responsible for triggering the `onRecordEnrich` hook events.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`routerAdd("GET", "/custom-article", (e) => {     let records = e.app.findRecordsByFilter("article", "status = 'active'", "-created", 40, 0)      // enrich the records with the "categories" relation as default expand     $apis.enrichRecords(e, records, "categories")      return e.json(200, records) })`

</div>

### Sending request to custom routes using the SDKs

The official PocketBase SDKs expose the internal `send()` method that could be used to send requests to your custom route(s).

<div class="tabs code-tabs m-t-10 m-b-base">

<div class="tabs-header compact combined left">

<div class="txt">

JavaScript

</div>

<div class="txt">

Dart

</div>

</div>

<div class="tabs-content">

<div class="tab-item active">

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`import PocketBase from 'pocketbase';  const pb = new PocketBase('http://127.0.0.1:8090');  await pb.send("/hello", {     // for other options check     // https://developer.mozilla.org/en-US/docs/Web/API/fetch#options     query: { "abc": 123 }, });`

</div>

</div>

<div class="tab-item">

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`import 'package:pocketbase/pocketbase.dart';  final pb = PocketBase('http://127.0.0.1:8090');  await pb.send("/hello", query: { "abc": 123 })`

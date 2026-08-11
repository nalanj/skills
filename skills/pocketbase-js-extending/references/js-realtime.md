# Realtime messaging

> Source: https://pocketbase.io/docs/js-realtime/ (PocketBase JSVM / "Extend with JavaScript" docs)

By default PocketBase sends realtime events only for Record create/update/delete operations (*and for the OAuth2 auth redirect*), but you are free to send custom realtime messages to the connected clients via the <a href="/jsvm/functions/_app.subscriptionsBroker.html" target="_blank" rel="noopener noreferrer"><code>$app.subscriptionsBroker()</code></a> instance.

<a href="/jsvm/interfaces/subscriptions.Broker.html#clients" target="_blank" rel="noopener noreferrer"><code>$app.subscriptionsBroker().clients()</code></a> returns all connected <a href="/jsvm/interfaces/subscriptions.Client.html" target="_blank" rel="noopener noreferrer"><code>subscriptions.Client</code></a> indexed by their unique connection id.

The current auth record associated with a client could be accessed through `client.get("auth")`

<div class="alert alert-info m-t-xs m-b-xs" svelte-h="svelte-zq38uj">

<div class="icon">

</div>

<div class="content">

Note that a single authenticated user could have more than one active realtime connection (aka. multiple clients). This could happen for example when opening the same app in different tabs, browsers, devices, etc.

</div>

</div>

Below you can find a minimal code sample that sends a JSON payload to all clients subscribed to the "example" topic:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`const message = new SubscriptionMessage({     name: "example",     data: JSON.stringify({ ... }), });  // retrieve all clients (clients id indexed map) const clients = $app.subscriptionsBroker().clients()  for (let clientId in clients) {     if (clients[clientId].hasSubscription("example")) {         clients[clientId].send(message)     } }`

</div>

From the client-side, users can listen to the custom subscription topic by doing something like:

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

`import PocketBase from 'pocketbase';  const pb = new PocketBase('http://127.0.0.1:8090');  ...  await pb.realtime.subscribe('example', (e) => {     console.log(e) })`

</div>

</div>

<div class="tab-item">

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`import 'package:pocketbase/pocketbase.dart';  final pb = PocketBase('http://127.0.0.1:8090');  ...  await pb.realtime.subscribe('example', (e) {     print(e) })`

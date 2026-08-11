# Event hooks

> Source: https://pocketbase.io/docs/js-event-hooks/ (PocketBase JSVM / "Extend with JavaScript" docs)

## Contents of this page

  - App hooks
  - Mailer hooks
  - Realtime hooks
  - Record model hooks
  - Collection model hooks
  - Request hooks
  - Base model hooks

You can extend the default PocketBase behavior with custom server-side code using the exposed JavaScript app event hooks.

Throwing an error or not calling `e.next()` inside a handler function stops the hook execution chain.

<div class="alert alert-info m-t-sm m-b-sm">

<div class="icon" svelte-h="svelte-hgzhfc">

</div>

<div class="content">

All hook handler functions share the same `function(e){}` signature and expect the user to call `e.next()` if they want to proceed with the execution chain.

</div>

</div>

<div class="toc">

</div>

### App hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onbootstrap" class="link-primary">onBootstrap</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onBootstrap` hook is triggered when initializing the main application resources (db, app settings, etc).

Note that attempting to access the database before the `e.next()` call will result in an error.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onBootstrap((e) => {     e.next()      // e.app })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onsettingsreload" class="link-primary">onSettingsReload</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onSettingsReload` hook is triggered every time when the `$app.settings()` is being replaced with a new state.

Calling `e.app.settings()` after `e.next()` returns the new state.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onSettingsReload((e) => {     e.next()      // e.app.settings() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onbackupcreate" class="link-primary">onBackupCreate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onBackupCreate` is triggered on each `$app.createBackup` call.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onBackupCreate((e) => {     // e.app     // e.name    - the name of the backup to create     // e.exclude - list of pb_data dir entries to exclude from the backup })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onbackuprestore" class="link-primary">onBackupRestore</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onBackupRestore` is triggered before app backup restore (aka. on `$app.restoreBackup` call).

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onBackupRestore((e) => {     // e.app     // e.name    - the name of the backup to restore     // e.exclude - list of dir entries to exclude from the backup })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onterminate" class="link-primary">onTerminate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onTerminate` hook is triggered when the app is in the process of being terminated (ex. on `SIGTERM` signal).  
Note that the app could be terminated abruptly without awaiting the hook completion.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onTerminate((e) => {     // e.app     // e.isRestart })`

</div>

</div>

</div>

</div>

### Mailer hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onmailersend" class="link-primary">onMailerSend</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onMailerSend` hook is triggered every time when a new email is being sent using the `$app.newMailClient()` instance.

It allows intercepting the email message or to use a custom mailer client.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onMailerSend((e) => {     // e.app     // e.mailer     // e.message      // ex. change the mail subject     e.message.subject = "new subject"      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmailerrecordauthalertsend" class="link-primary">onMailerRecordAuthAlertSend</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onMailerRecordAuthAlertSend` hook is triggered when sending a new device login auth alert email, allowing you to intercept and customize the email message that is being sent.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onMailerRecordAuthAlertSend((e) => {     // e.app     // e.mailer     // e.message     // e.record     // e.meta.info      // ex. change the mail subject     e.message.subject = "new subject"      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmailerrecordpasswordresetsend" class="link-primary">onMailerRecordPasswordResetSend</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onMailerRecordPasswordResetSend` hook is triggered when sending a password reset email to an auth record, allowing you to intercept and customize the email message that is being sent.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onMailerRecordPasswordResetSend((e) => {     // e.app     // e.mailer     // e.message     // e.record     // e.meta.token      // ex. change the mail subject     e.message.subject = "new subject"      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmailerrecordverificationsend" class="link-primary">onMailerRecordVerificationSend</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onMailerRecordVerificationSend` hook is triggered when sending a verification email to an auth record, allowing you to intercept and customize the email message that is being sent.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onMailerRecordVerificationSend((e) => {     // e.app     // e.mailer     // e.message     // e.record     // e.meta.token      // ex. change the mail subject     e.message.subject = "new subject"      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmailerrecordemailchangesend" class="link-primary">onMailerRecordEmailChangeSend</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onMailerRecordEmailChangeSend` hook is triggered when sending a confirmation new address email to an auth record, allowing you to intercept and customize the email message that is being sent.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onMailerRecordEmailChangeSend((e) => {     // e.app     // e.mailer     // e.message     // e.record     // e.meta.token     // e.meta.newEmail      // ex. change the mail subject     e.message.subject = "new subject"      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmailerrecordotpsend" class="link-primary">onMailerRecordOTPSend</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onMailerRecordOTPSend` hook is triggered when sending an OTP email to an auth record, allowing you to intercept and customize the email message that is being sent.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onMailerRecordOTPSend((e) => {     // e.app     // e.mailer     // e.message     // e.record     // e.meta.otpId     // e.meta.password      // ex. change the mail subject     e.message.subject = "new subject"      e.next() })`

</div>

</div>

</div>

</div>

### Realtime hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onrealtimeconnectrequest" class="link-primary">onRealtimeConnectRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRealtimeConnectRequest` hook is triggered when establishing the SSE client connection.

Any execution after e.next() of a hook handler happens after the client disconnects.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onRealtimeConnectRequest((e) => {     // e.app     // e.client     // e.idleTimeout     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrealtimesubscriberequest" class="link-primary">onRealtimeSubscribeRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRealtimeSubscribeRequest` hook is triggered when updating the client subscriptions, allowing you to further validate and modify the submitted change.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onRealtimeSubscribeRequest((e) => {     // e.app     // e.client     // e.subscriptions     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrealtimemessagesend" class="link-primary">onRealtimeMessageSend</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRealtimeMessageSend` hook is triggered when sending an SSE message to a client.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onRealtimeMessageSend((e) => {     // e.app     // e.client     // e.message     // and all original connect RequestEvent fields...      e.next() })`

</div>

</div>

</div>

</div>

### Record model hooks

<div class="alert alert-info">

<div class="icon">

</div>

<div class="content">

These are lower level Record model hooks and could be triggered from anywhere (custom console command, scheduled cron job, when calling `e.save(record)`, etc.) and therefore they have no access to the request context!

If you want to intercept the builtin Web APIs and to access their request body, query parameters, headers or the request auth state, then please use the designated [Record `*Request` hooks](#request-hooks) .

</div>

</div>

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onrecordenrich" class="link-primary">onRecordEnrich</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordEnrich` is triggered every time when a record is enriched - as part of the builtin Record responses, during realtime message serialization, or when `apis.enrichRecord` is invoked.

It could be used for example to redact/hide or add computed temporary Record model props only for the specific request info.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onRecordEnrich((e) => {     // hide one or more fields     e.record.hide("role")      // add new custom field for registered users     if (e.requestInfo.auth?.collection()?.name == "users") {         e.record.withCustomData(true) // for security custom props require to be enabled explicitly         e.record.set("computedScore", e.record.get("score") * e.requestInfo.auth.get("base"))     }      e.next() }, "posts")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordvalidate" class="link-primary">onRecordValidate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordValidate` is a Record proxy model hook of `onModelValidate`.

`onRecordValidate` is called every time when a Record is being validated, e.g. triggered by `$app.validate()` or `$app.save()`.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordValidate((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordValidate((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Record model create hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onrecordcreate" class="link-primary">onRecordCreate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordCreate` is a Record proxy model hook of `onModelCreate`.

`onRecordCreate` is triggered every time when a new Record is being created, e.g. triggered by `$app.save()`.

Operations BEFORE the `e.next()` execute before the Record validation and the INSERT DB statement.

Operations AFTER the `e.next()` execute after the Record validation and the INSERT DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Record is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onRecordAfterCreateSuccess` or `onRecordAfterCreateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordCreate((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordCreate((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordcreateexecute" class="link-primary">onRecordCreateExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordCreateExecute` is a Record proxy model hook of `onModelCreateExecute`.

`onRecordCreateExecute` is triggered after successful Record validation and right before the model INSERT DB statement execution.

Usually it is triggered as part of the `$app.save()` in the following firing order:  
`onRecordCreate`  
<span class="txt-mono"> -\> </span> `onRecordValidate` (skipped with `$app.saveNoValidate()`)  
<span class="txt-mono"> -\> </span> `onRecordCreateExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Record is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onRecordAfterCreateSuccess` or `onRecordAfterCreateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordCreateExecute((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordCreateExecute((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordaftercreatesuccess" class="link-primary">onRecordAfterCreateSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAfterCreateSuccess` is a Record proxy model hook of `onModelAfterCreateSuccess`.

`onRecordAfterCreateSuccess` is triggered after each successful Record DB create persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Record is persisted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordAfterCreateSuccess((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordAfterCreateSuccess((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordaftercreateerror" class="link-primary">onRecordAfterCreateError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAfterCreateError` is a Record proxy model hook of `onModelAfterCreateError`.

`onRecordAfterCreateError` is triggered after each failed Record DB create persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.save()` failure
-   **delayed** on transaction rollback

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordAfterCreateError((e) => {     // e.app     // e.record     // e.error      e.next() })  // fires only for "users" and "articles" records onRecordAfterCreateError((e) => {     // e.app     // e.record     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Record model update hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onrecordupdate" class="link-primary">onRecordUpdate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordUpdate` is a Record proxy model hook of `onModelUpdate`.

`onRecordUpdate` is triggered every time when a new Record is being updated, e.g. triggered by `$app.save()`.

Operations BEFORE the `e.next()` execute before the Record validation and the UPDATE DB statement.

Operations AFTER the `e.next()` execute after the Record validation and the UPDATE DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Record is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onRecordAfterUpdateSuccess` or `onRecordAfterUpdateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordUpdate((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordUpdate((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordupdateexecute" class="link-primary">onRecordUpdateExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordUpdateExecute` is a Record proxy model hook of `onModelUpdateExecute`.

`onRecordUpdateExecute` is triggered after successful Record validation and right before the model UPDATE DB statement execution.

Usually it is triggered as part of the `$app.save()` in the following firing order:  
`onRecordUpdate`  
<span class="txt-mono"> -\> </span> `onRecordValidate` (skipped with `$app.saveNoValidate()`)  
<span class="txt-mono"> -\> </span> `onRecordUpdateExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Record is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onRecordAfterUpdateSuccess` or `onRecordAfterUpdateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordUpdateExecute((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordUpdateExecute((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordafterupdatesuccess" class="link-primary">onRecordAfterUpdateSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAfterUpdateSuccess` is a Record proxy model hook of `onModelAfterUpdateSuccess`.

`onRecordAfterUpdateSuccess` is triggered after each successful Record DB update persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Record is persisted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordAfterUpdateSuccess((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordAfterUpdateSuccess((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordafterupdateerror" class="link-primary">onRecordAfterUpdateError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAfterUpdateError` is a Record proxy model hook of `onModelAfterUpdateError`.

`onRecordAfterUpdateError` is triggered after each failed Record DB update persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.save()` failure
-   **delayed** on transaction rollback

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordAfterUpdateError((e) => {     // e.app     // e.record     // e.error      e.next() })  // fires only for "users" and "articles" records onRecordAfterUpdateError((e) => {     // e.app     // e.record     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Record model delete hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onrecorddelete" class="link-primary">onRecordDelete</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordDelete` is a Record proxy model hook of `onModelDelete`.

`onRecordDelete` is triggered every time when a new Record is being deleted, e.g. triggered by `$app.delete()`.

Operations BEFORE the `e.next()` execute before the Record validation and the UPDATE DB statement.

Operations AFTER the `e.next()` execute after the Record validation and the UPDATE DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Record is deleted from the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted deleted events, you can bind to `onRecordAfterDeleteSuccess` or `onRecordAfterDeleteError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordDelete((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordDelete((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecorddeleteexecute" class="link-primary">onRecordDeleteExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordDeleteExecute` is a Record proxy model hook of `onModelDeleteExecute`.

`onRecordDeleteExecute` is triggered after the internal delete checks and right before the Record the model DELETE DB statement execution.

Usually it is triggered as part of the `$app.delete()` in the following firing order:  
`onRecordDelete`  
<span class="txt-mono"> -\> </span> internal delete checks  
<span class="txt-mono"> -\> </span> `onRecordDeleteExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Record is deleted from the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onRecordAfterDeleteSuccess` or `onRecordAfterDeleteError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordDeleteExecute((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordDeleteExecute((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordafterdeletesuccess" class="link-primary">onRecordAfterDeleteSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAfterDeleteSuccess` is a Record proxy model hook of `onModelAfterDeleteSuccess`.

`onRecordAfterDeleteSuccess` is triggered after each successful Record DB delete persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Record is deleted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordAfterDeleteSuccess((e) => {     // e.app     // e.record      e.next() })  // fires only for "users" and "articles" records onRecordAfterDeleteSuccess((e) => {     // e.app     // e.record      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordafterdeleteerror" class="link-primary">onRecordAfterDeleteError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAfterDeleteError` is a Record proxy model hook of `onModelAfterDeleteError`.

`onRecordAfterDeleteError` is triggered after each failed Record DB delete persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.delete()` failure
-   **delayed** on transaction rollback

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every record onRecordAfterDeleteError((e) => {     // e.app     // e.record     // e.error      e.next() })  // fires only for "users" and "articles" records onRecordAfterDeleteError((e) => {     // e.app     // e.record     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

### Collection model hooks

<div class="alert alert-info">

<div class="icon">

</div>

<div class="content">

These are lower level Collection model hooks and could be triggered from anywhere (custom console command, scheduled cron job, when calling `e.save(collection)`, etc.) and therefore they have no access to the request context!

If you want to intercept the builtin Web APIs and to access their request body, query parameters, headers or the request auth state, then please use the designated [Collection `*Request` hooks](#collection-request-hooks) .

</div>

</div>

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#oncollectionvalidate" class="link-primary">onCollectionValidate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionValidate` is a Collection proxy model hook of `onModelValidate`.

`onCollectionValidate` is called every time when a Collection is being validated, e.g. triggered by `$app.validate()` or `$app.save()`.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionValidate((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionValidate((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Collection mode create hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#oncollectioncreate" class="link-primary">onCollectionCreate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionCreate` is a Collection proxy model hook of `onModelCreate`.

`onCollectionCreate` is triggered every time when a new Collection is being created, e.g. triggered by `$app.save()`.

Operations BEFORE the `e.next()` execute before the Collection validation and the INSERT DB statement.

Operations AFTER the `e.next()` execute after the Collection validation and the INSERT DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Collection is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onCollectionAfterCreateSuccess` or `onCollectionAfterCreateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionCreate((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionCreate((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectioncreateexecute" class="link-primary">onCollectionCreateExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionCreateExecute` is a Collection proxy model hook of `onModelCreateExecute`.

`onCollectionCreateExecute` is triggered after successful Collection validation and right before the model INSERT DB statement execution.

Usually it is triggered as part of the `$app.save()` in the following firing order:  
`onCollectionCreate`  
<span class="txt-mono"> -\> </span> `onCollectionValidate` (skipped with `$app.saveNoValidate()`)  
<span class="txt-mono"> -\> </span> `onCollectionCreateExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Collection is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onCollectionAfterCreateSuccess` or `onCollectionAfterCreateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionCreateExecute((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionCreateExecute((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionaftercreatesuccess" class="link-primary">onCollectionAfterCreateSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionAfterCreateSuccess` is a Collection proxy model hook of `onModelAfterCreateSuccess`.

`onCollectionAfterCreateSuccess` is triggered after each successful Collection DB create persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Collection is persisted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionAfterCreateSuccess((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionAfterCreateSuccess((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionaftercreateerror" class="link-primary">onCollectionAfterCreateError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionAfterCreateError` is a Collection proxy model hook of `onModelAfterCreateError`.

`onCollectionAfterCreateError` is triggered after each failed Collection DB create persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.save()` failure
-   **delayed** on transaction rollback

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionAfterCreateError((e) => {     // e.app     // e.collection     // e.error      e.next() })  // fires only for "users" and "articles" collections onCollectionAfterCreateError((e) => {     // e.app     // e.collection     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Collection mode update hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#oncollectionupdate" class="link-primary">onCollectionUpdate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionUpdate` is a Collection proxy model hook of `onModelUpdate`.

`onCollectionUpdate` is triggered every time when a new Collection is being updated, e.g. triggered by `$app.save()`.

Operations BEFORE the `e.next()` execute before the Collection validation and the UPDATE DB statement.

Operations AFTER the `e.next()` execute after the Collection validation and the UPDATE DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Collection is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onCollectionAfterUpdateSuccess` or `onCollectionAfterUpdateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionUpdate((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionUpdate((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionupdateexecute" class="link-primary">onCollectionUpdateExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionUpdateExecute` is a Collection proxy model hook of `onModelUpdateExecute`.

`onCollectionUpdateExecute` is triggered after successful Collection validation and right before the model UPDATE DB statement execution.

Usually it is triggered as part of the `$app.save()` in the following firing order:  
`onCollectionUpdate`  
<span class="txt-mono"> -\> </span> `onCollectionValidate` (skipped with `$app.saveNoValidate()`)  
<span class="txt-mono"> -\> </span> `onCollectionUpdateExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Collection is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onCollectionAfterUpdateSuccess` or `onCollectionAfterUpdateError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionUpdateExecute((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionUpdateExecute((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionafterupdatesuccess" class="link-primary">onCollectionAfterUpdateSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionAfterUpdateSuccess` is a Collection proxy model hook of `onModelAfterUpdateSuccess`.

`onCollectionAfterUpdateSuccess` is triggered after each successful Collection DB update persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Collection is persisted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionAfterUpdateSuccess((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionAfterUpdateSuccess((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionafterupdateerror" class="link-primary">onCollectionAfterUpdateError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionAfterUpdateError` is a Collection proxy model hook of `onModelAfterUpdateError`.

`onCollectionAfterUpdateError` is triggered after each failed Collection DB update persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.save()` failure
-   **delayed** on transaction rollback

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionAfterUpdateError((e) => {     // e.app     // e.collection     // e.error      e.next() })  // fires only for "users" and "articles" collections onCollectionAfterUpdateError((e) => {     // e.app     // e.collection     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Collection mode delete hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#oncollectiondelete" class="link-primary">onCollectionDelete</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionDelete` is a Collection proxy model hook of `onModelDelete`.

`onCollectionDelete` is triggered every time when a new Collection is being deleted, e.g. triggered by `$app.delete()`.

Operations BEFORE the `e.next()` execute before the Collection validation and the UPDATE DB statement.

Operations AFTER the `e.next()` execute after the Collection validation and the UPDATE DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Collection is deleted from the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted deleted events, you can bind to `onCollectionAfterDeleteSuccess` or `onCollectionAfterDeleteError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionDelete((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionDelete((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectiondeleteexecute" class="link-primary">onCollectionDeleteExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionDeleteExecute` is a Collection proxy model hook of `onModelDeleteExecute`.

`onCollectionDeleteExecute` is triggered after the internal delete checks and right before the Collection the model DELETE DB statement execution.

Usually it is triggered as part of the `$app.delete()` in the following firing order:  
`onCollectionDelete`  
<span class="txt-mono"> -\> </span> internal delete checks  
<span class="txt-mono"> -\> </span> `onCollectionDeleteExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Collection is deleted from the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onCollectionAfterDeleteSuccess` or `onCollectionAfterDeleteError` hooks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionDeleteExecute((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionDeleteExecute((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionafterdeletesuccess" class="link-primary">onCollectionAfterDeleteSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionAfterDeleteSuccess` is a Collection proxy model hook of `onModelAfterDeleteSuccess`.

`onCollectionAfterDeleteSuccess` is triggered after each successful Collection DB delete persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Collection is deleted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionAfterDeleteSuccess((e) => {     // e.app     // e.collection      e.next() })  // fires only for "users" and "articles" collections onCollectionAfterDeleteSuccess((e) => {     // e.app     // e.collection      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionafterdeleteerror" class="link-primary">onCollectionAfterDeleteError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionAfterDeleteError` is a Collection proxy model hook of `onModelAfterDeleteError`.

`onCollectionAfterDeleteError` is triggered after each failed Collection DB delete persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.delete()` failure
-   **delayed** on transaction rollback

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onCollectionAfterDeleteError((e) => {     // e.app     // e.collection     // e.error      e.next() })  // fires only for "users" and "articles" collections onCollectionAfterDeleteError((e) => {     // e.app     // e.collection     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

### Request hooks

<div class="alert alert-info">

<div class="icon">

</div>

<div class="content">

The request hooks are triggered only when the corresponding API request endpoint is accessed.

</div>

</div>

###### Record CRUD request hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onrecordslistrequest" class="link-primary">onRecordsListRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordsListRequest` hook is triggered on each API Records list request. Could be used to validate or modify the response before returning it to the client.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that if you want to hide existing or add new computed Record fields prefer using the [`onRecordEnrich`](#onrecordenrich) hook because it is less error-prone and it is triggered by all builtin Record responses (including when sending realtime Record events).

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onRecordsListRequest((e) => {     // e.app     // e.collection     // e.records     // e.result     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "articles" collections onRecordsListRequest((e) => {     // e.app     // e.collection     // e.records     // e.result     // and all RequestEvent fields...      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordviewrequest" class="link-primary">onRecordViewRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordViewRequest` hook is triggered on each API Record view request. Could be used to validate or modify the response before returning it to the client.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that if you want to hide existing or add new computed Record fields prefer using the [`onRecordEnrich`](#onrecordenrich) hook because it is less error-prone and it is triggered by all builtin Record responses (including when sending realtime Record events).

</div>

</div>

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onRecordViewRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "articles" collections onRecordViewRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordcreaterequest" class="link-primary">onRecordCreateRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordCreateRequest` hook is triggered on each API Record create request.  
Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onRecordCreateRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "articles" collections onRecordCreateRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordupdaterequest" class="link-primary">onRecordUpdateRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordUpdateRequest` hook is triggered on each API Record update request.  
Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onRecordUpdateRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "articles" collections onRecordUpdateRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecorddeleterequest" class="link-primary">onRecordDeleteRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordDeleteRequest` hook is triggered on each API Record delete request.  
Could be used to additionally validate the request data or implement completely different delete behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every collection onRecordDeleteRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "articles" collections onRecordDeleteRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Record auth request hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onrecordauthrequest" class="link-primary">onRecordAuthRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAuthRequest` hook is triggered on each successful API record authentication request (sign-in, token refresh, etc.). Could be used to additionally validate or modify the authenticated record data and token.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordAuthRequest((e) => {     // e.app     // e.record     // e.token     // e.meta     // e.authMethod     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordAuthRequest((e) => {     // e.app     // e.record     // e.token     // e.meta     // e.authMethod     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordauthrefreshrequest" class="link-primary">onRecordAuthRefreshRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAuthRefreshRequest` hook is triggered on each Record auth refresh API request (right before generating a new auth token).

Could be used to additionally validate the request data or implement completely different auth refresh behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordAuthRefreshRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordAuthRefreshRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordauthwithpasswordrequest" class="link-primary">onRecordAuthWithPasswordRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAuthWithPasswordRequest` hook is triggered on each Record auth with password API request.

`e.record` could be `nil` if no matching identity is found, allowing you to manually locate a different Record model (by reassigning `e.record`).

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordAuthWithPasswordRequest((e) => {     // e.app     // e.collection     // e.record (could be null)     // e.identity     // e.identityField     // e.password     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordAuthWithPasswordRequest((e) => {     // e.app     // e.collection     // e.record (could be null)     // e.identity     // e.identityField     // e.password     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordauthwithoauth2request" class="link-primary">onRecordAuthWithOAuth2Request</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAuthWithOAuth2Request` hook is triggered on each Record OAuth2 sign-in/sign-up API request (after token exchange and before external provider linking).

If `e.record` is not set, then the OAuth2 request will try to create a new auth record.  
To assign or link a different existing record model you can change the `e.record` field.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordAuthWithOAuth2Request((e) => {     // e.app     // e.collection     // e.providerName     // e.providerClient     // e.record (could be null)     // e.oauth2User     // e.createData     // e.isNewRecord     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordAuthWithOAuth2Request((e) => {     // e.app     // e.collection     // e.providerName     // e.providerClient     // e.record (could be null)     // e.oauth2User     // e.createData     // e.isNewRecord     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordrequestpasswordresetrequest" class="link-primary">onRecordRequestPasswordResetRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordRequestPasswordResetRequest` hook is triggered on each Record request password reset API request.

Could be used to additionally validate the request data or implement completely different password reset behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordRequestPasswordResetRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordRequestPasswordResetRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordconfirmpasswordresetrequest" class="link-primary">onRecordConfirmPasswordResetRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordConfirmPasswordResetRequest` hook is triggered on each Record confirm password reset API request.

Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordConfirmPasswordResetRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordConfirmPasswordResetRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordrequestverificationrequest" class="link-primary">onRecordRequestVerificationRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordRequestVerificationRequest` hook is triggered on each Record request verification API request.

Could be used to additionally validate the loaded request data or implement completely different verification behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordRequestVerificationRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordRequestVerificationRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordconfirmverificationrequest" class="link-primary">onRecordConfirmVerificationRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordConfirmVerificationRequest` hook is triggered on each Record confirm verification API request.

Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordConfirmVerificationRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordConfirmVerificationRequest((e) => {     // e.app     // e.collection     // e.record     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordrequestemailchangerequest" class="link-primary">onRecordRequestEmailChangeRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordRequestEmailChangeRequest` hook is triggered on each Record request email change API request.

Could be used to additionally validate the request data or implement completely different request email change behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordRequestEmailChangeRequest((e) => {     // e.app     // e.collection     // e.record     // e.newEmail     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordRequestEmailChangeRequest((e) => {     // e.app     // e.collection     // e.record     // e.newEmail     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordconfirmemailchangerequest" class="link-primary">onRecordConfirmEmailChangeRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordConfirmEmailChangeRequest` hook is triggered on each Record confirm email change API request.

Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordConfirmEmailChangeRequest((e) => {     // e.app     // e.collection     // e.record     // e.newEmail     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordConfirmEmailChangeRequest((e) => {     // e.app     // e.collection     // e.record     // e.newEmail     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordrequestotprequest" class="link-primary">onRecordRequestOTPRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordRequestOTPRequest` hook is triggered on each Record request OTP API request.

`e.record` could be `nil` if no user with the requested email is found, allowing you to manually create a new Record or locate a different Record model (by reassigning `e.record`).

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordRequestOTPRequest((e) => {     // e.app     // e.collection     // e.record (could be null)     // e.password     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordRequestOTPRequest((e) => {     // e.app     // e.collection     // e.record (could be null)     // e.password     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onrecordauthwithotprequest" class="link-primary">onRecordAuthWithOTPRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onRecordAuthWithOTPRequest` hook is triggered on each Record auth with OTP API request.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth collection onRecordAuthWithOTPRequest((e) => {     // e.app     // e.collection     // e.record     // e.otp     // and all RequestEvent fields...      e.next() })  // fires only for "users" and "managers" auth collections onRecordAuthWithOTPRequest((e) => {     // e.app     // e.collection     // e.record     // e.otp     // and all RequestEvent fields...      e.next() }, "users", "managers")`

</div>

</div>

</div>

</div>

###### Batch request hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onbatchrequest" class="link-primary">onBatchRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onBatchRequest` hook is triggered on each API batch request.

Could be used to additionally validate or modify the submitted batch requests.

This hook will also fire the corresponding `onRecordCreateRequest`, `onRecordUpdateRequest`, `onRecordDeleteRequest` hooks, where `e.app` is the batch transactional app.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onBatchRequest((e) => {     // e.app     // e.batch     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

</div>

###### File request hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onfiledownloadrequest" class="link-primary">onFileDownloadRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onFileDownloadRequest` hook is triggered before each API File download request. Could be used to validate or modify the file response before returning it to the client.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onFileDownloadRequest((e) => {     // e.app     // e.collection     // e.record     // e.fileField     // e.servedPath     // e.servedName     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onfiletokenrequest" class="link-primary">onFileTokenRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onFileTokenRequest` hook is triggered on each auth file token API request.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every auth model onFileTokenRequest((e) => {     // e.app     // e.record     // e.token     // and all RequestEvent fields...      e.next(); })  // fires only for "users" onFileTokenRequest((e) => {     // e.app     // e.record     // e.token     // and all RequestEvent fields...      e.next(); }, "users")`

</div>

</div>

</div>

</div>

###### Collection request hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#oncollectionslistrequest" class="link-primary">onCollectionsListRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionsListRequest` hook is triggered on each API Collections list request. Could be used to validate or modify the response before returning it to the client.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onCollectionsListRequest((e) => {     // e.app     // e.collections     // e.result     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionviewrequest" class="link-primary">onCollectionViewRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionViewRequest` hook is triggered on each API Collection view request. Could be used to validate or modify the response before returning it to the client.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onCollectionViewRequest((e) => {     // e.app     // e.collection     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectioncreaterequest" class="link-primary">onCollectionCreateRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionCreateRequest` hook is triggered on each API Collection create request.  
Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onCollectionCreateRequest((e) => {     // e.app     // e.collection     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionupdaterequest" class="link-primary">onCollectionUpdateRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionUpdateRequest` hook is triggered on each API Collection update request.  
Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onCollectionUpdateRequest((e) => {     // e.app     // e.collection     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectiondeleterequest" class="link-primary">onCollectionDeleteRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionDeleteRequest` hook is triggered on each API Collection delete request.  
Could be used to additionally validate the request data or implement completely different delete behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onCollectionDeleteRequest((e) => {     // e.app     // e.collection     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#oncollectionsimportrequest" class="link-primary">onCollectionsImportRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onCollectionsImportRequest` hook is triggered on each API collections import request.  
Could be used to additionally validate the imported collections or to implement completely different import behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onCollectionsImportRequest((e) => {     // e.app     // e.collectionsData     // e.deleteMissing      e.next() })`

</div>

</div>

</div>

</div>

###### Settings request hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onsettingslistrequest" class="link-primary">onSettingsListRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onSettingsListRequest` hook is triggered on each API Settings list request.  
Could be used to validate or modify the response before returning it to the client.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onSettingsListRequest((e) => {     // e.app     // e.settings     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onsettingsupdaterequest" class="link-primary">onSettingsUpdateRequest</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onSettingsUpdateRequest` hook is triggered on each API Settings update request.  
Could be used to additionally validate the request data or implement completely different persistence behavior.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`onSettingsUpdateRequest((e) => {     // e.app     // e.oldSettings     // e.newSettings     // and all RequestEvent fields...      e.next() })`

</div>

</div>

</div>

</div>

### Base model hooks

<div class="alert alert-info">

<div class="icon">

</div>

<div class="content">

The Model hooks are fired for all PocketBase structs that implements the Model DB interface - Record, Collection, Log, etc.

For convenience, if you want to listen to only the Record or Collection DB model events without doing manual type assertion, you can use the [`onRecord*`](#record-model-hooks) and [`onCollection*`](#collection-model-hooks) proxy hooks above.

</div>

</div>

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onmodelvalidate" class="link-primary">onModelValidate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelValidate` is called every time when a Model is being validated, e.g. triggered by `$app.validate()` or `$app.save()`.

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelValidate((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelValidate((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Base model create hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onmodelcreate" class="link-primary">onModelCreate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelCreate` is triggered every time when a new Model is being created, e.g. triggered by `$app.save()`.

Operations BEFORE the `e.next()` execute before the Model validation and the INSERT DB statement.

Operations AFTER the `e.next()` execute after the Model validation and the INSERT DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Model is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onModelAfterCreateSuccess` or `onModelAfterCreateError` hooks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelCreate((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelCreate((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelcreateexecute" class="link-primary">onModelCreateExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelCreateExecute` is triggered after successful Model validation and right before the model INSERT DB statement execution.

Usually it is triggered as part of the `$app.save()` in the following firing order:  
`onModelCreate`  
<span class="txt-mono"> -\> </span> `onModelValidate` (skipped with `$app.saveNoValidate()`)  
<span class="txt-mono"> -\> </span> `onModelCreateExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Model is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onModelAfterCreateSuccess` or `onModelAfterCreateError` hooks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelCreateExecute((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelCreateExecute((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelaftercreatesuccess" class="link-primary">onModelAfterCreateSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelAfterCreateSuccess` is triggered after each successful Model DB create persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Model is persisted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelAfterCreateSuccess((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelAfterCreateSuccess((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelaftercreateerror" class="link-primary">onModelAfterCreateError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelAfterCreateError` is triggered after each failed Model DB create persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.save()` failure
-   **delayed** on transaction rollback

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelAfterCreateError((e) => {     // e.app     // e.model     // e.error      e.next() })  // fires only for "users" and "articles" models onModelAfterCreateError((e) => {     // e.app     // e.model     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Base model update hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onmodelupdate" class="link-primary">onModelUpdate</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelUpdate` is triggered every time when a new Model is being updated, e.g. triggered by `$app.save()`.

Operations BEFORE the `e.next()` execute before the Model validation and the UPDATE DB statement.

Operations AFTER the `e.next()` execute after the Model validation and the UPDATE DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Model is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onModelAfterUpdateSuccess` or `onModelAfterUpdateError` hooks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelUpdate((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelUpdate((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelupdateexecute" class="link-primary">onModelUpdateExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelUpdateExecute` is triggered after successful Model validation and right before the model UPDATE DB statement execution.

Usually it is triggered as part of the `$app.save()` in the following firing order:  
`onModelUpdate`  
<span class="txt-mono"> -\> </span> `onModelValidate` (skipped with `$app.saveNoValidate()`)  
<span class="txt-mono"> -\> </span> `onModelUpdateExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Model is persisted in the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onModelAfterUpdateSuccess` or `onModelAfterUpdateError` hooks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelUpdateExecute((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelUpdateExecute((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelafterupdatesuccess" class="link-primary">onModelAfterUpdateSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelAfterUpdateSuccess` is triggered after each successful Model DB update persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Model is persisted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelAfterUpdateSuccess((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelAfterUpdateSuccess((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelafterupdateerror" class="link-primary">onModelAfterUpdateError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelAfterUpdateError` is triggered after each failed Model DB update persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.save()` failure
-   **delayed** on transaction rollback

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelAfterUpdateError((e) => {     // e.app     // e.model     // e.error      e.next() })  // fires only for "users" and "articles" models onModelAfterUpdateError((e) => {     // e.app     // e.model     // e.error      e.next() }, "users", "articles")`

</div>

</div>

</div>

</div>

###### Base model delete hooks

<div class="accordions">

<div class="accordion" tabindex="0">

**<a href="#onmodeldelete" class="link-primary">onModelDelete</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelDelete` is triggered every time when a new Model is being deleted, e.g. triggered by `$app.delete()`.

Operations BEFORE the `e.next()` execute before the Model validation and the UPDATE DB statement.

Operations AFTER the `e.next()` execute after the Model validation and the UPDATE DB statement.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Model is deleted from the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted deleted events, you can bind to `onModelAfterDeleteSuccess` or `onModelAfterDeleteError` hooks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelDelete((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelDelete((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodeldeleteexecute" class="link-primary">onModelDeleteExecute</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelDeleteExecute` is triggered after the internal delete checks and right before the Model the model DELETE DB statement execution.

Usually it is triggered as part of the `$app.delete()` in the following firing order:  
`onModelDelete`  
<span class="txt-mono"> -\> </span> internal delete checks  
<span class="txt-mono"> -\> </span> `onModelDeleteExecute`

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that successful execution doesn't guarantee that the Model is deleted from the database since its wrapping transaction may not have been committed yet. If you want to listen to only the actual persisted events, you can bind to `onModelAfterDeleteSuccess` or `onModelAfterDeleteError` hooks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelDeleteExecute((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelDeleteExecute((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelafterdeletesuccess" class="link-primary">onModelAfterDeleteSuccess</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelAfterDeleteSuccess` is triggered after each successful Model DB delete persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that when a Model is deleted as part of a transaction, this hook is delayed and executed only AFTER the transaction has been committed. This hook is NOT triggered in case the transaction fails/rollbacks.

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelAfterDeleteSuccess((e) => {     // e.app     // e.model      e.next() })  // fires only for "users" and "articles" models onModelAfterDeleteSuccess((e) => {     // e.app     // e.model      e.next() }, "users", "articles")`

</div>

</div>

</div>

<div class="accordion" tabindex="0">

**<a href="#onmodelafterdeleteerror" class="link-primary">onModelAfterDeleteError</a>**

<div class="accordion-content hidden">

<div class="content m-b-sm">

`onModelAfterDeleteError` is triggered after each failed Model DB delete persistence.

<div class="alert alert-warning m-t-xs m-b-xs">

<div class="content">

Note that the execution of this hook is either immediate or delayed depending on the error:  

-   **immediate** on `$app.delete()` failure
-   **delayed** on transaction rollback

</div>

</div>

For convenience, if you want to listen to only the Record or Collection models events without doing manual type assertion, you can use the equivalent `onRecord*` and `onCollection*` proxy hooks.

</div>

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`// fires for every model onModelAfterDeleteError((e) => {     // e.app     // e.model     // e.error      e.next() })  // fires only for "users" and "articles" models onModelAfterDeleteError((e) => {     // e.app     // e.model     // e.error      e.next() }, "users", "articles")`

<div class="content" tabindex="0" style="color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ac-container ac-adaptiveCard"><div class="ac-textBlock"><h1>Authentication Route</h1><p>This route is used to register new users, authenticate existing users, and log out users.</p>

<h2>Register</h2>
<h3>URL</h3><cib-code-block code-lang="" clipboard-data="POST /api/auth/register
"><pre><code>POST /api/auth/register
</code></pre></cib-code-block><h3>Parameters</h3>

Name | Type | Required | Description
-- | -- | -- | --
username | string | Yes | The user’s username
password | string | Yes | The user’s password
role | string | Yes | The user’s role
shop_name | string | No | The name of the user’s shop (if applicable)

<h3 style="padding: 0px; margin: 12px 0px 0px; user-select: text; word-break: break-word; font-size: var(--cib-type-subtitle1-stronger-font-size); line-height: var(--cib-type-subtitle1-stronger-line-height); font-weight: var(--cib-type-subtitle1-stronger-font-weight); font-variation-settings: var(--cib-type-subtitle1-stronger-font-variation-settings); color: rgb(210, 208, 206); font-family: -apple-system, Roboto, SegoeUI, &quot;Segoe UI&quot;, &quot;Helvetica Neue&quot;, Helvetica, &quot;Microsoft YaHei&quot;, &quot;Meiryo UI&quot;, Meiryo, &quot;Arial Unicode MS&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgba(255, 255, 255, 0.08); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Response</h3><h4 style="padding: 0px; margin: 12px 0px 0px; user-select: text; word-break: break-word; font-size: 16px; line-height: var(--cib-type-subtitle2-stronger-line-height); font-weight: var(--cib-type-subtitle2-stronger-font-weight); font-variation-settings: var(--cib-type-subtitle2-stronger-font-variation-settings); color: rgb(210, 208, 206); font-family: -apple-system, Roboto, SegoeUI, &quot;Segoe UI&quot;, &quot;Helvetica Neue&quot;, Helvetica, &quot;Microsoft YaHei&quot;, &quot;Meiryo UI&quot;, Meiryo, &quot;Arial Unicode MS&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgba(255, 255, 255, 0.08); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Status Codes</h4>

Code | Description
-- | --
200 | OK
409 | Username already exists
400 | Please enter a username and role or shop name
500 | Error

<br class="Apple-interchange-newline">

### JSON response:
```
{
  "message": "User customer created with username: john.doe",
  "username": "john.doe",
  "role": "buyer"
}
```
<h2>Login</h2>
<h3>URL</h3><cib-code-block code-lang="" clipboard-data="POST /api/auth/login
"><pre><code>POST /api/auth/login
</code></pre></cib-code-block>
<h3>Parameters</h3>

Name | Type | Required | Description
-- | -- | -- | --
username | string | Yes | The user’s username
password | string | Yes | The user’s password

<h3 style="padding: 0px; margin: 12px 0px 0px; user-select: text; word-break: break-word; font-size: var(--cib-type-subtitle1-stronger-font-size); line-height: var(--cib-type-subtitle1-stronger-line-height); font-weight: var(--cib-type-subtitle1-stronger-font-weight); font-variation-settings: var(--cib-type-subtitle1-stronger-font-variation-settings); color: rgb(210, 208, 206); font-family: -apple-system, Roboto, SegoeUI, &quot;Segoe UI&quot;, &quot;Helvetica Neue&quot;, Helvetica, &quot;Microsoft YaHei&quot;, &quot;Meiryo UI&quot;, Meiryo, &quot;Arial Unicode MS&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgba(255, 255, 255, 0.08); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Response</h3><h4 style="padding: 0px; margin: 12px 0px 0px; user-select: text; word-break: break-word; font-size: 16px; line-height: var(--cib-type-subtitle2-stronger-line-height); font-weight: var(--cib-type-subtitle2-stronger-font-weight); font-variation-settings: var(--cib-type-subtitle2-stronger-font-variation-settings); color: rgb(210, 208, 206); font-family: -apple-system, Roboto, SegoeUI, &quot;Segoe UI&quot;, &quot;Helvetica Neue&quot;, Helvetica, &quot;Microsoft YaHei&quot;, &quot;Meiryo UI&quot;, Meiryo, &quot;Arial Unicode MS&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgba(255, 255, 255, 0.08); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Status Codes</h4>

Code | Description
-- | --
200 | OK
401 | Invalid password
400 | Please enter a username and password
500 | Error

<br class="Apple-interchange-newline">

### JSON Response:
```
{
  "message": "User john.doe authenticated",
  "username": "john.doe",
  "role": "buyer"
}
```

<h2>Logout</h2>
<h3>URL</h3><cib-code-block code-lang="" clipboard-data="DELETE /api/auth/logout
"><pre><code>DELETE /api/auth/logout</code></pre></cib-code-block>

<h3 style="padding: 0px; margin: 12px 0px 0px; user-select: text; word-break: break-word; font-size: var(--cib-type-subtitle1-stronger-font-size); line-height: var(--cib-type-subtitle1-stronger-line-height); font-weight: var(--cib-type-subtitle1-stronger-font-weight); font-variation-settings: var(--cib-type-subtitle1-stronger-font-variation-settings); color: rgb(210, 208, 206); font-family: -apple-system, Roboto, SegoeUI, &quot;Segoe UI&quot;, &quot;Helvetica Neue&quot;, Helvetica, &quot;Microsoft YaHei&quot;, &quot;Meiryo UI&quot;, Meiryo, &quot;Arial Unicode MS&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgba(255, 255, 255, 0.08); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Response</h3><h4 style="padding: 0px; margin: 12px 0px 0px; user-select: text; word-break: break-word; font-size: 16px; line-height: var(--cib-type-subtitle2-stronger-line-height); font-weight: var(--cib-type-subtitle2-stronger-font-weight); font-variation-settings: var(--cib-type-subtitle2-stronger-font-variation-settings); color: rgb(210, 208, 206); font-family: -apple-system, Roboto, SegoeUI, &quot;Segoe UI&quot;, &quot;Helvetica Neue&quot;, Helvetica, &quot;Microsoft YaHei&quot;, &quot;Meiryo UI&quot;, Meiryo, &quot;Arial Unicode MS&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgba(255, 255, 255, 0.08); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Status Codes</h4>

Code | Description
-- | --
200 | OK
401 | User not found

<br class="Apple-interchange-newline">

### JSON Response:
```
{
  "message": "User john.doe log out",
  "username": "john.doe",
  "role": "buyer"
}
```




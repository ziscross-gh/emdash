# emdash

<!-- emdash-changelog-archive: ./changelog/1.6.0-to-1.7.0.md -->

## 1.8.0

### Minor Changes

- [#5364](https://github.com/emdash-cms/emdash/pull/5364) [`a020d98`](https://github.com/emdash-cms/emdash/commit/a020d982a2c494a4ef5c020767f28fef740ce580) Thanks [@ascorbic](https://github.com/ascorbic)! - Adds a declared contract for every plugin hook. Native and sandboxed plugins receive the same event: the fields documented for the hook, filtered by the capabilities the plugin declares. EmDash reads each handler's return value against the shape the hook accepts.
  
  - A content entry's `byline` and `bylines` in content hook events need the `bylines:read` capability. Entry IDs, revision IDs, other entry metadata, and `actor` are delivered as before.
  - `page:metadata` and `page:fragments` events gain `page.preview`, which is `true` when the page renders a draft through a preview link. `page.url` keeps its query string. The `_preview` parameter keeps its name and loses its value.
  - Each plugin receives its own copy of the page context, so a handler that changes it does not affect other plugins or the rendered page.
  - `content:beforeSave` applies a returned string `slug` along with the field values. Other keys that are not collection fields, such as `status` or `authorId`, are ignored and no longer fail the save.
  - Properties a hook does not accept are dropped from a handler's return value. In development, EmDash logs one warning per plugin and hook that names them. Invalid `page:metadata` and `page:fragments` contributions are dropped one by one.
  - `content:beforeDelete`, `email:beforeSend`, and `comment:beforeCreate` ignore a return value of the wrong type. Other hooks with a return value fail on one, and the hook's `errorPolicy` decides what happens next.
  - The `PageMetadataEvent` and `PageFragmentEvent` types gain the required `page.preview` field. Code that builds these events, such as tests, must set it.
  
  #### What should I do?
  
  If your plugin reads `byline` or `bylines` from an entry in a content hook, add `bylines:read` to its `capabilities`.
  
  If a `content:beforeSave` handler returns `status` to publish an entry, call `ctx.content.publish()` instead. It needs the `content:publish` capability.

- [#5266](https://github.com/emdash-cms/emdash/pull/5266) [`a194568`](https://github.com/emdash-cms/emdash/commit/a194568ae13aeea8da8fda8e6872faef7d7208bc) Thanks [@ascorbic](https://github.com/ascorbic)! - Adds a `notFoundLog` option that stops EmDash from recording requests that end in a 404 response. Sites that track 404s elsewhere, or must not store visitors' referrer and user-agent strings, can turn the log off:
  
  ```js
  emdash({
  	notFoundLog: false,
  });
  ```
  
  With `notFoundLog: false`, a 404 response no longer writes a row to the 404 log, so it no longer causes a database write. Redirect and gone rules still match, and redirect hit counts still update. Paths logged earlier stay in the **404 Errors** tab on the **Redirects** page. Sites that leave the option out keep logging as before.

### Patch Changes

- [#5399](https://github.com/emdash-cms/emdash/pull/5399) [`b23c4a7`](https://github.com/emdash-cms/emdash/commit/b23c4a7b4bbb38b07a7d17f84765ab5983709ead) Thanks [@swissky](https://github.com/swissky)! - Adds `@emdash-cms/internal-utils`, a new internal dependency of `emdash` and `@emdash-cms/admin` that holds the slug, HTML block, table, video block, editorial anchor and co-editing helpers both packages share. It installs automatically, and existing imports from `@emdash-cms/admin/slugify`, `@emdash-cms/admin/html-block`, `@emdash-cms/admin/portable-text-table` and `@emdash-cms/admin/internal/*` keep working. `@emdash-cms/internal-utils` is not a public API: do not import it directly, because its exports may change without notice.

- [#4985](https://github.com/emdash-cms/emdash/pull/4985) [`34c2818`](https://github.com/emdash-cms/emdash/commit/34c2818c57d68ad9c1048eccd703640bc339d0c4) Thanks [@mvvmm](https://github.com/mvvmm)! - Fixes the blurhash placeholder never showing on `<Image>`, Portable Text images and galleries while the image loads. The inline style used invalid `background` shorthand, so browsers dropped it and the image box stayed blank until the file arrived. The placeholder is now removed once the image loads or fails, so it never shows through the transparent areas of PNGs. To do this, pages that render these components now load a small client-side script, even with `placeholder={false}`. Without JavaScript, the placeholder stays behind the image. If your site has a strict Content Security Policy, check that it allows this script.

- [#5387](https://github.com/emdash-cms/emdash/pull/5387) [`5d2f9c6`](https://github.com/emdash-cms/emdash/commit/5d2f9c69ba3bd95b9129fc1210f68e19e69efcf2) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes API request size limits being bypassed by chunked or understated-`Content-Length` bodies: EmDash now counts the bytes a request actually sends and answers `413` once a route's limit is passed, instead of reading the body into memory in full.
  
  API routes that take a JSON, text or form body accept up to 10 MiB, the limit JSON routes already applied when a request declared its length. Routes with their own limits keep them, now counted on actual bytes:
  
  - Media uploads and replacements: the configured `maxUploadSize`, plus 64 KiB for multipart framing and form fields. Uploads to a media provider now follow the same body limit; before, only the file inside the body was checked, after the whole body had been read.
  - Direct media uploads to a pending item and site import package files still stream to storage and are limited by their declared size, as before.
  - Site import manifests: 8 MiB, as before.
  - Plugin routes that declare a request body: their declared `maxBytes` (1 MiB by default, at most 8 MiB), as before.
  
  These routes had no limit before and now have one:
  
  - Plugin routes without a request declaration: 100 MiB. This leaves room for form submissions from `@emdash-cms/plugin-forms`, which send each attached file of up to 10 MiB base64-encoded in the JSON body; a submission with seven files at that size still fits.
  - The MCP endpoint: room for a base64-encoded file of `maxUploadSize`, plus 10 MiB (about 77 MiB with the default 50 MB upload limit).
  - WordPress import analysis and execution: 256 MiB.
  - OAuth token, client registration and consent, theme preview, and the AI Search snippet endpoint in `@emdash-cms/cloudflare`: 10 MiB.
  
  These limits are fixed and cannot be changed in configuration; only the MCP and media limits follow `maxUploadSize`. A WordPress site whose export is larger than 256 MiB can be imported with the EmDash Exporter plugin instead of a WXR upload.
  
  An oversized body returns `PAYLOAD_TOO_LARGE`, the code JSON routes already used, with status `413`. Endpoints with their own error format keep it: plugin routes return `INVALID_PLUGIN_REQUEST`, media provider uploads `FILE_TOO_LARGE`, site import manifests `TRANSFER_LIMIT_EXCEEDED`, the OAuth token and client registration endpoints an OAuth error (`invalid_request` and `invalid_client_metadata`), the OAuth consent form an error page, the MCP endpoint a JSON-RPC error, and the AI Search snippet endpoint `{ "success": false, "error": "Request body too large" }`.

- [#5356](https://github.com/emdash-cms/emdash/pull/5356) [`87e7446`](https://github.com/emdash-cms/emdash/commit/87e7446ccd94986bc47f84cbd03f17c09788e78e) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes broken images on image-heavy Node pages when the image transform queue fills up. For media served through `/_emdash/api/media/file/…`, the `/_image` endpoint streams the stored original instead of returning 503 for overflow requests, without caching it as the requested rendition. Transform concurrency limits and overload responses for remote images, `publicUrl` media, and bundled assets are unchanged.

- [#5367](https://github.com/emdash-cms/emdash/pull/5367) [`f886a73`](https://github.com/emdash-cms/emdash/commit/f886a735d3a6037491de5084cff52fbff826d934) Thanks [@ascorbic](https://github.com/ascorbic)! - Updates the EmDash integration to inject only the routes that apply to the site's configuration. A request to a route that is not injected gets the same response as any other unknown path: usually 404, or the sign-in requirement first where the path is under an authenticated prefix.
  
  - Builds no longer contain the development endpoints `/_emdash/api/typegen`, `/_emdash/api/setup/dev-bypass`, `/_emdash/api/auth/dev-bypass`, `/_emdash/api/setup/dev-reset` and `/_emdash/api/dev/emails`. They now exist only under `astro dev`. In a build, a signed-in request to one now gets 404 instead of 403.
  - Sites that set `auth` (for example Cloudflare Access) no longer have `/_emdash/api/setup/admin` and `/_emdash/api/setup/admin/verify` in their builds. Those sites create the first admin when the provider signs someone in, and both routes already answered `NOT_SUPPORTED`.
  - Sites that do not set `marketplace` no longer have the deprecated marketplace browse, detail, icon, install and theme endpoints under `/_emdash/api/admin/plugins/marketplace` and `/_emdash/api/admin/themes/marketplace`. A signed-in request to one now gets 404 instead of `MARKETPLACE_NOT_CONFIGURED`. Updating and uninstalling installed plugins is unchanged.
  - Once a server process has seen that setup is complete, which happens on the first admin page load or setup status check, `POST /_emdash/api/setup`, `/_emdash/api/setup/admin` and `/_emdash/api/setup/admin/verify` answer 404 instead of an "already complete" error. `/_emdash/api/setup/status` still answers. If setup is marked complete but the site has no users, the admin step stays available so the wizard can create one, and the routes reopen if a later check finds setup incomplete.
  
  Two development checks now also require `astro dev`, not only `import.meta.env.DEV`: the setup wizard's use of the loopback request origin as the site URL, and the registry artifact proxy's acceptance of `http://localhost` artifact URLs. On Node.js, a build made with `NODE_ENV` other than `production` now needs `siteUrl` in the integration config, or the `EMDASH_SITE_URL` or `SITE_URL` environment variable, to run setup. On Cloudflare Workers, setup still uses the request's HTTPS origin when none of these is set.
  
  If a script or test calls one of the development endpoints, run it against `astro dev`. If you still have plugins installed from the legacy marketplace, keep `marketplace` set until you replace or uninstall them.

- [#5391](https://github.com/emdash-cms/emdash/pull/5391) [`9abde36`](https://github.com/emdash-cms/emdash/commit/9abde369d876e19d1e8b4e757c7129d866f79fde) Thanks [@swissky](https://github.com/swissky)! - Reduces server chunk hash churn across unchanged Astro rebuilds, keeps admin locale UI and server translation modules off the Cloudflare Worker startup path, and loads visual editing toolbar translations on demand in request middleware only when inserting a new server toolbar.

- [#5357](https://github.com/emdash-cms/emdash/pull/5357) [`7615e5f`](https://github.com/emdash-cms/emdash/commit/7615e5f5e609d75ba10f3d83a8bc10fe81e376d9) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes `<PortableText components>` mark and inline component overrides being dropped inside multi-paragraph blockquotes and tables, and preserves component overrides in Columns and Cover content. Table cells also apply the site's block-style overrides. `<WidgetArea>` accepts a `components` prop to apply the same overrides to content widgets.

- [#5371](https://github.com/emdash-cms/emdash/pull/5371) [`96ade76`](https://github.com/emdash-cms/emdash/commit/96ade76f870f5d828685122d09469735f38afb13) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes framing and caching headers on responses EmDash serves, so its own pages and API cannot be framed, and a response that depends on who is signed in is not stored by a shared cache.
  
  #### Framing under `/_emdash/`
  
  Responses under `/_emdash/` (the admin, the API, the OAuth consent page, and plugin routes) now send `frame-ancestors 'none'` in their Content-Security-Policy and `X-Frame-Options: DENY`. This now also covers public API routes, plugin routes, and the admin under `astro dev`, which could previously be framed by the same origin or, with a route's own policy, by any origin. A `frame-ancestors` directive a route sets is replaced with `'none'`.
  
  Media files served from `/_emdash/api/media/file/` keep the framing headers they had. Your site's own pages are unchanged: they get `X-Frame-Options: SAMEORIGIN` when they send no Content-Security-Policy, as before.
  
  #### Content-Security-Policy on admin responses
  
  Admin and API responses that sandbox themselves, such as plugin registry artifacts, marketplace images, and media asset downloads, now keep their own `sandbox` policy instead of having it replaced by the admin policy.
  
  A response that sends `X-Content-Type-Options` with a value other than `nosniff` now gets `nosniff`.
  
  #### Caching
  
  A response is now sent with `Cache-Control: private, no-store`, without `CDN-Cache-Control` or similar shared-cache headers, when it could otherwise be stored by a shared cache and either:
  
  - the request is signed in, through a session, an API or OAuth token, or an external auth provider; or
  - EmDash sets or clears its session, sign-in, setup, preview, or playground cookie on it.
  
  This applies to every path, including the image endpoint and media files when a response there sets one of these cookies, and to the playground and preview responses from `@emdash-cms/cloudflare`. A response that already sends an unqualified `private`, or `no-store`, keeps its own `Cache-Control`; a field-qualified `private="…"` does not count. For signed-in requests that set no EmDash cookie, the image endpoint, `/_emdash/api/media/file/`, and the OAuth consent page's versioned script keep their caching, because those bytes are the same for every visitor. Pages rendered with draft access, in edit mode or with a preview link, are sent `private, no-store` as before.
  
  Signed-in editors and API clients are affected: their responses are no longer stored by browsers or CDNs that follow `Cache-Control`. Anonymous visitors see no change, including on pages where your site sets its own cookies.

- [#5388](https://github.com/emdash-cms/emdash/pull/5388) [`1e8c865`](https://github.com/emdash-cms/emdash/commit/1e8c865e9b6c3e69d36c6c7c16283c5491ffe914) Thanks [@ascorbic](https://github.com/ascorbic)! - Updates outbound HTTP requests made by the server so they follow one set of address, redirect and size rules. This covers:
  
  - plugin HTTP access
  - WordPress and seed imports
  - the plugin registry and marketplace
  - update checks
  - Turnstile verification
  - custom-domain checks
  - remote images
  - AT Protocol sign-in
  - the Cloudflare Images, Stream, D1, Access and preview integrations
  - the forms and AI Search plugins
  - the Bluesky embed
  
  #### Addresses
  
  URLs that come from content, plugins, publishers or other sites must reach a public address. Loopback, private, link-local and other non-public addresses are refused, as imports and plugin HTTP access already did.
  
  Names ending in `.localhost`, `.local` or `.internal` are now refused for these URLs even when they resolve to a public address. So are `localhost.localdomain`, `ip6-localhost` and `ip6-loopback`.
  
  URLs you configure yourself keep working on private and loopback addresses. These include a marketplace, a registry aggregator, an S3 or image endpoint, and a Cloudflare Access team domain.
  
  Under `astro dev`, AT Protocol sign-in and the Cloudflare preview source may also reach loopback addresses, so a local PDS keeps working.
  
  When the forms plugin cannot load a form definition in-process, it requests it from the site's configured origin (`siteUrl`, `EMDASH_SITE_URL` or `SITE_URL`). With no configured origin it uses the page's request URL, which must then reach a public address. Plugins can read the same origin with the new `getConfiguredSiteOrigin(locals)` from `emdash/plugin-utils`.
  
  #### Redirects
  
  - **Checks on every hop.** Every redirect target gets the same checks as the first URL.
  - **Fixed service hosts.** Requests to a fixed service host must stay on that host's origin when redirected. These are the npm registry, Turnstile, the Cloudflare API, the DNS-over-HTTPS resolver, the PLC directory and Bluesky's oEmbed endpoint.
  - **Credentials.** `Authorization`, `Cookie` and `Proxy-Authorization` are dropped when a redirect changes origin.
  - **Method changes.** A 303 response, or a 301 or 302 after a POST, continues as a GET without the body.
  
  #### Connections on Node.js
  
  On Node.js, a request to a public host connects only to the addresses that passed the checks. Another address is tried only when the connection could not be opened, never after the request was sent. Each address gets 10 seconds to connect.
  
  When Node.js sends `fetch` through a forward proxy, requests keep going through the proxy, with the address check before each request. This covers `NODE_USE_ENV_PROXY=1` or `--use-env-proxy` with `HTTPS_PROXY` or `HTTP_PROXY` set, and a proxy dispatcher installed with undici's `setGlobalDispatcher`.
  
  Hosts that `NO_PROXY` sends around the proxy are still checked, but the connection is not limited to the checked addresses. A global dispatcher that is a plain undici `Agent`, for example one with its own CA certificates, is not detected, and requests to public hosts open their own connections without its settings.
  
  Requests that did not check addresses before now use the operating system's DNS resolver for the check. These are AT Protocol sign-in, Stream uploads and the preview source. The others keep using DNS over HTTPS. Through a proxy, the operating system's answer is still checked, and a name that does not resolve locally is left for the proxy to resolve. On Cloudflare Workers, every address check is a DNS-over-HTTPS lookup: two subrequests per request and per redirect.
  
  #### Limits
  
  Requests that already had limits keep them. Requests that had none now get these defaults:
  
  | Limit                 | Default    |
  | --------------------- | ---------- |
  | Redirects followed    | 20         |
  | Response body size    | 1 GiB      |
  | Total time, with body | 15 minutes |
  
  These requests have their own limits:
  
  - **Imports:** at most 5 redirects, as before.
  - **Cloudflare Stream uploads:** no time limit, as before.
  - **Marketplace catalogue and download requests:** no time limit, as before. Marketplace install reports get the 15-minute default.
  
  Plain `http://` URLs keep working wherever they worked before. No new configuration is needed.
  
  #### Not covered yet
  
  These still make requests their own way:
  
  - The Link Preview, Mastodon and Gist embeds, whose embed libraries call `fetch` themselves.
  - GitHub, Google and Microsoft sign-in in `@emdash-cms/auth`, including Microsoft's signing-key download.
  
  #### Package requirements
  
  `@emdash-cms/auth-atproto`, `@emdash-cms/plugin-forms`, `@emdash-cms/plugin-ai-search` and `@emdash-cms/plugin-embeds` now require `emdash` 1.8.0 or later. Upgrade `emdash` together with them.

- [#5371](https://github.com/emdash-cms/emdash/pull/5371) [`96ade76`](https://github.com/emdash-cms/emdash/commit/96ade76f870f5d828685122d09469735f38afb13) Thanks [@ascorbic](https://github.com/ascorbic)! - Renames sign-in, setup, preview, and playground cookies with the `__Host-` prefix, which browsers accept only with `Secure`, `Path=/`, and no `Domain`, so a sibling subdomain or a plain-HTTP response cannot set or replace a cookie under the new name:
  
  | Cookie                                | Old name                                  | New name                                                | Renamed when                                                                                                 |
  | ------------------------------------- | ----------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
  | Session                               | `astro-session`                           | `__Host-astro-session`                                  | In a production build. Astro already marks this cookie `Secure` there. Under `astro dev` it keeps its name.  |
  | OAuth sign-in state                   | `emdash_oauth_state_*`                    | `__Host-emdash_oauth_state_*`                           | `siteUrl`, `EMDASH_SITE_URL`, or `SITE_URL` is `https://`, or none is set and the request URL is `https://`. |
  | Setup nonce                           | `emdash_setup_nonce`                      | `__Host-emdash_setup_nonce`                             | As for OAuth sign-in state.                                                                                  |
  | Preview (`@emdash-cms/cloudflare`)    | `emdash_preview`, `emdash_preview_params` | `__Host-emdash_preview`, `__Host-emdash_preview_params` | The request URL is `https://`.                                                                               |
  | Playground (`@emdash-cms/cloudflare`) | `emdash_playground`                       | `__Host-emdash_playground`                              | The request URL is `https://`.                                                                               |
  
  Otherwise each cookie keeps its old name. Behind a proxy that terminates TLS, set `siteUrl` so the OAuth and setup cookies get the `__Host-` name. The WordPress import cookies (`emdash_wp_auth`, `emdash_wp_auth_state`) are unchanged.
  
  The session cookie keeps its name if your Astro config sets `session.cookie` to a name, a `domain`, a `path` other than `/`, or `secure: false`. A custom preview `cookieName` gets the prefix too. The OAuth and setup cookies now use `Path=/` instead of a path under `/_emdash/` when renamed. The preview params cookie is now `HttpOnly`.
  
  Nobody is signed out by upgrading. On the first request after the upgrade, a browser holding only `astro-session` gets the same session under `__Host-astro-session`, and its `astro-session` cookie is left in place. Signing out clears both. A sign-in or setup started before the upgrade finishes after it.
  
  In this release EmDash still reads the old names when the browser has no `__Host-` cookie, and copies an old `astro-session` to the new name, so a sibling subdomain that can set cookies for your domain can still set the old names. The next minor release stops reading the old names; from then on, only a cookie under the `__Host-` name is accepted.
  
  #### Rolling back
  
  If you roll back to the previous version, sessions that existed before the upgrade keep working, because the browser still holds `astro-session`. Users who first signed in after the upgrade hold only `__Host-astro-session`, which the previous version does not read, so they must sign in again.
  
  #### What should I do?
  
  Update anything that matches these cookies by name, such as a CDN cache bypass rule, a WAF rule, a reverse proxy, or a test, so it also matches `__Host-astro-session`, `__Host-emdash_oauth_state_*`, `__Host-emdash_setup_nonce`, `__Host-emdash_preview`, `__Host-emdash_preview_params`, and `__Host-emdash_playground`.

- [#5370](https://github.com/emdash-cms/emdash/pull/5370) [`ee10b61`](https://github.com/emdash-cms/emdash/commit/ee10b6109883a92629111574f888d2e6dc27df7a) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes requests from `EmDashClient` and the visual editor for items whose identifiers contain `$ & + , : ; = @`, such as a term slug `c++`. These requests now reach their route unchanged. In the admin, `EmDashClient`, the visual editor and server-side requests, each identifier now fills exactly one path segment and cannot change which route a request addresses. URLs sent to the plugin marketplace and the Cloudflare APIs keep the encoding they already had, and configured delivery domains are used as written.
  
  Some values cannot fill one path segment: an empty value, `.` or `..`, or a value that contains a backslash or a control character. These values are now refused before any request is sent:
  
  - A client call made with such a value throws a `TypeError`.
  - The marketplace icon and thumbnail routes respond with 404.
  - Where the value comes from stored data, no URL is built. Media items returned to plugins have an empty `url`, and the admin shows no media preview, backup or export download, marketplace thumbnail or licence link.
  
  To restore these URLs, upload the affected media files again under plain filenames.
  
  `@emdash-cms/admin` adds these exports for building API paths:
  
  - `apiPath`
  - `pathSegments`
  - `withQuery`
  - the `ApiPath` type
  
  The `apiFetch` it exports, and the `optionsEndpoint` and `verifyEndpoint` props of `PasskeyLogin` and `PasskeyRegistration`, accept an `ApiPath` as well as a string.
  
  A route still receives an encoded `/`, `?` or `#` in an identifier as `%2F`, `%3F` or `%23`. Items whose identifiers contain those characters, such as scoped plugin IDs like `@scope/name`, are still not found.

- [#5385](https://github.com/emdash-cms/emdash/pull/5385) [`469a679`](https://github.com/emdash-cms/emdash/commit/469a6797628a0eff168740192ed1ee5ec4b2f9e7) Thanks [@ascorbic](https://github.com/ascorbic)! - Updates sandboxed plugins so every plugin operation has one implementation, and plugins behave the same on the Cloudflare and workerd runtimes. Plugin content writes now go through the same save path as the admin and REST API on both runtimes.
  
  #### What changes for plugin authors
  
  - `ctx.content.create()` accepts only the collection's fields and `seo` in `data`. `ctx.content.update()` accepts only the collection's fields, `slug` and `status`, so it rejects `seo` unless the collection has a field named `seo`. A string `status` on update still sets the entry's status, and a `status` of another type is still ignored. Both methods ignore `author_id` and `primary_byline_id`, which the host sets. Other keys, including `status` and `slug` on create, `authorId` and timestamps, are rejected with a `VALIDATION_ERROR`. Previously `update()` ignored system columns such as `created_at`. To publish, unpublish or schedule an entry, prefer `ctx.content.publish()`, `unpublish()` or `schedule()`, which need the `content:publish` capability.
  - `ctx.content.update()` and `ctx.content.delete()` take an entry's ID. `update()` reports `NOT_FOUND` and `delete()` returns `false` when no entry has that ID.
  - `ctx.content.update()` replies with the entry's actual `authorId`, `translationGroup`, `liveRevisionId`, `draftRevisionId` and `version`.
  - `ctx.content.update()` and `ctx.content.delete()` report `NOT_FOUND`, `CONFLICT` and `VALIDATION_ERROR` failures with their codes on Cloudflare, as `create()` already did.
  - `ctx.content.list()` filters by `status`, `locale` and `fieldFilters` in `where` on both runtimes. On Cloudflare, other `where` keys are now ignored.
  - `ctx.comments.list()` and `ctx.bylines.list()` reject a `limit` outside 1–100 on Cloudflare, as they already did on workerd.
  - Removes `ctx.content.createMany()`, `updateMany()` and `deleteMany()`, which existed only on Node.js and were never part of the typed or documented API. Call `ctx.content.create()`, `update()` and `delete()` for each entry instead.
  - `ctx.http.fetch()` on Cloudflare applies the same host allowlist, redirect and private-address checks as the other runtimes, and reports refusals with the same messages. It resolves each hostname through DNS over HTTPS before connecting, which adds two subrequests per request and per redirect, and refuses a host with no public DNS record.
  - `ctx.http.fetch()` refuses `*.localhost` hostnames, such as `app.localhost`, on every runtime.
  - `ctx.storage` writes on Cloudflare record `created_at` and `updated_at` as ISO 8601 timestamps, as on workerd.
  - Invalid arguments, such as a malformed `orderBy` in `ctx.content.list()`, are rejected with the same message on both runtimes. When a call has several invalid arguments, the error names the same one as before, with these exceptions:
    - `ctx.content.create()` with an invalid locale and a non-string `translationOf` reports `translationOf`.
    - A non-string `invocationId` is rejected even when the runtime supplies the invocation, where it was ignored.
    - `ctx.media.delete()` rejects a non-string `invocationId` before deleting anything. Previously it deleted the media, then rejected the argument only for cached images.
  - `ctx.comments.list()` and `ctx.comments.count()` on Cloudflare treat options that are not an object, such as `null`, as no options. Previously `null` threw a `TypeError`.
  - Every plugin operation declares its arguments. Arguments and option keys an operation does not declare are still ignored, and they no longer reach the host's handlers. In development, the host logs a warning naming the plugin, the operation and the ignored argument, once for each. Production logs no warning.
  - `ctx.email.send()` passes on only `to`, `cc`, `replyTo`, `subject`, `text` and `html`. Other keys in the message no longer reach `email:beforeSend` hooks or the email provider.
  
  #### What should I do?
  
  If a plugin sets `status` through `data` in `ctx.content.create()`, create the entry and then publish it with `ctx.content.publish()`. Remove `authorId` and timestamps from `data`. Set an entry's slug with `ctx.content.update()` after creating it, and address entries by ID in `update()` and `delete()`.

- [#5326](https://github.com/emdash-cms/emdash/pull/5326) [`00d46af`](https://github.com/emdash-cms/emdash/commit/00d46af2fcc99c5f31a23cfe2bf3ce337cb61451) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes the Vite warning about an unresolved `emdash > sanitize-html > parse5` dependency when starting `astro dev` with the Cloudflare adapter.

- [#5268](https://github.com/emdash-cms/emdash/pull/5268) [`3bf3168`](https://github.com/emdash-cms/emdash/commit/3bf3168b361fadb28acd405e30941de03e16747f) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes `emdash export-seed` dropping translation links between taxonomy terms in different locales, so seeding an export preserves their shared translation groups.

- [#5363](https://github.com/emdash-cms/emdash/pull/5363) [`1cc3b1f`](https://github.com/emdash-cms/emdash/commit/1cc3b1f73fcd006729ddb211c7bd8a79527c5344) Thanks [@ascorbic](https://github.com/ascorbic)! - Updates the Cloudflare and workerd sandbox bridges to check plugin capabilities in one place. No change for plugins: the same calls are allowed or refused, with the same error messages.

- [#5340](https://github.com/emdash-cms/emdash/pull/5340) [`3d08b1a`](https://github.com/emdash-cms/emdash/commit/3d08b1a8b685526fb1c73efd689940d4a762bb22) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes `PUT /_emdash/api/admin/bylines/:id` clearing the bio, avatar, website, and linked user when those fields are omitted. Partial updates now preserve existing values; send an explicit `null` to clear a field.

- [#5371](https://github.com/emdash-cms/emdash/pull/5371) [`96ade76`](https://github.com/emdash-cms/emdash/commit/96ade76f870f5d828685122d09469735f38afb13) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes page metadata from `<EmDashHead>` (SEO panel URLs, the default social image, JSON-LD site identifiers) using the address the request was sent to on a site with `siteUrl`, `EMDASH_SITE_URL`, or `SITE_URL` set. The order is otherwise unchanged: a `siteUrl` passed to `createPublicPageContext()` and the **Site URL** in **Settings > General** still come first, and a site with no configured origin still falls back to the request's address.
  
  No other URL changes. Auth, OAuth and MCP discovery, passkeys, and the cross-origin checks on form and API requests still use `siteUrl` or its environment variables, otherwise the request's address; the **Site URL** does not change them. Emails, `ctx.site.url`, sitemaps, and `robots.txt` keep their existing order.

- [#5024](https://github.com/emdash-cms/emdash/pull/5024) [`21f2667`](https://github.com/emdash-cms/emdash/commit/21f2667a8d4d4d3189076b5f8668b4a9638955b7) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes media usage indexing on large D1 sites reading far more rows than it needs, which could overload the database and fail other requests. Picking up, finishing, retrying and publishing indexing work now reads rows in proportion to the batch instead of the whole queue or many times the batch. Failure logs now include the underlying cause and PostgreSQL's error code and detail, and keep the original error when scheduling its retry also fails. On PostgreSQL, a failed media usage update now reports its own error instead of a follow-up cleanup error.

- [#5355](https://github.com/emdash-cms/emdash/pull/5355) [`e13808d`](https://github.com/emdash-cms/emdash/commit/e13808d1fa7b5fa9d22de08376524e8b13ebf139) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes excessive memory use for streamed media uploads on Node with local storage by writing incoming bytes to disk without buffering the whole file. Failed uploads leave existing files unchanged. Multipart upload and image replacement routes still buffer file data before passing it to storage.

- [#5148](https://github.com/emdash-cms/emdash/pull/5148) [`42e2ba6`](https://github.com/emdash-cms/emdash/commit/42e2ba657be1c5b726de0c27c02cca38b43495d5) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes users staying unverified after they prove they own their email address. Signing in with an emailed magic link or recovery link now marks the address verified. So does signing in through, or linking, a GitHub, Google, or Microsoft account whose provider has verified the same address. Links from `createMagicLinkUrl()`, such as sign-in handover links, are not emailed, so using one does not verify the address.
  
  The owner created through passkey setup now starts with a verified address, so comment notifications reach them.
  
  Includes database migration `101_verify_setup_owner_email`, which runs with your site's other migrations. It changes no schema. It marks the owner of an existing site verified: the first user created on the site, if they are still an admin, have a passkey, and have no linked provider account. It changes at most one row and is safe to rerun. Rolling it back does not unverify the owner.
  
  Other existing users, including owners who don't match those conditions, stay unverified after upgrading until they next sign in with a magic link, a recovery link, or a provider account. Signing in with a passkey does not verify an address.
  
  Custom `AuthAdapter` implementations can add the optional `markEmailVerified(id, email)` method, which marks the address verified only if it still matches. Without it, EmDash falls back to `updateUser()`.
- Updated dependencies [[`c1ddce4`](https://github.com/emdash-cms/emdash/commit/c1ddce466e18b586322ca79c3c65267463e7b9e4), [`b23c4a7`](https://github.com/emdash-cms/emdash/commit/b23c4a7b4bbb38b07a7d17f84765ab5983709ead), [`73b6380`](https://github.com/emdash-cms/emdash/commit/73b63806ee69e1411e011f1ebce4e6c513b3ca52), [`6f58810`](https://github.com/emdash-cms/emdash/commit/6f58810a4f917cab19c2a3576ee5861554fc671a), [`3e8bfb4`](https://github.com/emdash-cms/emdash/commit/3e8bfb4063d581345062571e02839eea11d20710), [`ee10b61`](https://github.com/emdash-cms/emdash/commit/ee10b6109883a92629111574f888d2e6dc27df7a), [`a194568`](https://github.com/emdash-cms/emdash/commit/a194568ae13aeea8da8fda8e6872faef7d7208bc), [`b150130`](https://github.com/emdash-cms/emdash/commit/b15013031bd781c8c80302fc144d45c969f3bcfd), [`42e2ba6`](https://github.com/emdash-cms/emdash/commit/42e2ba657be1c5b726de0c27c02cca38b43495d5)]:
  - @emdash-cms/auth@1.8.0
  - @emdash-cms/internal-utils@0.1.0
  - @emdash-cms/admin@1.8.0
  - @emdash-cms/blocks@1.8.0
  - @emdash-cms/gutenberg-to-portable-text@1.8.0

## 1.7.1

### Patch Changes

- [#5259](https://github.com/emdash-cms/emdash/pull/5259) [`af54d28`](https://github.com/emdash-cms/emdash/commit/af54d284f17bd3cda20606475c59d188d3ddc9df) Thanks [@khoinguyenpham04](https://github.com/khoinguyenpham04)! - Fixes admin text resizing when Noto Sans finishes loading. The system-font fallback the admin shows first is now sized from the upright Latin face of Noto Sans rather than an italic Cyrillic one, so it closely matches the web font and text barely reflows when the font arrives.

- [#2449](https://github.com/emdash-cms/emdash/pull/2449) [`2c98aa9`](https://github.com/emdash-cms/emdash/commit/2c98aa99d6d146cac6c387eed43060dadba32024) Thanks [@afonsojramos](https://github.com/afonsojramos)! - Fixes Cloudflare image renditions ignoring Astro's `fit` and single-keyword `position` options. Images requested with `fit="cover"` now crop to fill their box, and `cover`, `contain`, and `inside` never enlarge small sources. `fill` uses Cloudflare's `squeeze` mode, which can enlarge small sources.
  
  Cached renditions that revalidate by ETag refresh after upgrading, and renditions with different crop positions no longer share an ETag. Image requests with a `fit` value that is not valid in an HTTP header no longer fail with a 500 error, and on Cloudflare the same holds for `position`.

- [#5300](https://github.com/emdash-cms/emdash/pull/5300) [`8e7e77f`](https://github.com/emdash-cms/emdash/commit/8e7e77f0964b61a0a1b9776751af56b59ad4a7ef) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes the EmDash CLI sharing one stored login between every local dev server in the same project. Credentials saved by `emdash login` for a `localhost`, `127.0.0.1`, or `[::1]` URL now apply only to that exact scheme, host, and port, so dev servers on different ports keep separate logins.
  
  Existing local logins keep working: the first command you run against a local URL after upgrading moves the stored login to that URL. To use another local URL from the same project, run `emdash login --url <url>` for it.

- [#5300](https://github.com/emdash-cms/emdash/pull/5300) [`8e7e77f`](https://github.com/emdash-cms/emdash/commit/8e7e77f0964b61a0a1b9776751af56b59ad4a7ef) Thanks [@ascorbic](https://github.com/ascorbic)! - Updates the EmDash CLI and `EmDashClient` from `emdash/client` to follow HTTP redirects only when they stay on the same origin. A redirect to a different scheme, host, or port, or a 307 or 308 redirect for a request with a body, is no longer followed with your stored token, refresh token, or `--header` values; the command reports the redirect status instead, and `emdash login` names the origin the site redirects to.
  
  If your site URL redirects elsewhere, for example from `http://` to `https://` or from `example.com` to `www.example.com`, pass the final URL with `--url` or `EMDASH_URL`, then run `emdash login` again for that URL.

- [#5300](https://github.com/emdash-cms/emdash/pull/5300) [`8e7e77f`](https://github.com/emdash-cms/emdash/commit/8e7e77f0964b61a0a1b9776751af56b59ad4a7ef) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes EmDash CLI commands printing raw control characters from site responses in interactive terminal output. Line breaks, escape sequences, and other control characters in keys, values, and cursors now appear as visible escapes such as `\n` and `\x1b`, as do the site name, user details, and verification URL and code shown by `emdash login` and `emdash whoami`. Output with `--json`, or when stdout is not a terminal, is unchanged.

- [#5298](https://github.com/emdash-cms/emdash/pull/5298) [`42f4f7f`](https://github.com/emdash-cms/emdash/commit/42f4f7fe12eab98aeb9ef651cd0141a1c6295508) Thanks [@ascorbic](https://github.com/ascorbic)! - Updates client IP resolution on Cloudflare so EmDash no longer reads `X-Forwarded-For` implicitly when `CF-Connecting-IP` is absent. The IP used by auth rate limits, comment rate limits, comment reactions and plugin request metadata now comes from `CF-Connecting-IP` or from a header you list in `trustedProxyHeaders`.
  
  Requests from Cloudflare's edge always carry `CF-Connecting-IP`, so most sites see no change. If your Worker receives requests without it, for example through another proxy you control, add that proxy's header to `trustedProxyHeaders`, such as `trustedProxyHeaders: ["x-forwarded-for"]`.

- [#5220](https://github.com/emdash-cms/emdash/pull/5220) [`f911ced`](https://github.com/emdash-cms/emdash/commit/f911ced36690c3e1911cc6fa5810e3488b743876) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes long-running CLI commands failing when a stored login token expires. The CLI refreshes the token during the command and reuses it for later requests. If an import execution step still fails, the error includes the `emdash site import resume` command to continue it.

- [#5292](https://github.com/emdash-cms/emdash/pull/5292) [`710c872`](https://github.com/emdash-cms/emdash/commit/710c872425253aebc69302c119ddf2eeaca86ec4) Thanks [@angristan](https://github.com/angristan)! - Decodes HTML entities (such as `&amp;` and `&#039;`) in WordPress site titles and taglines during WordPress plugin imports instead of storing them literally.

- [#5298](https://github.com/emdash-cms/emdash/pull/5298) [`42f4f7f`](https://github.com/emdash-cms/emdash/commit/42f4f7fe12eab98aeb9ef651cd0141a1c6295508) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes content saves by users who can edit only their own drafts, such as Contributors, so a save sent with an empty `_rev` fails with `409 CONFLICT` when the entry is published before the write, instead of changing the published entry's slug.

- [#5298](https://github.com/emdash-cms/emdash/pull/5298) [`42f4f7f`](https://github.com/emdash-cms/emdash/commit/42f4f7fe12eab98aeb9ef651cd0141a1c6295508) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes `POST /_emdash/api/content/{collection}/{id}/terms/{taxonomy}` for users who can edit only their own drafts, such as Contributors, so the request fails with `409 CONFLICT` when the entry is published while the request is in progress, instead of changing the published entry's terms.

- [#5285](https://github.com/emdash-cms/emdash/pull/5285) [`4e9e68f`](https://github.com/emdash-cms/emdash/commit/4e9e68f2411ade18c39eea6da93bfa777e1da1ab) Thanks [@angristan](https://github.com/angristan)! - Reduces server bundle size for sites that do not use the inline Portable Text editor or co-editing by keeping TipTap and ProseMirror out of the server build (for example, the Cloudflare blog template shrinks by about 240 KiB gzipped).

- [#5294](https://github.com/emdash-cms/emdash/pull/5294) [`2565bf2`](https://github.com/emdash-cms/emdash/commit/2565bf25ddc9250804e7857a8194b838d4ef8577) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes redundant layout-data reads on Cloudflare sites using both the object cache and Astro's route cache. Layout prefetch now reads fresh data in the page render's cache scope instead of reading the object cache and forcing the render to load the same data again.

- [#5242](https://github.com/emdash-cms/emdash/pull/5242) [`3d4d36b`](https://github.com/emdash-cms/emdash/commit/3d4d36b246bc3c31472cf3b4a0ec9a9beaeb270f) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes dashboard Recent Activity showing an entry's slug instead of its title when the collection's `titleField` is set to a field other than `title`.

- [#5291](https://github.com/emdash-cms/emdash/pull/5291) [`f525c36`](https://github.com/emdash-cms/emdash/commit/f525c364de180801b491176763e71a7932e1ee10) Thanks [@angristan](https://github.com/angristan)! - Fixes `getComments()` silently stopping at 100 approved comments on posts with larger threads by walking cursor pages up to the 500-comment cap.

- [#5018](https://github.com/emdash-cms/emdash/pull/5018) [`b63139e`](https://github.com/emdash-cms/emdash/commit/b63139ea44e7b01cdea7d5575c9f9a27516313c5) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Reduces SQLite and D1 rows read when listing plugin settings and other options by prefix, avoiding full-table scans while preserving existing prefix matching.
  
  Adds an index through a database migration. Sites using `check` migration mode must apply pending migrations before the upgraded application can initialize. Sites using `manual` mode can continue without the migration, but must apply it to benefit from the index.

- [#5299](https://github.com/emdash-cms/emdash/pull/5299) [`1266faa`](https://github.com/emdash-cms/emdash/commit/1266faaf907495538522cd9ef6a71eb0e975bbc0) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes site settings and redirect rules on requests that use a per-session database, such as playground sessions and Durable Object preview sessions created with `createPreviewMiddleware()`. Each session now reads its own `getSiteSettings()` values and redirect rules. Previously, sessions that shared a Worker isolate could receive the title, tagline and other settings, or the redirects, of a different session.

- [#5287](https://github.com/emdash-cms/emdash/pull/5287) [`5c63ba5`](https://github.com/emdash-cms/emdash/commit/5c63ba525fdb7d521e16b62925b9ad02d887a8c8) Thanks [@angristan](https://github.com/angristan)! - Defers loading `sanitize-html` in `Embed` and `HtmlBlock` until raw HTML sanitization is needed. Pages rendering Portable Text without inline HTML or provider embed HTML no longer load the HTML sanitizer on cold start.

- [#5275](https://github.com/emdash-cms/emdash/pull/5275) [`ef54a44`](https://github.com/emdash-cms/emdash/commit/ef54a4423547771594a1148274e583af04557612) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Reduces database work when loading dashboard content counts on large sites. On SQLite and D1, counts can use existing indexes without reading every full content row. Counts remain current on each load.

- [#5257](https://github.com/emdash-cms/emdash/pull/5257) [`cf135e0`](https://github.com/emdash-cms/emdash/commit/cf135e0c5a2ca6fb96d7f2f50c3ac13ca448c4c9) Thanks [@khoinguyenpham04](https://github.com/khoinguyenpham04)! - Adds each collection's `description` to the admin manifest, so the admin can size the Content Types list's loading rows before the full schema arrives. The field is present only when a collection has a description.

- [#5297](https://github.com/emdash-cms/emdash/pull/5297) [`915b2c6`](https://github.com/emdash-cms/emdash/commit/915b2c613fdf2cfda6a93f224288c8ebe4fc2dd8) Thanks [@ascorbic](https://github.com/ascorbic)! - Limits marketplace plugin bundle downloads to 512 KB. Installing or updating a plugin from the marketplace now stops downloading a larger bundle and fails with `INVALID_BUNDLE`, instead of reading the whole response into memory before checking it. Bundles that unpack to more than 256 KB were already refused, so valid plugins are not affected.

- [#5297](https://github.com/emdash-cms/emdash/pull/5297) [`915b2c6`](https://github.com/emdash-cms/emdash/commit/915b2c613fdf2cfda6a93f224288c8ebe4fc2dd8) Thanks [@ascorbic](https://github.com/ascorbic)! - Applies `maxUploadSize` to the whole request body of media uploads (`POST /_emdash/api/media`) and media replacements (`PUT /_emdash/api/media/{id}/replace`), including requests sent without a `Content-Length` header. The server now stops reading a multipart body once it exceeds `maxUploadSize` plus a 64 KB allowance for form fields and multipart framing, and responds with `413 PAYLOAD_TOO_LARGE`. Previously such a body was read in full before the file size was checked, and extra form fields were not counted. Clients that send larger bodies need a higher `maxUploadSize` in the EmDash integration options.

- [#5312](https://github.com/emdash-cms/emdash/pull/5312) [`287ba33`](https://github.com/emdash-cms/emdash/commit/287ba33b99a893ba90999b959526898d982e8f9e) Thanks [@angristan](https://github.com/angristan)! - Returns mutable `no-store` `302` responses from `/_emdash/oauth/authorize` instead of `Response.redirect()`, so custom Astro middleware can add response headers without throwing `Can't modify immutable headers`.

- [#5300](https://github.com/emdash-cms/emdash/pull/5300) [`8e7e77f`](https://github.com/emdash-cms/emdash/commit/8e7e77f0964b61a0a1b9776751af56b59ad4a7ef) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes rich text read through the CLI, MCP content tools, `EmDashClient`, or `portableTextToMarkdown` from `emdash/client` ending a preserved block's `<!--ec:block ... -->` comment early when the block's data contains `-->`. Markdown output now writes `<` and `>` in preserved block data as the JSON escapes `\u003c` and `\u003e`, which read back to the same block. Markdown written by earlier versions still reads back unchanged.

- [#5302](https://github.com/emdash-cms/emdash/pull/5302) [`c813da6`](https://github.com/emdash-cms/emdash/commit/c813da653f8386ee851f305aa54b531184dfeba8) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes reference field limits on PostgreSQL so that two entries saved at the same moment can no longer both take the last slot on a relation limited by `maxParentsPerChild` or `maxChildrenPerParent`. The save that comes second is refused in the same way as a save made after the slot was taken. SQLite, libSQL and D1 already held the limit and are unaffected.

- [#5286](https://github.com/emdash-cms/emdash/pull/5286) [`227ff67`](https://github.com/emdash-cms/emdash/commit/227ff673116ff3a57598db2b0ad3accec5ef1cfd) Thanks [@angristan](https://github.com/angristan)! - Omits client-only `react-day-picker/locale/*` calendar locales from SSR server bundles, and prunes excluded `react-day-picker/locale/*` chunks from client builds when `admin.locales` is configured.

- [#4917](https://github.com/emdash-cms/emdash/pull/4917) [`138d3b6`](https://github.com/emdash-cms/emdash/commit/138d3b67c5088c38236830c66ab9cef6b272013f) Thanks [@swissky](https://github.com/swissky)! - Speeds up content saves, including admin autosave, on collections with revisions. Also fixes a save with a stale `_rev` that could store its draft over a schedule or unschedule landing at the same moment; it now returns `CONFLICT`.

- [#5297](https://github.com/emdash-cms/emdash/pull/5297) [`915b2c6`](https://github.com/emdash-cms/emdash/commit/915b2c613fdf2cfda6a93f224288c8ebe4fc2dd8) Thanks [@ascorbic](https://github.com/ascorbic)! - Limits the size of remote images the Node.js image endpoint fetches for transformation to the site's `maxUploadSize` (50 MB by default). The endpoint now stops downloading a source image once it exceeds the limit and responds with `404`, instead of reading the whole response into memory. Sites that transform larger remote images can raise `maxUploadSize` in the EmDash integration options.

- [#5298](https://github.com/emdash-cms/emdash/pull/5298) [`42f4f7f`](https://github.com/emdash-cms/emdash/commit/42f4f7fe12eab98aeb9ef651cd0141a1c6295508) Thanks [@ascorbic](https://github.com/ascorbic)! - Updates co-editing presence so a user with no display name appears to others in the room as "Unnamed user", in each viewer's admin language, instead of by their email address. Give users a display name to have them shown by name.

- [#5302](https://github.com/emdash-cms/emdash/pull/5302) [`c813da6`](https://github.com/emdash-cms/emdash/commit/c813da653f8386ee851f305aa54b531184dfeba8) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes co-editing on Node.js so a room socket that stops reading is disconnected once 8 MB of output is waiting to be sent to it, instead of the server holding an ever-growing queue in memory. The editor reconnects and resyncs as it does after any dropped connection.

- [#5264](https://github.com/emdash-cms/emdash/pull/5264) [`ae492da`](https://github.com/emdash-cms/emdash/commit/ae492daef7fb2a3b55ac80af49ca194a9b2dcdc3) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes content updates publishing draft edits when a collection schema read fails. The save now returns an error without changing content or revisions, rather than bypassing draft staging and field normalization.

- [#5271](https://github.com/emdash-cms/emdash/pull/5271) [`63b57fb`](https://github.com/emdash-cms/emdash/commit/63b57fbdfe63207ac478c0b674fa750b33377c16) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes local `$media.file` imports in the setup wizard and dev-bypass on Cloudflare Workers, including `astro dev`. Astro embeds referenced files from the seed directory so setup does not need runtime filesystem access. Embedded media increases the server bundle size and can exceed Cloudflare Workers script-size limits; use public URLs for large media collections.

- [#5302](https://github.com/emdash-cms/emdash/pull/5302) [`c813da6`](https://github.com/emdash-cms/emdash/commit/c813da653f8386ee851f305aa54b531184dfeba8) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes the Node.js cron scheduler so that scheduling or cancelling several plugin cron tasks at once, or while a scheduled run is in progress, leaves a single wake-up. Previously, overlapping changes could leave extra timers that kept running cron and maintenance work more often than intended until the server restarted.

- [#5300](https://github.com/emdash-cms/emdash/pull/5300) [`8e7e77f`](https://github.com/emdash-cms/emdash/commit/8e7e77f0964b61a0a1b9776751af56b59ad4a7ef) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes `emdash site export` accepting an export whose file index lists the same record chunk content under more than one path. Such an index never comes from a valid export. The command now stops with `TRANSFER_MANIFEST_INVALID` before downloading any files. A media file whose bytes match a record chunk is still downloaded once and written under both paths.

- [#5217](https://github.com/emdash-cms/emdash/pull/5217) [`ad0e396`](https://github.com/emdash-cms/emdash/commit/ad0e39674144a7291652fc0d9da6780894a1e5cb) Thanks [@SantiagoSM2000](https://github.com/SantiagoSM2000)! - Fixes duplicate entries in revision history when publishing an unmodified draft. **Publish now** in the admin no longer saves first when there are no unsaved edits, and a content update (`PUT /_emdash/api/content/:collection/:id`) whose fields, slug, and reference selections match the current draft no longer creates a revision or stages a draft on a published entry. A manual save that matches an existing autosave now keeps that autosave revision instead of adding a copy.

- [#5216](https://github.com/emdash-cms/emdash/pull/5216) [`939ae35`](https://github.com/emdash-cms/emdash/commit/939ae35c6362f30153b6de6425ecbba8a7b3bc58) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes media-usage maintenance getting stuck after an interrupted bulk repair, such as one that exceeded Cloudflare D1's per-invocation request limit. Maintenance can resume incremental reindexing 15 minutes after the last bulk repair attempt, allowing collection readiness and media usage counts to recover. Starting another bulk repair restarts that wait and can restart the maintenance scan from the first entry. A manual repair still running after 15 minutes can also be superseded by maintenance, including unbounded repairs on Node.js.

- [#5279](https://github.com/emdash-cms/emdash/pull/5279) [`cb32b27`](https://github.com/emdash-cms/emdash/commit/cb32b27b40fcf2c93b4a8448bb435744d2bd6b70) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes `emdash export-seed` leaving images in rich text, galleries, and content blocks pointing at the source database. Nested media now exports as `$media` references so seeding the export imports those images into the destination site.

- [#5204](https://github.com/emdash-cms/emdash/pull/5204) [`1f34ae9`](https://github.com/emdash-cms/emdash/commit/1f34ae9dc2c877a1dea6633f3ee7dc756daa0292) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Fixes JPEG image requests using Astro's `f=jpg` parameter falling back to the full-size original on Cloudflare. Both `jpg` and `jpeg` now select JPEG output for image transformations.

- [#5300](https://github.com/emdash-cms/emdash/pull/5300) [`8e7e77f`](https://github.com/emdash-cms/emdash/commit/8e7e77f0964b61a0a1b9776751af56b59ad4a7ef) Thanks [@ascorbic](https://github.com/ascorbic)! - Fixes how `emdash import wordpress --execute` applies custom field mappings. A custom field mapped to `status`, or to a nested field under `status`, no longer replaces the `draft` status of a post that is password-protected in WordPress. Custom field names that contain a `__proto__`, `constructor`, or `prototype` segment, such as `section.__proto__.title`, are now skipped.

- [#5297](https://github.com/emdash-cms/emdash/pull/5297) [`915b2c6`](https://github.com/emdash-cms/emdash/commit/915b2c613fdf2cfda6a93f224288c8ebe4fc2dd8) Thanks [@ascorbic](https://github.com/ascorbic)! - Limits the size of each attachment the WordPress importer downloads to the site's `maxUploadSize` (50 MB by default). An attachment over the limit is now reported as failed with "File exceeds the upload size limit", and the importer stops downloading it, instead of reading the whole file into memory. To import larger attachments, raise `maxUploadSize` in the EmDash integration options before running the import.

- [#5289](https://github.com/emdash-cms/emdash/pull/5289) [`e197b06`](https://github.com/emdash-cms/emdash/commit/e197b06d3a7f1d694e296f6f481452fae893e33a) Thanks [@emdash-autofix](https://github.com/apps/emdash-autofix)! - Removes a redundant redirect and settings freshness check on cacheable page requests to cold Workers, reducing database round trips before the response is returned.
- Updated dependencies [[`879b55b`](https://github.com/emdash-cms/emdash/commit/879b55b91ff8a2b5da43832599f22ee754c18791), [`1a8aa4d`](https://github.com/emdash-cms/emdash/commit/1a8aa4dd1d52294a0b26656ff38e7f3ae911f88a), [`32ad3f1`](https://github.com/emdash-cms/emdash/commit/32ad3f1b3693925089c74cf7b8865fffe4c6f505), [`cf135e0`](https://github.com/emdash-cms/emdash/commit/cf135e0c5a2ca6fb96d7f2f50c3ac13ca448c4c9), [`2ff5532`](https://github.com/emdash-cms/emdash/commit/2ff553296e70161450f9c61601a6102b3fc91e5a), [`043c7c4`](https://github.com/emdash-cms/emdash/commit/043c7c4c3d8302e735af783d09995c2c847db8c3), [`8f8b573`](https://github.com/emdash-cms/emdash/commit/8f8b5736df32f3794824223a2e3f5f6689209d40), [`5f8addc`](https://github.com/emdash-cms/emdash/commit/5f8addc14bb60f786dda729fa4cda5233720825d), [`b31f559`](https://github.com/emdash-cms/emdash/commit/b31f55933a344c5d30617b42c06027a2ef8e8951), [`377df25`](https://github.com/emdash-cms/emdash/commit/377df257ac6e1ae376441b95eed9a817a12e8eb3), [`3586a70`](https://github.com/emdash-cms/emdash/commit/3586a70444452811e6a7c4783e591c1b94078f4e), [`a9a25a6`](https://github.com/emdash-cms/emdash/commit/a9a25a6a6db257f2d4382b410fac6c6f5e9dd665), [`f6bdc6d`](https://github.com/emdash-cms/emdash/commit/f6bdc6d0bf4f34a4ab0f31be6267b30cfc0914dd), [`227ff67`](https://github.com/emdash-cms/emdash/commit/227ff673116ff3a57598db2b0ad3accec5ef1cfd), [`42f4f7f`](https://github.com/emdash-cms/emdash/commit/42f4f7fe12eab98aeb9ef651cd0141a1c6295508), [`42f4f7f`](https://github.com/emdash-cms/emdash/commit/42f4f7fe12eab98aeb9ef651cd0141a1c6295508), [`ad0e396`](https://github.com/emdash-cms/emdash/commit/ad0e39674144a7291652fc0d9da6780894a1e5cb), [`85c6803`](https://github.com/emdash-cms/emdash/commit/85c68031d371fbea8a5404af4a39924f5fa6e81e), [`01b7bc8`](https://github.com/emdash-cms/emdash/commit/01b7bc8187ccfc6744fdef4b857010acd2e4cd45), [`673039f`](https://github.com/emdash-cms/emdash/commit/673039f121def3949ec66b0a2ae41a075ae1c395), [`dc2600a`](https://github.com/emdash-cms/emdash/commit/dc2600a5e178e56fb433dd7ac4d8973c4d71f90a), [`9eea223`](https://github.com/emdash-cms/emdash/commit/9eea2233d3295ebdf7d5127e2a11fa0a80d69fde)]:
  - @emdash-cms/admin@1.7.1
  - @emdash-cms/auth@1.7.1
  - @emdash-cms/registry-verification@0.4.1
  - @emdash-cms/blocks@1.7.1
  - @emdash-cms/gutenberg-to-portable-text@1.7.1

# @dos41gw/astro-bun-adapter

An Astro adapter that runs your SSR site on Bun using `Bun.serve`.

This integration branch combines upstream PRs [#20 through #29](https://github.com/wyattjoh/astro-bun-adapter/pulls?q=is%3Apr+author%3Ados41gw) on top of 2.1.2. It uses a separate package name so the published adapter can coexist in other workspaces.

## Installation

This branch exports TypeScript sources directly. Run Astro with Bun, for example `bunx --bun astro build`. Pin a commit in place of the branch name for reproducible installs.

```bash
bun add @dos41gw/astro-bun-adapter@github:dos41gw/astro-bun-adapter#integration/pr-20-29 astro@^7.1.3
```

This release targets Astro `^7.1.3`. Use Bun `>=1.0.0` to run the built server. The build integration requires Node.js `>=22.12.0` and your chosen Astro version may require a newer Node.js release.

CI tests Astro 7.1.3 and the latest compatible Astro 7 release on Bun 1.3.13 and the latest stable Bun. These test versions do not change the package requirements. Older Bun versions without `server.requestIP()` can render pages, but cannot provide `Astro.clientAddress`.

> **Note:** The `@dos41gw/astro-bun-adapter/server.js` subpath is exported only so Astro can resolve it as the adapter's `serverEntrypoint`. It is not a public API -- importing it directly starts `Bun.serve` as a side effect and should be avoided.

## Usage

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import bun from "@dos41gw/astro-bun-adapter";

export default defineConfig({
  output: "server",
  adapter: bun(),
});
```

Build the site and start the generated server with Bun. Deploy the client and server output together, including the hidden `server/.astro-bun-adapter` directory.

```bash
bunx --bun astro build
bun run ./dist/server/entry.mjs
```

On `SIGTERM` or `SIGINT`, the server stops accepting connections, waits for active requests to finish, then flushes the ISR cache if enabled. A failed shutdown or a timeout after 30 seconds exits with status 1.

## Features

- **All output modes** — `static`, `server`, and `hybrid` are all supported.
- **Optimized static serving** — Pre-rendered pages and static assets are served directly from a build-time manifest with ETag/304 support. Vite-hashed assets (`/_astro/*`) get immutable 1-year cache headers; other static assets default to 24-hour must-revalidate (configurable via [`staticCacheControl`](#static-cache-control)). Pre-rendered HTML pages are accessible via clean URLs (e.g. `/about` serves `/about/index.html`). Static responses include an `x-astro-cache: STATIC` header.
- **Server islands** — Island requests bypass ISR. The adapter respects `base` and, on Astro 7.5 and later, [`serverIslands.routePrefix`](https://docs.astro.build/en/reference/configuration-reference/#serverislandsrouteprefix). Earlier versions keep the default `/_server-islands/` prefix.
- **Route-level headers** — When Astro's `staticHeaders` adapter feature is enabled, per-route headers (e.g. `Content-Security-Policy`) are included in static responses.
- **ISR (Incremental Static Regeneration)** — Optional two-tier cache for SSR responses. See [ISR](#isr-incremental-static-regeneration) below.

## Server limits

Use `server` to configure the standalone [Bun server](https://bun.com/docs/runtime/http/server#idletimeout). Omit either option to keep your Bun version's default. These settings do not affect `astro dev`.

```js
adapter: bun({
  server: {
    idleTimeout: 60, // seconds without sending or receiving data
    maxRequestBodySize: 8 * 1024 * 1024, // bytes
  },
}),
```

`idleTimeout` accepts integers from 0 to 255. Use 0 to disable the idle timeout. `maxRequestBodySize` accepts non-negative whole numbers of bytes.

## Static Cache Control

By default, non-hashed static assets are served with `Cache-Control: public, max-age=86400, must-revalidate`. You can override this with the `staticCacheControl` option:

```js
adapter: bun({
  staticCacheControl: "public, max-age=3600, must-revalidate",
}),
```

Hashed assets under `/_astro/` always use `public, max-age=31536000, immutable` regardless of this setting. Route-level headers from `staticHeaders` still take precedence over `staticCacheControl`.

## ISR (Incremental Static Regeneration)

Only enable shared caching for public content. Responses with `Vary` (including `*`), `Set-Cookie`, or a `private`, `no-store`, or `no-cache` directive are excluded, including at the image endpoint. ISR uses a single key per page and does not store separate header variants. Avoid marking personalized pages as public even if some responses set cookies.

Enable ISR to cache SSR responses using an in-memory LRU backed by persistent disk storage. Cached responses are served according to `Cache-Control` semantics (`s-maxage` and `stale-while-revalidate`).

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import bun from "@dos41gw/astro-bun-adapter";

export default defineConfig({
  output: "server",
  adapter: bun({ isr: true }),
});
```

ISR checks cache eligibility before cloning the response. Event streams (`text/event-stream`) bypass buffering even with a positive `s-maxage`. If a response exceeds `maxByteSize`, ISR stops buffering its copy and the original response continues to the client.

To customize ISR options:

```js
adapter: bun({
  isr: {
    maxByteSize: 100 * 1024 * 1024, // In-memory budget (default: 50 MB)
    cacheDir: "/tmp/my-cache",       // Disk cache directory (default: dist/server/.astro-bun-adapter/isr-cache)
    preFillMemoryCache: false,       // Load disk cache into memory on startup (default: false)
  },
}),
```

- Responses must include `Cache-Control: s-maxage=N` to be cached. Stale entries within the `stale-while-revalidate` window are served immediately while revalidating in the background.
- Page requests with a non-empty query string bypass ISR. For example, `/products?page=2` renders independently of `/products` and `/products?page=1`. The image endpoint retains its normalized query keys.
- Concurrent requests for the same cache key share one SSR render.
- Image endpoint responses are automatically ISR-cacheable (the adapter adds `s-maxage` to Astro's image `Cache-Control`).
- The cache survives restarts: evicted entries stay on disk and reload on demand. Each build gets its own cache namespace, and old caches are cleaned up automatically.
- ISR responses include an `x-astro-cache` header: `HIT`, `STALE`, `MISS`, or `BYPASS`.
- `Astro.clientAddress` is available on cache misses and during background revalidation when Bun supplies a peer address. Cache hits reuse the response across clients. Keep client-specific content out of shared cache entries.

If a background render fails, ISR keeps serving the previous entry within its stale window. A later request can retry the refresh. Enable the ISR debug namespace to inspect refresh errors.

### On-Demand Cache Expiration (Experimental)

> **Note:** This API is unstable and experimental. The function names and behavior may change in a future release without following semver.

You can expire individual ISR cache entries on demand using `unstable_expirePath`. The entry is deleted from the cache and will be lazily re-rendered on the next request.

```ts
import { unstable_expirePath, unstable_expireAll } from "@dos41gw/astro-bun-adapter/cache";

// Expire a single path:
await unstable_expirePath("/blog/my-post");

// Expire all cached paths:
await unstable_expireAll();
```

Expiration also covers renders and background refreshes already in progress. Existing requests can finish with the earlier response. Subsequent requests can render immediately, and the old render cannot overwrite the new entry. `unstable_expireAll()` preserves image entries and pending image renders.

Both functions are no-ops when ISR is not enabled, so they're safe to call unconditionally.

## Environment Variables

- `PORT` — Override the server port (default: from Astro config or `4321`)
- `HOST` — Override the server hostname
- `DEBUG` — Enable debug logging via the [`debug`](https://www.npmjs.com/package/debug) package. Use `DEBUG=@dos41gw/astro-bun-adapter:*` for all adapter logs, or target specific subsystems:
  - `@dos41gw/astro-bun-adapter:isr` — ISR cache hits, misses, revalidations, and bypasses
  - `@dos41gw/astro-bun-adapter:cache` — LRU cache internals (evictions, disk persistence, restore)
  - `@dos41gw/astro-bun-adapter:expire` — On-demand cache expiration via `unstable_expirePath` / `unstable_expireAll`

## Acknowledgements

Inspired by [astro-bun-adapter](https://github.com/ido-pluto/astro-bun-adapter) by [@ido-pluto](https://github.com/ido-pluto).

## License

MIT

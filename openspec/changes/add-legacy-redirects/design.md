# Design: Add Legacy Redirects

## Approach

Firebase Hosting supports a `redirects` array in `firebase.json` that maps URL paths to destination URLs with 301 (permanent) status codes. This is the simplest and most efficient approach — redirects are handled at the edge before any page is served, with zero application-level overhead.

## Configuration

Add a `redirects` array to the `hosting` block in `firebase.json`:

```json
"redirects": [
  {
    "source": "/about/**",
    "destination": "/#about",
    "type": 301
  },
  {
    "source": "/archives/**",
    "destination": "/posts/",
    "type": 301
  },
  {
    "source": "/categories/**",
    "destination": "/posts/",
    "type": 301
  },
  {
    "source": "/posts/somerled-creative-sets-sail/**",
    "destination": "/posts/",
    "type": 301
  }
]
```

## Why `redirects` instead of `rewrites`

- **Redirects** send a 301 response to the browser, which is what we want for legacy URLs — the browser and search engines update their records.
- **Rewrites** serve content from a different path behind the scenes, which is not appropriate for retired URLs.
- Firebase Hosting evaluates `redirects` before `rewrites`, so existing pages are unaffected.

## Why glob patterns with `/**`

The `/**` suffix ensures that any sub-path under the legacy URLs also redirects. For example `/categories/devlog/` and `/categories/` both redirect to `/posts/`. This covers all category sub-pages in one rule.

For `/about/**`, the trailing `/**` ensures that even if someone adds a trailing slash variation, it still redirects to `/#about`.

## Order matters

Firebase Hosting evaluates redirect rules in order. More specific rules should come before general ones. The order above is correct:
1. `/about/**` — specific path
2. `/archives/**` — specific path
3. `/categories/**` — catches all category sub-paths
4. `/posts/somerled-creative-sets-sail/**` — specific post path

None of these overlap, so the order is safe.

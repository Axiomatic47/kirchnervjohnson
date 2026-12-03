# kirchnervjohnson.com: security record

The findings of the security reviews of this repository, and what became of each. One row per finding; a fix names its
commit in the Status column and the row stays. A new review adds a dated section at the end.

- **Reviewed:** 2 Dec 2026, at commit `46fea87` (branch `device/macbook`), by the admin seat 653041e3 on the owner's
  word.
- **Scope:** `netlify.toml` (build, headers, policy), `public/_redirects`, the pages' raw-HTML writes (`app/`),
  `app/_components/Markdown.tsx`, the vendored review window (`public/casereview/vendor/`: every `innerHTML` write,
  what it reads from the page's address, how it opens a PDF), the vendored pdf.js by its version, the importer
  (`scripts/import-casereview.mjs`) for what it publishes and where it writes, `package.json`, `.gitignore`, and a
  search of the tracked tree for secret-shaped text.
- **How:** a read of the source. Nothing was run in a browser, nothing was sent to the site.

The site is a static export: no function, no form, no sign-in, no cookie of its own. What a visitor's browser can be
made to run on the site's address is therefore the whole surface, and the loss is words shown under the case's own
name, not an account.

Severity: **High** is a road from content the owner did not write to an account, a payment or the owner's files;
**Medium** is a road to script on the site's address with nothing of that kind behind it, or a missing wall that makes
one fault enough; **Low** needs another fault first or bounds a smaller loss; **Info** is a decision recorded.

## What holds

| Area | What holds | Where |
|---|---|---|
| Headers | HSTS with subdomains, `nosniff`, `X-Frame-Options: SAMEORIGIN` with `frame-ancestors 'self'`, a referrer policy, camera, microphone and location refused, `base-uri 'self'`, `form-action 'self'`, `connect-src 'self'`, frames from `youtube-nocookie.com` only. | `netlify.toml:14`-`:19` |
| What is published | A registry row without a `publish` word is held (fail closed); a served PDF is copied only when its sha256 is the registry's; seat names, notes, passage texts and file paths are left out of the bundle; a development bundle is refused under CI. | `scripts/import-casereview.mjs:20`-`:33`, `:238`, `:273`-`:285` |
| The vendored window | Its files are checked against recorded digests in every build (`casereview:check`); every list row, tab, transcript line and error it writes as HTML goes through `esc` (one line does not: KJ-01). | `package.json:13`, `public/casereview/vendor/casereview.js:505`-`:537`, `:785`, `:847` |
| pdf.js | Version 4.10.38, later than the 4.2.67 fix for script run from a PDF's font; the policy has no `'unsafe-eval'`, so that road is shut a second time. | `public/lib/pdfjs/pdf.min.mjs`, `netlify.toml:19` |
| Markdown | `react-markdown` with no raw-HTML plugin: a tag in the timeline's prose is shown as text; link addresses pass its own scheme check. | `app/_components/Markdown.tsx:16` |
| Raw HTML in pages | Two writes, both the site's own constant script text. | `app/layout.tsx:21`, `app/page.tsx:41` |
| Secrets | None in the 108 tracked files; `.env*` and `.claude/` ignored. | search of the tree, `.gitignore` |
| Dependencies | Four runtime packages, a lock file in the tree. | `package.json`, `package-lock.json` |

## Findings

| Id | Severity | Finding | Status |
|---|---|---|---|
| KJ-01 | Medium | A link can put markup into the review window's status line, and it runs as the site | Fixed `adec630` (the Studio's `102cf749b`, synced); live when `main` is deployed |
| KJ-02 | Low | The policy allows inline script, so it does not stop KJ-01 | Part: `object-src 'none'` `e403d4a`; the inline-script hashes open |
| KJ-03 | Low | The address can name where the window reads its registry from (`crfixture`) | Fixed `adec630`: the fixture lane is a path of this host, never another address |
| KJ-04 | Info | A push to `main` is the production deploy | Open |

### KJ-01 (Medium): the status line

The window restores its state from the address: `?casereview=doc=<id>&right=<id>` (`casereview.js:316`,
`casereview_core.js:2543`-`:2558`). After the registry loads it opens `right` first (`:1193`). When that id is not in
the registry, `openRight` says so with the id as given (`:698`):

```
says(`${id} is not in the registry — nothing opened.`, 'bad')
```

and `says` writes its argument as HTML (`:1054`, `el.innerHTML = html`). Every other caller of `says` escapes what it
passes (`:873`, `:999`, `:1255`); this one and the "could not open" line (`:728`, the document's label and an error's
text) do not. So a link of the form `/review?casereview=doc%3Dx%26right%3D<an element with an event handler>` makes
the visitor's browser run that handler on the site's address. The home page forwards the same query to `/review`
(`app/page.tsx:26`), so the link need not name the window.

What it reaches here: the page the visitor sees. A link sent to a reporter, to counsel or to an organization can show
words the owner never wrote, under the case's own domain, or send the reader on to another address. There is no
sign-in and no cookie to take, and `connect-src 'self'` and `form-action 'self'` keep what the script reads from
leaving by a request; a navigation still leaves. The site's charter says it is not yet launched.

The same line stands in the Studio (`ourstudio_frontend/ui/js/deck/casereview.js:915`, the source this copy is
vendored from) and in the copies on kirchner.ink and lawsofexistence.com, where there is a sign-in behind it: see
OS-12 in the Studio's record and WS-08 in those sites'.

**Remedy.** In the Studio's source, since the sites vendor it: `esc(id)` at the first line, `esc(doc.label || id)` and
`esc(String(e.message || e))` at the second; a row in the window's page harness that restores a state whose `right`
holds a tag and reads the status line's `children.length` as 0. Then `npm run casereview:sync` here and the build's
digest check. Read by source; not run in a browser.

### KJ-02 (Low): inline script

`script-src 'self' 'unsafe-inline'` (`netlify.toml:19`) lets any inline handler run, so the policy is no second wall
behind KJ-01. A static Next export writes inline scripts whose text changes with a build, which is why the word is
there. **Remedy:** a build step that hashes the export's inline scripts and writes `'sha256-…'` values into the
header in place of `'unsafe-inline'` (the two constant scripts in `app/layout.tsx` and `app/page.tsx` hash once); or
keep the word and let this row stand as the decision.

### KJ-03 (Low): `crfixture`

`pickSource` takes a base address from the query (`casereview.js:153`, `:118`) and reads `docs.json` and the link
tables from it: a development road left in the published window. On this site `connect-src 'self'` holds it to the
site's own files, so a link can at most point the window at another folder of the same site. **Remedy:** the fixture
source is taken only when the host is `localhost` or `127.0.0.1`.

### KJ-04 (Info): the deploy

Netlify builds `main` on a push, and that push is production. The build runs the type check, the timeline's check and
the bundle's check before `next build` (`package.json:13`), so a broken bundle does not deploy; nothing stands between
a push and the public site beyond that. Recorded so that it is a decision: who may push `main` here is the owner's to
say (GitHub's branch protection can require it be the owner).

## Best practice, beyond the findings

| Id | Improvement |
|---|---|
| BP-1 | `npm ci` in the build command, so the deploy installs exactly what the lock file names. |
| BP-2 | `rel="noopener noreferrer"` on the Markdown component's links (`app/_components/Markdown.tsx:19`), and `target` left unset as now. |
| BP-3 | A `security.txt` under `public/.well-known/` naming where a finding about the site is sent. |
| BP-4 | The Netlify account: two-factor on, the deploy key and build hooks listed and the unused ones removed. Only the owner can read that. |

## Not reviewed in this pass (owed)

`casereview_core.js` beyond the state parser and the video address; `reviews.js` and `base.js` beyond `esc`;
`scripts/sync-casereview.mjs`, `validate-timeline.mjs` and the importer beyond its publication and copy lines; the
timeline's pages and filter; the bundle's data (`public/casereview/data/`) for what it says; pdf.js itself; the
Netlify account, its DNS and who can deploy; the site in a browser.

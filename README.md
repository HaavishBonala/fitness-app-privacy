# Olympus Training Log — public privacy pages

This repository is the public privacy-policy site for **Olympus Training Log**.
It is a dependency-free static HTML site: no build step, no bundler, no
framework, no package manager. It is published with GitHub Pages straight from
the repository root.

Store reviewers reach these files by URL. Nothing here is meant for them except
the policy itself.

## What is here

| File | What it is |
|---|---|
| `PRIVACY-POLICY.md` | **The source of truth for the policy text.** Written in Markdown, deliberately plain. |
| `privacy-static.html` | The policy, rendered to HTML. Self-contained and JavaScript-free — this is the copy to submit to a store if a reviewer will not run JavaScript. |
| `privacy.html` | The same policy, rendered in the browser from `PRIVACY-POLICY.md`. Has an inline fallback so it still renders if the fetch fails. |
| `index.html` | A one-screen cover page that links to all three. |
| `.github/workflows/ci.yml` | Link-check only. This project has no build or test harness by design, and the check runs from the served root because a `../` href escapes a Pages site. |

The two HTML copies are generated from the Markdown. When the policy text
changes, change `PRIVACY-POLICY.md` and re-render — do not hand-edit the HTML,
which is how the two copies drifted apart in the first place. See
*Regenerating the HTML* below.

---

## Publishing runbook

> This section used to be printed at the bottom of `index.html`, at the top of
> `privacy.html` and at the foot of `privacy-static.html`, where every store
> reviewer could read it. It is a deployment instruction, not policy, so it
> lives here now.

### 1. Turn on Pages

1. Repository → **Settings** → **Pages**.
2. **Source: Deploy from a branch** → branch `main`, folder `/ (root)`.
3. Save. The site publishes at:

   ```
   https://<username>.github.io/fitness-app-privacy/
   ```

   Note the repository is `fitness-app-privacy`, so the path segment is
   `fitness-app-privacy` — **not** `fitness-app`, and the folder is `/ (root)`,
   **not** `docs`. Older notes in this repository's history say otherwise; they
   are wrong.

### 2. Verify the published copy

Open, in this order, and confirm each renders the full policy:

```
https://<username>.github.io/fitness-app-privacy/privacy.html
https://<username>.github.io/fitness-app-privacy/privacy-static.html
https://<username>.github.io/fitness-app-privacy/PRIVACY-POLICY.md
```

`privacy.html` fetches the Markdown, so test it **from the published URL**. If
you test it from a local server serving this folder as the server root, a `../`
path would be normalised into a valid path and a broken fetch would look fine.
That is exactly how this page stayed broken in production: the local capture
looked healthy and the published page rendered a 404 error body as the policy.

### 3. Submit the URL to the stores

- **Google Play Console** › your app › **Policy** › **App content** ›
  **Privacy policy** → `https://<username>.github.io/fitness-app-privacy/privacy.html`
- **App Store Connect** › your app › **App Privacy** › **Privacy Policy URL** →
  the same URL.

Submit `privacy-static.html` instead if you would rather point the stores at a
page with no JavaScript at all. The text is identical.

### 4. Clear the contact blocker before you publish

`olympus-training-log@example.com` is an **RFC 2606 reserved placeholder**, not a
real inbox. It appears exactly once per file, as a named constant, each with an
adjacent `BLOCKER: replace before publishing` comment:

| File | The constant |
|---|---|
| `PRIVACY-POLICY.md` | the `**…**` in the Contact section, after the `<!-- BLOCKER: … -->` comment |
| `privacy-static.html` | `<strong id="contact-email" data-constant="CONTACT_EMAIL">` |
| `privacy.html` | `const CONTACT_EMAIL = "…"` in the `<script>`; the inline fallback interpolates it |

Replace all three with a real, monitored address and delete the comments. Play
Console requires a working contact address, and the other two must agree or the
copies drift.

---

## Regenerating the HTML

Both HTML copies are produced from `PRIVACY-POLICY.md` by a real Markdown
renderer — `python-markdown` — plus a page wrapper. That is an **authoring-time**
step, not a build step: the output is committed, and this site still has no
toolchain to install or run.

Do **not** patch `privacy-static.html` by hand. Its markup was once produced by
a line-based converter that closed every `<ul>` after its first `<li>` and closed
`</p>` tags that were never opened, so paragraphs of a policy document were
rendered outside their lists. A renderer does not make that mistake.

If you re-render, re-apply by hand what the renderer does not own:

- the `CONTACT_EMAIL` constant and its `<!-- BLOCKER: … -->` comment;
- the `<main>` / `<footer>` landmarks, the skip link, and the focus styles.

## Before opening a pull request

```sh
python3 -c "import pathlib,re,sys; root=pathlib.Path('.').resolve(); broken=[(str(p),u) for p in sorted(pathlib.Path('.').glob('*.html')) for u in re.findall(r'''(?:href|src)=\"([^\"]+)\"''',p.read_text()) if not u.startswith(('#','mailto:','tel:','data:','http://','https://')) and ((not (root/u.split('#')[0]).resolve().is_relative_to(root)) or (not (root/u.split('#')[0]).exists()))]; print('broken:',broken); sys.exit(1 if broken else 0)"
```

That is the exact command CI runs, from the served root. It must exit 0.

## Validity window

Verified 2026-09-30 against `main`: 3 pages, 4 hrefs, 0 broken; the CI
link-check exits 0; the full policy renders under a subpath serve and from the
inline fallback. Re-verify after any change to the policy text or the page
wrapper.

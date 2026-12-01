# Bayes on the Beach – Africa 2027 website

A Hugo + Wowchemy (v5) site, based on the ICLR 2023 Machine Learning & Global Health workshop site.

## Run locally

You need **Go** (Hugo uses it to download the Wowchemy theme) and **Hugo extended v0.98.0**.
Use exactly this Hugo version: the theme does not build with current Hugo releases, so don't
`brew install hugo`.

### 1. Install Go

macOS (with [Homebrew](https://brew.sh)):

```bash
brew install go
```

Linux/Windows: download it from <https://go.dev/dl/>.

### 2. Install Hugo extended 0.98.0

macOS, Apple Silicon (M1/M2/M3…):

```bash
mkdir -p ~/bin && cd ~/bin && curl -L -o hugo.tgz https://github.com/gohugoio/hugo/releases/download/v0.98.0/hugo_extended_0.98.0_macOS-ARM64.tar.gz && tar -xzf hugo.tgz hugo && rm hugo.tgz
```

macOS, Intel: same command with `macOS-64bit` instead of `macOS-ARM64`.
Linux: use `Linux-64bit`. Windows: download `hugo_extended_0.98.0_Windows-64bit.zip` from the
[v0.98.0 release page](https://github.com/gohugoio/hugo/releases/tag/v0.98.0) and unzip `hugo.exe`.

If macOS blocks the file as coming from an unidentified developer:

```bash
xattr -d com.apple.quarantine ~/bin/hugo
```

Check it works (should print `v0.98.0 … +extended`):

```bash
~/bin/hugo version
```

### 3. Start the site

From this folder:

```bash
~/bin/hugo server -D
```

Open <http://localhost:1313>. The first run takes a minute while the theme downloads; after
that the page reloads whenever you save a file. Stop with Ctrl+C.

If you **delete or rename** files (e.g. remove an organiser), stop and restart the server —
it keeps showing removed pages until restarted.

## Publish

The live site is hosted on [Netlify](https://www.netlify.com); `netlify.toml` already pins
Hugo 0.98.0 and the build command.

- **Linked to GitHub:** every push to `main` rebuilds and publishes the site automatically.
- **Manual (Netlify Drop):** build into `public/`, then drag that folder onto the site's
  *Deploys* tab in Netlify:

  ```bash
  ~/bin/hugo --gc --minify -b https://bayes-on-the-beach-2027.netlify.app/
  ```

## Where to edit

| What | File |
|---|---|
| Title banner, dates, venue line | `content/home/intro.md` |
| About, learning tracks, outputs | `content/home/about.md` |
| Draft schedule | `content/home/schedule.md` |
| Who can apply, scholarships, key dates, application link | `content/home/apply.md` |
| Organiser cards | `content/authors/<name>/_index.md` (+ optional `avatar.jpg`) |
| Navigation menu | `config/_default/menus.yaml` |
| Colours / small style tweaks | `assets/scss/template.scss` |
| Site title, SEO description, footer | `config/_default/config.yaml`, `config/_default/params.yaml` |

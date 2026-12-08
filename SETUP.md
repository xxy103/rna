# rnacenter — no-theme Jekyll site

Replaces the jekyll-TeXt-theme fork with your own layouts. Your 73 posts need
no edits: this site uses `layout: post`, exactly what your front matter already
says, and `catalog: true` is simply ignored.

What's here:

```
_config.yml              permalink: date is preserved — do not change it
Gemfile
_layouts/default.html    page shell: head, header, footer
_layouts/post.html       post page
_layouts/page.html       about and any other static page
index.html               home: intro, the two rRNA maps, 8 recent posts
archive.html             all posts, grouped by year      -> /archive.html
all.html                 redirects to /archive.html      (keeps the old URL alive)
tags.html                tag index + per-tag lists       -> /tags.html
404.html
about.md                 your text, with the TeXt front matter removed
assets/css/main.css      the whole design, ~165 lines
```

---

## Steps

Run these from the repo, on a branch, so `gh-pages` is untouched until you're happy.

### 0. Branch

```bash
cd ~/path/to/rna
git checkout -b newsite
```

### 1. Get the images out of the underscore directory

Jekyll never publishes `_img`, which is why all 192 image links point at
`raw.githubusercontent.com` with the branch name baked in.

```bash
git mv _img img
sed -i '' 's|https://raw.githubusercontent.com/xxy103/rna/gh-pages/_img/|/img/|g' _posts/*.md
grep -rn raw.githubusercontent _posts/ | wc -l     # expect 0
```

After this your images come from your own domain, and renaming the branch to
`main` is no longer dangerous.

### 2. Fix 12 headings that never rendered

Seven posts have `##Heading` with no space, so kramdown prints them as literal
text instead of headings. No post has a fenced code block, so this is safe:

```bash
sed -i '' -E 's/^(#{1,6})([^# ])/\1 \2/' _posts/*.md
git diff --stat _posts/                            # expect 7 files changed
```

### 3. Delete the theme

```bash
git rm -r -q _data _includes _layouts _sass assets docs screenshots test tools .github .vscode
git rm -q gulpfile.js package.json jekyll-text-theme.gemspec \
          _config.demo.yml _config.dev.yml .travis.yml \
          .eslintrc .stylelintrc .stylelintignore \
          CHANGELOG.md CHECKLIST.md HOW_TO_RELEASE.md \
          README.md README-en.md README-zh.md LICENSE Gemfile \
          screenshot.jpg screenshot.png
```

Keep `CNAME`, `_posts`, `img`, `.gitignore`, and both `*-Drosophila.html` maps.

### 4. Drop in the new site

```bash
unzip -o ~/Downloads/rnacenter-notheme.zip -d .
```

### 5. Add the logo

The mark goes at the repo root, because `favicon.ico` and `apple-touch-icon.png`
are served from `/`:

```bash
L=~/Downloads/rnacenter-final-mark-navy
cp "$L"/rnacenter-mark.svg "$L"/rnacenter-mark-small.svg "$L"/rnacenter-mark-paper.svg .
cp "$L"/favicons/favicon.ico "$L"/favicons/apple-touch-icon.png .
```

- `rnacenter-mark.svg` — header on light pages
- `rnacenter-mark-paper.svg` — header in dark mode, where the navy disc would vanish
- `rnacenter-mark-small.svg` — the SVG favicon
- `-deep`, `-mono` — unused here; keep them in the repo or not, as you like

Then open `assets/css/main.css` and set `--navy` to the disc's actual hex, so the
year rules and links match the mark exactly.

### 6. Look at it

Either locally:

```bash
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

Or, without Ruby: push the branch and point Settings -> Pages -> Source at
`newsite` for a few minutes.

### 7. Ship

```bash
git add -A
git commit -m "Replace TeXt theme fork with own layouts"
git push -u origin newsite
# happy with it:
git checkout gh-pages && git merge newsite && git push
```

---

## Notes

- **`permalink: date` is load-bearing.** All 73 post URLs are
  `/YYYY/MM/DD/title.html`. Change that line and every one of them moves.
- **Tags** are messy in a couple of posts — one `Tech` has a trailing space, so
  it becomes a second tag. `grep -n "^tags:" _posts/*.md` to spot them.
- **`jekyll-feed` and `jekyll-sitemap`** are both on GitHub Pages' allowed list,
  so `/feed.xml` and `/sitemap.xml` appear with no extra setup.
- **The maps** (`18S-Drosophila.html`, `28S-Drosophila.html`) have no front
  matter, so Jekyll copies them through untouched. Nothing here affects them.
- **Your About page** still says Case Western Reserve while its own links point
  at Graveley Lab and UConn — worth a look while you're in there.

# Maintaining the EMAS website

This guide covers the EMAS main page built with Jekyll and the So Simple theme. Routine content changes go in the JSON files under `_data/`; changes to wording and layout go in the HTML templates.

The intended repository is [`emas-workshop/emas-workshop.github.io`](https://github.com/emas-workshop/emas-workshop.github.io), serving [https://emas-workshop.github.io/](https://emas-workshop.github.io/). Individual annual workshop websites are maintained separately.

## Quick reference

| What you want to change | File to edit |
| --- | --- |
| Add or update a steering committee member | `_data/committee.json` |
| Move a member to the former-members list | `_data/committee.json` |
| Add a workshop or change its venue, dates, or links | `_data/workshops.json` |
| Add proceedings and a citation | `_data/workshops.json` |
| Add a project, demo, software, or other resource | `_data/resources.json` |
| Change navigation labels | `_data/navigation.json` |
| Change the subtitle or header wording | `_includes/masthead.html` |
| Change the About text or the earlier-editions year range | `index.html` |
| Change footer wording | `_includes/footer.html` |
| Change the logo | `assets/images/emas-logo.jpg`, or `logo` in `_config.yml` |
| Change site metadata | `_config.yml` and the front matter at the top of `index.html` |
| Change colours, spacing, or other presentation | `assets/css/workshop.css` |

Edit source files, not generated files in `_site/` or `dist/`. Generated files are replaced during a build. Editing this wiki changes the documentation; it does not change the website.

## Is the latest edition updated automatically?

**Yes, after you add the new workshop at the beginning of `_data/workshops.json` and rebuild/publish the site.** The header uses this Liquid instruction in `_includes/masthead.html`:

```liquid
{% assign latest = site.data.workshops | first %}
```

The first entry supplies the year, location, dates, workshop URL, and AAMAS URL for the latest-edition panel and its button. Keep the array in descending year order. It is not sorted automatically.

There is no external feed, scheduled update, or calendar-based rollover. A new year does not create a workshop entry, and adding an edition at the bottom will not make it the latest. Once a future edition is placed first and published, it becomes the displayed latest edition immediately, regardless of its event dates.

The first three entries are shown in the main workshop list; the remaining entries appear under **Earlier editions**. These groups update automatically. The year range beside **Earlier editions** is currently written directly in `index.html` and must be updated separately; see the workshop instructions below.

## Add or update steering committee members

Open `_data/committee.json`. It contains two arrays: `current` and `former`.

To add a current member, insert an object into `current`, keeping the existing alphabetical order by surname. The website displays the file's order and does not sort names. This example uses fictional details; replace them with the member's actual information:

```json
{
  "name": "Alex Example",
  "url": "https://example.org/alex",
  "email": "alex@example.org",
  "country": "UK",
  "origin": ""
}
```

| Field | Meaning |
| --- | --- |
| `name` | Display name, including accents where appropriate |
| `url` | Personal or institutional profile linked from the name |
| `email` | Email address for the email icon; use a real `@`, not `[AT]` |
| `country` | Country label shown beside the member |
| `origin` | Historic founding-workshop affiliation, such as `AOSE`, `DALT`, or `ProMAS`; use `""` if none applies |

Keep all five keys, including an empty `origin`. To update an existing member, edit their object rather than adding a duplicate.

When a member leaves, move their complete object from `current` to `former`, maintaining alphabetical order in both lists. Remove it from `current` so the person appears only once. The former-members count updates automatically on the next build.

Preview the committee section and check the profile and email links before publishing.

## Add a workshop

1. Open `_data/workshops.json`.
2. Copy an existing workshop object and insert the copy immediately after the opening `[` so it is the first entry.
3. Replace its year, edition number, location, dates, and URLs. Use the confirmed workshop details. The `dates` field is display text, not a machine-parsed date.
4. Use `"publications": []` until proceedings are available.
5. Add a comma between the new object and the next object. Keep the remaining editions in descending year order.
6. Update the **Earlier editions** year range in `index.html`.
7. Preview the latest-edition panel, the three visible editions, and the expanded archive. Check both the workshop and AAMAS links.

For reference, this is the existing 2026 record:

```json
{
  "year": 2026,
  "edition": 14,
  "location": "Paphos, Cyprus",
  "url": "https://emas-workshop.github.io/2026/",
  "conference_url": "https://cyprusconferences.org/aamas2026/",
  "publications": [],
  "dates": "25–26 May 2026"
}
```

`year` and `edition` are numbers without quotation marks; the other fields shown above are strings or an array. Supply `dates` for every new edition that will appear first. Many older entries omit it because the archive rows do not display dates.

### Update the archive label

Find this text in `index.html`:

```html
<span class="summary-meta">2013–2023</span>
```

The label should run from the oldest archived year to the newest archived year. The archive starts with the **fourth** entry in the workshop data. For example, after adding 2027 above 2026, 2025, and 2024, the archived range becomes `2013–2024`.

### Annual workshop websites

Adding a record creates a link on the main page; it does not create the annual website. Publish the annual site separately and put its address in `url`. If using `https://emas-workshop.github.io/2027/`, that address must already be served by the annual workshop's own setup before linking visitors to it.

The template labels the conference as AAMAS. If a future edition is co-located with another conference, also update `_includes/masthead.html` and `_includes/workshop-row.html` to reflect that change.

## Add proceedings or other publications

Find the relevant workshop in `_data/workshops.json` and add an object to its `publications` array. For example, the existing 2025 workshop has:

```json
"publications": [
  {
    "url": "https://link.springer.com/book/10.1007/978-3-032-18011-7",
    "title": "Post-proceedings",
    "citation": "Sebastian Rodriguez, Lu Feng, Jörg P. Müller, eds. 13th International Workshop, EMAS 2025, Detroit, MI, USA, May 19–20, 2025, Revised Selected Papers. Vol. 16407. Springer, 2026."
  }
]
```

This is a property inside the workshop object, not a complete JSON file. Use a stable publisher or DOI link when available. `title` is the clickable label; `citation` appears under **Bibliographic details**. Multiple publication objects can be separated with commas. Leave the array empty when nothing is available, and add the proceedings later without moving the workshop's position.

## Update resources

Open `_data/resources.json`. Each category has an `id`, a `title`, and an `items` array. The array entries are HTML strings embedded in JSON.

To add a resource to an existing category, insert a string into its `items` array, for example:

```json
"<a href=\"https://example.org/tool\">Example agent tool</a> — A brief description."
```

Replace the example URL and text before publishing. Escape double quotation marks inside the string as `\"`. Use `&amp;` for an ampersand in HTML text or an HTML link URL where needed.

To add a category, insert a complete object in the category array:

```json
{
  "id": "tutorials",
  "title": "Tutorials",
  "items": [
    "<a href=\"https://example.org/tutorial\">Example tutorial</a> — A brief description."
  ]
}
```

Use a unique `id` without spaces. Preserve existing IDs and their capitalisation, including `Links`, because links may point to them. Categories and items display in file order, the first category is expanded initially, and item counts update automatically.

## Change page wording, navigation, or appearance

- **Subtitle:** edit the `<p class="site-description">` text in `_includes/masthead.html`. The current wording is “Advancing the engineering of autonomous agents.” Changing only `_config.yml` will not change this visible subtitle.
- **About text and sections:** edit `index.html`, preserving its front matter at the top.
- **Navigation:** edit `_data/navigation.json`. Each entry has a `title` and a `url`. Anchors must match the page's IDs: `#about`, `#workshops`, `#s-c`, and `#work`.
- **Footer:** edit `_includes/footer.html`. The migration backlink to the original main website has been removed; historical workshop and resource links can still point to their original locations.
- **Logo:** replace `assets/images/emas-logo.jpg`, or change `logo` in `_config.yml` and adjust the dimensions in `_includes/masthead.html` if needed.
- **Metadata:** review `_config.yml` and the title/description in `index.html` front matter when changing the site's identity.
- **Styling:** use `assets/css/workshop.css` for custom presentation changes. Retain the bundled theme files and `LICENSE-theme.txt`.

## JSON editing rules

Use double quotes for keys and string values. Put commas between objects or items, but not after the last item. JSON does not allow comments. Save files as UTF-8 so accents and en dashes are preserved.

From the website repository root, validate all content files with Ruby:

```sh
ruby -rjson -e 'Dir["_data/*.json"].each { |file| JSON.parse(File.read(file)); puts "OK: #{file}" }'
```

This checks JSON syntax. It does not check whether names, dates, email addresses, or destinations are correct; inspect those in the preview.

## Test locally

Run commands from the website repository root, where `Gemfile` and `_config.yml` are located. Ruby 3.3 matches the supplied GitHub Actions workflow. If local setup already works, skip installation and start the preview directly.

For a new setup with Ruby 3.3 and its development tools installed:

```sh
gem install bundler -v 2.5.22
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload
```

Open [http://localhost:4000/](http://localhost:4000/). Content changes normally rebuild while the server is running. Restart the server after changing `_config.yml`. Press `Ctrl+C` to stop it.

For a production build without a preview server:

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

The generated output is in `_site/`. Do not commit it or manually edit it.

Before publishing, check the changed content, the latest-edition panel, expanded archive/committee/resource sections, and all links you changed. For layout changes, also check a narrow mobile-sized window.

## Publish an update

### One-time GitHub Pages setup

Use a repository named **`emas-workshop.github.io`** within the **`emas-workshop`** organisation to serve the root address [https://emas-workshop.github.io/](https://emas-workshop.github.io/).

Upload the Jekyll source to the repository root, including `.github/workflows/pages.yml`. Under **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**. The supplied workflow detects the site's origin and base path; no hardcoded domain change in `_config.yml` is required for this workflow.

### Routine changes

You can edit the source through GitHub's file editor or locally. Commit to `main` or `master`, or merge a pull request into the branch used for the published site. The supplied workflow runs on pushes to either of those branch names. A commit to another branch does not publish by itself.

For a local committee change, after reviewing your diff and testing:

```sh
git diff
git add _data/committee.json
git commit -m "Update steering committee"
git push
```

Stage the actual files you changed; adding a workshop normally involves both `_data/workshops.json` and `index.html` because of the archive label.

In **Actions**, open **Deploy Jekyll site to GitHub Pages** and confirm both the build and deployment succeed. Then check the public page. The latest-edition panel changes only once the updated build is successfully deployed. A failed build does not publish your new content. You can also use **Run workflow** to trigger a deployment manually.

To undo a mistaken published change, revert its commit and push the revert, or revert the merged pull request. This creates a new deployment with the restored content.

## Troubleshooting

### Native extension build fails because `ruby.h` is missing

Install development headers matching the Ruby executable in use, plus compilation tools. For the Ubuntu 22.04 system Ruby 3.0 setup used during initial testing:

```sh
sudo apt update
sudo apt install ruby3.0-dev build-essential zlib1g-dev libssl-dev
bundle install
```

If Ruby is installed through a version manager, use that installation's matching development environment. The system Ruby 3.0 headers will not repair a different Ruby installation.

### Dependencies reject Ruby 3.0

The distributed lockfile was generated with Ruby 3.3. For a local Ruby 3.0 setup, if Bundler reports incompatible `i18n` or `public_suffix` versions, resolve compatible versions with:

```sh
bundle update --conservative i18n public_suffix
```

Review the resulting `Gemfile.lock` diff and retry the build. Keep a locally working lockfile when applying documentation or Sass-only updates. Using Ruby 3.3 instead matches the supplied deployment workflow.

### Sass cannot import `so-simple/vendor/breakpoint/breakpoint`

The theme's Sass dependencies are missing. Restore the complete `_sass/so-simple/vendor/` directory from the corrected source package, or extract `EMAS-Sass-Repair.zip` into the website root:

```sh
unzip -n ~/Downloads/EMAS-Sass-Repair.zip -d .
```

Check that `_sass/so-simple/vendor/breakpoint/_breakpoint.scss` and `_sass/so-simple/vendor/lity/_lity.scss` exist. In `.gitignore`, exclude the root gem directory as `/vendor/`, with the leading slash. An unanchored `vendor/` rule also hides the theme's nested Sass dependencies.

If this directory was omitted from Git, add the restored files after correcting the ignore rule:

```sh
git add .gitignore _sass/so-simple/vendor
```

Then rebuild. Keep these theme dependencies in all future source archives.

### A change does not appear

Check the edited source file, JSON syntax, local build output, and GitHub Actions status. Confirm the commit reached `main` or `master`. For the latest-edition panel, confirm the intended workshop is the first array entry and includes `dates`. Restart a local server after config changes, and refresh the browser after deployment.

## Maintain this wiki

The downloadable guide is in `wiki/Home.md`, with navigation in `wiki/_Sidebar.md`. The website's `_config.yml` excludes `wiki`, so the guide does not create additional public website pages.

GitHub stores the **Wiki tab in a separate Git repository**. Committing `wiki/` to the website repository alone does not populate that tab. Follow `INSTALL-WIKI.txt` in the wiki download to publish these pages. If you maintain both copies, copy documentation edits between them; no automatic synchronisation is configured.

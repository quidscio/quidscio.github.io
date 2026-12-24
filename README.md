# Quid scio?

This repository is the Markdown source for [Quid scio?](https://quidscio.github.io/), a Jekyll site using the Midnight theme. GitHub Pages builds from the root of `origin/master`. Each post on GitHub Pages is the primary version.

## Author and review posts

Follow the [post-authoring procedure](docs/Post-authoring-procedure_md-pages-LI.md) for filenames, front matter, approval, and preparing LinkedIn Article copy. Keep post sources in `_posts/` and their images in `assets/images/`.

Posts show publication dates above the title and previous/next links at both ends. The desktop reading column is capped at 1,000px and the mobile layout uses Midnight's existing sizing.

## Preview locally in WSL

Use WSL for edits and commits so the executable bits on the build scripts are preserved. The local Ruby version is pinned in `.ruby-version` to 3.2.6. The current WSL bundle uses Bundler 2.6.3, which is also the version used by CI. Install any missing project gems with `bundle install`.

```bash
bundle check
bundle exec jekyll serve --livereload --force_polling
```

Open the [local posts index](http://127.0.0.1:4000/posts/). On a Windows-mounted checkout, polling lets Jekyll detect saves from Windows editors. Restart Jekyll when changing `_config.yml`.

## Validate and publish

Run `script/cibuild` in WSL to build the site in production mode and run HTMLProofer, RuboCop, and the [Nu Html Checker (vnu)](https://validator.github.io/validator/). HTMLProofer checks internal links and assets. Check important external links separately.

`script/validate-html` runs vnu locally on every HTML and CSS file under `_site/`. Run it directly to recheck an existing build. It reports errors in both file types and fails if either check fails or the home page or main stylesheet is missing. Warnings do not fail the build.

Use Java 17 or newer, curl, tar, and sha512sum. On a cache miss, the script downloads the pinned `vnu-jar` archive from npm. It verifies the SHA-512 checksum on every run, including cache hits. The default cache is `~/.cache/quidscio/` in WSL and GitHub Actions. Once cached, validation works offline. No site files are uploaded to a validation service.

To upgrade vnu, update the version and checksum together in `script/validate-html`. Compare the archive's SHA-512 digest with the package's published `dist.integrity` (base64), then record the digest in hex and run the full build.

Review the diff and stage only the approved posts and assets. A local commit records the change. Pushing `master` publishes it through GitHub Pages.

After an authorized push, confirm that both CI and the Pages deployment pass for the pushed commit. Open the deployed post and check its visible publication date, canonical URL, and images. [Repository Actions](https://github.com/quidscio/quidscio.github.io/actions)

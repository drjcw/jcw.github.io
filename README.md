# The Code Cabin — jcw.jonawals.io

Personal blog by **jcw** (John Coimbra Walsh). Built with [Jekyll](https://jekyllrb.com/) and the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme, hosted on GitHub Pages.

---

## Prerequisites

- **Ruby 3.3.x (x64) with Devkit** — download the `=>` recommended **Ruby+Devkit 3.3.x** installer from [rubyinstaller.org/downloads](https://rubyinstaller.org/downloads/).
  - Do **not** use Ruby 4.x — Jekyll is not compatible with it yet.
  - Do **not** use the installer variant without Devkit — native gem extensions (e.g. `bigdecimal`, `sass-embedded`) will fail to build.
  - After installation, run the MSYS2 toolchain setup when prompted, or run it manually:
    ```powershell
    ridk install
    ```
    Select option **3** (MSYS2 and MINGW development toolchain).
- **Bundler** — install once after Ruby is set up:
  ```sh
  gem install bundler
  ```
- **Node.js** (optional, only needed if modifying JS assets)

Verify your setup:

```sh
ruby -v   # should show 3.3.x
bundle -v
```

---

## Running the site locally

1. **Install dependencies** (first time, or after changing `Gemfile`):

   ```sh
   bundle install
   ```

2. **Start the development server:**

   ```sh
   bundle exec jekyll serve
   ```

   The site will be available at `http://localhost:4000`.

   > Tip: add `--livereload` to auto-refresh the browser on file changes:
   > ```sh
   > bundle exec jekyll serve --livereload
   > ```

3. **Stop the server** with `Ctrl+C`.

> Note: changes to `_config.yml` require a server restart — they are not picked up automatically.

---

## Adding a new post

Posts live in the `_posts/` directory. Each file must follow the naming convention:

```
YYYY-MM-DD-your-post-title.markdown
```

### Steps

1. Create a new file in `_posts/`:

   ```sh
   # Example
   touch _posts/2026-06-12-my-new-post.markdown
   ```

2. Add front matter at the top of the file:

   ```yaml
   ---
   layout: single
   title: "My New Post"
   date: 2026-06-12 12:00:00 +0000
   tags: gametech audio
   categories: gametech
   ---
   ```

   | Field        | Required | Description                                      |
   |--------------|----------|--------------------------------------------------|
   | `layout`     | Yes      | Always `single` for blog posts                   |
   | `title`      | Yes      | Post title (displayed in the header)             |
   | `date`       | Yes      | Must match the filename date; include timezone   |
   | `categories` | No       | Used for URL path (e.g. `/gametech/my-post/`)    |
   | `tags`       | No       | Space-separated tags for discovery               |
   | `math`       | No       | Set to `true` to enable LaTeX math rendering     |

3. Write your post content in Markdown below the front matter.

4. Preview locally with `bundle exec jekyll serve` before pushing.

---

## Publishing

The site is deployed automatically by GitHub Pages when changes are pushed to the `main` branch.

```sh
git add _posts/2026-06-12-my-new-post.markdown
git commit -m "Add post: My New Post"
git push
```

GitHub Pages builds and publishes the updated site within a minute or two. Check the **Actions** tab in the repository for build status.

---

## Configuration

Key settings are in `_config.yml`:

| Setting       | Description                                  |
|---------------|----------------------------------------------|
| `title`       | Site name shown in the masthead              |
| `subtitle`    | Tagline shown below the site name            |
| `author.bio`  | Short bio shown in the sidebar               |
| `author.links`| Social links (GitHub, Twitter, etc.)         |
| `url`         | Full base URL of the site (set for SEO)      |
| `repository`  | `username/repo-name` (enables GitHub links)  |

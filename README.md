# psyb0t.github.io

The code behind [psyb0t.github.io](https://psyb0t.github.io/): a bit about me, my most starred shit, my latest blog posts, and every public project I have, sorted by category.

I don't maintain the project list by hand. The build pulls it from the GitHub API with the same [`update.py`](https://github.com/psyb0t/psyb0t/blob/main/scripts/update.py) that regenerates my [profile README](https://github.com/psyb0t/psyb0t), and sorts it with the same [`categories.json`](https://github.com/psyb0t/psyb0t/blob/main/categories.json). Edit that file to change a project's category. This site picks up the change on its next build.

A GitHub Action rebuilds and deploys it on every push, four times a day, and whenever I hit the button. If the blog feed is down, the blog section just disappears. If the GitHub API is down, the build fails and the live site stays as it was.

Each category also gets its own page under `/projects/<slug>/`, with a title, description and intro from [`pages.json`](pages.json), and `/projects/` lists them all. Every project sits on exactly one of those pages. The home page shows the first five of each category and links to the rest. A category with no entry in `pages.json` gets no page, and the build logs a warning instead of failing.

My MetaTrader indicators, expert advisors and MQL libraries are on the MQL5 Market and CodeBase, not GitHub, so the API can't list them. They get their own section under `/metatrader/`, built from [`metatrader/products.json`](metatrader/products.json) and the WebP screenshots in [`metatrader/img/`](metatrader/img/): one overview page and one page per product, with its MQL5 links, video tutorials, screenshots and guides. Add a product by adding its entry there and its screenshots under `metatrader/img/<slug>/`. The build refuses a missing screenshot or a description that doesn't fit the snippet length.

Besides the pages, the build writes a `sitemap.xml` that points at these pages and at the sitemap of every project docs site under psyb0t.github.io, so one sitemap submission covers all of them. For LLMs and agents it writes an `llms.txt`, a short index of the MetaTrader products, the project pages, the latest posts and every project docs site's own `llms.txt`, and an `llms-full.txt` with every MetaTrader product and every repository in full. And it copies whatever is in [`static/`](static/), which is the stylesheet, the shared analytics script and the IndexNow key. Every page carries the Google Analytics tag, which is also how Search Console verifies the site.

## Preview locally

You'll need Git, Make, and Python 3.12 or newer. The site and profile checkouts go next to each other. The profile checkout provides the project list generator and category settings.

```bash
git clone https://github.com/psyb0t/psyb0t.github.io.git
git clone https://github.com/psyb0t/psyb0t.git
cd psyb0t.github.io
make preview
```

Open `http://localhost:8000`. `make preview` builds the site in `_site/` and serves it. Run `make build` if you only need the generated files. If you already have the profile repo elsewhere, pass `PROFILE_DIR=/path/to/psyb0t` to either target.

The build uses `GITHUB_TOKEN` when set, or your GitHub CLI login if available. If you hit the anonymous API rate limit, run `gh auth login` or set `GITHUB_TOKEN`, then try again.

## Run the tests

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
make test
```

## License

[WTFPL](LICENSE)

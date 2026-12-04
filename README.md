# Complementarism

## 🌐 [Visit the Complementarism wiki on GitHub Pages](https://dylanfesta.github.io/Complementarism/) 🚀

A Quarto wiki with an introduction, essays, and project news.

Run `quarto preview` to edit and preview locally, or `quarto render` to build the site into `_site/`. Add new `.qmd` files to `essays/` or `news/` and they will appear in the relevant listing. Give each page a title and description, and include a date on news items.

## Automatic publishing

With **GitHub Actions** selected as the source in **Settings → Pages**, the [publishing workflow](.github/workflows/publish.yml) renders and deploys the wiki on every push to `main`. To deploy manually, use **Actions → Render and publish Quarto site → Run workflow** on `main`. The deployment job shows the live URL once it succeeds.

GitHub Pages requires an eligible plan for private repositories, and a published site may be public even when its source repository is private.

## License

Dedicated to the public domain under CC0 1.0 Universal (CC0-1.0). Provided strictly as-is, without warranty of any kind.

[Full license text](LICENSE)

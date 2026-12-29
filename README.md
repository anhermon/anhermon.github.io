# anhermon.dev

Source for [Angel Hermon’s portfolio](https://anhermon.dev/), including case studies, services, and open-source projects.

The site uses static HTML, CSS, and JavaScript. The homepage is [index.html](index.html), case studies live in [work/](work/), and shared styles and scripts are in [assets/](assets/).

## Preview locally

From the repository root, run `python3 -m http.server 8000` and open [localhost:8000](http://localhost:8000/).

## Deploy and maintain

GitHub Pages publishes the root of `main` to [anhermon.dev](https://anhermon.dev/). [CNAME](CNAME) sets the domain and [.nojekyll](.nojekyll) enables direct serving of static files. When a public URL changes, update [sitemap.xml](sitemap.xml) and any internal links to that page.

Maintain contact details in [contact/index.html](contact/index.html) and check the homepage for any matching contact links. For inquiries, use the [contact page](https://anhermon.dev/contact/).

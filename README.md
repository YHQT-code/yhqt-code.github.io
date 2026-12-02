# HANZIVA Labs discovery homepage

This repository serves the account-level GitHub Pages site at <https://yhqt-code.github.io/>. It links the existing project sites from a small HTML and CSS homepage. The full project catalog remains at <https://yhqt-code.github.io/hanziva-labs/>.

Run `python3 -m http.server 8000 --bind 127.0.0.1` here to preview the homepage locally. Links beginning with `/hanziva-` resolve at the shared Pages host after deployment.

`robots.txt` points crawlers to the root `sitemap.xml`. Add a page after its primary public URL returns a successful response. Keep one clean URL per indexable page and omit query variants, feeds, asset URLs, and dates without an authoritative source.

Homepage code and copy are available under the [MIT license](LICENSE). The DataKit CSV Compare hero preview (`assets/datakit-compare.jpg`) is captured from the built-in sample in `hanziva-labs` under MIT license; `assets/ridge-relay.jpg` retains its [original MIT notice](assets/LICENSE.ridge-relay.txt).

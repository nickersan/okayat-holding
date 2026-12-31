# okayat-holding

The company website served at https://okayat.com by GitHub Pages (from `main`, root folder) until the real web app launches.

- `index.html`, `how-it-works.html`, `safety.html`, `about.html`, `support.html`: the pages, plain HTML. The header and footer are
  repeated in each, so change them in all five.
- `style.css`: their one stylesheet (palette and fonts match okayat-web).
- `screens/`: okayat-web's real screens at phone width, showing made-up places and people.
- `logo.png`: the full OKAY AT logo (from the 596x681 transparent cut-out, logo-okay-at.png); `favicon.png`: the pin, from okayat-web.
- `CNAME`: the custom domain Pages serves.

DNS: `okayat.com` A records to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; `www` CNAME to `nickersan.github.io`.
At launch, point the DNS at the web app and archive this repo.

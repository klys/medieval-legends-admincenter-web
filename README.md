# medieval-legends-admincenter-web

The compiled web app of the *Medieval Legends* admin center, served by GitHub Pages at https://admin-ml.klys.tech.
It asks the API at https://admin-ml-api.klys.tech.

Do not edit files here: they are built from `medieval-legends-admin-center-webapp`. To publish a new version, in that
repository:

```bash
npm ci && npm test && VITE_API_URL=https://admin-ml-api.klys.tech npm run build
```

Then replace `index.html`, `emblem.svg`, `assets/`, `fonts/` and `items/` here with those in `dist/`, keep `CNAME` and `.nojekyll`,
commit and push. The API's address is fixed in the build, also in the page's content security policy.

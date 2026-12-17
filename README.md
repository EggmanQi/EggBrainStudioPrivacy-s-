# EggBrain Studio privacy policies

Public site for product privacy-policy URLs. One folder per product. The site root is `docs/`, not the repository root.

## Pages

Settings → Pages → Deploy from a branch:

- Branch: `main`
- Folder: `/docs`

After that, a product page is:

`https://eggmanqi.github.io/EggBrainStudioPrivacy-s-/<slug>/`

FactRaven: `https://eggmanqi.github.io/EggBrainStudioPrivacy-s-/factraven/`

P's Paste: `https://eggmanqi.github.io/EggBrainStudioPrivacy-s-/pspaste/`

P's Paste Terms of Use: `https://eggmanqi.github.io/EggBrainStudioPrivacy-s-/pspaste/terms/`

## Add a product

1. Add `docs/<slug>/index.html`.
2. Add one link on `docs/index.html`.
3. Push to `main`.

Do not turn on Jekyll. `docs/.nojekyll` is there so GitHub publishes the files as-is.

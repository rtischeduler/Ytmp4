# Ytmp4

Reverse-engineering workspace for `https://ytmp4.store`, with requests sent through the same Singuloxy (libcurl + wisp) proxy layer as `rtischeduler/DeepAI`.

- `.github/workflows/pull-ytmp4.yml` + `.github/scripts/crawl.mjs`: crawler (run from the Actions tab). Output goes to `Site/`.
- `src/proxy.mjs`, `src/wisps.mjs`, `src/health.mjs`: proxy layer from DeepAI.

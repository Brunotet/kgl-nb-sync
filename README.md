# kgl-nb-sync

Notebook sync helper for the Kaggle account `simoncreaty` (kernels, GPU jobs).

- Auth: GitHub Actions secret `KAGGLE_API_TOKEN` (set in this repo's Settings > Secrets). The token value is never stored in files.
- Use the `Kaggle sync` workflow (manual run): `status`, `output` or `push` for a kernel slug such as `simoncreaty/episode-images-qwen`.
- Related image pipeline repo: `cpu-image-test`.

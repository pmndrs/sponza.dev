# sponza.dev

The deployment of [sponza.dev](https://sponza.dev): a walk through the Sponza atrium, built for the web with WebGPU.

There is no source here. The walk lives in [pmndrs/rendering](https://github.com/pmndrs/rendering) under `atrium/`, next to the [`@pmndrs/sponza`](https://github.com/pmndrs/rendering/tree/main/sponza) model it shows off. This repository only builds that and serves it.

## Deploying

```
gh workflow run deploy.yml -R pmndrs/sponza.dev
```

That builds `main` of pmndrs/rendering. Add `-f ref=<branch>` to build something else.

The lit building (baked model, textures and lightmaps) is not in git. It is read from the address in this repository's `LIT_URL` variable. See `site/DEPLOY.md` in pmndrs/rendering.

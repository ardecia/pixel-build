# ardecia/pixel-build

The reusable GitHub Actions workflow that builds a Pixel engine game (JSON + Rhai + assets) into
a static web build. This repo holds only that workflow; it contains no engine code. It is
generated from the engine repository and refreshed at engine releases: do not edit it here.

## Use it from a game repo

```yaml
# .github/workflows/build.yml in the game repo
name: Build
on: [push, pull_request]
jobs:
  build:
    uses: ardecia/pixel-build/.github/workflows/build-game.yml@v1
    permissions:
      contents: read
    secrets:
      packages_token: ${{ secrets.PIXEL_PACKAGES_TOKEN }}
```

- `PIXEL_PACKAGES_TOKEN`: a repository secret holding your own **classic** personal access
  token with the `read:packages` scope. Your account needs read access to the `@ardecia`
  engine packages (ask the engine owner).
- The game pins its engine in `config.json` `engine_version` (e.g. `"v0.3.0"`); `@v1` only
  selects this pipeline.
- Inputs: `game_dir` (default `.`), `artifact_name` (default `game-web-<sha>`).
- Output: the artifact `game-web-<sha>`, a static site; serve it and open `/?game=game/`.

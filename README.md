# Shared workflows

GitHub workflows the studio's repositories share. This repository is public, so keep server
addresses, keys and place IDs out of it.

| Workflow | What it does |
| --- | --- |
| [`docker.yml`](.github/workflows/docker.yml) | Builds an image, stores it in GitHub's registry, and can deploy it with Portainer |
| [`roblox-place.yml`](.github/workflows/roblox-place.yml) | Checks and builds a game, and can publish it to Roblox |
| [`roblox-package.yml`](.github/workflows/roblox-package.yml) | Checks and builds the studio's packages, and publishes new versions with Wally |

To use one, open the other repository's **Actions > New workflow** and choose it from the
organization's list, or copy its file from `workflow-templates`.

## Docker

Each image is tagged `sha-<commit>`, and `latest` on the main branch. To deploy it, use the tag in
the stack's Compose file, turn on the stack's webhook in Portainer, and save the webhook's address
as the repository secret `PORTAINER_WEBHOOK`.

```yaml
image: ghcr.io/nohudstudio/api:${TAG:-latest}
```

The deploy job passes once Portainer accepts the request. It does not wait for the new version to
start, so check the stack in Portainer.

## Roblox places

The template sends every push on the main branch to a test place, and a tag such as `v1.2.0` to
the live game. The repository needs two variables and two secrets:

| Name | Kind | Value |
| --- | --- | --- |
| `TEST_PLACE_ID`, `LIVE_PLACE_ID` | Variable | The two place IDs |
| `TEST_ROBLOX_API_KEY`, `LIVE_ROBLOX_API_KEY` | Secret | One Open Cloud key per experience, with only the `universe:publish` permission |

Publishing replaces the whole place. Anything that exists only in Roblox Studio, such as a map, is
overwritten, so save it into the repository first.

## Roblox packages

Each package is a folder in `packages` with its own `default.project.json` and `wally.toml`. Raise
the version in `wally.toml`, and the package is published when the change reaches the main branch.
The repository needs the secret `WALLY_WRITE_KEY`.

A game that uses packages lists them in its own `wally.toml`, and needs the secret `WALLY_READ_KEY`.

## Changing a workflow

Every repository uses the version on `main`, so a change here reaches all of them at once. The
check runs each workflow on the small projects in `tests` without publishing anything.

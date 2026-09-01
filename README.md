# Discord Notify

A composite GitHub Action that posts a workflow-status embed to a Discord channel. Thin wrapper around [`sarisia/actions-status-discord`](https://github.com/sarisia/actions-status-discord) with Digital-Gravy defaults: green/red color presets keyed off `status`, optional role ping that fires on failure only, GitHub Actions branding by default, and auto-resolved workflow run URL.

Use it once with `if: success()` and once with `if: failure()` to drive separate messages per outcome, or wrap with your own decision logic if you want to suppress duplicate failure notifications (see the Etch CI example below).

## Usage

```yaml
- name: Notify on success
  if: success()
  uses: Digital-Gravy/action-discord-notify@v1
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK }}
    status: success
    title: '✅ Release shipped'
    description: 'Etch ${{ inputs.release_tag }} deployed and changelog published.'

- name: Notify on failure
  if: failure()
  uses: Digital-Gravy/action-discord-notify@v1
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK }}
    status: failure
    title: '❌ Release failed'
    description: |
      Deploy: ${{ steps.surecart_deploy.outcome }}
      Publish: ${{ steps.publish_changelog.outcome }}
    mention_role_id: ${{ vars.DISCORD_ETCH_GROUP_ID }}
```

For a compact pipeline alert containing only the linked commit and its author:

```yaml
- name: Notify on failure
  if: failure()
  uses: Digital-Gravy/action-discord-notify@v1
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK }}
    status: failure
    title: '❌ Etch CI is broken'
    mention_role_id: ${{ vars.DISCORD_ETCH_GROUP_ID }}
    compact: 'true'
```

This renders the description as, for example, ``[`dbb35ff` feat: render link fields](https://github.com/Digital-Gravy/etch/commit/dbb35ff...) by Hakira-Shymuy``. The title links to the failed workflow run.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `webhook` | Yes | — | Discord webhook URL. Pass as a secret. |
| `status` | Yes | — | `success` or `failure`. Drives color preset (green / red) and whether the role mention fires. |
| `title` | Yes | — | Embed title. |
| `description` | No | `''` | Embed body. Multi-line supported. |
| `mention_role_id` | No | `''` | Discord role ID. Only pinged when `status=failure`. Leave empty to never ping. |
| `compact` | No | `'false'` | Replace Sarisia's context fields with a linked commit summary and commit author, and suppress the embed timestamp. |
| `nodetail` | No | `'false'` | Suppress Sarisia's repository, ref, event, actor, and workflow fields. Ignored when `compact=true`. |
| `username` | No | `'GitHub Actions'` | Bot display name. |
| `avatar_url` | No | GitHub Mark | Bot avatar URL. |

## Behavior notes

- The workflow run URL is wired automatically; you do not need to pass `url`.
- `mention_role_id` is ignored on `status=success` by design — success messages stay quiet so the channel doesn't get pinged on every green pipeline.
- `compact` uses the push event's head commit. It falls back to the workflow SHA and actor when head-commit metadata is unavailable. A supplied `description` is retained above the generated commit line.
- For "pipeline recovered" messaging (only notify success when the previous run was a failure), keep the decision logic in your calling workflow (`actions/github-script` querying previous runs) and gate the step with `if:`. This action does not implement run-history awareness.

## Development

Composite action; no build step. Edit `action.yml` and tag a new version.

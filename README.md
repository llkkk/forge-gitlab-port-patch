# forge-gitlab-port-patch

Trial patch for DSH's official GitLab provider (`@deepseek-ai/dsh-forge-gitlab`,
shipped in the experimental forge bundle) so that change-request status syncs
for self-managed GitLab instances that the stock provider cannot serve:

1. **Non-standard port hosts.** If your GitLab web/MR URLs carry a port
   (e.g. `http://gitlab.example.com:8000/group/project/-/merge_requests/1`),
   the stock provider never polls them: it passes the port-bearing host to
   `glab api --hostname host:port`, which glab rejects with
   `error parsing --hostname: invalid hostname`. This patch strips the port
   for glab calls (glab reaches the port through the host's `api_host`
   setting, the way glab itself expects it to be configured), treats a host
   with or without its port as served when either form is configured or
   signed in, and uses `http` for canonical URLs on explicit non-443 ports.
2. **GitLab 14.x GraphQL.** The stock status query selects fields that do not
   exist on GitLab 14.x (`detailedMergeStatus`, `closedAt`, `approved`,
   discussion counters, `CiJob.webPath`, the `retried` jobs argument, ...), so
   every poll fails on old self-managed instances. This patch removes those
   fields from the status query, makes them optional in the response schema,
   and derives what it can from `mergeStatusEnum`.

Verified against glab 1.131.0 and a self-managed GitLab 14.1.8 instance on a
custom HTTP port: all tracked merge requests synced with real titles/states.

## Layout

- `forge-gitlab-patched/` — the patched provider package (renamed
  `@local/dsh-forge-gitlab-patched`, based on upstream 0.3.0-rc.1; see its
  `LICENSE`).
- `forge-gitlab-port-patch/` — a patch bundle whose `cordis.patch.yml`
  inserts a `forge-gitlab-patched` row backed by the patched provider. The
  forge registry allows only one provider per family, so the shipped
  `forge-gitlab` row must be **disabled** while this patch is active.

## Install

1. In `forge-gitlab-patched/`, run `pnpm install --ignore-scripts`
   (creates the `node_modules` the linked provider needs at runtime).
2. In the bundle's `cordis.patch.yml`, set `hosts` to your self-managed host
   (without port is fine).
3. In DSH: **Plugins → Add plugin**, choose the local directory
   `forge-gitlab-port-patch/`.
4. Disable the shipped GitLab row: **Plugins → 变更请求与工作树 / GitLab
   change requests** component switch off. (If activation reports
   `forge: a provider for "gitlab" is already registered`, toggle this patch
   bundle off and on; the shipped row must be off first.)
5. Open a session that tracks merge requests on that host; cards should
   switch from “暂不支持读取该平台的变更请求状态” to live states.

Note: the Plugins-page host editor edits the (disabled) shipped row, so
change hosts in the bundle's `cordis.patch.yml` and reinstall the bundle
(remove + add) while the patch is active.

## Uninstall

1. Remove the `@local/forge-gitlab-port-patch` bundle in Plugins.
2. Re-enable the shipped GitLab component row.
3. Delete these two directories.

## Known limitations

- Status polling is adapted; other features that use newer GraphQL fields
  (description, activity, review threads, viewer lists) are not adapted and
  may fail on GitLab 14.x.
- On 14.x, checks include retried job attempts (`retried` filter unsupported),
  job links are absent, `mergeReady` is derived from `mergeStatusEnum`, and
  every merge request reads as not approval-required.
- Scheme heuristic: an explicit non-443 port is assumed to be plain HTTP.
  HTTPS on a custom port will get wrong canonical/file links (status data
  itself comes from GitLab's own `webUrl` and is unaffected).
- Based on upstream 0.3.0-rc.1; re-copy and re-apply against newer upstream
  versions before use. Upstream does not accept external PRs at the moment
  (see the repo's CONTRIBUTING), so this is a local/community workaround.

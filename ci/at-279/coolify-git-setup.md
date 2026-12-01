# AT-279: Git-based Coolify candidate handoff

**Status:** this guide records the pre-deployment review candidate. The later
repository commit `daea2b50efc1b3658ddabcbc1872100e14c62b1a` was used for
an isolated owner VPS trial. External HTTPS and Chrome checks verified five fixed
synthetic evaluations and `/demo/review`; same-volume reopening on the VPS and
owner acceptance remain pending. The owner trial is not an approved judge build
or link. The project/environment name below is an intended target, not proof of
production readiness.

## Identify the three artifacts

| Artifact | Exact identity | What was tested |
| --- | --- | --- |
| Portable local package | API `dac8c64c314bb362c6254825c65640ba732ca168`, web `1b95205596f50d38ba60254319bb12584bde3a5a`; [package manifest](package/MANIFEST.sha256) and [archive digest](ARCHIVE-SHA256.txt) | Disposable loopback Compose, five technical cases, static `/demo/review` screen, synthetic store reopen, and browser interactions. It is not a Git-based Coolify resource. |
| Refreshed Git candidate | Repository commit `daea2b50efc1b3658ddabcbc1872100e14c62b1a`, with [`coolify-compose.yaml`](coolify-compose.yaml), API `dac8c64c314bb362c6254825c65640ba732ca168`, and web `1b95205596f50d38ba60254319bb12584bde3a5a` | CI built the Git-fetched sources and tested the internal web origin without a host port. A temporary **CI-only** overlay bound web to `127.0.0.1:8080` for the same-origin browser test; it is not part of the deployment Compose. The later owner VPS trial exercised HTTPS and the fixed scenarios. |
| Immutable fallback | Repository commit `46e97c160963bf094f04d3d9eb4319b61c435441`, API `dac8c64c314bb362c6254825c65640ba732ca168`, web `d8a6d359bf909872ebfe48d52dfe5d8980c2c68b` | The previously validated Git Compose candidate. This ref remains unchanged. Its old web source does not contain the refreshed review screen. |

The candidate Dockerfiles fetch public **exact commit SHAs** and verify `FETCH_HEAD`.
The Python, Node, Nginx, and uv base images are digest-pinned, and dependency locks
are consumed. Runtime needs no model provider or secret. Builds need HTTPS access
to GitHub, package registries, and base-image registries.

To reproduce the Git candidate on a disposable machine, from `ci/at-279` run:

```sh
docker compose -f coolify-compose.yaml config --quiet
docker compose -f coolify-compose.yaml build
docker compose -f coolify-compose.yaml up --no-build -d
python3 verify_coolify_git.py
docker compose -f coolify-compose.yaml down -v --remove-orphans
```

This default Compose publishes no host port. The candidate's CI workflow created a
temporary loopback overlay for browser testing and removes the disposable stack.

## Historical owner handoff procedure

1. In the intended `estimate-agent → production` project/environment, create a
   **Public Repository Application** from `https://github.com/oicrruf/estimate-api.git`
   with the **Docker Compose** build strategy. Do not use **Docker Compose Empty**:
   that mode lacks the Git checkout needed by the Dockerfiles and local `COPY`
   instructions. Do not enable automatic deployment or previews.
2. Select the reviewed **full commit SHA** `daea2b50efc1b3658ddabcbc1872100e14c62b1a`,
   not a moving branch. Use Base Directory `/ci/at-279` and Docker Compose Location
   `/coolify-compose.yaml` relative to that directory. Confirm the selected file
   contains the two source pins in the table. If the installed UI cannot pin a
   commit, stop and resolve that control before deployment. The proposed UI or API
   path for pinning is not verified here.
3. Inspect the **generated** Compose before any authorized deploy. Keep Raw Compose
   disabled unless its generated proxy/network effects are understood. Only `web`
   should receive the approved HTTPS demo route at internal port `8080`; `api` and
   `seed` must have no domain or host `ports:`. Confirm the private `backplane`,
   `api`'s read-only `/data`, the dedicated `synthetic_store` volume, one-shot seed,
   resource limits, and absence of Docker socket or privileged access. Apply the
   owner's access policy before any link is shared.
4. If deployment is separately authorized, check Deployment Logs for the selected
   repository SHA and Dockerfile `FETCH_HEAD` pins. Check seed creation/reuse and API
   health without disclosing logs or data. Through the approved HTTPS demo route,
   test `/demo`, the five technical cases, and `/demo/review` with its eight,
   missing-measurement, and changed-ten synthetic cases. Verify API and seed have no
   direct public route. These steps were written before the owner trial; they
   remain a checklist for any later release, not a record of its execution.

For rollback, retain the last approved release and its volume identity in the
owner's change record. If the refreshed candidate fails, the owner can select the
immutable repository commit `46e97c160963bf094f04d3d9eb4319b61c435441`
and recheck the older five-scenario demo. Its source pins are fixed as shown above;
rollback is a separate authorized action, not a CI side effect. Do not discard or
migrate a persistent volume automatically.

The [AT-279 local validation guide](README.md) contains exact CI and disposable
Compose commands. The uninstalled [deployment workflow proposal](coolify-deploy-proposal.yml)
is a separate future design; it does not deploy this candidate.

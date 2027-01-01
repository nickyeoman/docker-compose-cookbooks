# Scan Images with Trivy in Gitea Actions

[Trivy](https://trivy.dev/) checks container images for known vulnerabilities and leaked secrets. This workflow builds your image, scans it, and pushes it to Gitea's registry only if the scan passes.

## Before you start

You need a [Gitea runner](https://docs.gitea.com/usage/actions/quickstart) whose jobs can use Docker. To check, run `docker version` as a step in any workflow: it should show both a client and a server.

A runner with Docker access has root access to its host. Only let people you trust run workflows on it, and keep it off the server that runs Gitea if you can.

## 1. Create a token

Gitea's built-in job token can't publish packages, so make your own:

1. Go to your user **Settings → Applications** and generate a token with **package: Read and Write**. Leave everything else at no access.
2. In the repository, go to **Settings → Actions → Secrets** and add:

   | Secret | Value |
   |---|---|
   | `REGISTRY_USER` | your Gitea username |
   | `REGISTRY_TOKEN` | the token |

## 2. Add the workflow

Save this as `.gitea/workflows/build.yaml` in the repository that has your `Dockerfile`. Change `REGISTRY` and `IMAGE`. The image name must be all lowercase.

```yaml
name: Build, scan and push

on:
  push:
    branches: [main]
  pull_request:

env:
  REGISTRY: git.example.com
  IMAGE: git.example.com/your-user/your-app
  TRIVY_IMAGE: aquasec/trivy:0.77.0@sha256:6c905f47039ccead7e05e9c452b9a880e02d5a410d7eb6b70fa71fd9f7f54a36

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Build
        run: docker build --pull -t "$IMAGE:${{ github.sha }}" .

      - name: Install Trivy
        run: |
          id=$(docker create "$TRIVY_IMAGE")
          docker cp "$id:/usr/local/bin/trivy" /usr/local/bin/trivy
          docker rm "$id"

      - name: Show everything found
        run: trivy image "$IMAGE:${{ github.sha }}"

      - name: Stop on serious problems that have a fix
        run: |
          trivy image --exit-code 1 --severity HIGH,CRITICAL \
            --ignore-unfixed "$IMAGE:${{ github.sha }}"

      - name: Push
        if: github.event_name == 'push'
        env:
          REGISTRY_USER: ${{ secrets.REGISTRY_USER }}
          REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}
        run: |
          echo "$REGISTRY_TOKEN" | docker login "$REGISTRY" -u "$REGISTRY_USER" --password-stdin
          docker tag "$IMAGE:${{ github.sha }}" "$IMAGE:latest"
          docker push "$IMAGE:${{ github.sha }}"
          docker push "$IMAGE:latest"

      - name: Clean up
        if: always()
        run: |
          docker logout "$REGISTRY" || true
          docker image rm "$IMAGE:${{ github.sha }}" "$IMAGE:latest" || true
```

Pull requests are built and scanned but never pushed.

## 3. Scan again every week

An image that passed when you built it can have known vulnerabilities a month later. Save this as `.gitea/workflows/scan.yaml` to check the published image every Monday:

```yaml
name: Weekly image scan

on:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

env:
  IMAGE: git.example.com/your-user/your-app
  TRIVY_IMAGE: aquasec/trivy:0.77.0@sha256:6c905f47039ccead7e05e9c452b9a880e02d5a410d7eb6b70fa71fd9f7f54a36

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Install Trivy
        run: |
          id=$(docker create "$TRIVY_IMAGE")
          docker cp "$id:/usr/local/bin/trivy" /usr/local/bin/trivy
          docker rm "$id"

      - name: Scan the published image
        env:
          TRIVY_USERNAME: ${{ secrets.REGISTRY_USER }}
          TRIVY_PASSWORD: ${{ secrets.REGISTRY_TOKEN }}
        run: |
          trivy image --image-src remote --exit-code 1 \
            --severity HIGH,CRITICAL --ignore-unfixed "$IMAGE:latest"
```

If it fails, run the build workflow again. `--pull` picks up a patched base image if there is one.

## When a scan fails

1. **Update the base image** in your `Dockerfile`. This fixes most findings.
2. **Update your app's packages** if the finding is in one of them.
3. **Leaked secret?** Remove it from the image and replace the password or key. Deleting the file in a later `Dockerfile` step isn't enough, since it stays in the earlier layer.
4. **Doesn't affect you?** Add it to a `.trivyignore` file in the top folder of the repository. Give it an end date so it gets looked at again:

   ```
   # Only affects a feature we don't use
   CVE-2026-12345 exp:2027-06-30
   ```

   The weekly scan doesn't check out the repository. If you use `.trivyignore`, add `- uses: actions/checkout@v7` as its first step.

**A pass doesn't mean the base image is supported.** Old releases such as `alpine:3.15` no longer get fixes, so `--ignore-unfixed` can hide their problems. Keep the `FROM` line on a supported version.

To be stricter, remove `--ignore-unfixed` or add `MEDIUM` to `--severity`.

## Updating Trivy

The version is pinned with its digest (`@sha256:...`) on purpose. In March 2026, attackers [published a malicious Trivy release](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23) and changed existing tags of its GitHub Action. A digest can't be changed like a tag can. That is also why this guide runs Trivy directly instead of using `trivy-action`.

To update, check the [releases](https://github.com/aquasecurity/trivy/releases), then get the new digest and change `TRIVY_IMAGE` in both files:

```bash
docker buildx imagetools inspect aquasec/trivy:NEW_VERSION
```

The vulnerability list itself is downloaded fresh on every run, so an older Trivy still knows about new vulnerabilities.

## Troubleshooting

- **`Cannot connect to the Docker daemon`:** the runner's jobs don't have Docker access. See [Before you start](#before-you-start).
- **`docker: command not found`:** the runner's job image has no Docker client. Use one that does, such as `docker.gitea.com/runner-images:ubuntu-latest`.
- **`unauthorized` when pushing:** the token is missing package write access, or `IMAGE` names an owner you can't publish to.
- **Large images fail to push (413):** raise the upload limit for Gitea in NPM's Advanced tab, for example `client_max_body_size 0;`.
- **The database download fails:** it comes from a public registry and is sometimes rate limited. Run the job again.

Each push adds another image version. Set a cleanup rule in your user or organization **Settings → Packages** to remove old ones.

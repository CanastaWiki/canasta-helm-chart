# Canasta Helm chart (unmaintained)

This is the Helm chart that Canasta CLI 4.x used to run Canasta on Kubernetes,
with the files that went with it. Canasta CLI 5.x supports Docker Compose
only, so nothing here is maintained or tested. The repository is archived as a
starting point for anyone who wants to run Canasta on Kubernetes themselves.

The files are as of Canasta CLI 4.34.0, which installs the Canasta 3.6.2 image
(MediaWiki 1.43). The chart's history from the Canasta-CLI repository is kept.

The older `CanastaWiki/Canasta-Helm` repository holds an earlier chart and is
unrelated to this one.

## Contents

- `chart/`: the chart. It deploys the web, database, Caddy, Varnish, Redis,
  Elasticsearch and CrowdSec workloads for one Canasta instance, and
  optionally an Argo CD Application.
- `extras/`: files the CLI applied alongside the chart.
  - `values-template.yaml.j2`: the template the CLI rendered into each
    instance's `values.yaml`. Read it to see which values the CLI set.
  - `argocd/`: the helm-sops config management plugin and the Argo CD
    repo-server values that add it, for SOPS-encrypted secrets in a gitops
    repository.
  - `registry/`: an in-cluster image registry for locally built images, and a
    DaemonSet that makes every node's containerd trust it.
  - `traefik-externaltrafficpolicy.yaml`: keeps the real client address at the
    k3s Traefik ingress, which CrowdSec needs.
  - `nfs/`: a script with a systemd service and timer that limits an NFS
    server's exports to the cluster's nodes.
  - `check_node_resources.py`: checks that a node meets the minimum CPU,
    memory and disk.
- `ansible-reference/`: the CLI's Kubernetes Ansible tasks and playbooks, at
  their paths in the Canasta-CLI repository. They don't run on their own;
  they show how the CLI installed k3s, cert-manager and Argo CD, set up NFS or
  EFS storage, created Secrets, deployed the chart, and ran backups and
  restores.

## Using the chart

The CLI ran it on k3s `v1.34.8+k3s1` with Helm `v3.20.1`.

Before installing, create these Secrets in the instance's namespace
(`canasta-<id>`). The chart refuses to render without them.

- `<id>-db-credentials`, with keys `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`
  (the root password) and `WIKI_DB_PASSWORD`.
- `<id>-mw-secrets`, with key `MW_SECRET_KEY`.

Then install the release, with your values file applied after the chart's
defaults:

```bash
helm upgrade --install canasta-<id> chart --namespace canasta-<id> --create-namespace -f values.yaml --wait --timeout 15m
```

The CLI also applied up to five more values files: config data, sidecars,
domains, gitops checksums and the wiki database account. See
`ansible-reference/roles/orchestrator/tasks/helm_deploy.yml` for when each
one applies.

Content volumes (extensions, images, skins and public assets) use
`ReadWriteMany` claims on a multi-node cluster, so they need a storage class
that supports it, such as NFS. See
`ansible-reference/playbooks/storage_setup_nfs.yml`.

## Known problems

These were open in the Canasta-CLI repository when Kubernetes support was
removed. They are closed there as not planned, but still apply to these
files. The `k8s` label in that repository lists every Kubernetes issue.

Security:

- [Unauthenticated pushes to the in-cluster registry, and a shared image name for build-from instances](https://github.com/CanastaWiki/Canasta-CLI/issues/1641)
- [No NetworkPolicies isolate instances on a shared cluster](https://github.com/CanastaWiki/Canasta-CLI/issues/1643)
- [Unencrypted flannel VXLAN traffic, and no firewall on the cluster ports](https://github.com/CanastaWiki/Canasta-CLI/issues/1626)
- [NFS exports use `no_root_squash` and include pod CIDRs](https://github.com/CanastaWiki/Canasta-CLI/issues/1642)

Scheduling:

- [No nodeSelector, tolerations or affinity in the chart](https://github.com/CanastaWiki/Canasta-CLI/issues/1476)
- [No PodDisruptionBudgets, so a drain can evict the whole web tier](https://github.com/CanastaWiki/Canasta-CLI/issues/1478)

Running it:

- [MariaDB never starts on Ubuntu 26.04 hosts](https://github.com/CanastaWiki/Canasta-CLI/issues/2470)
- [Web pods run `update.php` at every start](https://github.com/CanastaWiki/Canasta-CLI/issues/2417)
- [Backup job kubectl image and Argo CD SOPS sidecar image not pinned together](https://github.com/CanastaWiki/Canasta-CLI/issues/2491)
- [Replacing Traefik with the HAProxy ingress controller](https://github.com/CanastaWiki/Canasta-CLI/issues/2074)
- [The pinned k3s and Helm versions need bumping](https://github.com/CanastaWiki/Canasta-CLI/issues/1380)

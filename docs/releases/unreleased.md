# Policy Core Module Release vX.Y.Z

Welcome to the latest release of `Policy` module of [SIGHUP Distribution](https://github.com/sighupio/distribution) maintained by team SIGHUP by ReeVo.

## Component Images 🚢

| Component                   | Supported Version                                                                     | Previous Version |
| --------------------------- | ------------------------------------------------------------------------------------- | ---------------- |
| `gatekeeper`                | [`v3.23.1`](https://github.com/open-policy-agent/gatekeeper/releases/tag/v3.23.1)     | `v3.23.1`        |
| `gatekeeper-policy-manager` | [`v2.1.2`](https://github.com/sighupio/gatekeeper-policy-manager/releases/tag/v2.1.2) | `v2.1.2`         |
| `kyverno`                   | [`v1.19.1`](https://github.com/kyverno/kyverno/releases/tag/v1.19.1)                  | `v1.19.1`        |

> Please refer the individual release notes to get a detailed information on each release.

## Breaking Changes 💔

### Gatekeeper kapp configuration moved to `katalog/gatekeeper/kapp`

The kapp configuration for Gatekeeper moved from `katalog/tests/kapp/` to `katalog/gatekeeper/kapp/`. The file `katalog/tests/kapp/exists.yaml` does not exist anymore.

The configuration is now in two files:

- `exists.yaml`: placeholders for the constraint CRDs that Gatekeeper creates from the default rules. Use this file only when you install `katalog/gatekeeper/rules`.
- `webhook-cert.yaml`: a rebase rule that tells kapp to keep the content of the `gatekeeper-webhook-server-cert` secret. Use this file with every Gatekeeper installation.

If you deploy the module with kapp and use the old file, change your deploy command to use the new files. The SD versions that include this release use the new files.

If you deploy the module without kapp, no action is necessary.

## Bug Fixes 🐛

- [[#150](https://github.com/sighupio/module-policy/issues/150)] **The default policies blocked the cert-manager HTTP-01 solver pod**: in the namespaces that are not excluded, an Ingress with an HTTP-01 issuer did not get its certificate. This release fixes the problem in Gatekeeper and in Kyverno:
  - The probe rules (`liveness-probe` and `readiness-probe` in Gatekeeper, `require-pod-probes` in Kyverno) do not apply to pods that a cert-manager `Challenge` owns. All the other rules apply to these pods.
  - The Gatekeeper constraint `enforce-deployment-and-pod-security-controls` accepts `runAsNonRoot: true` at the pod level. Before, it read only the value of each container and rejected pods that did not run as root. If a container sets `runAsNonRoot: false`, the constraint rejects the pod.

If you added a `customPatches` workaround for this problem, remove it. A workaround that uses the `acme.cert-manager.io/http01-solver` label lets any user skip the rules.

## Update Guide 🦮

### Process

#### Gatekeeper

To upgrade this package, you need to download this new version, then apply the `kustomize` project. No further action is required.

```bash
kustomize build katalog/gatekeeper | kubectl apply -f -
```

#### Kyverno

To upgrade this package, you need to download this new version, then apply the `kustomize` project. No further action is required.

```bash
kustomize build katalog/kyverno | kubectl apply -f -
```

# Changelog

## [3.0.0](https://github.com/bitwise-media-group/flux-manifests/compare/v2.0.0...v3.0.0) (2027-01-02)


### ⚠ BREAKING CHANGES

* **kyverno-policies:** an application signed by its own identity must replace its kyverno.io/v2 PolicyException and ClusterPolicy with a policies.kyverno.io/v1 PolicyException (policyRefs naming the ImageValidatingPolicy verify-platform-signature) and its own ImageValidatingPolicy closing over every image in its pods. See docs/reference/migrating-cel-policies.md for the order on a running cluster.
* the edge, edge-next, staging and stable tags no longer move and staging is gone: clusters must follow edge or stable through FLUX_SYNC_SEMVER/FLUX_SYNC_SEMVER_FILTER, and verify SIGNED_IDENTITY_MANIFESTS against the release workflow's identity (^https://github\.com/<org>/[^/]+/\.github/workflows/release\.yaml@refs/heads/main$), so the cluster modules must ship both before clusters take this version. make build now builds the artifacts, not the docs site (mise run docs-build).
* the artifact layout, the FluxInstance sync url and the cluster-vars contract change. Clusters sync oci://<registry>/manifests/platform (FLUX_SYNC_URL, PLATFORM_TREE) and must publish PLATFORM_COMPONENTS, PLATFORM_DOMAIN and DEX_CLIENTS; STACK_COMPONENTS, FLUX_SYNC_PATH, PATCHY_DOMAIN, PATCHY_EVALUATION, AGENT_*, CLAUDE_*, SCC_* and KUBECTL_OIDC_* are no longer read. The Gateway serves one wildcard listener (platform-tls replaces patchy-tls); routes attach by hostname from gateway-access-labelled namespaces. Applications, patchy included, deploy from their own manifest images. See README: Migrating from 3.x.
* **aws:** the aws tree now requires the SECRETS_ROLE_PREFIX cluster var -- pair with the terraform-aws-eks-flux release that registers the cluster's IRSA OIDC provider and publishes it.
* the artifact layout contract changes. There is no ./stack entrypoint any more: clusters must sync path "aws" or "google" (terraform-aws-eks-flux / terraform-google-gke-flux >= their matching feat! releases, or a manual kubectl patch fluxinstance flux -n flux-system --type merge -p '{"spec":{"sync":{"path":"aws"}}}'). The CLOUD cluster var is retired, the aws tree requires the aws module's reserved vars (OCI_PROVIDER, ARTIFACT_TAG_PROVIDER, AWS_*, DNS_ZONE_ID, GATEWAY_*) bare, and otel-collector is gone.

### Features

* **auth-proxy:** add dex SSO in front of UIs with no login ([f13f325](https://github.com/bitwise-media-group/flux-manifests/commit/f13f3259e82c08c6610c73b57411fc815aeb2022))
* **aws:** deploy the AWS Load Balancer Controller ([efd1486](https://github.com/bitwise-media-group/flux-manifests/commit/efd14860b0c2e2e77edb4cd6273a1d390a31e818))
* **aws:** elect an internal Gateway NLB via GATEWAY_NLB_SCHEME ([e7b38b4](https://github.com/bitwise-media-group/flux-manifests/commit/e7b38b4c27a53b96cca6a8182d13eb9e0f2804ed))
* **aws:** filter external-dns on both split-horizon zone ids ([3535b07](https://github.com/bitwise-media-group/flux-manifests/commit/3535b0777e1779de991bcd508a6912e4149ef004))
* **aws:** hand cilium off from terraform to flux after gateway API CRDs establish ([5a2d1d0](https://github.com/bitwise-media-group/flux-manifests/commit/5a2d1d01457c9d0d839256dac6a7b987df9f92ec))
* branch artifact verification on the KMS signing mode ([526c899](https://github.com/bitwise-media-group/flux-manifests/commit/526c8998e60942aebe09633f35bf54be201e4681))
* **cilium:** metrics, dashboards, Hubble relay and UI ([4338ec2](https://github.com/bitwise-media-group/flux-manifests/commit/4338ec29a280cf2a36d23a747b253a4fa636dc80))
* **dex:** render connectors from DEX_CONNECTORS instead of a hardcoded google entry ([9ebfbd7](https://github.com/bitwise-media-group/flux-manifests/commit/9ebfbd73b4e539759f3e48efceb5e2e4ceb9afd6))
* **dex:** run dex-client-controller beside dex ([815bb22](https://github.com/bitwise-media-group/flux-manifests/commit/815bb2267b7ce757f976ac44268019dd01a7d856))
* follow mirror-tracked image tags via per-image input providers ([9da9856](https://github.com/bitwise-media-group/flux-manifests/commit/9da985626af54a9af2b74da061534a2a4d59e2b3))
* **gateway:** install the Gateway API CRDs on aws ([7ee632d](https://github.com/bitwise-media-group/flux-manifests/commit/7ee632de72dc2fde9d1eeb903fddf025b1d90c6a))
* **gateway:** serve from an EIP-bound NLB on aws ([cc8045a](https://github.com/bitwise-media-group/flux-manifests/commit/cc8045a55320dd26a05114eaa5073575ea430994))
* **karpenter:** install karpenter and the default node capacity on aws ([3443e05](https://github.com/bitwise-media-group/flux-manifests/commit/3443e057aa5f80b8f81ef7d79f40dbe8a814bbd7))
* **karpenter:** read the namespace from KARPENTER_NAMESPACE ([62b2714](https://github.com/bitwise-media-group/flux-manifests/commit/62b27145a77164e2cde5bad47a48ab87e9cb6b9e))
* **kube-prometheus-stack:** add the kube-prometheus-stack component ([9eb5b70](https://github.com/bitwise-media-group/flux-manifests/commit/9eb5b7094bb219e6f6b58ef58ecbb214a23e1702))
* **kyverno-policies:** migrate the platform policies to Kyverno's CEL kinds ([f054363](https://github.com/bitwise-media-group/flux-manifests/commit/f054363ed85765a1da0e432ee7ff066d90dd40c0))
* **kyverno:** ship the chart's Grafana dashboard ([1bdbc5f](https://github.com/bitwise-media-group/flux-manifests/commit/1bdbc5fbe86746edb3ce1dbc9ce61e6ff908aad9))
* **patchy:** configure the egress broker and model provider via cluster vars ([a0cf97d](https://github.com/bitwise-media-group/flux-manifests/commit/a0cf97d78bda889a2389c7fcd05e5b3bd90198a1))
* **patchy:** deploy the optional evaluation controller ([b95fa58](https://github.com/bitwise-media-group/flux-manifests/commit/b95fa585850b61a4ca6538788ec79fbab81ed584))
* **patchy:** ingest Security Command Center findings ([aa7fa71](https://github.com/bitwise-media-group/flux-manifests/commit/aa7fa710dc7e026c30843ff71e0188069a9d59ae))
* port external-dns, otel-collector and the issuers to aws ([80c4314](https://github.com/bitwise-media-group/flux-manifests/commit/80c43142ffd14b8d53d77abd54d2a2ebf14e7dd9))
* publish immutable edge builds and promote releases from the release pipeline ([8871d86](https://github.com/bitwise-media-group/flux-manifests/commit/8871d86dd14ce3e5a8b458128da3b518455a02df))
* publish the platform as an entrypoint plus one image per component ([d20a47b](https://github.com/bitwise-media-group/flux-manifests/commit/d20a47b1b21fcf333d1451a372a5be83b81f2ca2))
* split the stack into per-cloud trees (aws / google / common) ([b3d165a](https://github.com/bitwise-media-group/flux-manifests/commit/b3d165a27afb80dd4dbadc07fad283878e852662))
* sync secrets from AWS Secrets Manager when CLOUD=aws ([05f6321](https://github.com/bitwise-media-group/flux-manifests/commit/05f632199573d6f313a6bd6d0e4429b43d9b50c3))


### Bug Fixes

* **aws:** serve each Route53 zone flavour with its own external-dns ([a7b804d](https://github.com/bitwise-media-group/flux-manifests/commit/a7b804d349650ee663af7518b70151c1a0235652))
* **aws:** sync secrets via IRSA instead of EKS Pod Identity ([62e773a](https://github.com/bitwise-media-group/flux-manifests/commit/62e773a603cdbd65f6bc72b3b828d5fd35087266))
* default cloud-branch secret-sync vars so strict envsubst passes cross-cloud ([2348f3c](https://github.com/bitwise-media-group/flux-manifests/commit/2348f3c5aa582f2c6026aded492d94fdf8be1a05))
* **deps:** update aws-actions/configure-aws-credentials action to v6.2.4 ([#64](https://github.com/bitwise-media-group/flux-manifests/issues/64)) ([27da7e8](https://github.com/bitwise-media-group/flux-manifests/commit/27da7e815bd7300baa75a34f84712dad8f9117c1))
* **deps:** update aws-actions/configure-aws-credentials action to v6.3.0 ([#65](https://github.com/bitwise-media-group/flux-manifests/issues/65)) ([4a82eee](https://github.com/bitwise-media-group/flux-manifests/commit/4a82eeee2e6a0a68be3022750ffb913cc0c7bc9d))
* **deps:** update bitwise-media-group/github-workflows action to v6.1.1 ([#26](https://github.com/bitwise-media-group/flux-manifests/issues/26)) ([ea1c174](https://github.com/bitwise-media-group/flux-manifests/commit/ea1c174f96111a60aee0dd8cf7c262597b990dab))
* **deps:** update bitwise-media-group/github-workflows action to v6.2.0 ([#34](https://github.com/bitwise-media-group/flux-manifests/issues/34)) ([48982ee](https://github.com/bitwise-media-group/flux-manifests/commit/48982eee4a79c64df36aa1bce87067d037d819b2))
* **deps:** update bitwise-media-group/github-workflows action to v6.3.0 ([#59](https://github.com/bitwise-media-group/flux-manifests/issues/59)) ([e8d6acc](https://github.com/bitwise-media-group/flux-manifests/commit/e8d6accf9f8f6df1989c0fff76f622a8f343b9ec))
* **deps:** update bitwise-media-group/github-workflows action to v7.0.1 ([#71](https://github.com/bitwise-media-group/flux-manifests/issues/71)) ([02a3286](https://github.com/bitwise-media-group/flux-manifests/commit/02a3286d32f46eb512a95a02fb3a8367ac53ccb9))
* **deps:** update bitwise-media-group/github-workflows action to v8 ([#72](https://github.com/bitwise-media-group/flux-manifests/issues/72)) ([7372d70](https://github.com/bitwise-media-group/flux-manifests/commit/7372d705446d1e74f4cfffd2e295881fca71d494))
* **deps:** update bitwise-media-group/github-workflows action to v8.0.1 ([#74](https://github.com/bitwise-media-group/flux-manifests/issues/74)) ([5664a1a](https://github.com/bitwise-media-group/flux-manifests/commit/5664a1af179b295584b21ae40521cf8faa072b81))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.0 ([#86](https://github.com/bitwise-media-group/flux-manifests/issues/86)) ([fd1c97e](https://github.com/bitwise-media-group/flux-manifests/commit/fd1c97ebc36a4e57cddbd1920e154cc21d217d94))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.1 ([#87](https://github.com/bitwise-media-group/flux-manifests/issues/87)) ([14c86e9](https://github.com/bitwise-media-group/flux-manifests/commit/14c86e93d0b96686fb1512910208f76a414a639c))
* **deps:** update bitwise-media-group/github-workflows action to v8.3.0 ([#103](https://github.com/bitwise-media-group/flux-manifests/issues/103)) ([a3f6439](https://github.com/bitwise-media-group/flux-manifests/commit/a3f64398f47da1563809cba42196bfd994ad6a99))
* **deps:** update bitwise-media-group/github-workflows action to v8.4.0 ([#111](https://github.com/bitwise-media-group/flux-manifests/issues/111)) ([fe40746](https://github.com/bitwise-media-group/flux-manifests/commit/fe40746d6919ce3f4bfdd0c1c427ff831e6210ee))
* **deps:** update bitwise-media-group/github-workflows action to v8.5.0 ([#117](https://github.com/bitwise-media-group/flux-manifests/issues/117)) ([1d7cb12](https://github.com/bitwise-media-group/flux-manifests/commit/1d7cb1255bec5c5bba36776c6dd5bde6c1444666))
* **deps:** update bitwise-media-group/github-workflows action to v8.5.1 ([#124](https://github.com/bitwise-media-group/flux-manifests/issues/124)) ([d03c182](https://github.com/bitwise-media-group/flux-manifests/commit/d03c1825d9ce9c9e0f160bef7c2d15f48ce10348))
* **deps:** update bitwise-media-group/github-workflows action to v9 ([#130](https://github.com/bitwise-media-group/flux-manifests/issues/130)) ([3cec64e](https://github.com/bitwise-media-group/flux-manifests/commit/3cec64e80783e2b8c5e3bca0543d76fa2e8475a2))
* **deps:** update bitwise-media-group/github-workflows action to v9.0.1 ([#137](https://github.com/bitwise-media-group/flux-manifests/issues/137)) ([cdc52c7](https://github.com/bitwise-media-group/flux-manifests/commit/cdc52c7adb0fa60aa22a59644cdb72f4cb7e364e))
* **deps:** update fluxcd/flux2 action to v2.10.0 ([#82](https://github.com/bitwise-media-group/flux-manifests/issues/82)) ([c1cf283](https://github.com/bitwise-media-group/flux-manifests/commit/c1cf283638b2f12171635930401b093669d191d2))
* **deps:** update fluxcd/flux2 action to v2.9.4 ([#27](https://github.com/bitwise-media-group/flux-manifests/issues/27)) ([d9e9c5f](https://github.com/bitwise-media-group/flux-manifests/commit/d9e9c5fccbbc9e5c7d014b88eda8ad788cff3e3b))
* **deps:** update fluxcd/flux2 action to v2.9.5 ([#56](https://github.com/bitwise-media-group/flux-manifests/issues/56)) ([0aa50e2](https://github.com/bitwise-media-group/flux-manifests/commit/0aa50e2679cfce0187b2cdb696e28c4fdfd8be4e))
* **deps:** update fluxcd/flux2 action to v2.9.6 ([#67](https://github.com/bitwise-media-group/flux-manifests/issues/67)) ([b37d0e6](https://github.com/bitwise-media-group/flux-manifests/commit/b37d0e6bf1391bfebde3fd985ca7851e0b343e06))
* **deps:** update sigstore/cosign-installer action to v4.1.3 ([#94](https://github.com/bitwise-media-group/flux-manifests/issues/94)) ([5aa3cb5](https://github.com/bitwise-media-group/flux-manifests/commit/5aa3cb5c0e7e7c888dc64fb4a3df25b693bf9ac2))
* **flux-web:** admit each cloud's gateway data plane to the web UI ([697e8ae](https://github.com/bitwise-media-group/flux-manifests/commit/697e8ae57af326c513b3197c9551a78556fe123a))
* **flux-web:** label flux-system for gateway access from the FluxInstance ([402a478](https://github.com/bitwise-media-group/flux-manifests/commit/402a4782c1011208d70dd2606966d32ee7c37221))
* **flux-web:** probe the operator's readiness port, not the SSO UI ([1c6473f](https://github.com/bitwise-media-group/flux-manifests/commit/1c6473f1e9544e25a0ae6b2151583ab2b650ed04))
* **flux:** gate off helm-controller chart digest tracking ([91b1979](https://github.com/bitwise-media-group/flux-manifests/commit/91b1979ad1364980b14bccab5e7d4c36262b9fe6))
* **flux:** substitute cluster-vars into the sync Kustomization ([de9503b](https://github.com/bitwise-media-group/flux-manifests/commit/de9503b06a9bfe131bf59743e84decc12c60fe85))
* **gateway:** apply the Gateway API CRDs from the gateway image ([5e92830](https://github.com/bitwise-media-group/flux-manifests/commit/5e92830f1e8356f990208e52bc4a39e8d0641c79))
* **gateway:** describe the private NLB's subnets as terraform's internal subnets ([06b8c77](https://github.com/bitwise-media-group/flux-manifests/commit/06b8c7734e860246fb426c3ed259b6a8dfac45af))
* **kyverno-policies:** skip GKE's regional Artifact Registry mirrors ([0d756c3](https://github.com/bitwise-media-group/flux-manifests/commit/0d756c3802d17a5f4727aa74c8641ab682a8cecc))
* **publish:** pre-create pull dirs and quieten cosign signing ([f5779eb](https://github.com/bitwise-media-group/flux-manifests/commit/f5779eb712e65e01ef0d9b9a9352ed062c8ed7f0))
* read cluster vars inline in ResourceSet templates ([a78c07d](https://github.com/bitwise-media-group/flux-manifests/commit/a78c07d67da0d2cff08588ba2b957cce604ca036))
* render the optional tier on aws without the google-only cluster vars ([f08778b](https://github.com/bitwise-media-group/flux-manifests/commit/f08778bd5bcb54d8e4783b824a9330996bfcb20f))
* substitute the RSIP type from ARTIFACT_TAG_PROVIDER ([3f931fe](https://github.com/bitwise-media-group/flux-manifests/commit/3f931fe3e3b73eeed59c7648162ded41bbaf0149))

## [2.0.0](https://github.com/bitwise-media-group/flux-manifests/compare/v1.0.0...v2.0.0) (2026-07-26)


### ⚠ BREAKING CHANGES

* **patchy:** the patchy chart floor moves from 0.5.0 to 0.7.0; a cluster pinning PATCHY_SEMVER below that will fail schema validation on the agent.runners block.
* **rbac:** the devops subject group no longer holds cluster-admin; enrol cluster administrators in the admins group (RBAC_GROUP_ADMINS) instead.

### Features

* **ci:** publish edge channel on every merge to main ([136c4e1](https://github.com/bitwise-media-group/flux-manifests/commit/136c4e1c5682e241536923f5bfdc494850833eb5))
* **dex:** deploy dex as the platform OIDC provider ([1cc8c12](https://github.com/bitwise-media-group/flux-manifests/commit/1cc8c12a1e484ed423bdd38c895a6f9a31bf3283))
* **flux-web:** put the Flux status web UI behind dex on its own hostname ([ac975ef](https://github.com/bitwise-media-group/flux-manifests/commit/ac975ef8c613a17ecc98b90c48a878710a4884cf))
* **flux:** manage flux itself from the stack ([9ef920f](https://github.com/bitwise-media-group/flux-manifests/commit/9ef920f563ef44172c42cce6f698b8013ea68df6))
* **gateway:** serve the integrations, status, dex and flux hostnames ([281fb10](https://github.com/bitwise-media-group/flux-manifests/commit/281fb10e92ebbf092bbb145100a9a6f160a08d77))
* **kyverno-policies:** trust patchy's release identity for its ghcr images ([063c7dd](https://github.com/bitwise-media-group/flux-manifests/commit/063c7ddc54513285427061256e1c87c28a60525b))
* **patchy:** deploy patchy with Secret Manager-synced credentials and a mocked CMDB ([48ec9be](https://github.com/bitwise-media-group/flux-manifests/commit/48ec9be528c5f59086c976dfeaeaabb4b0c5f8c5))
* **patchy:** deploy the 0.4.0 CRD stack and the status page behind dex ([8e48c3a](https://github.com/bitwise-media-group/flux-manifests/commit/8e48c3a57ed76a229fac1ccba289c9aac53cd1c4))
* **patchy:** let the agent egress dialect resolve per cluster ([b27e3dc](https://github.com/bitwise-media-group/flux-manifests/commit/b27e3dcfdf55ccbded93702141bdb38a48dd4417))
* **patchy:** move to the per-harness agent runner surface ([d9e5581](https://github.com/bitwise-media-group/flux-manifests/commit/d9e55818f6032fecfe0a284443516663ecf12779))
* **patchy:** run every controller at info log level ([8d1f2db](https://github.com/bitwise-media-group/flux-manifests/commit/8d1f2db0c9cfa14b9f3efce693682f5c8b939b61))
* **patchy:** split the Integration/Forge CRs into the patchy-config chart ([0990de6](https://github.com/bitwise-media-group/flux-manifests/commit/0990de6ad9f38234685557670aed21205d57c6f4))
* **rbac:** bind admins to cluster-admin and drop devops to edit ([498be32](https://github.com/bitwise-media-group/flux-manifests/commit/498be323a30acec6f41b03fee62d9cd4ee1846da))
* **rbac:** bind Google Groups to cluster RBAC via a templated ResourceSet ([9b0656b](https://github.com/bitwise-media-group/flux-manifests/commit/9b0656b0ae2e115b5fef9e50c86f84ea6060dee2))
* **secrets:** prefix Secret Manager container names with SECRET_PREFIX ([e98a9bc](https://github.com/bitwise-media-group/flux-manifests/commit/e98a9bc428e503f40f2d92839d0f407bbfef14d3))
* **stack:** elect the optional tier (dex, flux-web, patchy) via STACK_COMPONENTS ([e758bbb](https://github.com/bitwise-media-group/flux-manifests/commit/e758bbbb01c99580004b0cb19016b9fc6ec2d277))


### Bug Fixes

* **ci:** log in to the registry with docker login, not flux oci login ([80dfe9a](https://github.com/bitwise-media-group/flux-manifests/commit/80dfe9a3395a051a307abcf30b9193c52711d350))
* **components:** reorder semver defaults so post-build output stays valid YAML ([8e52a83](https://github.com/bitwise-media-group/flux-manifests/commit/8e52a8360d8e9c7e74e4c6051144cc16fc4e9df4))
* **flux:** single-quote issuer in FluxInstance verify patch ([feaae54](https://github.com/bitwise-media-group/flux-manifests/commit/feaae544b2a2112413212129b36d6796eea72021))
* **kyverno-policies:** add rekor url to keyless attestors ([e611b3d](https://github.com/bitwise-media-group/flux-manifests/commit/e611b3d9b6f7b18bf2d55c3458b22158ac6aacd4))
* **kyverno-policies:** disable digest mutation to keep the policy valid under Audit ([6c6bc2a](https://github.com/bitwise-media-group/flux-manifests/commit/6c6bc2a13257f3e0f984a4c35dc18405d42cbf66))
* **kyverno-policies:** verify patchy images as sigstore bundles from the shared workflow identity ([b328d1e](https://github.com/bitwise-media-group/flux-manifests/commit/b328d1ebc418f20762ece26a84c573b840187710))
* **kyverno-policies:** verify patchy images via the legacy cosign path ([cc77c6d](https://github.com/bitwise-media-group/flux-manifests/commit/cc77c6df6652d2b384bc666ef6c4d0be92c66408))
* **kyverno:** verify the sigstore bundle format cosign v3 actually signs ([0e2d772](https://github.com/bitwise-media-group/flux-manifests/commit/0e2d77292a8f15819281ee41075c1bee01a7c543))
* **patchy:** point the gateway health check at /readyz ([a465931](https://github.com/bitwise-media-group/flux-manifests/commit/a4659314a92aa622baa727307c53cc9ba3b95b14))
* **patchy:** reorder the semver default so post-build substitution yields valid YAML ([60be918](https://github.com/bitwise-media-group/flux-manifests/commit/60be918d714de2981c5e275df7041fc2168dec83))
* set flux-operator image to use the platform registry ([2a9c734](https://github.com/bitwise-media-group/flux-manifests/commit/2a9c734af8873d736dfb1bafa6c97f2aaf3716e7))

## 1.0.0 (2026-07-17)


### Features

* GKE platform stack synced as a signed OCI artifact ([6f26a72](https://github.com/bitwise-media-group/flux-manifests/commit/6f26a72b46a28fb73ecf0b886182ac6f91f2e4e5))


### Bug Fixes

* **ci:** read the publisher SA from GCP_MANIFEST_PUBLISHER_SA ([fd6c724](https://github.com/bitwise-media-group/flux-manifests/commit/fd6c724a4806c4e320f9f584822175f66790d3d8))

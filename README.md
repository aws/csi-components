# Components for CSI

[![Push Staging Images](https://github.com/aws/csi-components/actions/workflows/release.yaml/badge.svg?event=push)](https://github.com/aws/csi-components/actions/workflows/release.yaml)
[![AWS Janitor](https://github.com/aws/csi-components/actions/workflows/janitor.yaml/badge.svg)](https://github.com/aws/csi-components/actions/workflows/janitor.yaml)
[![Renovate](https://github.com/aws/csi-components/actions/workflows/renovate.yaml/badge.svg)](https://github.com/aws/csi-components/actions/workflows/renovate.yaml)

## Overview

This repository contains the tooling used to build minimal Amazon Linux based versions of the [Kubernetes CSI Sidecars](https://kubernetes-csi.github.io/docs/sidecar-containers.html) (and other related components such as the Kubernetes CSI `snapshot-controller` image).

These images are used in the official releases of the [EBS CSI Driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/) versions `v1.45.0` and later.

## Images

The released images are hosted on the [`csi-components` ECR Public Registry](https://gallery.ecr.aws/csi-components).

| Project | Latest Released Version | Image Pull URI |
| ------------- | ------------- | ------------- |
| [external-attacher](https://github.com/kubernetes-csi/external-attacher) | v4.13.1-eksbuild.1 | `public.ecr.aws/csi-components/csi-attacher:v4.13.1-eksbuild.1` |
| [node-driver-registrar](https://github.com/kubernetes-csi/node-driver-registrar) | v2.18.1-eksbuild.1 | `public.ecr.aws/csi-components/csi-node-driver-registrar:v2.18.1-eksbuild.1` |
| [external-provisioner](https://github.com/kubernetes-csi/external-provisioner) | v6.4.1-eksbuild.1 | `public.ecr.aws/csi-components/csi-provisioner:v6.4.1-eksbuild.1` |
| [external-resizer](https://github.com/kubernetes-csi/external-resizer) | v2.3.1-eksbuild.1 | `public.ecr.aws/csi-components/csi-resizer:v2.3.1-eksbuild.1` |
| [external-snapshotter](https://github.com/kubernetes-csi/external-snapshotter) | v8.7.1-eksbuild.1 | `public.ecr.aws/csi-components/csi-snapshotter:v8.7.1-eksbuild.1` |
| [livenessprobe](https://github.com/kubernetes-csi/livenessprobe) | v2.20.1-eksbuild.1 | `public.ecr.aws/csi-components/livenessprobe:v2.20.1-eksbuild.1` |
| [external-health-monitor](https://github.com/kubernetes-csi/external-health-monitor) | v0.19.0-eksbuild.7 | `public.ecr.aws/csi-components/csi-external-health-monitor-controller:v0.19.0-eksbuild.7` |
| [snapshot-controller](https://github.com/kubernetes-csi/external-snapshotter) | v8.7.1-eksbuild.1 | `public.ecr.aws/csi-components/snapshot-controller:v8.7.1-eksbuild.1` |
| [volume-modifier-for-k8s](https://github.com/awslabs/volume-modifier-for-k8s) | v0.10.0-eksbuild.1 | `public.ecr.aws/ebs-csi-driver/volume-modifier-for-k8s:v0.10.0-eksbuild.1` |

### Image Signing

Official AWS-published images in ECR Public from this repository are signed with [cosign](https://github.com/sigstore/cosign). The public key is [`csi-components-images.pub`](./csi-components-images.pub).

Example verification of an image:

```
$ cosign verify --key csi-components-images.pub public.ecr.aws/csi-components/csi-attacher:v4.13.1-eksbuild.1 >/dev/null

Verification for public.ecr.aws/csi-components/csi-attacher:v4.13.1-eksbuild.1 --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The signatures were verified against the specified public key
```

### FIPS

The binaries are built with Go's certified FIPS 140-3 cryptographic module. The images set FIPS mode off by default. Set `GODEBUG=fips140=on` on a container to enable FIPS mode for that container.

## Building

### Dependencies

The following dependencies are required to build:
- `yq`: https://github.com/mikefarah/yq
- `git`: https://git-scm.com/downloads
- `docker` and `docker buildx`: https://docs.docker.com/get-docker/ and https://github.com/docker/buildx#installing
- `make`
- `go`: https://go.dev/doc/install (only if building binaries locally or reporting licenses)
- `go-licenses`: https://github.com/google/go-licenses (only if reporting licenses)

### `make all`

`make all` will build all of the binaries that are used in each image, but not the images themselves.

`make bin/PROJECT` may be used to build an individual binary.

### `make all-images`

`make all-images` will build and push all images provided by this project. The `REGISTRY` environment variable can be used to set the destination registry.

`make image/PROJECT` may be used to build and push an individual image. `make setup-ecr` can be used to automatically setup ECR repositories for testing.

### `make all-trivy`

`make all-trivy` will use the [Trivy vulnerability scanner](https://github.com/aquasecurity/trivy) to scan for vulnerabilities in the built image and binaries.

`make trivy/PROJECT` will scan only a single project's image.

### `make e2e/TEST`

`make e2e/TEST` will run E2E tests using the [AWS EBS CSI Driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/). The `TEST` to run is equivalent to the target passed to `make` in the EBS CSI Driver repo (e.g. `make e2e/test-e2e-external`).

### `make licenses/PROJECT`

`make licenses/PROJECT` will output all the licences used by the Golang projects built for these images.

## Contributing and Security

See [CONTRIBUTING.md](CONTRIBUTING.md) for more information.

## License

The build tooling in this repository is licensed under the [Apache License 2.0](./LICENSE). Sub-projects and dependencies have their own licenses, see above section on `make licenses/PROJECT`.

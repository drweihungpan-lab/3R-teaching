# Release a Docker image on Docker Hub

Status: accepted. Supersedes [0002](0002-distribute-by-git-tag-not-registry.md) in part.

## Decision

A **Release** is a Docker image on Docker Hub. One version number drives both the git tag and the image tag: the student bumps the version, tags `v0.1.0`, builds `<dockerhub-user>/<package>:0.1.0` from the template's Dockerfile, and pushes it. Others get that exact version with `docker pull` and run it with `docker run`, mounting their data folder with `-v`.

- Each student has their own Docker Hub account and pushes to their own namespace.
- Images are built for the student's own platform (`docker build` without `--platform`), to keep the command simple. *Changed 2026-11-30; previously always `linux/amd64`.* If an Apple Silicon build fails on a classmate's Windows machine with `no matching manifest`, the student rebuilds with `--platform linux/amd64`. The CI push job builds on `ubuntu-latest`, which is amd64.
- In Session 3, students push by hand. At home they **write the CI job themselves** that builds and pushes the image when a `v*` tag is pushed, using `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets. The template ships no such job. A reference solution lives only in the instructor notes.
- The git tag stays: it ties each image to a commit. The package itself still goes to no package registry (PyPI and TestPyPI remain out, as in 0002).

## Why

The course's distribution goal is that someone else gets the same result from your exact version on their own machine. An image carries the Python version and dependencies along with the code, so a partner's `docker run` on the shared synthetic data is a direct replicability check against the output the author documents and pins in their tests. It also prepares Session 4, where Compose runs the same image as an API.

ADR 0002's objections to PyPI apply less to Docker Hub:

| 0002 objection | For Docker Hub |
| --- | --- |
| Uploads are permanent | Tags and repositories can be deleted or overwritten by their owner. |
| Package names clash in one global index | Each image lives under its owner's namespace (`<user>/<package>`). |
| Account, 2FA and publisher setup inside a 40-minute block | One account, created as Session 2 homework; the CI token is take-home work, not in-class. |

Building without `--platform` keeps the first build simple, at the cost of an occasional `no matching manifest` failure when an Apple Silicon student's image is pulled on a Windows machine; the fix is a rebuild with `--platform linux/amd64`. Images pushed by CI are amd64 and run everywhere (Macs run them under emulation).

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Keep the `pip install git+…@tag` Release alongside the image | Two distribution mechanisms in one session; it remains as a single slide. |
| GitHub Container Registry | No extra account, but packages are private by default and visibility must be changed per package; Docker Hub is the name students meet elsewhere. |
| Multi-architecture images (`buildx`, QEMU) | Correct everywhere but adds manifests and slower CI; shown as what a mature image would do. |
| CI push job shipped commented out | Faster, but reduces the take-home to setting a secret; writing it teaches reading CI documentation and the failures it produces. |

## Consequences

- Session 2 homework adds Docker Desktop (`docker run hello-world`) and a Docker Hub account.
- Session 3 covers tests, CI and Docker, and ends with an assigned partner pulling and testing each image.
- Session 4 runs the same image with Compose, overriding `command:` for the API, and demonstrates the `v0.2.0` release through CI on the Reference Backend repo; groups release their own version with the API for the final project.
- Images must contain only synthetic data, since they are public.
- Docker Hub's free-tier pull limits apply; a class pulling each other's small images stays far below them.

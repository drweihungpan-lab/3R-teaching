# Session 3 instructor notes: tests, CI, and a Docker Hub Release

Students first write unit tests and one integration test for the function they added in Session 2, reach at least 60% coverage, and run them locally; then they switch on the commented-out `test-pytest` job and watch CI turn red and green. They build their image locally, push their first Release to Docker Hub, and test an assigned partner's image. The bonus, at home, is continuous delivery: a CI job they write themselves that pushes `:latest` on every merge to `main`, after the tests pass. Use the [slides](../slides/session-3.md), [guided exercise](../exercises/session-3.md), the [glossary](../../GLOSSARY.md) and [ADR 0003](../../docs/adr/0003-release-a-docker-image-on-docker-hub.md).

## Prepare before class

- Check the Session 2 check-in issue: every student has a merged PR, a `hello-world` screenshot and a Docker Hub username. Message anyone missing Docker now; they pair with a neighbour for §3 in class.
- **Pairing plan.** Pair students across groups and, where possible, across platforms (a Windows/WSL student with a Mac student), so the peer test really changes the machine. Post the pairs in a new pinned Sandbox issue **Session 3 check-in**; students post their peer-test evidence there. With an odd number, make one group of three that tests round-robin.
- The Reference Backend repo [device_analysis_demo](https://github.com/drweihungpan-lab/device_analysis_demo) has the end of Session 2 on its `feature/device-summary` branch and the end of Session 3 on `session-3` (tests, the missing-column check, `0.1.0`; no `push-latest` job, which stays private until the bonus is due). Start the demo from `feature/device-summary`: `mean_daily_count(path)` returns `{device_id: mean}`, and `device_analysis --input` prints `DEV-A 174.00`, `DEV-B 209.94`, `DEV-C 254.77` on `../3R-device-example/data/device_counts.csv`. Its template tests still import `hello_world`: keep it that way, so switching on `test-pytest` fails for real in the demo.
- Rehearse on the Reference repo: replace the two tests with the exercise's unit and integration tests, plus `tests/data/counts.csv` and the missing-column check; `make format`; `make test-all` locally; then switch on the job, open the PR, and do the controlled red and green.
- Rehearse the Release by hand: `__version__ = "0.1.0"`, merge, `git tag v0.1.0`, push the tag, `docker build -t <you>/device_analysis:0.1.0 .`, `docker login -u <you>` with a PAT, `docker push`. Pull it on a **second machine** (ideally Windows/WSL) and run it with `-v` on the shared data. Delete the rehearsal tag on Docker Hub afterwards if you want a clean live demo.
- The classroom network must allow Docker Hub. A `python:3.10-slim` base pull is about 50 MB per student; pre-pull it on the instructor machine and warn students to pull it at home (`docker pull python:3.10-slim`).
- Prepare the "works locally" demo for the CI failures slide: a test that reads `../3R-device-example/data/device_counts.csv` passes locally and fails in CI with `FileNotFoundError`.

## 170-minute run sheet

| Clock | Mode | Slides | Delivery |
| --- | --- | --- | --- |
| 0–8 | Why test | Today's Plan; Why Test? ×2 | Tests first, CI after: nothing about CI until 36. Tests state expectations written down in advance; a test guards behavior, it is not a proof. |
| 8–18 | Unit vs integration | Unit Tests: One Function, Tiny Input; Integration Tests: The Whole Command; Which One Fails? | The template's two tests call the same function: they are not a real unit/integration pair. |
| 18–28 | pytest | pytest Finds Your Tests; One Test, Many Cases; Exact or Approximate?; Invalid Input Must Fail Clearly | Live on the Reference repo, locally: `make test-pytest`, see the `ImportError`. Point at the template's own `parametrize`; the `[0, 0, 3]` case would catch the Stage 4 cleanup. Add the missing-column test and its two-line check. |
| 28–36 | TDD and coverage | Test-Driven Development: Test First; TDD in Practice: One Day, Two Rows; Coverage: Which Lines Ran? | Live: write the same-date test first, `pytest -k same_date` red (6.67, not 10), sum per device and date, green, then `make test-all`. Ask whether summing is the right rule. Show the coverage TOTAL line: target 60%, unit tests only. |
| 36–44 | CI | Stage 5: CI Catches the Cleanup; What CI Needs | The device example's "cleanup" PR failing CI. Then read `github_actions.yml` top to bottom and switch on `test-pytest`. |
| 44–50 | Why CI fails | Why CI Fails (1/2) and (2/2); Secrets Stay Out of the Repo | A real failure, lint, works-locally (uncommitted file, missing requirement, path outside the repo), secrets. Show the prepared path failure. |
| 50–60 | Break | | 10 minutes. |
| 60–72 | Image vs container | Image and Container; Read the Template's Dockerfile | The Dockerfile is the instructions, the image the frozen result (Python, dependencies, package), a container a running copy. |
| 72–84 | Build and run | `docker build`; `docker run -v`: Give It Your Data | Build live; run `--help`, then on the shared data with `-v`. |
| 84–96 | Release | One Version, Three Places; Log In with a Token; Push to Docker Hub | `__version__` → `v0.1.0` → `:0.1.0`; create a PAT on Docker Hub, `docker login -u`, `docker push`; show the Docker Hub page. |
| 96–106 | Demo | Demo: A Classmate Pulls It; The Peer Test Is Replicability | A student pulls your image on their laptop and reads the output aloud; compare with the README. |
| 106–110 | Mature path | Optional: What a Mature Release Adds | PyPI, multi-arch, and `pip install git+…@v0.1.0` in one slide; not done in this course. |
| 110–170 | Hands-on | Hands-On; Prepare for Session 4 | [Exercise](../exercises/session-3.md) §§1–4: tests locally (15), CI with the PR and red → green (15), build/tag/push (20), peer test (10). §4 may finish at home; the §5 CD bonus is at home. |

## Cues and expected observations

- TDD step: before the fix, `pytest -k same_date` fails with `assert {'A': 6.666666666666667} == {'A': 10 ± 1.0e-05}` (three rows counted as three days); after it, `1 passed`. The shared data has no repeated dates, so the three means do not change. Without the missing-column check, `pytest -k missing` fails with `KeyError` (pandas), not `ValueError`. Parametrize IDs read `test_mean_of_one_device[counts2-1]`.
- Running `make test-pytest` locally in a repo where `hello_world` was replaced: `ImportError: cannot import name 'hello_world'` in both template tests. Students who kept `hello_world` see green; they still replace the tests.
- After the exercise the Reference repo gives `7 passed` (six unit, counting each parametrize case, and one integration). The controlled failure shows `assert '176.00' in 'DEV-A  175.00\nDEV-B  210.00\n'` (the exact text depends on how the command prints).
- `docker run --rm device_analysis --help` (the local build, before login) prints the click help: the `ENTRYPOINT` is the command, so arguments after the image name go to it.
- Students build without `--platform`. If an Apple Silicon student's image fails on a Windows partner with `no matching manifest for linux/amd64`, they rebuild with `--platform linux/amd64` and push again (the exercise's troubleshooting table says so). The bonus `push-latest` job builds on `ubuntu-latest`, which is amd64.
- `make test-pytest` prints the coverage table for the unit tests only. On the Reference repo the TOTAL is 70%: the function is fully covered and the CLI script shows 0%. The integration test does not count; if a student asks why, that is the point of the Makefile line that runs `--cov` on `tests/unit` only. A student below 60% usually has a helper module or a branch with no unit test.
- The peer test on the shared data should print the same three means as the README. A **no match** is a finding, not a failure: ask what differs (a different tag, a stale local build, an unpushed change).

## Common failures

| Symptom | Cause |
| --- | --- |
| YAML error after un-commenting | Indentation changed while toggling comments. |
| `test-formatting-linting` red, tests green | Forgot `make format`; or flake8 on an unused import in the new test. |
| Integration test green locally, red in CI | `tests/data/counts.csv` not committed, or a path outside the repo. |
| `ModuleNotFoundError: pandas` in CI | pandas missing from `install_requires` or `requirements.txt` not regenerated. |
| `repository name must be lowercase` | Capital letters in the Docker Hub username or the tag. |
| `denied: requested access to the resource is denied` | Not logged in, or the tag does not start with the student's own username. |
| `docker: command not found` (WSL) | Docker Desktop's WSL integration for Ubuntu-24.04 is off. |
| `/data/...: No such file` | `-v` run from the wrong folder; the left side of `-v` must be the folder that holds the CSV. |
| Reading an old CI run | New commits start new runs; open the checks of the latest commit. |

## Reference CD job (instructor only)

Do not share this job with students; they write their own for the bonus (exercise §5). Use it to rehearse and to help a student who is stuck on a specific error. It is a third job in the template's `.github/workflows/github_actions.yml`, under `jobs:`:

```yaml
  push-latest:
    needs: [test-pytest, test-formatting-linting]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/device_analysis:latest
```

Notes for helping students:

- The workflow runs `on: [push]`, so merging a PR (a push to `main`) starts it. On feature branches `push-latest` shows as **skipped**, which is correct.
- `needs:` names jobs in the **same** workflow; a separate workflow file cannot `needs:` these test jobs, so a student who wrote `cd.yml` pushes even when tests are red.
- `:latest` is not a Release (see the glossary): it carries no version and moves with `main`. Students must not bump `__version__` or tag for the bonus.
- The username secret is used in the tag, so it must be lowercase.
- `docker/build-push-action` builds `linux/amd64` natively on `ubuntu-latest`; no QEMU or `setup-buildx-action` step is needed for a single platform.

## Rehearsal checklist

- [ ] `make test-pytest` on the Reference repo shows the `ImportError`; after the new tests, `make test-all` passes locally, and after switching on `test-pytest` both checks are green.
- [ ] The controlled failure produces red, then green on the same PR.
- [ ] `v0.1.0` is tagged, and `<you>/device_analysis:0.1.0` is on Docker Hub.
- [ ] A second machine pulls and runs the image with `-v` and prints the three means.
- [ ] Coverage TOTAL from `make test-pytest` is at least 60% on the Reference repo.
- [ ] The reference `push-latest` job is skipped on a feature branch and green on `main` in a scratch repo, with the two secrets set, and `:latest` is on Docker Hub.
- [ ] The Session 3 check-in issue exists, is pinned, and lists the pairs.

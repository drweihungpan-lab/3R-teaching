# Session 3 guided practice: tests, CI, and a Docker Hub Release

Start in class (60 minutes) and finish at home (about 2 hours). Everything happens in **your own Backend repo**, on the package you extended in Session 2. You will write unit tests and an integration test, reach at least 60% test coverage, and run them locally, then switch on CI and watch it turn red and green, build your image locally and push your first Release to Docker Hub, and test a partner's image on your machine. A bonus step automates the push with continuous delivery (CD).

**Deadline:** your tests PR merged with both checks green on `main`, your coverage line and your partner test posted, **before Session 4 starts**.

The [Reference Backend repo](https://github.com/drweihungpan-lab/device_analysis_demo) shows each step first. Replace `device_analysis` with your own `package_name`, `mean_daily_count` with your own function, and `<user>` with your Docker Hub username.

## Before you start

You need the Session 2 homework done: your PR merged, and `docker run hello-world` working.

```bash
cd YOUR-BACKEND-REPO
git switch main
git pull
source .venv/bin/activate
make install-dev
git switch -c feature/tests
```

`make install-dev` is the **editable** install with the test tools: from now on, code changes apply without reinstalling.

> Your repo and your image are public. Any data in them must be **synthetic**: never real data, personal information, or secrets.

| When | Activity | Checkpoint |
| --- | --- | --- |
| In class, 15 min | 1. Tests: unit tests with parametrize, one TDD cycle, an integration test, coverage, locally | `make test-all` passes on your laptop; coverage at least 60% |
| In class, 15 min | 2. CI: switch on the test job, PR, a controlled red, then green | Two green checks on the latest commit |
| In class, 20 min | 3. Build, tag, and push `0.1.0` | Your image is on Docker Hub |
| In class or at home, 10 min | 4. Test your partner's image | Command, output and match posted |
| Bonus, at home | 5. CD: push `:latest` on every merge to `main` | Green run on `main`; `:latest` on Docker Hub |

## 1. Tests: write and run them locally — 15 minutes

Everything in this step runs on your laptop; CI comes in step 2. First run the template's tests:

```bash
make test-pytest
```

If you replaced `hello_world` in Session 2, both template tests now fail with `ImportError: cannot import name 'hello_world'`. That is a **real failure**: the tests still describe code that no longer exists. Replace them with the two tests below.

### Unit tests: one function, tiny hand-made inputs

A unit test calls **one function** directly, with an input small enough to check by hand. In `tests/unit/test_device_analysis.py`:

```python
import pytest

from device_analysis.device_analysis import mean_daily_count


def write_counts(path, counts):
    """Write one device "A" with the given daily counts to a CSV."""
    rows = [f"A,2025-01-{day:02d},{count}" for day, count in enumerate(counts, start=1)]
    path.write_text("device_id,date,daily_count\n" + "\n".join(rows) + "\n", encoding="utf-8")
    return path


def test_mean_daily_count_per_device(tmp_path):
    path = tmp_path / "counts.csv"
    path.write_text(
        "device_id,date,daily_count\n"
        "A,2025-01-01,1\n"
        "A,2025-01-02,2\n"
        "B,2025-01-01,10\n",
        encoding="utf-8",
    )
    assert mean_daily_count(path) == {
        "A": pytest.approx(1.5),
        "B": pytest.approx(10),
    }


@pytest.mark.parametrize(
    "counts, expected",
    [
        ([1, 2], 1.5),
        ([10], 10),
        ([0, 0, 3], 1),
    ],
)
def test_mean_of_one_device(tmp_path, counts, expected):
    path = write_counts(tmp_path / "counts.csv", counts)
    assert mean_daily_count(path)["A"] == pytest.approx(expected)
```

- `tmp_path` is a fresh, empty folder that pytest gives each test, so nothing leaks between tests.
- `@pytest.mark.parametrize` runs one test body once per case. pytest reports each case on its own, so you see which one broke. The `[0, 0, 3]` case pins that zero-count days count in the mean. Add one case of your own.

Run them: `pytest tests/unit -v`.

### Invalid input must fail clearly

A CSV without a `daily_count` column should stop with a clear message, not a pandas `KeyError` from deep inside. Add the test:

```python
def test_missing_daily_count_column_is_rejected(tmp_path):
    bad = tmp_path / "bad.csv"
    bad.write_text("device_id,date\nA,2025-01-01\n", encoding="utf-8")
    with pytest.raises(ValueError, match="daily_count"):
        mean_daily_count(bad)
```

and the check, right after reading the CSV in your function:

```python
    if "daily_count" not in counts.columns:
        raise ValueError("no daily_count column in the CSV")
```

Run `pytest -k missing`: `1 passed`.

### Test first: one day, two rows (TDD)

Now add a behavior **test-first**: red, green, refactor. The rule: two rows with the same device and the same date are two partial records of **one** day, so their counts are added up.

1. **Red.** Add this test to the same file **before** changing your function:

   ```python
   def test_same_date_counts_as_one_day(tmp_path):
       path = tmp_path / "counts.csv"
       path.write_text(
           "device_id,date,daily_count\n"
           "A,2025-01-01,4\n"
           "A,2025-01-01,6\n"
           "A,2025-01-02,10\n",
           encoding="utf-8",
       )
       assert mean_daily_count(path) == {"A": pytest.approx(10)}
   ```

   Day 1 is 4 + 6 = 10 and day 2 is 10, so the mean is 10. Run `pytest -k same_date`. It fails with `assert {'A': 6.666666666666667} == {'A': 10 ± 1.0e-05}`: your function takes the mean over rows, so it counts three days. A test you have seen fail is a test that can catch a bug.

2. **Green.** Add the least code that passes: replace the last line of your function with

   ```python
       per_day = counts.groupby(["device_id", "date"])["daily_count"].sum()
       return per_day.groupby("device_id").mean().to_dict()
   ```

   Run `pytest -k same_date` again: `1 passed`.

3. **Refactor.** Tidy the names if you like, and run `pytest` to check that every test is still green. The shared data has no repeated dates, so `device_analysis --input` still prints the same means.

### An integration test: the whole command, on a committed file

An integration test runs **several parts together**: here the command-line tool, the CSV reader and your function, exactly as a user calls them. It needs a data file that CI can see, so commit a small **synthetic** CSV to `tests/data/counts.csv` (the first few rows of `device_counts.csv` are fine):

```text
device_id,date,daily_count
DEV-A,2025-01-01,170
DEV-A,2025-01-02,180
DEV-B,2025-01-01,200
DEV-B,2025-01-02,220
```

In `tests/integration/test_device_analysis_integration.py`:

```python
from pathlib import Path

from click.testing import CliRunner

from device_analysis.scripts.device_analysis_script import device_analysis_cli

DATA = Path(__file__).parent.parent / "data" / "counts.csv"


def test_command_prints_the_mean_per_device():
    result = CliRunner().invoke(device_analysis_cli, ["--input", str(DATA)])
    assert result.exit_code == 0
    assert "DEV-A" in result.output
    assert "175.00" in result.output
    assert "210.00" in result.output
```

`DATA` is built from the test file's own location, so the test works from any folder and on the CI machine. A path like `../3R-device-example/data/device_counts.csv` would pass on your laptop and fail in CI, which has no such folder.

### Run everything locally

```bash
make format
make test-all
```

`make test-all` runs the linters as well as pytest, so run `make format` first. All tests must pass on your laptop before you go on.

### Coverage: at least 60%

**Coverage** is the share of your package's lines that the tests run. `make test-pytest` prints a coverage table before its full test run. Find its last line; yours has different numbers:

```text
TOTAL                                    71     21    70%
```

Your **TOTAL must be at least 60%**. The table counts the **unit tests only** (`pytest --cov=... tests/unit`), so the integration test does not raise it, and the command-line script shows `0%`. That is expected. If you are below 60%, read which file has the most missed lines and add a unit test for it.

Coverage tells you which lines ran, not that they are right: a test with no `assert` still raises it. In the **Session 3 check-in** issue, post your TOTAL line.

Why is the mean compared with `pytest.approx` while the device names are compared exactly? Explain it to your neighbour.

## 2. CI: switch on the test job, then red and green — 15 minutes

### Switch it on

Open `.github/workflows/github_actions.yml`. The `test-pytest` job is commented out with `# `. Select its lines and toggle the comment in your editor (`Ctrl+/` or `Cmd+/`). Leave the OPTIONAL release job commented. Check that the indentation is unchanged.

### Commit and open the PR

```bash
git add .github/ src/ tests/
git commit -m "Add unit and integration tests; switch on pytest in CI"
git push -u origin feature/tests
```

Open a PR. It shows two checks, **test-formatting-linting** and **test-pytest**; wait until both are green. If a test that passed locally is red in CI, read the log: a file not committed, or a path outside the repo?

Open the **test-pytest** log and find the same coverage table: CI runs `make test-pytest` too, so its TOTAL matches your laptop's.

### A controlled red, then green

In the integration test, change `"175.00"` to `"176.00"`. Commit and push. On the PR, open the red **test-pytest** check, find the failing line, and read the output it printed. Restore the value, push again, and confirm the check turns green **on the latest commit**. Ask a classmate to review and approve the PR, then merge it and pull `main`.

## 3. Build, tag, and push your first Release — 20 minutes

A **Release** is one version number shared by a git tag and a Docker Hub image tag ([ADR 0003](../../docs/adr/0003-release-a-docker-image-on-docker-hub.md)). Anyone who pulls that image gets identical code, Python and dependencies.

1. On a branch, set the version in `src/device_analysis/__init__.py` to `__version__ = "0.1.0"`. Commit, push, open a PR, and merge it after approval.
2. Tag the merged commit on `main` and push the tag:

   ```bash
   git switch main
   git pull
   git tag v0.1.0
   git push origin v0.1.0
   ```

3. Read the template's `Dockerfile` before you build: it installs `requirements.txt`, then the package, and its `ENTRYPOINT` is your command. First build and run it **locally**, from your repo's root. This image stays on your laptop, so a short name is enough and you do not need a Docker Hub account yet:

   ```bash
   docker build -t device_analysis .
   docker run --rm device_analysis --help
   ```

   Then run it on the shared data. From the folder that contains `3R-device-example`:

   ```bash
   cd 3R-device-example
   docker run --rm -v "$PWD/data:/data" device_analysis --input /data/device_counts.csv
   ```

   `-v` mounts your `data` folder into the container as `/data`; the container cannot see your files otherwise. Docker image names must be **lowercase**.

4. Log in to Docker Hub with a **personal access token (PAT)**, not your account password:

   1. On [hub.docker.com](https://hub.docker.com/), open **Account settings → Personal access tokens → Generate new token**. Give it a name such as `laptop`, choose **Read & Write** access, and copy the token straight away: Docker Hub shows it only once.
   2. Log in, and when asked for `Password:`, paste the token. Nothing appears while you paste, which is normal.

      ```bash
      docker login -u <user>
      ```

      You should see `Login Succeeded`. Docker Desktop saves the token securely, so you log in only once per machine.

   Keep the token out of files, commits and chat messages. If it leaks, delete it on the same Docker Hub page and create a new one.

5. Back in your repo's root, build again with the **Docker Hub name**, `<user>/<package>:<version>`, and push it:

   ```bash
   docker build -t <user>/device_analysis:0.1.0 .
   docker push <user>/device_analysis:0.1.0
   ```

   The rebuild is fast because Docker reuses the cached layers from step 3. Docker Hub accepts the push only when the name starts with **your** username.

6. Add a **Release** section to your repo's README: the `docker run` command from step 3, with the image name `<user>/device_analysis:0.1.0`, and the output you expect. Open `https://hub.docker.com/r/<user>/device_analysis` and check the tag `0.1.0` is there.

| Symptom | Fix |
| --- | --- |
| `invalid reference format: repository name must be lowercase` | Use a lowercase username and package name in the tag. |
| `denied: requested access to the resource is denied` | Run `docker login`; the tag must start with **your** Docker Hub username. |
| `unauthorized: incorrect username or password` | You typed your password, or the token was not copied whole. Create a new token and log in again. |
| Your partner gets `no matching manifest for linux/amd64` | Your image was built on an Apple Silicon Mac. Rebuild with `docker build --platform linux/amd64 -t <user>/device_analysis:0.1.0 .` and push again. |
| Mac: `error getting credentials ... docker-credential-desktop` | In Docker Desktop, open **Settings → Advanced**, choose **System** and apply. Then open a new terminal. |
| `Cannot connect to the Docker daemon` | Start Docker Desktop and wait for **Engine running**. |
| `no such file or directory` for `/data/...` | Run from the folder that contains `data/`, and pass `/data/...`, not your laptop path. |

## 4. Test your partner's image — 10 minutes

Your instructor assigns you a partner. Find their Docker Hub username in the Session 2 check-in issue and the expected output in their README. On **your** machine:

```bash
cd 3R-device-example
docker pull <partner>/<package>:0.1.0
docker run --rm -v "$PWD/data:/data" <partner>/<package>:0.1.0 --input /data/device_counts.csv
```

Compare the output with your partner's README. In the Sandbox's **Session 3 check-in** issue, post one comment with:

- the exact command you ran,
- the output,
- **match** or **no match**, and what differs.

This is replicability: the same Release, on a different machine, gives the same result. If time runs out in class, finish this step at home.

## 5. Bonus: continuous delivery (CD) — at home

So far you pushed the image by hand. **Continuous delivery** pushes it for you: every time a PR is merged to `main` and the tests pass, CI builds the image and pushes it as `<user>/<package>:latest`. You write the job yourself from the documentation; the template does not ship it.

`:latest` is **not a Release**. It has no version number and changes with every merge. Your Release stays `0.1.0`, so do not change `__version__` or push new git tags in this step.

1. On Docker Hub, open **Account settings → Personal access tokens** and create a **second** token with **Read & Write** access, named for example `github-actions`. Keep it separate from your laptop token, so you can delete one without breaking the other.
2. In your GitHub repo, open **Settings → Secrets and variables → Actions** and add two repository secrets: `DOCKERHUB_USERNAME` (your username) and `DOCKERHUB_TOKEN` (the token). Never put the token in a file.
3. On a new branch, add a third job, for example `push-latest`, to `.github/workflows/github_actions.yml`. Hints:
   - It must run **only after both test jobs pass**: look up `needs:` in the GitHub Actions documentation.
   - It must run **only on `main`**, not on your feature branches: an `if:` on `github.ref` does it. The workflow already starts on every push, and merging a PR pushes to `main`.
   - Log in with [`docker/login-action`](https://github.com/docker/login-action), reading the two secrets as `${{ secrets.DOCKERHUB_USERNAME }}` and `${{ secrets.DOCKERHUB_TOKEN }}`.
   - Build and push with [`docker/build-push-action`](https://github.com/docker/build-push-action): `push: true`, `platforms: linux/amd64`, and the tag `<user>/device_analysis:latest`. Image names must be lowercase.
4. Open a PR. On the PR, the new job should show as **skipped**: it is not `main`. After approval, merge it, open the **Actions** tab and read the run on `main`: the two test jobs first, then `push-latest`. If it is red, read the log and fix the workflow in a new PR; the next merge runs it again.
5. Check that `:latest` is on Docker Hub, and in the **Session 3 check-in** issue post a link to the green run on `main` and to your Docker Hub tags page.

| Symptom | Fix |
| --- | --- |
| `push-latest` runs on your feature branch | The `if:` is missing or compares the wrong ref; on `main` it is `refs/heads/main`. |
| `push-latest` starts before the tests finish | `needs:` is missing or names a job that does not exist. |
| `Username and password required` | A secret name in the workflow does not match the one in Settings. |
| `unauthorized: incorrect username or password` | The token was copied wrongly or has only Read access; create a new one. |
| `repository name must be lowercase` | Lowercase the tag in the workflow. |

## Checkpoint

Before Session 4 starts:

- Your PR with the unit and integration tests is approved and merged, and both checks are green on `main`.
- Your coverage TOTAL is at least 60%, and you posted the line in the Session 3 check-in issue.
- `<user>/<package>:0.1.0` is on Docker Hub, and your README says how to run it and what it prints.
- You posted your partner's command, output and match in the Session 3 check-in issue, and they posted yours.
- Bonus: your `push-latest` job is green on `main`, and `:latest` is on Docker Hub.

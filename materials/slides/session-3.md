### 3R COURSE · SESSION 3
# Session 3: Tests, CI, and a Release

**Today:** Tests guard your code. CI runs them for you. A classmate runs your Release.

```notes
Today has two halves. Before the break: first tests, on the function you
wrote in Session 2, run on your laptop; then CI, which runs the same tests
on GitHub. After the break: Docker and your first Release. The day
ends with a classmate pulling your image onto their machine and checking
that it gives the same answer as yours.
```

---

### COURSE FORMAT
## Today's Plan

1. **Why test:** unit and integration
2. **pytest** and **TDD**
3. **CI,** and why it fails
4. **Image and container**
5. **Release** on Docker Hub
6. **Hands-on** and the peer test

```notes
No timings on purpose. Everything happens in your own Backend repo, on the
function you added in Session 2. Docker Desktop and a Docker Hub account
were Session 2 homework: anyone without them pairs with a neighbour for the
Docker part of the hands-on.
```

---

### WHY TEST · 1 OF 2
## Why Test? Expectations Written Down

A test calls your code with a **known input** and checks the result.

The expected value is written down **before** you run it.

```notes
A test is an expectation you wrote down in advance, from an independent
source: a hand calculation, a value you checked once and pinned. If you
copy the expected value from today's output without checking it, the test
only proves the code still does what it does.

```

---

### WHY TEST · 2 OF 2
## Why Test? A Guard on `main`

A passing test says **the behavior still holds.**

It does **not** prove your statistics are right.

> [!TIP] **Tests protect what you declared.**

```notes
Tests are about change: the next edit, the next library version, the next
teammate. They catch a behavior that changed by accident. They cannot tell
you whether the mean was the right statistic in the first place: that is
your analysis, not the test's job. The final presentation asks you to show
tests for the behavior you declared, not a correct model.
```

---

### TESTING · UNIT
## Unit Tests: One Function, Tiny Input

```python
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
```

**One function.** An input small enough to **check by hand.**

```notes
The test writes three rows: A has 1 and 2 (mean 1.5), B has 10. You can
check the answer in your head; that is the point. Unit tests are fast, and
a failure points at one place. tmp_path is a fresh,
empty folder that pytest gives each test, so tests never share files. A unit test calls one function
directly, with no command line and no real data file. When it fails, you
know exactly which function to open.

Lives in tests/unit/; copied from tests/unit/test_device_analysis.py in the
Reference repo.
```

---

### TESTING · INTEGRATION
## Integration Tests: The Whole Command

```python
result = CliRunner().invoke(
    device_analysis_cli, ["--input", str(DATA)]
)
assert result.exit_code == 0
assert "175.00" in result.output
```

The **command, the reader and your function** together, as a user runs them.

```notes
An integration test runs several parts together: click parses --input, the
CSV is read, the function runs, the output is printed. It catches what unit
tests cannot: a renamed option, a wrong import in the CLI script, a
formatting change.

DATA is tests/data/counts.csv, a small synthetic file committed to the
repo, found relative to the test file. Lives in tests/integration/.

The template's two tests are both called hello_world tests and call the
same function: they are not a real unit/integration pair. Today you replace
them.
```

---

### DISCUSSION PROMPT
## Which One Fails?

**Someone renames** `--input` **to** `--file`.

**Which test turns red: unit, integration, or both?**

```notes
Ask the room. Answer: only the integration test. The function is
unchanged, so the unit test stays green; the command line changed, so the
integration test fails with "No such option: --input".

Second question if time: someone changes the mean to a median. Both fail.
Unit tests localise a bug; integration tests prove the pieces fit.
```

---

### TOOLS · PYTEST
## pytest Finds Your Tests

```bash
make test-pytest
pytest tests/unit -q
pytest -k missing
```

Files `test_*.py`, functions `test_*`: **collected automatically.**

A failure shows **expected and actual** side by side.

```notes
Your repo has tests/unit and tests/integration; make test-pytest runs both
-q is quiet: one dot per pass, F per failure. -k selects tests by name.

Live on the Reference repo, locally: run make test-pytest and show the
ImportError: the template tests still import
hello_world, which Session 2 replaced. A real failure: the tests describe
code that no longer exists.
```

---

### TOOLS · PARAMETRIZE
## One Test, Many Cases

```python
@pytest.mark.parametrize("counts, expected", [
    ([1, 2], 1.5),
    ([10], 10),
    ([0, 0, 3], 1),
])
def test_mean_of_one_device(tmp_path, counts, expected):
    path = write_counts(tmp_path / "c.csv", counts)
    assert mean_daily_count(path)["A"] == pytest.approx(expected)
```

**One test body.** Each case **passes or fails on its own.**

```notes
parametrize runs the same test once per row of inputs. pytest reports
each case separately, e.g. test_mean_of_one_device[counts2-1], so
you see exactly which case broke. Add a case by adding a line, not a new
function. The template's own hello_world tests already use parametrize:
open them.

The [0, 0, 3] case pins that zero-count days are included in the mean
(1.0, not 3.0). That is exactly the "drop zero-count days" cleanup from the
device example: this one line would catch it. write_counts is a small
helper in the test file that writes one device's counts; it is in the
exercise.
```

---

### TOOLS · TOLERANCE
## Exact or Approximate?

```python
assert means["A"] == pytest.approx(1.5)
```

**Exact:** device names, counts, dates, order.

**Approximate:** calculated decimals, such as means.

> [!TIP] **Say which, and why.**

```notes
Floating-point arithmetic can differ in the last digits between machines
and library versions. 0.1 + 0.2 == 0.3 is False in Python. pytest.approx
allows a tiny relative difference (1e-6 by default); rel=0.02 would allow
2%. Whatever you choose, say why in the test name or a comment.

This is an engineering rule, not a statistical threshold. The device
example's limit dates are whole days: compared exactly.
```

---

### TOOLS · INVALID INPUT
## Invalid Input Must Fail Clearly

```python
with pytest.raises(ValueError, match="daily_count"):
    mean_daily_count(bad)
```

Test the **bad cases** as deliberately as the good ones.

The message says **what is wrong.**

```notes
bad is a CSV without a daily_count column. Without a
check, pandas raises a KeyError deep inside; with one line in your
function, the user reads "no daily_count column in the CSV". Keep the
message free of the path: in Session 4 the same function receives an
uploaded file object, and the API adds the file name itself.

The check is two lines right after reading the CSV:
    if "daily_count" not in counts.columns:
        raise ValueError("no daily_count column in the CSV")

Next we add a behavior test-first: the next two slides.
```

---

### TESTING · TDD
## Test-Driven Development: Test First

```text
1. red       write a test for behavior
             that does not exist yet
2. green     write the least code that passes
3. refactor  tidy up; the tests stay green
```

> [!TIP] **A test you saw fail can catch a bug.**

```notes
TDD: write the test before the code. Red: the new test fails, because
the behavior is missing. That proves the test can fail; a test written
after the code may pass for the wrong reason and never notice anything.
Green: the smallest change that makes it pass. Refactor: rename, simplify,
remove duplication, with the tests as a safety net.

TDD is a working habit, not a rule for every line. It fits best when the
expected behavior is clear before you start, like a rule for repeated
dates.
```

---

### EXAMPLE · TDD
## TDD in Practice: One Day, Two Rows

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

```text
$ pytest -k same_date    red     {'A': 6.67} != {'A': 10}
$ pytest -k same_date    green   1 passed
```

```notes
Live on the Reference repo, locally. Neither the test nor the fix is in the
repo before class: type both in front of the room. The rule we declare: two rows with the
same device and date are two partial records of ONE day, so they are added
up. Day 1 is 4 + 6 = 10, day 2 is 10: the mean is 10. Today the function
takes the mean over rows, so it counts three days: (4 + 6 + 10) / 3 = 6.67.

Write the test BEFORE touching the function. Run pytest -k same_date: red,
AssertionError: assert {'A': 6.666666666666667} == {'A': 10 ± 1.0e-05}.
The test can fail, and it fails for the reason we expect. Now replace the
last line of mean_daily_count with:
    per_day = counts.groupby(["device_id", "date"])["daily_count"].sum()
    return per_day.groupby("device_id").mean().to_dict()
Run again: green. Then make test-all: everything is still green, and the
shared data gives the same three means (it has no repeated dates).

Ask the room: is summing right? Another study might keep one row, or
reject the file. The test does not decide that; it records what you
decided. Students do exactly this cycle in exercise section 1.
```

---

### TOOLS · COVERAGE
## Coverage: Which Lines Ran?

```text
TOTAL      71     21    70%
```

`make test-pytest` prints it. Your target: **at least 60%**.

Coverage shows what ran, **not** what is right.

```notes
Coverage is the share of the package's lines that the tests executed. The
template's make test-pytest runs pytest --cov on tests/unit only, so the
integration test does not count and the CLI script shows 0%. That is
expected. The Reference repo reaches 70% with the exercise's unit tests.

Nothing fails below 60%: the target is in the exercise, and students post
their TOTAL line in the check-in issue. Below 60%, read the Miss column and
add a unit test for the file with the most missed lines.

A test with no assert still raises coverage. High coverage with weak
asserts is a false comfort; the number finds untested code, it does not
grade the tests.
```

---

### FAILURE MODES · STAGE 5
## Stage 5: CI Catches the Cleanup

```text
FAILED test_limit_dates_are_pinned
3 failed, 3 passed     CI: red
```

The same "cleanup" from Stage 4 now arrives as a **pull request**.

> [!TIP] **CI catches the bug before it reaches** `main`.

```notes
Device example, Stage 5 (the 3R-device-example repo, stage-5-tests-ci).
Stage 4's package gains six tests; one pins the expected limit date for
each device on the fixed synthetic data (DEV-A 2026-06-30, DEV-B 2026-04-01,
DEV-C 2026-01-16). The "drop zero-count days" cleanup that silently changed
the dates in Stage 4 now arrives as a pull request, and CI turns red on
exactly that bug. main stays green.

This opens the CI part: your tests now exist and pass on your laptop; CI
runs them on every push. Show the demo branch demo/cleanup-drops-zero-days
and its red PR in the Actions tab.
```

---

### CONTINUOUS INTEGRATION
## What CI Needs

```text
on: push            → when
runs-on: ubuntu     → a fresh machine
checkout            → your committed files
setup-python        → Python
make install-test   → your dependencies
make test-pytest    → your tests
```

**Everything** the tests need must be **in the repo.**

```notes
Open .github/workflows/github_actions.yml and read it top to bottom. CI is
a brand-new Ubuntu machine for every push. It has nothing from your laptop:
no venv, no data folder next to the repo, no uncommitted file. It gets only
what is committed and what the workflow installs.

The test-pytest job is commented out with "# ". Select its lines and toggle
the comment (Ctrl+/ or Cmd+/). Leave the OPTIONAL release job commented.
```

---

### FAILURE MODES · CI
## Why CI Fails (1/2)

1. **A real failure:** the code broke a test.
2. **Lint:** forgot `make format`.

> [!TIP] **Read the log of the latest commit.**

```notes
These two are CI doing its job. A real failure: read the assertion, fix the
code or the test. Lint: the test-formatting-linting job runs isort, black,
flake8 and pylint; run make format and make test-all before pushing.

New commits start new runs: always open the checks of the latest commit,
not an old red run.
```

---

### FAILURE MODES · WORKS LOCALLY
## Why CI Fails (2/2): "Works on My Machine"

3. **A file not committed:** `tests/data/counts.csv`.
4. **A missing requirement:** pandas not in `setup.cfg`.
5. **A path outside the repo:** `../3R-device-example/…`

```notes
Each of these passes on your laptop and fails in CI, because CI is a fresh
machine:
3. git status before you push; untracked files are not in CI.
4. Installed by hand in your venv, but not declared: ModuleNotFoundError.
   Add it to install_requires and make update-requirements.
5. Your laptop has the 3R-device-example folder next to the repo; CI does
   not: FileNotFoundError. Commit a small synthetic copy under tests/data.

Demo the prepared path failure now.

This is replicability again: CI is the first "slightly different machine".
```

---

### SECURITY & PRIVACY RULE
## Secrets Stay Out of the Repo

> [!CAUTION] **Never commit** a password or token. Your repo is public.

CI reads secrets from **repository settings**, not from files.

```notes
Today you log in to Docker Hub by hand. In the CD bonus you write a CI job
that logs in for you; it reads DOCKERHUB_USERNAME and DOCKERHUB_TOKEN from
Settings → Secrets and variables → Actions. A token committed to a public
repo is found by bots within minutes: revoke it immediately if it happens.
```

---

### ANALOGY
## Back at the Bubble Tea Shop: Seal the Recipe

```text
the written recipe          → Dockerfile
a sealed tea kit            → image
  (tea, syrup, pearls, all measured and packed)
a cup made from the kit     → container
the central warehouse       → Docker Hub
```

**One kit, many cups.** Every cup tastes the same.

```notes
Back to the shop from Session 1. You open a branch in Hsinchu. Sending the
written recipe is not enough: their tea leaves and syrup are different. So
you send a sealed kit: every ingredient already measured and packed.

- The kit is the IMAGE. It is sealed: nobody changes it, it does nothing by
  itself sitting on the shelf, and every branch gets the identical kit.
- A cup made from it is a CONTAINER. It is live: you make it, someone drinks
  it, you throw the cup away. Making a cup never changes the kit, and one
  kit makes as many cups as you want, side by side.
- The recipe card is the Dockerfile: how to pack the kit.
- The warehouse is Docker Hub: branches order kits by name.

Ask: "If a customer spills a cup, is the kit ruined?" No: throw the cup
away (--rm) and make another from the same kit.
```

---

### TOOLS · DOCKER
## Image and Container

```text
Dockerfile  → the build instructions        (recipe)
image       → Python + dependencies +       (sealed kit)
              your package, frozen
container   → a running copy of the image   (one cup)
```

**Image:** sealed, on disk, never changes.
**Container:** running, temporary, made from an image.

```notes
Now the same thing in Docker words. docker build follows the Dockerfile
once and freezes the result into an image: Python, your dependencies and
your package. docker run starts a container from the image: a running copy
that disappears when it stops (--rm). Run docker run twice and you get two
containers from one image; neither changes the image.

Quick check: docker images lists your kits; docker ps lists the cups being
made right now.

The venv froze your packages on one laptop. The image freezes the Python
too, and travels.
```

---

### TEMPLATE ANATOMY · DOCKERFILE
## Read the Template's Dockerfile

```text
FROM python:3.10-slim
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY setup.cfg pyproject.toml ./
COPY src src/
RUN pip install .
ENTRYPOINT ["device_analysis"]
```

The **same install order** as your venv.

`ENTRYPOINT` is **your command.**

```notes
You do not write a Dockerfile today: the template already has one. Read it
line by line. It installs exactly as you did in Session 2: pinned
requirements first, then the package. That is why we used pip install .
without -e.

ENTRYPOINT means: running the container runs your command. Anything after
the image name in docker run is passed to it as arguments, like --input.
```

---

### TOOLS · DOCKER BUILD
## `docker build`: First on Your Laptop

```bash
docker build -t device_analysis .
docker run --rm device_analysis --help
```

`-t` names the image. **Local only:** no account needed yet.

Lowercase only.

```notes
Run it live on the Reference repo. The final "." is the build context: the
folder Docker reads the Dockerfile and files from. .dockerignore keeps
tests/ and build files out.

This first build stays on your laptop, so a short local name is enough:
check it builds and runs before you touch Docker Hub. Image names must be
lowercase, or you get "repository name must be lowercase".
```

---

### TOOLS · DOCKER RUN
## `docker run -v`: Give It Your Data

```bash
cd 3R-device-example
docker run --rm -v "$PWD/data:/data" \
  device_analysis \
  --input /data/device_counts.csv
```

The container **cannot see your files.**

`-v` mounts a folder: **yours : inside.**

```notes
Left of the colon: a folder on your machine. Right: where it appears inside
the container. The command inside the container reads /data/..., not your
laptop path. Run it from the folder that contains data/.

Expected on the shared data: DEV-A 174.00, DEV-B 209.94, DEV-C 254.77.
--rm removes the stopped container afterwards.
```

---

### RELEASE · VERSION
## One Version, Three Places

```text
__version__ = "0.1.0"     → the code
git tag v0.1.0            → the commit
<user>/pkg:0.1.0          → the image
```

> [!TIP] **One number ties code, commit and image together.**

```notes
A Release in this course: one version number, shared by the git tag and the
Docker Hub image tag (GLOSSARY.md, ADR 0003). Bump __version__ in a PR,
merge it, tag the merged commit on main, push the tag, then build and push
the image with the same number.

Anyone who pulls :0.1.0 gets identical code, Python and dependencies.
Never reuse a version for different code: bump it.
```

---

### SECURITY · TOKEN
## Log In with a Token

```bash
docker login -u <user>
Password:   ← paste your token
```

Docker Hub → **Account settings → Personal access tokens**, **Read & Write**.

> [!CAUTION] **Never commit a token.** Leaked? Delete it.

```notes
Docker Hub wants a personal access token (PAT), not the account password.
Generate one under Account settings, Personal access tokens, with Read &
Write access, because pushing writes. Copy it at once: Docker Hub shows it
only once.

Nothing appears while you paste the token: that is normal. Login Succeeded
means Docker Desktop has stored it, so you log in once per machine.

A token is a password with a narrower scope: keep it out of files, commits
and chat. If one leaks, delete it on the same page and make a new one. In
the CD bonus you make a second token for GitHub Actions.
```

---

### RELEASE · PUSH
## Build and Push to Docker Hub

```bash
docker build -t <user>/device_analysis:0.1.0 .
docker push <user>/device_analysis:0.1.0
```

The Docker Hub name is **user / package : version.**

> [!CAUTION] **Synthetic data only.** Images are public.

```notes
Now that you are logged in, build again with the full name: your Docker Hub
username, the package, and the version. The rebuild is fast, because Docker
reuses the cached layers from the local build. Docker Hub only accepts a
push to a name that starts with your own username.

docker push uploads the layers; the first push creates the repository,
public by default.

Show the Docker Hub page: hub.docker.com/r/<user>/device_analysis, with the
tag 0.1.0. Unlike PyPI, you can delete or overwrite a tag, and the name is
under your own namespace, so nobody clashes.
```

---

### EXAMPLE · LIVE DEMO
## Demo: A Classmate Pulls It

```bash
docker pull <user>/device_analysis:0.1.0
docker run --rm -v "$PWD/data:/data" \
  <user>/device_analysis:0.1.0 \
  --input /data/device_counts.csv
```

**Their machine. My Release. Same three means?**

```notes
Ask a volunteer (ideally on Windows/WSL if you are on a Mac) to pull your
image and run it on their copy of the shared data. They read the three
means aloud; compare with the README. Same Release, different machine,
same result: replicability.
```

---

### THE THREE RS
## The Peer Test Is Replicability

1. **Repeatability:** your image, twice, your laptop.
2. **Replicability:** your image, **your partner's** laptop.
3. **Reproducibility:** an independent re-implementation. Not today.

```notes
Course definitions from GLOSSARY.md. In the hands-on you test an assigned
partner's image and post evidence in the Sandbox's Session 3 check-in
issue: the exact command, the output, and match or no match.

A "no match" is a finding, not a failure: what differs? A different tag, a
stale local build, a change that was never pushed?
```

---

### OPTIONAL · MATURE PATH
## Optional: What a Mature Release Adds

**PyPI:** `pip install` by name.

**Multi-arch:** one image, several CPUs.

**A git tag:** `pip install git+…@v0.1.0`, without Docker.

```notes
Not done in this course; know they exist.
- PyPI: a public, permanent package index. Names clash and uploads cannot
  be reused, which is why we do not publish student packages there
  (ADR 0002, 0003).
- Multi-arch: docker buildx with several --platform values builds one name
  for amd64 and arm64.
- pip install "git+https://github.com/OWNER/REPO.git@v0.1.0" installs the
  tagged code straight from GitHub, without an image: still useful, but
  you bring your own Python.
```

---

### HANDS-ON
## Hands-On

1. **Tests:** TDD, integration, 60% coverage.
2. **CI:** switch on `test-pytest`, PR, red, then green.
3. **Release:** build locally, log in, build and push `0.1.0`.
4. **Peer test:** your partner's image.

[Exercise](../exercises/session-3.md) steps.

```notes
60 minutes: tests locally (15), CI with the PR and red then green (15), build/tag/push (20),
peer test (10). The peer test may finish at home. Pairs are in the pinned
Session 3 check-in issue; post command, output and match there.

COMMON PROBLEMS:
  - YAML indentation broken after toggling comments
  - Forgot make format: the linting check is red
  - tests/data/counts.csv not committed: green locally, red in CI
  - Capital letters in the image name
  - "denied" on push: not logged in, or the tag does not start with your
    own username
  - docker: command not found in WSL: switch on WSL integration
```

---

### NEXT SESSION
## Prepare for Session 4

**At home:** finish the exercise. **Bonus:** CD pushes `:latest` on every merge to `main`.

**Next:** the same image runs an API.

```notes
The exercise is finished at home (about 2 hours), before Session 4: tests
merged with both checks green, the coverage TOTAL and the peer test posted.

Bonus, section 5: continuous delivery. Create a second Docker Hub token,
add DOCKERHUB_USERNAME and DOCKERHUB_TOKEN as repository secrets, and add a
job to github_actions.yml that runs only on main, only after both test jobs
pass (needs, if), and pushes <user>/<package>:latest. Write it yourself
from the docker/login-action and docker/build-push-action documentation.
latest is not a Release: no version bump, no new tag.

Session 4: an API and Docker Compose. Compose runs the same image as a
FastAPI service next to the Frontend repo's page.
```

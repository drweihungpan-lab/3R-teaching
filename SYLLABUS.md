# Repeatability, Reproducibility, and Replicability

## Course overview

This practical course introduces the engineering framework and collaborative workflow used to make statistical data processing repeatable and portable. Students learn how environments, reusable Python packages, tests, code review, automated checks, APIs, and containers fit together.

The emphasis is on understanding and using the workflow. Building a sophisticated model or designing a polished interface is not the goal. One running example, the [device example](GLOSSARY.md), supports every session: synthetic daily measurement counts for medical devices, used to predict when each device reaches its usage limit. It grows through seven stages from a messy notebook to a containerized application. Groups apply the framework to their own datasets and questions in the final project.

The course uses four repositories (see [GLOSSARY.md](GLOSSARY.md) for the terms):

| Repository | Owner | Role |
| --- | --- | --- |
| This repository (3R-teaching) | Instructor | Materials only: syllabus, slides, exercises, instructor notes, glossary, decisions |
| **Sandbox** (`3R-sandbox`) | Instructor, class-wide | Session check-in issues, the device example's seven stage folders, and starter files. Nothing in it counts as final-project evidence |
| **Backend repo** | Each group, public | Created in Session 1 from the course cookiecutter; holds the group's package, command-line tool, tests, API and container setup |
| **Frontend repo** | Each group, public | The group's Streamlit CSV-upload page and its Dockerfile, built from a pinned release in the group's Compose file. The instructor's [3R-frontend](https://github.com/drweihungpan-lab/3R-frontend) is the Reference Frontend repo to follow |

## Audience and workload

- **Audience:** 20 statistics students familiar with Python functions, pandas, and basic regression.
- **Classroom time:** 13 hours 10 minutes across five sessions: four of 170 minutes and Session 4 of 110 minutes (see [session shape](#session-shape)).
- **Outside-class work:** finish the session's guided exercise at home, about two hours after each of Sessions 1–3, about six hours in total. There is no separate homework; the exercise is the outside-class work.
- **Group size:** at most three students, with one public Backend repo and one public Frontend repo per group.
- **Language:** English.

## The three Rs in this course

Terminology varies across disciplines. This course uses the definitions in [GLOSSARY.md](GLOSSARY.md).

| Principle | Course meaning | Course activity |
| --- | --- | --- |
| Repeatability | Matching results under the same conditions | Run the same pipeline twice using the same input and local environment |
| Replicability | Matching results under slightly different conditions | Pull and run a partner's Release image on your own machine, and run the same code locally and in Docker, then compare outputs |
| Reproducibility | Matching results under very different conditions, such as an independent simulation | Discuss conceptually; an independent simulation is not required |

The practical focus is repeatability and replicability. Cleaned records and counts must match exactly. Calculated decimal values must agree within a stated numerical tolerance documented in the tests. Cross-group reproduction and new-data experiments are not required.

## Learning outcomes

By the end of the course, students should be able to:

1. Use an isolated Python environment and explain how configuration and dependencies affect execution.
2. Collaborate through feature branches, descriptive commits, pull requests, and meaningful peer reviews.
3. Generate a package from a template, explain how its modules, metadata, and command-line entry point fit together, and release it as a versioned Docker image that others can pull and run.
4. Run tests for declared processing behavior and invalid inputs, and interpret local and CI failures.
5. Connect the processing package to a FastAPI service and launch it with the group's own Streamlit page using Docker Compose, explaining how the services communicate.
6. Demonstrate repeatability and replicability with explicit output comparisons.

## Session shape

Every session except Session 4 has the same shape, 170 minutes in all:

| Block | Minutes | Content |
| --- | --- | --- |
| Instruction 1 | 50 | Explanation and demonstration, opened by the device-example segment |
| Break | 10 | |
| Instruction 2 | 50 | Explanation and demonstration |
| Hands-on | 60 | Guided practice in groups |

Guided practice not finished in the 60 minutes continues at home (about 2 hours). Session 5 keeps the 170-minute length with a showcase schedule.

**Exception: Session 4** is 110 minutes (50 / 10 / 50) with no hands-on block and no exercise. It is lecture and live demonstration only; groups add the API and Compose to their Backend repo for the final project.

## Teaching approach and projects

The [device example](GLOSSARY.md) is the one dataset used in class. It is synthetic, generated with a fixed seed, and documented in the Sandbox. Each session opens with the device example's next stage. Students apply the same steps to their own package: the function they add in Session 2 reads the device example's data, and the same data carries through their tests, their Docker image, the API, and the Docker comparison, so outputs can be compared across students.

Each group will independently select its own dataset and statistical question for the final project. Topic approval is not required; groups may discuss their selected topic with the instructor. Cleaning, processing, summaries, visualization, and modeling are possible project activities. Modeling is optional, and complexity earns no additional credit.

FastAPI, a Streamlit page in the group's own Frontend repo, and Docker Compose are required parts of every group's application. Groups write both the backend and the frontend, each with its own Dockerfile; the Reference Frontend repo is the example to follow. UI polish is not graded. The [final project brief](materials/assessment/final-project.md) lists the steps.

Each student must author at least one pull request in their group's Backend repo and review at least one teammate's pull request there. Reviews must address behavior, tests, or clarity rather than provide approval alone. The instructor will inspect this evidence in each group's repository. Practice in the Sandbox does not count.

Group repositories are public. They must never contain real or sensitive data or secrets.

## Session 0: Required self-paced setup (pre-course)

**Duration:** none in class. This is a pre-course requirement, separate from the five sessions.

Students complete the [Session 0 guide](docs/session-0.md) at home: a GitHub account, a terminal (Mac Terminal, or WSL with Ubuntu 24.04 LTS on Windows), Git, an SSH key connected to GitHub, Python 3.12 and VS Code. They then check in by commenting the output of three commands on a pinned issue in the Sandbox, by **3 days before Session 1**. Session 0 does not teach commit or push. See the [instructor notes](materials/instructor/session-0.md) and the [decision record](docs/adr/0001-wsl-and-ssh-for-all-students.md).

## Session 1: Environments and packages

**Duration:** 170 minutes

**Core technologies:** Python 3.12, cookiecutter, Git clone and push.

### Topics

- Why notebooks fail: unrecorded dependencies, versions, and run order. Isolated environments are set up hands-on in Session 2.
- Package structure: modules, metadata, entry points, and the standard Python layout.
- Cookiecutter templates: generating a package structure from a template.
- Git clone and push: putting your first package on GitHub as a public repository.
- Public repositories and why no real or sensitive data belongs in them.

### Guided practice

Create a new GitHub repository. Clone the course cookiecutter template, run cookiecutter to generate your Backend repo with your group's information, commit the generated package structure, and push to your repository. Verify the push succeeded and the repo is public. No branches, pull requests, or reviews yet; these come in Session 2. Finish the exercise at home (about 2 hours).

**Progress checkpoint:** each group has created a public Backend repo containing the generated cookiecutter package template, and the initial push succeeded.

## Session 2: Environments and collaboration

**Duration:** 170 minutes

**Core technologies:** Virtual environments (`venv`), Git (`clone`, `commit`, `push`, `pull`), branches, pull requests, code review, GitHub Actions (first look).

### Topics

- Show-and-tell: what students did in the Session 1 exercise and what was difficult.
- Why a cookiecutter template rather than copying a repo: readability, shareability, and maintenance; the hyphen pitfall in `package_name`.
- The three Rs in one slide: repeatability, replicability, and reproducibility, and why a virtual environment protects replicability.
- One repo, one virtual environment: creating, activating, and checking which Python is in use; why the venv runs old code until you reinstall.
- What `pip install .` does with `setup.cfg`, and the template's `Makefile` targets (`make install`, `make install-dev`) that CI also uses.
- Why a command-line tool: anyone, any machine, CI and Docker run the same command; where the command comes from (the `console_scripts` entry point).
- Data in, data out: on a branch, the Reference Backend repo's command reads a CSV and reports the mean `daily_count` per device.
- Git in three places (working folder, local repo, GitHub): `clone`, `commit`, `push`, and `pull`.
- Why branches, and how a branch works: a label on a commit.
- Pull requests and code review on GitHub: a line comment, Approve, the author merges, everyone pulls `main`.
- Optional: a very quick look at CI, the check that runs on every push and pull request.
- Optional: a merge conflict, and how to resolve it.

### Guided practice

In your Backend repo, create one virtual environment, install the dependencies and the package the way the Dockerfile does (`pip install -r requirements.txt`, then `pip install .`), and reinstall after each code change. Then, on a feature branch, add your own function and command-line option, push, open a pull request, and post its link in the Sandbox's Session 2 check-in issue. Review a classmate's pull request (Approve plus at least one line comment), and merge your own only after approval. At home, also install Docker Desktop, run `docker run hello-world`, and create a Docker Hub account for Session 3. Finish the exercise at home (about 2 hours).

**Progress checkpoint:** before Session 3, each student has merged one approved pull request in their Backend repo, reviewed one classmate's, and has Docker working with a Docker Hub account.

## Session 3: Tests, CI, and a Docker Hub Release

**Duration:** 170 minutes

**Core technologies:** pytest, `parametrize`, `pytest.approx`, test-driven development, GitHub Actions, Docker, Docker Hub, git tags.

### Topics

- Why test: expectations written down in advance; a passing test guards behavior, it does not prove the statistics right.
- Unit tests (one function, a tiny hand-made input) versus integration tests (the whole command on a committed synthetic file).
- pytest, `pytest.mark.parametrize` for many cases in one test, explicit numerical tolerances with `pytest.approx`, and invalid input that fails with a clear message.
- Test-driven development: write the test first, see it fail (red), make it pass (green), then refactor.
- What CI needs (everything committed to the repo), switching on the commented-out test job, and why CI fails: a real failure, lint, "works on my machine" (an uncommitted file, a missing requirement, a path outside the repo), and secrets that stay out of the repo.
- Images and containers; reading the template's Dockerfile; `docker build`; logging in to Docker Hub with a personal access token; `docker run -v` to give the container data.
- A Release: one version number shared by the git tag (`v0.1.0`) and the Docker Hub image tag (`<user>/<package>:0.1.0`), pushed with `docker login` and `docker push` ([decision record](docs/adr/0003-release-a-docker-image-on-docker-hub.md)). PyPI, multi-architecture images, and `pip install git+…@v0.1.0` are shown as what a mature package would add.

### Guided practice

In your Backend repo, add one unit test and one integration test for your own function and run them locally. Then switch on the pytest job, open a pull request, and watch a controlled failing test turn CI red, then green. Tag `v0.1.0`, build your image, log in with a personal access token, and push it to Docker Hub. Pull and run an assigned partner's image on the shared data and post the command, output, and match or no match in the Sandbox's Session 3 check-in issue (this may finish at home). At home, write the CI job that builds and pushes your image when a `v*` tag is pushed, release `v0.1.1` through it, and ask your partner to re-test. Finish the exercise at home (about 2 hours).

**Progress checkpoint:** before Session 4, each student has passing local tests and green CI in their Backend repo with a reviewed pull request, `0.1.0` on Docker Hub, a partner's match evidence in the check-in issue, and a green CI push job for `v0.1.1`.

## Session 4: An API and Docker Compose

**Duration:** 110 minutes (lecture and live demonstration; no hands-on block)

**Core technologies:** FastAPI, uvicorn, Docker Compose, Streamlit (the Reference Frontend repo).

### Topics

- Hour one: adding an API to the Backend repo, with FastAPI as a regular dependency so the image contains it; the Frontend page's request and response as a contract; one processing function behind two interfaces (command line and API); running it with `uvicorn` and testing it in the browser on the `/docs` page (Swagger UI); invalid input as HTTP 422.
- Hour two: one image, two commands: Compose runs the Session 3 image with `command:` overridden to start the API, and `build: .` during development; container networking and service names such as `http://backend:8000`, readiness, and building the Frontend repo from a pinned release in Compose.
- Demonstrated on the Reference Backend repo: releasing `v0.2.0` through the CI push job, and comparing the local command, `docker run`, and the API.

### No exercise

Session 4 is watch-only. Adding the API and Compose to your Backend repo, building your own Streamlit page and its Dockerfile in a Frontend repo, a tagged Release with the API, and the local-versus-Docker comparison are part of the final project.

## Session 5: Final showcase and live engineering review

**Duration:** 170 minutes

**Format:** group demonstrations and questions about the workflow.

Each group will demonstrate its project and show the required evidence in its own Backend repo. Every student must be able to explain their contribution and participation in pull requests and reviews. Presentation timings will be arranged to fit the number of groups.

### Required demonstration and evidence

- Launch the backend and the group's own Frontend page with `docker compose up --build`.
- Show the Frontend repo: the Streamlit page, its Dockerfile, and the pinned release Compose builds.
- Upload the group's CSV data through the page, process it through FastAPI and the package, and display results.
- Explain the connection between the page, API, processing package, and container services.
- Show feature branches, descriptive commits, pull requests, and meaningful peer code reviews in the Backend repo.
- Show each student's required authored PR and review of a teammate's PR.
- Show tagged Releases on Docker Hub, the CI job that pushes them, and a partner's successful run of a Release image.
- Show passing local tests and GitHub Actions checks.
- Demonstrate input validation and explain the relevant tests.
- Demonstrate matching repeated local runs and matching local/Docker outputs using the declared comparison criteria.
- Show environment and configuration hygiene, including appropriate ignore rules and a shareable configuration example.
- Present `REFLECTION.md`: what each student learned in the course and their plan for applying it.

## Assessment policy

Assessment is **pass/fail**. All engineering requirements above must be met; there are no weighted scores. Statistical analysis correctness is not graded. Students must still demonstrate that tests and output comparisons check the processing behavior they have declared.

All assessment takes place at the final presentation. There is no separate submission, resubmission, or reassessment. The final presentation result is final. Exercises and session checkpoints support preparation for that presentation.

## Course materials and surveys

The [materials index](materials/README.md) links the Session 0 guide and instructor notes, the five editable PowerPoint decks and Markdown sources, three guided exercises, five instructor notes, surveys, and final checklist.

The [pre-course survey](materials/surveys/pre-course.md) covers prior experience, confidence, and setup readiness. The [post-course survey](materials/surveys/post-course.md) repeats relevant confidence and understanding questions and collects feedback. The surveys support course evaluation; they are not part of the pass/fail assessment.

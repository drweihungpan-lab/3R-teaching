# Final project

Build a small application around a real data use case. It has two parts: a
Python package that runs as an API (the backend) and a Streamlit page (the
frontend). Each part runs in its own Docker container, and Docker Compose
starts both with one command. You show it working on your laptop at the final
showcase in Session 5, then tell us what you learned and how you plan to use it.

The course examples show every step:

| Example | What it shows |
| --- | --- |
| [device_analysis_demo](https://github.com/drweihungpan-lab/device_analysis_demo) (branch `session-4`) | A backend repo: package, command-line tool, tests, `api.py`, `Dockerfile`, `compose.yaml` |
| [3R-frontend](https://github.com/drweihungpan-lab/3R-frontend) | A Streamlit frontend: `app.py`, `Dockerfile`, `requirements.txt`, tests |

Read them, copy their structure, and change what is specific to your data.

## 1. Form a group

- At most **3 people** per group. Working alone or in pairs is allowed.
- Agree on who does what, but everyone must author at least one pull request and
  review at least one teammate's pull request.
- Write the group members and their GitHub usernames in the backend repo's
  README.

## 2. Find a real data use case

Choose a dataset and a question that someone would actually want answered.

- **Real use case:** describe who would use the result and what decision it
  helps with, in two or three sentences.
- **Public data only.** Your repositories are public. Use open data (for
  example a government open-data portal, Kaggle, or the UCI Machine Learning
  Repository) or a synthetic file that imitates your real data. Never commit
  patient data, personal data, company data, or secrets.
- **Small is fine.** A CSV of a few hundred to a few thousand rows is enough.
  Keep a small sample of it in the repo for tests.
- **Simple processing is fine.** Cleaning, a summary per group, a trend, or a
  simple model are all acceptable. Complexity earns no extra credit.

Write down in the README: the data source and its licence, the question, the
input columns your code expects, and what the output means.

## 3. Build the backend repo as a Python package

Start from the course cookiecutter, as in Session 1, and follow
`device_analysis_demo`.

- [ ] A public **backend repo** generated from the cookiecutter template.
- [ ] One **processing function** in the package that reads a CSV (a path or a
      file object) and returns your result. It knows nothing about HTTP or
      Streamlit.
- [ ] A **command-line tool** that runs the same function on a CSV file.
- [ ] **Input validation:** missing columns, wrong types, or impossible values
      raise a clear `ValueError`.
- [ ] **Tests** with pytest: at least one unit test, one integration test on a
      committed sample CSV, and one test for invalid input. Decimal results are
      compared with `pytest.approx`.
- [ ] **CI** on GitHub Actions runs the tests on every push and pull request.
- [ ] An **API** in `api.py` with FastAPI:
  - `GET /health` returns `{"status": "ok"}`.
  - `POST /predict` takes an uploaded CSV, calls your processing function, and
    returns JSON. Invalid input returns HTTP 422 with a clear message.
- [ ] You can run `uvicorn <your_package>.api:app --port 8000` and test the API
      on `http://127.0.0.1:8000/docs` (Swagger UI).
- [ ] Work happens on **feature branches** with descriptive commits, merged
      through reviewed **pull requests**.

## 4. A Docker container for the backend

- [ ] A `Dockerfile` in the backend repo (the template already has one). The
      image contains your package and FastAPI.
- [ ] `docker build` works, and `docker run -v` runs your command-line tool on a
      CSV from your laptop.
- [ ] A **tagged Release**: a git tag such as `v0.2.0` and the matching Docker
      Hub image `<user>/<package>:0.2.0`, pushed by the CI job when the tag is
      pushed.

## 5. Build a Streamlit frontend

Create a second public repo for your frontend and follow `3R-frontend`.

- [ ] `app.py` lets the user **upload a CSV**, sends it to your backend's
      `POST /predict`, and **shows the result** as a table and at least one
      chart.
- [ ] The backend address comes from the `BACKEND_URL` environment variable,
      never written into the code.
- [ ] When the backend rejects a file or cannot be reached, the page shows the
      error message instead of crashing.
- [ ] Explain on the page, in one or two sentences, what the user should upload
      and what the result means.
- [ ] `requirements.txt` lists `streamlit`, `requests` and anything else the
      page needs.

The frontend should only display results. All processing stays in the backend
package, so the command line, the API, and the page give the same answer.

## 6. A Docker container for the frontend

- [ ] A `Dockerfile` in the frontend repo, like the one in `3R-frontend`: start
      from `python:3.12-slim`, install `requirements.txt`, copy `app.py`, and run
      Streamlit on `0.0.0.0` port `8501`.
- [ ] `docker build` works for the frontend on its own.
- [ ] Tag a release of the frontend repo, for example `v1.0.0`.

## 7. Docker Compose

Put `compose.yaml` in the backend repo, like the one in `device_analysis_demo`.

```yaml
services:
  backend:
    build: .
    entrypoint: ["uvicorn", "<your_package>.api:app", "--host", "0.0.0.0", "--port", "8000"]
    ports:
      - "127.0.0.1:8000:8000"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2).close()"]
      interval: 5s
      timeout: 3s
      retries: 12

  frontend:
    build: https://github.com/<your-org-or-user>/<your-frontend-repo>.git#v1.0.0
    environment:
      BACKEND_URL: http://backend:8000
    ports:
      - "127.0.0.1:8501:8501"
    depends_on:
      backend:
        condition: service_healthy
```

- [ ] The backend is built from the repo (`build: .`) or taken from your Docker
      Hub Release (`image: <user>/<package>:0.2.0`).
- [ ] The frontend is built from a **pinned tag** of your frontend repo. While
      you develop, you may use `build: ../<your-frontend-repo>` with both repos
      cloned side by side.
- [ ] The frontend calls the backend at `http://backend:8000`, the service name.
      Inside a container, `localhost` means that container itself.

## 8. Run it with `docker compose up` and show it on localhost

From the backend repo:

```bash
docker compose up --build
```

- [ ] `docker compose ps` shows `backend` as `healthy` and `frontend` running.
- [ ] Open `http://127.0.0.1:8501`, upload your CSV, and the results appear.
- [ ] Upload an invalid CSV and the page shows the backend's error message.
- [ ] `http://127.0.0.1:8000/docs` still works for testing the API directly.
- [ ] Repeatability and replicability: run the command-line tool twice locally
      and once in the Docker Release image on the same CSV, and show that the
      outputs match under the rules your tests declare.

At the showcase you run this live, so rehearse on a clean clone first. Stop any
other server using ports 8000 or 8501 before you start.

## 9. Tell us what you learned and how you will apply it

Add a file `REFLECTION.md` to the backend repo and present it in the last few
minutes of your slot. Each member writes their own section.

**What you learned** (half a page each)

- Which tool or practice from the course was new to you: virtual
  environments, packages, Git branches and pull requests, code review, tests, CI,
  Docker, Docker Hub, FastAPI, Streamlit, Docker Compose.
- One problem you hit during the project and how you solved it.
- What the three Rs (repeatability, replicability, reproducibility) mean to you
  now, with an example from your project.

**Your plan for applying it** (half a page each)

- One piece of your current or future work (a thesis, a lab analysis, a job
  task) where you will use what you learned.
- The first three concrete steps you will take, for example "put my thesis
  analysis in a package with a `venv`", "add tests for the cleaning step",
  "share a Docker image with my supervisor".
- When you will do them, and what would show that it worked.

## What to bring to the showcase

- Links to the backend repo, the frontend repo, and the Docker Hub image in the
  backend repo's README.
- A laptop that runs `docker compose up --build` on a clean clone.
- Your pull requests and reviews, your passing CI run, and your tagged Releases,
  ready to open.
- `REFLECTION.md`.

The pass/fail checklist the instructor uses is in the
[final presentation brief](final-presentation.md).

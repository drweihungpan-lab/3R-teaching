# Session 4 instructor notes: one image, two commands

Docker basics were Session 3. Hour one puts the student's Session 2 function behind a FastAPI service. Hour two runs the **same image** as the API with Docker Compose next to the supplied Frontend page, and spends its time on networking, service names, readiness and the frontend. The hands-on ends with `v0.2.0` released through each student's own CI push job. Use the [slides](../slides/session-4.md), [guided exercise](../exercises/session-4.md), the [glossary](../../GLOSSARY.md) and [ADR 0003](../../docs/adr/0003-release-a-docker-image-on-docker-hub.md).

## Prepare before class

- **The Frontend repo must have the tag `v1.0.0`** that `compose.yaml` pins to, and `docker compose build` must work from it on a clean machine. Check: `gh api repos/drweihungpan-lab/3R-frontend/tags`.
- Check the Session 3 check-in issue: every student has `0.1.x` on Docker Hub and a green CI push job. Students whose job is still red release `v0.2.0` by hand in class (`docker build --platform linux/amd64`, `docker push`) and fix the job at home.
- The Reference Backend repo [device_analysis_demo](https://github.com/drweihungpan-lab/device_analysis_demo) has the end of Session 3 on its `session-3` branch and the end of Session 4 on `session-4` (API, `compose.yaml`, `0.2.0`, README comparison). Start the demo from `session-3`. Its CI push job is added after the Session 3 take-home is due. `mean_daily_count` must accept a path **or** a file object (`pandas.read_csv` does both); the API passes the upload's file object.
- Rehearse on the Reference repo: the dependency change and `make update-requirements`; `api.py`; `uvicorn` with both `curl` calls and the 422; `compose.yaml`; `docker compose up --build`, an upload, the wrong-port fault and its fix; the `v0.2.0` tag and the green push job; Compose with `image: <you>/device_analysis:0.2.0`.
- Pre-build the Frontend image on the instructor machine. On a slow network, students can share one build: `docker compose build frontend` takes the longest the first time.
- Free ports 8000 and 8501 on the instructor machine.

## 170-minute run sheet

| Clock | Mode | Slides | Delivery |
| --- | --- | --- | --- |
| 0–8 | Opening | Back at the Bubble Tea Shop; Stage 6: An API and a Page; Stage 7: Docker Compose | Second shop, same tea? Then Stages 6 → 7. |
| 8–20 | One function, two interfaces | One Function, Two Interfaces; An API Is a Contract | The Frontend page fixes the contract: `POST /predict`, field `file`, a list of records. |
| 20–35 | The API | The API in Twelve Lines; Dependencies Go in the Image | Live: `api.py`, `install_requires`, `make update-requirements`. |
| 35–50 | Run it locally | Run the API Locally First; Bad Input Is a 422 | `uvicorn`, `curl`, `/docs`, the missing-column 422. |
| 50–60 | Break | | 10 minutes. |
| 60–70 | One image, two commands | One Image, Two Commands; Development: `build: .` | `entrypoint:` replaces the image's `ENTRYPOINT`; the Dockerfile is unchanged. |
| 70–85 | Networking | Compose Puts Services on One Network; Addresses Depend on Who Is Calling; Pitfall: `localhost` in a Container | Service names as DNS; host ports versus container ports; `0.0.0.0`. |
| 85–92 | Readiness | Started Is Not Ready | `healthcheck` and `depends_on: service_healthy`; read logs instead of adding `sleep`. |
| 92–97 | The frontend | The Frontend Comes From a Pinned Tag | Built from `3R-frontend.git#v1.0.0`; configure `BACKEND_URL`, never edit. |
| 97–107 | Demo | Demo: Run Both Services; Demo: A Controlled Connection Fault | Upload, then the wrong port, the message, `docker compose logs`. |
| 107–110 | Release | Release `v0.2.0` Through Your CI Job | Tag, watch the Actions run, Docker Hub page. |
| 110–170 | Hands-on | Hands-On; Prepare for Session 5 | [Exercise](../exercises/session-4.md) §§1–4: API (15), Compose (15), fault (15), PR and `v0.2.0` (15). §5 at home. |

## Cues and expected observations

- `curl -F file=@3R-device-example/data/device_counts.csv http://127.0.0.1:8000/predict` returns `{"devices": [{"device_id": "DEV-A", "mean_daily_count": 174.0…}, …]}`; DEV-B ≈ 209.94, DEV-C ≈ 254.77.
- A CSV without `daily_count` returns HTTP 422 with the message from the Session 3 validation.
- `docker compose ps` shows `backend` as `healthy`; the frontend starts only after that.
- With `BACKEND_URL: http://backend:8001` the page names that address; the backend log shows no request at all. That absence is the clue.
- Without `--host 0.0.0.0`, the backend is healthy (the probe runs inside the container) but the page cannot connect: a good extra question for fast students.

## Common failures

| Symptom | Cause |
| --- | --- |
| `No module named 'fastapi'` in the container | API packages in an extra, or `requirements.txt` not regenerated; the Dockerfile installs only `requirements.txt` and the package. |
| `Form data requires "python-multipart"` | `python-multipart` missing. |
| `address already in use` | A local `uvicorn` still holds port 8000. |
| The frontend build fails | The Frontend tag is missing, or the network blocks GitHub from Docker. |
| The page shows 404 | Path not `/predict`, or the form field not `file`. |
| `AttributeError` or `TypeError` in `/predict` | The student's function only accepts a path (e.g. `Path(path).open()`); accept a file object too, or write the upload to a temporary file. |
| The push job did not run for `v0.2.0` | Branch pushed instead of the tag; or the tag points to a commit before the version bump. |

## Rehearsal checklist

- [ ] The Frontend repo has the `v1.0.0` tag and builds from its git URL.
- [ ] On the Reference repo, `docker compose up --build` shows a healthy backend and an upload shows the three means.
- [ ] The fault and its fix work as written.
- [ ] `v0.2.0` is pushed by the CI job, and Compose with `image: <you>/device_analysis:0.2.0` gives the same table.
- [ ] The local command, `docker run` of `0.2.0`, and the API agree to two decimals.

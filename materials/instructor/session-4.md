# Session 4 instructor notes: an API and Docker Compose

Docker basics were Session 3. Hour one puts the student's Session 2 function behind a FastAPI service. Students test it in the browser on the `/docs` page (Swagger UI). Hour two runs the **same image** as the API with Docker Compose next to the Reference Frontend page, and spends its time on networking, service names, readiness and the frontend. It ends with a demonstration of the `v0.2.0` release through CI on the Reference repo.

Session 4 is 110 minutes (50 / 10 / 50): lecture and live demo only, with **no hands-on block and no exercise**. Groups add the API and Compose to their own Backend repo, build their own Streamlit page in a Frontend repo, release their own version, and write the local-versus-Docker comparison for the final project. Use the [slides](../slides/session-4.md), the [glossary](../../GLOSSARY.md) and [ADR 0003](../../docs/adr/0003-release-a-docker-image-on-docker-hub.md).

## Prepare before class

- **The Frontend repo must have the tag `v1.0.0`** that `compose.yaml` pins to, and `docker compose build` must work from it on a clean machine. Check: `gh api repos/drweihungpan-lab/3R-frontend/tags`.
- The Reference Backend repo [device_analysis_demo](https://github.com/drweihungpan-lab/device_analysis_demo) has the end of Session 3 on its `session-3` branch and the end of Session 4 on `session-4` (API, `compose.yaml`, `0.2.0`, README comparison). Start the demo from `session-3`. Its CI push job is added after the Session 3 take-home is due. `mean_daily_count` must accept a path **or** a file object (`pandas.read_csv` does both); the API passes the upload's file object.
- Rehearse on the Reference repo: the dependency change and `make update-requirements`; `api.py`; `uvicorn` and the three Swagger checks; `compose.yaml`; `docker compose up --build`, an upload, the wrong-port fault and its fix; the `v0.2.0` tag and the green push job; Compose with `image: <you>/device_analysis:0.2.0`.
- Pre-build the Frontend image on the instructor machine. On a slow network, students can share one build: `docker compose build frontend` takes the longest the first time.
- Free ports 8000 and 8501 on the instructor machine.
- Pull `3R-device-example` so it has `data/device_counts_bad.csv`, the deliberately wrong CSV for the 422.

### Retake the `/docs` screenshot

The slide "Try It Out in `/docs`" shows `materials/slides/images/session-4-swagger-predict.png`. If the API or Swagger UI changes, retake it by hand: start the Reference repo's API (`uvicorn device_analysis.api:app --port 8000`), open <http://127.0.0.1:8000/docs> in a browser window about 900 pixels wide, expand **POST /predict**, select **Try it out**, choose `3R-device-example/data/device_counts.csv`, select **Execute**, and capture the open row from its header down to the end of the **Response body**. Leave out the generated command-line box above **Request URL** (Session 4 teaches the browser only) and the response headers. Save it under the same name and rebuild the deck.

## 110-minute run sheet

| Clock | Mode | Slides | Delivery |
| --- | --- | --- | --- |
| 0–8 | Opening | Recap: Tools and Concepts; Today's Plan; Back at the Bubble Tea Shop | Students fill in the blank Concept column for each tool aloud. Then: second shop, same tea? The counter is the page, the kitchen is the API. |
| 8–20 | One function, two interfaces | One Function, Two Interfaces; An API Is a Contract | The Frontend page fixes the contract: `POST /predict`, field `file`, a list of records. |
| 20–35 | The API | The API in Twelve Lines; Dependencies Go in the Image | Live: `api.py`, `install_requires`, `make update-requirements`. |
| 35–50 | Run it locally | Run the API Locally First; From `api.py` to `/docs`; Try It Out in `/docs`; WSL: Find the CSV From Windows; Bad Input Is a 422 | `uvicorn` piece by piece, the code-to-page mapping, the three Swagger checks. |
| 50–60 | Break | | 10 minutes. |
| 60–70 | One image, two commands | One Image, Two Commands; Development: `build: .` | `entrypoint:` replaces the image's `ENTRYPOINT`; the Dockerfile is unchanged. |
| 70–82 | Networking | Compose Puts Services on One Network; Addresses Depend on Who Is Calling; Pitfall: `localhost` in a Container | Service names as DNS; host ports versus container ports; `0.0.0.0`. |
| 82–87 | Readiness | Started Is Not Ready | `healthcheck` and `depends_on: service_healthy`; read logs instead of adding `sleep`. |
| 87–90 | The frontend | The Frontend Comes From a Pinned Tag | Built from `3R-frontend.git#v1.0.0`; configure `BACKEND_URL`, never edit. |
| 90–98 | Demo | Demo: Run Both Services; Demo: A Controlled Connection Fault | Upload, then the wrong port, the message, `docker compose logs`. |
| 98–102 | Release | Demo: Release `v0.2.0` Through CI | Tag, watch the Actions run, Docker Hub page; the local-versus-Docker comparison. |
| 102–110 | Final project | Your Final Project: Today's Demo, Your Data; Steps 1–6; Bring This to Session 5; Prepare for Session 5 | Walk through the [final project brief](../assessment/final-project.md) in build order: group and data, Backend repo, Frontend repo, images and Compose, the clean-clone run, `REFLECTION.md`, then the pass/fail showcase. |

## Cues and expected observations

- `uvicorn device_analysis.api:app --port 8000` prints `Uvicorn running on http://127.0.0.1:8000`; add `/docs`. No `--reload`: the command is the `compose.yaml` entrypoint minus `--host 0.0.0.0`. `Ctrl+C` stops it.
- The three Swagger checks, in order, each with **Try it out** and **Execute**:
  1. `GET /health` → `200`, `{"status": "ok"}`.
  2. `POST /predict` with `3R-device-example/data/device_counts.csv` → `200`, DEV-A 174.00, DEV-B 209.94, DEV-C 254.77.
  3. `POST /predict` with `3R-device-example/data/device_counts_bad.csv` → `422`, `device_counts_bad.csv: no daily_count column in the CSV`.
- On WSL the file dialog opens Windows folders: **Linux → Ubuntu-24.04 → home → *your-name* → … → 3R-device-example → data**, or run `explorer.exe 3R-device-example/data` in Ubuntu first.
- `docker compose ps` shows `backend` as `healthy`; the frontend starts only after that.
- With `BACKEND_URL: http://backend:8001` the page names that address; the backend log shows no request at all. That absence is the clue.
- Without `--host 0.0.0.0`, the backend is healthy (the probe runs inside the container) but the page cannot connect: a good extra question for fast students.

## Common failures

| Symptom | Cause |
| --- | --- |
| `No module named 'fastapi'` in the container | API packages in an extra, or `requirements.txt` not regenerated; the Dockerfile installs only `requirements.txt` and the package. |
| `Form data requires "python-multipart"` | `python-multipart` missing. |
| `address already in use` | A local `uvicorn` still holds port 8000. |
| `/docs` does not load | `uvicorn` is not running, or the browser is on a different port than the startup line. |
| The frontend build fails | The Frontend tag is missing, or the network blocks GitHub from Docker. |
| The page shows 404 | Path not `/predict`, or the form field not `file`. |
| `AttributeError` or `TypeError` in `/predict` | The student's function only accepts a path (e.g. `Path(path).open()`); accept a file object too, or write the upload to a temporary file. |
| The push job did not run for `v0.2.0` | Branch pushed instead of the tag; or the tag points to a commit before the version bump. |

## Rehearsal checklist

- [ ] The Frontend repo has the `v1.0.0` tag and builds from its git URL.
- [ ] `uvicorn` and the three Swagger checks give the results above, including the exact 422 message.
- [ ] On the Reference repo, `docker compose up --build` shows a healthy backend and an upload shows the three means.
- [ ] The fault and its fix work as written.
- [ ] `v0.2.0` is pushed by the CI job, and Compose with `image: <you>/device_analysis:0.2.0` gives the same table.
- [ ] The local command, `docker run` of `0.2.0`, and the API agree to two decimals.

# Session 4 guided practice: one image, two commands

Start in class (60 minutes) and finish at home (about 2 hours). Everything happens in **your own Backend repo**. You will put your Session 2 function behind an API, run your Session 3 image a second way (as the API) with Docker Compose next to the supplied Frontend page, diagnose a controlled connection fault, and release `v0.2.0` through the CI push job you wrote at home.

**Deadline:** `v0.2.0` on Docker Hub and the local-versus-Docker comparison in your README, **before Session 5 starts**.

The [Reference Backend repo](https://github.com/drweihungpan-lab/device_analysis_demo) shows each step first. Replace `device_analysis` with your own `package_name`, `mean_daily_count` with your own function, and `<user>` with your Docker Hub username. The Frontend page is supplied: you configure it, you never edit it.

## Before you start

You need Session 3 done: tests green in CI, `0.1.x` on Docker Hub, and your CI push job working.

```bash
cd YOUR-BACKEND-REPO
git switch main
git pull
source .venv/bin/activate
git switch -c feature/api
```

Start Docker Desktop and check `docker version`. Free ports 8000 and 8501.

| When | Activity | Checkpoint |
| --- | --- | --- |
| In class, 15 min | 1. Add the API and run it locally | `curl` returns JSON; a bad CSV returns 422 |
| In class, 15 min | 2. One image, two commands: Compose with the page | The page shows your table |
| In class, 15 min | 3. A controlled connection fault | Found from the message and logs, fixed |
| In class, 15 min | 4. PR, then release `v0.2.0` through your CI job | `0.2.0` on Docker Hub |
| At home | 5. Run the Release with Compose; compare local and Docker | Comparison recorded in the README |

## 1. Add the API and run it locally — 15 minutes

### Dependencies

The image must contain the web server too, so the API packages are **regular** dependencies, not an optional extra. In `setup.cfg`:

```ini
install_requires =
    click
    pandas
    fastapi
    uvicorn
    python-multipart
```

and add `httpx` to the `test =` line (FastAPI's test client needs it). Then, as in Session 2:

```bash
make update-requirements
pip install -r requirements.txt
make install-dev
```

### The API

Create `src/device_analysis/api.py`:

```python
"""HTTP API for the device_analysis package."""

from fastapi import FastAPI, File, HTTPException, UploadFile

from device_analysis.device_analysis import mean_daily_count

app = FastAPI(title="device_analysis API")


@app.get("/health")
def health():
    """Report that the API is up."""
    return {"status": "ok"}


@app.post("/predict")
def predict(file: UploadFile = File(...)):
    """Return the mean daily_count per device of the uploaded CSV."""
    try:
        means = mean_daily_count(file.file)
    except ValueError as error:
        raise HTTPException(
            status_code=422, detail=f"{file.filename}: {error}"
        ) from error
    return {
        "devices": [
            {"device_id": device, "mean_daily_count": mean}
            for device, mean in sorted(means.items())
        ]
    }
```

The API calls **the same function** as your command-line tool. The path `/predict` and the form field `file` are the Frontend page's contract: keep them exactly. The page shows the first list of records in the JSON (`devices`) as a table.

### Run it

```bash
uvicorn device_analysis.api:app --port 8000
```

In a second terminal, from the folder that contains your repo and `3R-device-example`:

```bash
curl http://127.0.0.1:8000/health
curl -F file=@3R-device-example/data/device_counts.csv http://127.0.0.1:8000/predict
```

Expect `{"status":"ok"}`, then three devices with their means (DEV-A about 174.00). Open <http://127.0.0.1:8000/docs> for the page FastAPI generates. Then send a CSV without the `daily_count` column and read the **HTTP 422** message, for example `bad.csv: no daily_count column in the CSV`: the validation you tested in Session 3, with the uploaded file's name in front.

Stop the server with `Ctrl+C`: Compose needs port 8000 next.

## 2. One image, two commands — 15 minutes

Your Session 3 image's `ENTRYPOINT` is your command-line tool. Compose can run **the same image** with a different start command. Create `compose.yaml` in the repo root:

```yaml
services:
  backend:
    build: .
    entrypoint: ["uvicorn", "device_analysis.api:app", "--host", "0.0.0.0", "--port", "8000"]
    ports:
      - "127.0.0.1:8000:8000"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2).close()"]
      interval: 5s
      timeout: 3s
      retries: 12

  frontend:
    build: https://github.com/drweihungpan-lab/3R-frontend.git#v1.0.0
    environment:
      BACKEND_URL: http://backend:8000
    ports:
      - "127.0.0.1:8501:8501"
    depends_on:
      backend:
        condition: service_healthy
```

- `build: .` builds the backend from **your** Dockerfile, unchanged: the development setup.
- `entrypoint:` replaces the image's `ENTRYPOINT` (your command-line tool) with `uvicorn`. Same image, second command. `--host 0.0.0.0` makes the server reachable from outside its container.
- The frontend is built from the Frontend repo's pinned tag `v1.0.0`.
- `BACKEND_URL` uses the **service name** `backend`: inside Compose, containers find each other by name.
- `depends_on` with `service_healthy` starts the page only after `/health` answers.

Start both:

```bash
docker compose up --build
```

The first build downloads the Frontend repo and can take a few minutes. Open <http://localhost:8501>, upload `3R-device-example/data/device_counts.csv`, and select **Send to backend**. The table shows the same means as `curl`. In another terminal, `docker compose ps` shows the backend as **healthy**. Stop with `Ctrl+C`, then `docker compose down`.

## 3. A controlled connection fault — 15 minutes

In `compose.yaml`, change the frontend's `BACKEND_URL` to `http://backend:8001`. Run `docker compose up --build` and upload again. The page reports that it could not connect to the backend at that address.

1. Which part of the message names the wrong address?
2. Run `docker compose logs backend frontend`. Which service logged a problem, and which did not?
3. Why would `http://localhost:8000` inside the frontend container **not** reach the backend?

Restore `http://backend:8000`, restart, and confirm the upload works.

## 4. PR, then release `v0.2.0` — 15 minutes

Add a short **Run the app** section to your README: `docker compose up --build`, the page address, and what the fault looked like. Then:

```bash
make format
make test-all
git add setup.cfg requirements.txt src/ compose.yaml README.md
git commit -m "Add the API and a Compose file"
git push -u origin feature/api
```

Open a PR and ask a classmate to review it. After approval, merge, and release through **your own CI push job** from Session 3:

1. On a new branch set `__version__ = "0.2.0"`, open a PR, merge it after approval.
2. Tag and push:

   ```bash
   git switch main
   git pull
   git tag v0.2.0
   git push origin v0.2.0
   ```

3. Open the **Actions** tab and wait for the push job to turn green. Check that `0.2.0` is on Docker Hub.

The new image contains the API as well as the command: one Release, two ways to run it.

| Symptom | Fix |
| --- | --- |
| `address already in use` on 8000 | A local `uvicorn` is still running; stop it with `Ctrl+C`. |
| `No module named 'fastapi'` in the container | FastAPI is in an extra, not `install_requires`, or `requirements.txt` was not regenerated. |
| `Form data requires "python-multipart"` | Add `python-multipart` to `install_requires`. |
| Backend never becomes **healthy** | Read `docker compose logs backend`; usually an import error in `api.py`. |
| The page shows 404 | The path is not `/predict`, or the field is not named `file`. |
| The push job did not start | You pushed a branch, not the `v0.2.0` tag. |

## 5. Run the Release, and compare local and Docker — at home

### Run the Release with Compose

Development builds from your code (`build: .`). To run the **Release** instead, replace the backend's `build: .` with:

```yaml
    image: <user>/device_analysis:0.2.0
```

Run `docker compose up` (no `--build`), upload the CSV again, and check that the table is unchanged. Put `build: .` back before you continue developing.

### Compare local and Docker

Decide what must agree before you compare. The device names must match exactly; the means are calculated decimals, so compare them **to two decimals**, as your command prints them.

1. Run your command locally: `device_analysis --input 3R-device-example/data/device_counts.csv`.
2. Run the Release image's command: `docker run --rm -v "$PWD/3R-device-example/data:/data" <user>/device_analysis:0.2.0 --input /data/device_counts.csv`.
3. Send the same CSV to the API running in Docker: `curl -F file=@3R-device-example/data/device_counts.csv http://127.0.0.1:8000/predict`.
4. Compare the three results device by device.
5. Write the result in your README: what you compared, the criterion (names exact; means equal to two decimals), and whether they agreed. If they differ, record the Python and library versions in both environments before changing anything.

Keep this note for Session 5, where you demonstrate matching local and Docker outputs.

## Checkpoint

Before Session 5 starts:

- Your API PR is approved and merged; `docker compose up --build` starts both services and an upload shows your table.
- `<user>/<package>:0.2.0` is on Docker Hub, pushed by your CI job.
- Your README has the Run the app section and the local-versus-Docker comparison.

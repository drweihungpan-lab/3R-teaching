### 3R COURSE · SESSION 4
# Session 4: One Image, Two Commands

**Today:** Your function behind an API. Your image runs it. A page talks to it.

```notes
Docker basics were Session 3: you already built, pushed and pulled an image.
Today that same image gets a second job. Before the break: an API in front
of the function you wrote in Session 2. After the break: Compose runs your
image as the API next to the supplied page, and we spend the time on how
the two services find each other. The hands-on ends with v0.2.0, released
by the CI job you wrote at home.
```

---

### COURSE FORMAT
## Today's Plan

1. **One function, two interfaces**
2. **The API**, run locally
3. **One image, two commands**
4. **Networking** and readiness
5. **Hands-on** and `v0.2.0`

```notes
No timings on purpose. Everything happens in your own Backend repo. The
Frontend page is supplied: you configure it, you never edit it.
```

---

### ANALOGY
## Back at the Bubble Tea Shop

**You open a second shop in Hsinchu Science Park.**

**How do you make sure it tastes the same?**

```notes
Ask 2–3 students. Steer toward: the same sealed recipe, the same
ingredients, and a way for the counter (the page) to pass orders to the
kitchen (the API). Last session you sealed the recipe as an image. Today
the same image runs the kitchen, and the counter finds it by name.
```

---

### EXAMPLE · STAGE 6
## Stage 6: An API and a Page

```text
terminal 1: uvicorn app.main:app
terminal 2: streamlit run frontend/app.py
```

A page for people who **do not program.**

> [!WARNING] **Works only on a correctly set-up machine,** with two terminals.

```notes
Device example, Stage 6 (3R-device-example, stage-6-api-ui). A FastAPI
endpoint returns each device's predicted limit date; a one-page Streamlit
app shows it. The pain: the right Python, the right packages, and two
terminals running at once, in the right order.
```

---

### EXAMPLE · STAGE 7
## Stage 7: Docker Compose

```text
local  DEV-C 2026-01-16
docker DEV-C 2026-01-16
MATCH: limit dates are identical
```

**One command** starts the API and the page.

> [!TIP] **Same code, different environment, same answer.**

```notes
Stage 7 (stage-7-docker): docker compose up starts both services. Comparing
the limit dates from a local run and a Docker run, exactly, is
replicability. Session 5 recaps all seven stages; tell this story in your
final presentation. Today you do Stage 6 and 7 for your own package.
```

---

### SOLUTION · ONE FUNCTION
## One Function, Two Interfaces

```text
device_analysis --input a.csv ─┐
                               ├→ mean_daily_count
POST /predict  (CSV upload)  ──┘
```

The function **does not know** who called it.

```notes
The command line and the API are both thin layers around the same
function. Adding the API does not change what the command does, and your
Session 3 tests still guard the function underneath both.
```

---

### API · CONTRACT
## An API Is a Contract

```text
GET  /health  → {"status": "ok"}
POST /predict → {"devices": [
  {"device_id": "DEV-A",
   "mean_daily_count": 174.0}, ...]}
```

The page sends the CSV in the field `file`.

> [!IMPORTANT] **Keep** `/predict` **and** `file` **exactly.**

```notes
API: a defined way for programs to talk to each other. The Frontend repo
fixes this contract for every group: POST {BACKEND_URL}/predict with the
CSV in the multipart field "file". It shows the first list of records in
the JSON as a table, and an error's status and detail. The name /predict
is the page's, even when your function computes a mean.
```

---

### API · CODE
## The API in Twelve Lines

```python
app = FastAPI()

@app.post("/predict")
def predict(file: UploadFile = File(...)):
    try:
        means = mean_daily_count(file.file)
    except ValueError as error:
        raise HTTPException(422, f"{file.filename}: {error}")
    return {"devices": [...]}
```

**Your function**, called with the uploaded file.

```notes
The full file, with /health and the list of records, is in the exercise,
section 1: src/device_analysis/api.py. file.file is the uploaded file as a
file object; pandas.read_csv accepts it like a path. If your function only
accepts a path, accept a file object too.

The ValueError is the validation you tested in Session 3. Here it becomes
HTTP 422 with the same message instead of a crash.
```

---

### ENVIRONMENTS · DEPENDENCIES
## Dependencies Go in the Image

```text
install_requires =
    click
    pandas
    fastapi
    uvicorn
    python-multipart
```

The Dockerfile installs **only** `requirements.txt` and your package.

```notes
The image must contain the web server, so the API packages are regular
dependencies, not an optional extra. Then, as in Session 2:
make update-requirements, pip install -r requirements.txt, make install-dev.
Add httpx to the test extra for FastAPI's test client.

If FastAPI sits in an extra, everything works locally and the container
fails with "No module named 'fastapi'": works on my machine, again.
```

---

### API · RUN
## Run the API Locally First

```bash
uvicorn device_analysis.api:app --port 8000
curl http://127.0.0.1:8000/health
curl -F file=@3R-device-example/data/device_counts.csv \
  http://127.0.0.1:8000/predict
```

> [!TIP] **If it fails locally, it fails in Docker.**

```notes
Live on the Reference repo. Run curl from the folder that holds both your
repo and 3R-device-example. Expected: three devices, DEV-A about 174.00,
DEV-B 209.94, DEV-C 254.77. Show http://127.0.0.1:8000/docs, the page
FastAPI generates from the code. Stop uvicorn with Ctrl+C before Compose:
both want port 8000.
```

---

### API · INVALID INPUT
## Bad Input Is a 422

```text
HTTP 422
{"detail": "bad.csv: no daily_count column in the CSV"}
```

The Session 3 validation, now **over HTTP.**

```notes
Send a CSV with the daily_count column removed. 422 means "I understood the
request but the content is wrong". The page shows the status and the
detail. The test you wrote in Session 3 is what guarantees this message.
```

---

### SOLUTION · ONE IMAGE
## One Image, Two Commands

```yaml
backend:
  build: .
  entrypoint: ["uvicorn",
    "device_analysis.api:app",
    "--host", "0.0.0.0", "--port", "8000"]
```

The image's `ENTRYPOINT` runs your command. Compose **replaces it** with the API.

```notes
Your Session 3 Dockerfile is unchanged: its ENTRYPOINT is device_analysis.
docker run passes arguments to that command. Compose's entrypoint: replaces
it, so the same image starts uvicorn instead. One image, one Release, two
ways to run it: the command line in Session 3, the API today.

--host 0.0.0.0: listen on every network interface of the container, so
other containers and your host can reach it. The default 127.0.0.1 would
only accept calls from inside the backend container itself.
```

---

### SOLUTION · DEVELOPMENT
## Development: `build: .`

`build: .` builds from **your code**, every `--build`.

`image: <user>/…:0.2.0` runs **a Release**.

> [!TIP] **Develop with build. Ship with image.**

```notes
While you change code, Compose builds the backend from your folder. To run
the Release, replace build: . with image: <user>/device_analysis:0.2.0 and
run docker compose up without --build: exactly what a classmate would run.
The exercise does this at home (section 5).
```

---

### NETWORKING · SERVICES
## Compose Puts Services on One Network

```text
compose.yaml
  backend   → reachable as  backend:8000
  frontend  → reachable as  frontend:8501
  BACKEND_URL=http://backend:8000
```

A **service name** is an address.

```notes
Compose creates one network per project and runs a small DNS on it: each
service name resolves to that service's container. DNS: looking up an
address by name. So the frontend reaches the API at http://backend:8000,
without knowing any IP address.
```

---

### NETWORKING · ADDRESSES
## Addresses Depend on Who Is Calling

```text
your browser → page   127.0.0.1:8501
your curl    → API    127.0.0.1:8000
page         → API    backend:8000
API probe    → itself 127.0.0.1:8000
```

**Who is calling** decides the address.

```notes
ports: "127.0.0.1:8000:8000" publishes the container's port 8000 on your
laptop's 127.0.0.1:8000, so your browser and curl can reach it. Container
to container needs no published port at all: they talk on the Compose
network by service name. Your browser cannot resolve "backend": that name
exists only inside the Compose network.
```

---

### PITFALL · LOCALHOST
## Pitfall: `localhost` in a Container

```text
BACKEND_URL=http://localhost:8000
→ the frontend calls itself
→ connection refused
```

> [!WARNING] **Inside a container,** `localhost` **is that container.**

```notes
The most common Compose mistake. localhost always means "my own network
environment". On your laptop that is your laptop; inside the frontend
container it is the frontend container, where nothing listens on 8000.
Use the service name.
```

---

### RELIABILITY · READINESS
## Started Is Not Ready

```yaml
healthcheck:
  test: [... "/health" ...]
depends_on:
  backend:
    condition: service_healthy
```

The page starts **after** `/health` answers.

```notes
A container can be running while the API inside is still importing pandas.
The healthcheck probes /health inside the backend container every 5
seconds; depends_on with service_healthy holds the frontend back until it
passes. It is a startup gate only: it does not restart anything if the
backend fails later. When something is slow, read docker compose logs
instead of adding sleep.
```

---

### FRONTEND · PINNED
## The Frontend Comes From a Pinned Tag

```yaml
frontend:
  build: https://github.com/drweihungpan-lab/3R-frontend.git#v1.0.0
  environment:
    BACKEND_URL: http://backend:8000
```

**Configure** it. **Never edit** it.

```notes
Compose builds the page straight from the Frontend repo's tag v1.0.0: the
same idea as your own Release, one fixed version everyone gets. BACKEND_URL
is its only setting. If the page shows something odd, the fix is in your
API's response, not in the page.
```

---

### EXAMPLE · LIVE DEMO
## Demo: Run Both Services

```bash
docker compose up --build
docker compose ps
```

Open **localhost:8501**, upload the CSV, **Send to backend.**

```notes
Live on the Reference repo. The first build downloads the Frontend repo and
takes a few minutes; pre-build it before class. docker compose ps in a
second terminal: backend healthy. The table shows the same three means as
curl. Stop with Ctrl+C, then docker compose down.
```

---

### FAILURE MODES · CONNECTION
## Demo: A Controlled Connection Fault

```text
BACKEND_URL: http://backend:8001
```

**Which line names the wrong address?**

**Which service logged nothing?**

```notes
Change the port, docker compose up --build, upload. The page says it could
not connect to http://backend:8001. Then docker compose logs backend
frontend: the backend logged no request at all. The silence is the clue:
the request never reached it. Fix the port, restart, upload again.
```

---

### RELEASE · V0.2.0
## Release `v0.2.0` Through Your CI Job

```bash
git tag v0.2.0
git push origin v0.2.0
```

Your job **builds and pushes** `<user>/…:0.2.0`.

> [!TIP] **One Release, now with the API inside.**

```notes
After the API PR is merged: bump __version__ to 0.2.0 in a PR, merge, tag,
push the tag. Open the Actions tab: the push job you wrote at home builds
and pushes the image. Show the new tag on Docker Hub. Anyone can now run
your command or your API from the same image.
```

---

### HANDS-ON
## Hands-On

1. **API:** dependencies, `api.py`, `curl`.
2. **Compose:** both services, upload.
3. **Fault:** wrong port, find it, fix it.
4. **PR,** then release `v0.2.0`.

[Exercise](../exercises/session-4.md) steps.

```notes
60 minutes: API (15), Compose (15), fault (15), PR and v0.2.0 (15).
Students whose CI push job is still red release v0.2.0 by hand and fix the
job at home.

COMMON PROBLEMS:
  - FastAPI in an extra: "No module named 'fastapi'" in the container
  - Port 8000 still held by a local uvicorn
  - Backend never healthy: docker compose logs backend, usually an import
    error in api.py
  - 404 on the page: path not /predict or field not "file"
  - The function only accepts a path, not the uploaded file object
```

---

### NEXT SESSION
## Prepare for Session 5

**At home:** run your Release with Compose. Compare local and Docker.

**Next:** the final showcase in your Backend repo.

```notes
Exercise section 5, about 2 hours, before Session 5. Replace build: . with
image: <user>/device_analysis:0.2.0 and check the table. Then compare the
local command, docker run of 0.2.0, and the API: names exact, means to two
decimals. Write the comparison in the README.

Session 5: each group demonstrates startup, an upload, tests and CI,
Releases on Docker Hub, and the comparisons. Keep links to PRs, reviews and
CI runs ready. See the final presentation checklist.
```

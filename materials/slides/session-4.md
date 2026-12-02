### 3R COURSE · SESSION 4
# Session 4: One Image, Two Commands

**Today:** Your function behind an API. Your image runs it. A page talks to it.

```notes
Docker basics were Session 3: you already built, pushed and pulled an image.
Today that same image gets a second job. Before the break: an API in front
of the function you wrote in Session 2. After the break: Compose runs your
image as the API next to the supplied page, and we spend the time on how
the two services find each other.

There is no hands-on block today: Session 4 is lecture and live demo only,
on the Reference repo. Your group adds the API and Compose to its own
Backend repo for the final project.
```

---

### COURSE FORMAT
## Today's Plan

1. **One function, two interfaces**
2. **The API**, tried in `/docs`
3. **One image, two commands**
4. **Networking** and readiness
5. **Release** `v0.2.0`, demonstrated

```notes
No timings on purpose. Everything today is demonstrated live on the
Reference repo; there is no exercise. Your group does the same in its own
Backend repo for the final project. The Frontend page is supplied: you
configure it, you never edit it.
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
final presentation. Today you watch Stage 6 and 7 on the Reference repo;
your group does them for its own package in the final project.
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
app = FastAPI(title="device_analysis API")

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
The full file, with /health and the list of records, is
src/device_analysis/api.py in the Reference repo (device_analysis_demo,
session-4 branch). file.file is the uploaded file as a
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
```

```text
Uvicorn running on http://127.0.0.1:8000
```

Add `/docs`: the `/docs` page (Swagger UI) opens in your browser.

> [!TIP] **If it fails locally, it fails in Docker.**

```notes
Live on the Reference repo. Read the command piece by piece:
  - device_analysis.api is the module src/device_analysis/api.py
  - :app is the variable in it, app = FastAPI(...)
  - --port 8000 is the port it listens on
No --reload: this is the same command as the compose.yaml entrypoint, minus
--host 0.0.0.0, which comes after the break.

Read the startup line "Uvicorn running on http://127.0.0.1:8000" and add
/docs: http://127.0.0.1:8000/docs. The server keeps this terminal busy;
Ctrl+C stops it. Stop it before Compose: both want port 8000.
```

---

### API · DOCS
## From `api.py` to `/docs`

```text
FastAPI(title=...)          → the page title
@app.get("/health")         → an endpoint row
@app.post("/predict")       → an endpoint row
def health()                → the row label "Health"
"""docstring"""             → text in the open row
file: UploadFile = File()   → the file picker
HTTPException(422, ...)     → the 422 response
```

> [!TIP] **FastAPI writes** `/docs` **from your code.**

```notes
Point at the page and the code side by side. Nothing on /docs is written
by hand: the title comes from FastAPI(title=...), each decorator gives one
endpoint row, the function name gives the row's label (def health() shows
as "Health", def predict() as "Predict"), the docstring appears when you
expand a row, the parameter file: UploadFile = File(...) becomes the file
picker, and the HTTPException(422, ...) is the 422 you will see in a minute.
```

---

### API · TRY IT OUT
## Try It Out in `/docs`

![POST /predict in /docs after Execute with device_counts.csv: 200 and three device means](images/session-4-swagger-predict.png)

```notes
Three checks in /docs, in this order:
  1. GET /health: Try it out, Execute. 200, {"status": "ok"}.
  2. POST /predict: Try it out, choose
     3R-device-example/data/device_counts.csv, Execute. 200 with three
     devices: DEV-A 174.00, DEV-B 209.94, DEV-C 254.77 (to two decimals).
  3. POST /predict with 3R-device-example/data/device_counts_bad.csv:
     422 (next slide but one).

The screenshot is check 2 on the Reference repo: the docstring, the file
picker, the request URL, the 200 and the JSON.
```

---

### WSL · FILE DIALOG
## WSL: Find the CSV From Windows

The browser runs on **Windows**. In its file dialog, open:

```text
Linux → Ubuntu-24.04 → home → your-name → …
  → 3R-device-example → data
```

Or open the folder first, from Ubuntu:

```bash
explorer.exe 3R-device-example/data
```

```notes
Your repos live inside Ubuntu, but the browser is a Windows program, so its
file dialog starts in Windows folders. The Linux entry in the dialog's left
panel reaches the Ubuntu files. explorer.exe, run in the Ubuntu terminal
from the folder that holds 3R-device-example, opens that folder in Windows
Explorer. Mac users choose the folder as usual.
```

---

### API · INVALID INPUT
## Bad Input Is a 422

```text
POST /predict  device_counts_bad.csv
422
{"detail": "device_counts_bad.csv: no daily_count column in the CSV"}
```

The Session 3 validation, now **over HTTP.**

```notes
Check 3: in /docs, POST /predict with
3R-device-example/data/device_counts_bad.csv. Its column is called count
instead of daily_count. 422 means "I understood the request but the content
is wrong". The page shows the status and the detail. The test you wrote in
Session 3 is what guarantees this message.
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
Shown here on the Reference repo; your group does it for the final project.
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
your browser → /docs  127.0.0.1:8000
page         → API    backend:8000
API probe    → itself 127.0.0.1:8000
```

**Who is calling** decides the address.

```notes
ports: "127.0.0.1:8000:8000" publishes the container's port 8000 on your
laptop's 127.0.0.1:8000, so your browser can reach /docs. Container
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
/docs. Stop with Ctrl+C, then docker compose down.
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
## Demo: Release `v0.2.0` Through CI

```bash
git tag v0.2.0
git push origin v0.2.0
```

The CI job **builds and pushes** `<user>/…:0.2.0`.

> [!TIP] **One Release, now with the API inside.**

```notes
Live on the Reference repo. After the API PR is merged: bump __version__ to
0.2.0 in a PR, merge, tag, push the tag. Open the Actions tab: the push job
builds and pushes the image. Show the new tag on Docker Hub. Anyone can now
run the command or the API from the same image.

Then the comparison: the local command, docker run of 0.2.0, and the API
agree, names exactly and means to two decimals. Your group releases its own
version with the API, and writes the same comparison, for the final project.
```

---

### NEXT SESSION
## Prepare for Session 5

**Before Session 5:** follow the final-project guide.

**Next:** the final showcase in your Backend repo.

```notes
Placeholder: the final-project guide is written separately; link it here
when it exists.

Session 5: each group demonstrates startup, an upload, tests and CI,
Releases on Docker Hub, and the comparisons. Keep links to PRs, reviews and
CI runs ready. See the final presentation checklist.
```

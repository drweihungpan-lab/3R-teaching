# Docker: build, run, log in, and push

This guide uses the Reference Backend repo, `device_analysis_demo`. Replace `device_analysis` with your own `package_name` and `<user>` with your Docker Hub username (lowercase).

## 1. Build and run

From the project root (`device_analysis_demo/`), the simplest way is:

```bash
docker build -t device_analysis:0.2.0 .
```

Then run it. The image's `ENTRYPOINT` is the `device_analysis` command:

```bash
docker run --rm -v "$PWD/data:/data" device_analysis:0.2.0 --input /data/device_counts.csv
```

- `-v "$PWD/data:/data"` makes your local `data/` folder appear as `/data` inside the container.
- `--input /data/device_counts.csv` is the path **inside** the container, not on your laptop.

## 2. Log in with a personal access token

Docker Hub wants a **personal access token (PAT)** at login, not your account password.

1. On [hub.docker.com](https://hub.docker.com/), open **Account settings → Personal access tokens → Generate new token**.
   - Give it a name you will recognize, for example `laptop`.
   - Choose **Read & Write** access, because pushing needs write access.
   - Copy the token straight away. Docker Hub shows it only once.
2. Log in:

   ```bash
   docker login -u <user>
   ```

   When asked for `Password:`, paste the token. Nothing appears while you paste, which is normal. You should see `Login Succeeded`.

Keep the token out of files, commits and chat messages. Docker Desktop saves it securely after you log in. If a token leaks, delete it on the same Docker Hub page and create a new one.

## 3. Tag and push

```bash
docker tag device_analysis:0.2.0 <user>/device_analysis:0.2.0
docker push <user>/device_analysis:0.2.0
```

`docker tag` does not copy the image. It gives the same image a second name that starts with your username, which Docker Hub needs before it accepts the push.

## Troubleshooting

| Error | Fix |
| --- | --- |
| `Cannot connect to the Docker daemon` | Start Docker Desktop and wait until it shows **Engine running**. |
| `failed to read dockerfile` | You are in the wrong folder. `cd` to the folder that contains the `Dockerfile`. |
| `invalid reference format: repository name must be lowercase` | Use a lowercase username and package name in the tag. |
| `unauthorized: incorrect username or password` | You typed your password, or the token was not copied whole. Create a new token and paste it again. |
| `denied: requested access to the resource is denied` | The tag does not start with your username, or the token is read-only. |
| Mac: `error getting credentials ... docker-credential-desktop` | In Docker Desktop, open **Settings → Advanced**, choose **System** and apply. Then open a new terminal. |

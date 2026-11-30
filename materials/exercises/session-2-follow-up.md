# Session 2 follow-up: get your PR approved and install Docker

Finish both tasks **before Session 3 starts**. They continue the [Session 2 guided practice](session-2.md).

## Task 1: Get your pull request approved

Last time, many of you could not approve a classmate's pull request because you were not a collaborator on their repository. Please fix this now.

1. Find a classmate to review your PR, and agree that you will review theirs.
2. In **your** Backend repo on GitHub, go to **Settings → Collaborators → Add people**. Enter your classmate's GitHub username and send the invitation.
3. Your classmate accepts the invitation, either from the email GitHub sends or from <https://github.com/notifications>.
4. In the [3R-sandbox issues](https://github.com/drweihungpan-lab/3R-sandbox/issues), open **Session 2 check-in**. If your PR link is not there yet, post it as a comment.
5. Your classmate reviews your PR: they open **Files changed**, leave at least one comment on a specific line, then choose **Review changes → Approve → Submit review**.
6. After approving, the reviewer adds a 👍 to your PR link comment in the Session 2 check-in issue.
7. Once your PR is approved, you merge it yourself. Then check that your command works on `main`:

   ```bash
   git switch main
   git pull
   pip install .
   ```

If you cannot find a reviewer, add me as a collaborator instead: **drweihungpan-lab**.

## Task 2: Install Docker Desktop

This is [step 6 of the Session 2 practice](session-2.md#6-prepare-docker-for-session-3). In Session 3 you will push a Docker image to Docker Hub, and a classmate will pull it and run it. Installing Docker can take a while and sometimes needs a restart, so do it at home before class.

1. Install **Docker Desktop** from <https://www.docker.com/products/docker-desktop/>.
   - Windows: keep **Use WSL 2** selected during setup. Then go to **Settings → Resources → WSL integration** and switch on **Ubuntu-24.04**.
   - Mac: choose the download for your chip (Apple silicon or Intel).
2. Start Docker Desktop. In your terminal (Ubuntu on Windows), run:

   ```bash
   docker run hello-world
   ```

   You should see `Hello from Docker!`.
3. Create a free account at <https://hub.docker.com/>. Use a lowercase username you are happy to show, because it becomes part of your image name.
4. In the **Session 2 check-in** issue, post a screenshot of the `hello-world` output and your Docker Hub username.

If something fails, check the [troubleshooting table](session-2.md#6-prepare-docker-for-session-3) first. If you are still stuck, post the error message in the check-in issue.

## Checklist

Before Session 3 starts:

- [ ] A classmate (or the instructor) is a collaborator on your Backend repo.
- [ ] Your PR is approved, merged, and your command runs on `main`.
- [ ] You approved a classmate's PR with a line comment and gave a 👍 on their comment in the Session 2 check-in issue.
- [ ] `docker run hello-world` works, and your screenshot and Docker Hub username are in the Session 2 check-in issue.

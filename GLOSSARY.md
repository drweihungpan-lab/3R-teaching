# Repeatability, Reproducibility, and Replicability

The three principles use the following course-specific meanings. Terminology varies between disciplines; these definitions govern this course.

## Language

**Repeatability**:
Agreement between results from successive runs of the same process under the same conditions, using declared comparison criteria.
_Avoid_: Replicability or reproducibility for unchanged conditions.

**Reproducibility**:
Agreement between results under very different conditions, such as an independent simulation intended to reproduce the original result. This is the course convention, rather than a universal definition.
_Avoid_: Replicability for the independent simulation meaning used here.

**Replicability**:
Agreement between results from the same process under slightly different conditions, using declared comparison criteria.
_Avoid_: Reproducibility for small changes in execution conditions within this course.

## Teaching examples

**Device example**:
The running synthetic example of daily measurement counts for medical devices, used to predict when each device reaches its usage limit; it evolves through seven stages across the course.
_Avoid_: Time-series example, device demo

**Stage**:
One snapshot of the device example, each showing one engineering pain point that the next stage fixes.
_Avoid_: Version, step, level

## Course repositories

**Sandbox**:
The one class-wide public repository that holds the session check-in issues, the device example, and starter files. Nothing in it counts as final-project evidence.
_Avoid_: Practice repo, demo repo

**Backend repo**:
A group's single repository, generated from the course cookiecutter in Session 1 and holding its processing package for the rest of the course. Public, and containing only synthetic or non-sensitive data.
_Avoid_: Group repo, project repo

**Reference Backend repo**:
The instructor's own Backend repo, generated from the same template as the groups' repos, used to demonstrate each session's step before students do it in theirs.
_Avoid_: Demo repo, example repo

**Frontend repo**:
A group's second public repository, holding its Streamlit CSV upload page and the page's Dockerfile. The group's Compose file builds it from a pinned release.
_Avoid_: UI repo

**Reference Frontend repo**:
The instructor's Frontend repo, [3R-frontend](https://github.com/drweihungpan-lab/3R-frontend), used in the Session 4 demonstration and as the example groups follow when they build their own.
_Avoid_: Supplied frontend, demo frontend

**Release**:
A version fixed by a git tag and a Docker Hub image tag that share one number, such as `v0.1.0` and `<user>/<package>:0.1.0`. Anyone who runs that image gets identical code and dependencies. The package itself is not uploaded to PyPI ([decision record](docs/adr/0003-release-a-docker-image-on-docker-hub.md)). An image tagged `:latest`, such as the one the Session 3 CD bonus pushes on every merge to `main`, has no version and is not a Release.
_Avoid_: Deploy, publish

## Class activities

**Show-and-tell**:
An informal sharing at the start of a session, where students say what they did in the previous session's exercise and what was difficult. Nothing is prepared or graded.
_Avoid_: Presentation, demo

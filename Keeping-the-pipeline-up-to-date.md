Note that this requires having read access to the private repo https://github.com/kundajelab/pipelines

```
git clone git@github.com:greysAcademicCode/docker-pipelines.git
cd docker-pipelines
git submodule update --recursive --init --remote
git add pipelines
git commit -m "upstream pipeline version bump"
git push
```
```
git clone git@github.com:greysAcademicCode/docker-pipelines.git
cd docker-pipelines
git submodule update --recursive --init --remote
docker build -t localPipelines .
```
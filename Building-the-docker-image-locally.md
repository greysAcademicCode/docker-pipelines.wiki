Note that this requires having read access to the private repo https://github.com/kundajelab/pipelines
```
GIT_SSH_COMMAND='ssh -i ~/.ssh/id_gac_rsa.pub' git clone git@github.com:greysAcademicCode/docker-pipelines.git
cd docker-pipelines
GIT_SSH_COMMAND='ssh -i ~/.ssh/id_gac_rsa.pub' git submodule update --recursive --init --remote
docker build -t localpipelines .
```
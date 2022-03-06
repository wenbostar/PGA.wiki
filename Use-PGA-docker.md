
### Install PGA docker

```shell
docker pull proteomics/pga
```

### Use PGA in docker
```shell
## Enter PGA docker
## See https://docs.docker.com/storage/volumes/#choose-the--v-or---mount-flag for how to set -v
docker run -it -v /your_data_full_path/:/opt/ -u $(id -u):$(id -g) proteomics/pga
## Enter R
R
```


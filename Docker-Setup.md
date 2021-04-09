1. ```source build.sh```
```
docker run \
  -it \
  --name cmu15721_build \
  --mount type=bind,source="$(pwd)"/noisepage/script/installation/packages.sh,target=/script/packages.sh \
  ubuntu:20.04
```
2. ```./script/packages.sh```
3. ```source commit.sh```
```
docker commit cmu15721_build pansicheng/cmu15721dev:latest
```
4. ```source push.sh```
```
docker push pansicheng/cmu15721dev:latest
```
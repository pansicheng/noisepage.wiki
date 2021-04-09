Welcome to the noisepage wiki!

**Dockerfile**
```
FROM ubuntu:20.04
COPY ./noisepage/script/installation/packages.sh /script/packages.sh
RUN echo Y > /script/Y
RUN /script/packages.sh < /script/Y
```

```
docker build -t cmu15721:v0 .
```

```
docker run \
  -it \
  --name cmu15721 \
  --mount type=bind,source="$(pwd)"/noisepage,target=/noisepage \
  cmu15721:v0
```
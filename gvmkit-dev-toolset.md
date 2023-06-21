## building image

```
$ gvmkit build alpine:latest
```

## running image in interactive mode

```
$ gvmkit run -it docker-alpine-latest-5e2b554c1c.gvmi
```

## running with 512 mb of ram
```
$ gvmkit run -it -m 512m docker-alpine-latest-5e2b554c1c.gvmi
```

## Starting image with external volume

```
$ gvmkit run -it -v /media:/mywork docker-alpine-latest-5e2b554c1c.gvmi
```

## Starting image with given manifest

```
$ gvmkit run -it --manifest outboud-rules.json docker-alpine-latest-5e2b554c1c.gvmi
```




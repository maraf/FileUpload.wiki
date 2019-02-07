# Docker

In [#35](https://github.com/maraf/FileUpload/issues/35) we have added support for building and distributing the application as docker image.

To build the docker image, first you need to build the application.

```
dotnet publish -c Release -r linux-arm -o ./bin/Release/docker
```

Then you need to build the image.

```
docker build -t FileUpload:{version} .
```
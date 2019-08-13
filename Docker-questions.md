**Difference between ENTRYPOINT and CMD** \
https://www.ctl.io/developers/blog/post/dockerfile-entrypoint-vs-cmd/
- The ENTRYPOINT specifies a command that will always be executed when the container starts.
- The CMD specifies arguments that will be fed to the ENTRYPOINT.
- If you want to make an image dedicated to a specific command you will use ENTRYPOINT ["/path/dedicated_command"]
Otherwise, if you want to make an image for general purpose, you can leave ENTRYPOINT unspecified and use CMD ["/path/dedicated_command"] as you will be able to override the setting by supplying arguments to docker run.

Both CMD and ENTRYPOINT instructions define what command gets executed when running a container. There are few rules that describe their co-operation.
- Dockerfile should specify at least one of CMD or ENTRYPOINT commands.
- ENTRYPOINT should be defined when using the container as an executable.
- CMD should be used as a way of defining default arguments for an ENTRYPOINT command or for executing an ad-hoc - command in a container.
- CMD will be overridden when running the container with alternative arguments.

**For both CMD and ENTRYPOINT, there are "shell" and "exec" versions** \
- The "exec" form is the recommended form
- we have used the "shell" form. This means that our command ls -l is run inside of /bin/sh -c 
- Note that sh -c is PID 1
- If we run in exec form the PID 1 will be directly used by ls -l



**How to run multiple CMD** \
- Using supervisor we can run multiple process/application
- Using **&&** we can run multiple CMD

**Docker difference between COPY and ADD** \
- COPY and ADD are both Dockerfile instructions that serve similar purposes. They let you copy files from a specific location into a Docker image.
- COPY takes in a src and destination. It only lets you copy in a local file or directory from your host (the machine building the Docker image) into the Docker image itself.
- ADD lets you do that too, but it also supports 2 other sources. First, you can use a URL instead of a local file / directory. Secondly, you can extract a tar file from the source directly into the destination.
- In most cases if you’re using a URL, you’re downloading a zip file and are then using the RUN command to extract it. However, you might as well just use RUN with curl instead of ADD here so you chain everything into 1 RUN command to make a smaller Docker image.
- A valid use case for ADD is when you want to extract a local tar file into a specific directory in your Docker image. This is exactly what the Alpine image does with ADD rootfs.tar.gz /.
- If you’re copying in local files to your Docker image, always use COPY because it’s more explicit.
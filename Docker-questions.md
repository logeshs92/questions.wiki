**Difference between ENTRYPOINT and CMD**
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

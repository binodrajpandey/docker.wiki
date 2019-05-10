## Docker File commands to create a docker file.
1. `FROM`</br>
->identifies where image come from? The first line and can have multiple
2. `MAINTAINER`
-> author
3.`RUN`
->executes the command while building a container
4. `CMD`</br>
-> doesn't run during the build but run when the container starts
5. `EXPOSE`</br>
-> expose container ports to host at runtime
6. `ENV`</br>
-> sets environment variable to pass at runtime
7. `ADD`</br>
->copies file(configuration/data) in to the container
8. `ENTRYPOINT`
->what to run to start command
9. `COPY` Copies file
10. `VOLUME` 
11. `USER`
12. `WORKDIR`</br>
->Sets working directory for CMD, RUN and ENTRYPOINT commands
13. `ONBUILD`


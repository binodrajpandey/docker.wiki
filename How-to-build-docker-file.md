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

#### Example
```
FROM openjdk:11
MAINTAINER Binod
RUN apt-get update && \
    apt-get install -y \
        python3 \
        python3-pip \
        python3-setuptools \
        groff \
        less \
    && pip3 install --upgrade pip \
    && apt-get clean

RUN pip3 --no-cache-dir install --upgrade awscli
RUN apt-get update && \
    apt-get install -y wget && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /bin
RUN wget "http://stedolan.github.io/jq/download/linux64/jq" && chmod 755 jq
COPY shell.sh shell.sh
COPY hello-world-0.0.1-SNAPSHOT.jar hello-world-0.0.1-SNAPSHOT.jar
CMD sh shell.sh data-processor-batch files/example.json
```

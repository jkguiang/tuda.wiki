To begin development on Monicron, you must first get its Docker container up and running. As such, before reading the remainder of this guide, be sure you have the following items:
1. An lxplus environment with access to Spark on CERN (a [CERN VM](https://openstack.cern.ch/project/instances/) is recommended)
2. A valid keytab (instructions for producing a keytab on lxplus can be found [here]())

## Establishing a Monicron Development Environment
1. Clone or otherwise download this repository
2. Install Docker (instructions can be found [here](https://docs.docker.com/install/))
3. Download the CERN HDFS Docker Image (following these [instructions](https://hadoop-user-guide.web.cern.ch/hadoop-user-guide/getstart/client_docker.html))
```console
$ docker login gitlab-registry.cern.ch
```
Specifically, pull the "master" image.
```console
$ docker pull gitlab-registry.cern.ch/db/cerndb-infra-hadoop-conf:master
```
4. Ensure that ports 5001 to 5300 are open so that Spark may use them
```console
$ sudo firewall-cmd --permanent --add-port=5001-5300/tcp
$ sudo firewall-cmd --reload
```
5. Launch the Docker container
```console
$ ./run-docker.sh
Building monicron image...
...
Starting container...
Intialized container named 264a20792e179c81e2d5f7e72855841348f672fdc9c9ec9d6d22279d9ecdd575
```
This will print out the Docker container's name as in the example above where, in this case, the container name is `264a2079...`

6. Attach your session to the Docker container using the container name `<container>` produced after the previous step
```console
$ docker attach <container>
```
7. Initialize a Kerberos certificate
```console
$ kinit <user>
```
You can detach from the container by pressing `Ctrl`+`p` followed immediately by `Ctrl`+`q`.
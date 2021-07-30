Docker
Cmd
Step 1: Open the Command Prompt, and type the PowerShell as a command, ------   
$ PowerShell
then press Enter key. 
Step 2: Now, the command prompt will turn to Windows PowerShell. Step 3: Type the command start-process PowerShell -verb runas and press "enter" key. Step 4: It will bring up an elevated Windows PowerShell as an administrator. ------------------ 
$ start-process PowerShell -verb runas
PS C:\WINDOWS\system32> docker --version
Docker version 20.10.7, build f0df350
PS C:\WINDOWS\system32> docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
b8dfde127a29: Pull complete                                                                                                            Digest: sha256:df5f5184104426b65967e016ff2ac0bfcd44ad7899ca3bbcf8e44e4461491a9e
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

PS C:\WINDOWS\system32> docker images
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
hello-world   latest    d1165f221234   4 months ago   13.3kB
PS C:\WINDOWS\system32> docker pull ubuntu
Using default tag: latest
7555a8182c42: Pushing [======================================>            ]  56.05MB/72.78MB                                           16ec32c2132b: Pull complete                                                                                                            Digest: sha256:82becede498899ec668628e7cb0ad87b6e1c371cb8a1e597d83a47fac21d6af3
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
PS C:\WINDOWS\system32> docker run -it -d ubuntu
d981a5fb18aff2d9b0d49b3374cf62d818e3796fed1b680f8144b11fc00cb945
PS C:\WINDOWS\system32> docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED              STATUS                          PORTS     NAMES
d981a5fb18af   ubuntu        "bash"     7 seconds ago        Up 6 seconds                              suspicious_murdock
349a14f5614d   hello-world   "/hello"   About a minute ago   Exited (0) About a minute ago             compassionate_bohr
PS C:\WINDOWS\system32> docker exec -it d981a5fb18af bash
root@d981a5fb18af:/# echo hello
hello
root@d981a5fb18af:/# exit
exit
PS C:\WINDOWS\system32> docker stop d981a5fb18af
d981a5fb18af
PS C:\WINDOWS\system32> docker commit d981a5fb18af kusumitha/ubuntu
sha256:76a06243512975760b21162bf4c6f08d762b7647970df85cda22b7c82bb77426
PS C:\WINDOWS\system32> docker images
REPOSITORY         TAG       IMAGE ID       CREATED         SIZE
kusumitha/ubuntu   latest    76a062435129   7 seconds ago   72.8MB
ubuntu             latest    1318b700e415   3 days ago      72.8MB
hello-world        latest    d1165f221234   4 months ago    13.3kB
PS C:\WINDOWS\system32> docker login
Authenticating with existing credentials...
Login Succeeded
PS C:\WINDOWS\system32> docker push kusumitha/ubuntu
Using default tag: latest
The push refers to repository [docker.io/kusumitha/ubuntu]
e6bbd6f2bf76: Preparing                                                                                                                7555a8182c42: Preparing                                                                                                                denied: requested access to the resource is denied
Issue - denied: requested access to the resource is denied    -------- 
•	You need to include the namespace for Docker Hub to associate it with your account.
The namespace is the same as your Docker Hub account name.
You need to rename the image to YOUR_DOCKERHUB_NAME/docker-whale.

PS C:\WINDOWS\system32> docker push kusumitha/ubuntu
Using default tag: latest
The push refers to repository [docker.io/kusumitha/ubuntu]
e6bbd6f2bf76: Preparing                                                                                                                7555a8182c42: Preparing                                                                                                                PS C:\WINDOWS\system32> ^C
PS C:\WINDOWS\system32> docker push kusumitha/ubuntu
Using default tag: latest
The push refers to repository [docker.io/kusumitha/ubuntu]
e6bbd6f2bf76: Preparing                                                                                                                7555a8182c42: Preparing                                                                                                                denied: requested access to the resource is denied
PS C:\WINDOWS\system32> docker commit d981a5fb18af kusumithavenkatesh/ubuntu
sha256:dc23e64aae4d94a6a2dc7b63e58acd5fabc95652020234782b4f93910de27919
PS C:\WINDOWS\system32> docker imges
docker: 'imges' is not a docker command.
See 'docker --help'
PS C:\WINDOWS\system32> docker images
REPOSITORY                  TAG       IMAGE ID       CREATED          SIZE
kusumithavenkatesh/ubuntu   latest    dc23e64aae4d   11 seconds ago   72.8MB
kusumitha/ubuntu            latest    76a062435129   3 minutes ago    72.8MB
ubuntu                      latest    1318b700e415   3 days ago       72.8MB
hello-world                 latest    d1165f221234   4 months ago     13.3kB
PS C:\WINDOWS\system32> docker push kusumithavenkatesh/ubuntu
Using default tag: latest
The push refers to repository [docker.io/kusumithavenkatesh/ubuntu]
e6bbd6f2bf76: Pushed                                                                                                                   7555a8182c42: Pushing [=====================================>             ]  54.93MB/72.78MB                                           

PS C:\WINDOWS\system32> docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
d981a5fb18af   ubuntu        "bash"     15 minutes ago   Exited (0) 12 minutes ago             suspicious_murdock
349a14f5614d   hello-world   "/hello"   17 minutes ago   Exited (0) 17 minutes ago             compassionate_bohr
PS C:\WINDOWS\system32> docker rm d981a5fb18af
d981a5fb18af
PS C:\WINDOWS\system32> docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
349a14f5614d   hello-world   "/hello"   17 minutes ago   Exited (0) 17 minutes ago             compassionate_bohr
PS C:\WINDOWS\system32> docker images
REPOSITORY                  TAG       IMAGE ID       CREATED          SIZE
kusumithavenkatesh/ubuntu   latest    dc23e64aae4d   9 minutes ago    72.8MB
kusumitha/ubuntu            latest    76a062435129   12 minutes ago   72.8MB
ubuntu                      latest    1318b700e415   3 days ago       72.8MB
hello-world                 latest    d1165f221234   4 months ago     13.3kB
PS C:\WINDOWS\system32> docker rmi 76a062435129
Untagged: kusumitha/ubuntu:latest
Deleted: sha256:76a06243512975760b21162bf4c6f08d762b7647970df85cda22b7c82bb77426
PS C:\WINDOWS\system32> docker images
REPOSITORY                  TAG       IMAGE ID       CREATED         SIZE
kusumithavenkatesh/ubuntu   latest    dc23e64aae4d   9 minutes ago   72.8MB
ubuntu                      latest    1318b700e415   3 days ago      72.8MB
hello-world                 latest    d1165f221234   4 months ago    13.3kB
PS C:\WINDOWS\system32>

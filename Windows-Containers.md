-   What are Containers?

Containers are an isolated, resource controlled, and portable runtime environment which runs on a host machine or virtual machine. An application or process which runs in a container is packaged with all the required dependencies and configuration files; It's given the illusion that there are no other processes running outside of its container. https://docs.microsoft.com/en-us/virtualization/windowscontainers/about/index#what-are-containers Containers: Docker, Windows and Trends by Mark Russinovich CTO, Microsoft Azure https://azure.microsoft.com/en-us/blog/containers-docker-windows-and-trends/

Usage examples: JDox- To quickly delpoy demo enviroment. Application Developers * Siemens To increase Dev speed Ziess Next Games AR app

Any OS, Any App, Any Language, Anywhere

-   What is Container orchestration?
    -   Manage and maintain at large scale.
    -   Azure offers two container orchestrators: Azure Container Service (AKS) and Service Fabric.
    -   Azure container registry *Azure Container Instances (ACI) *CPU and memory pay per second *offers elastic bursting

Windows Containers:

https://docs.microsoft.com/en-us/virtualization/windowscontainers/quick-start/quick-start-windows-server Windows Server Containers- Operate in user mode and share everything with the host computer, including the operating system kernel and the system memory. Hyper-V Containers- Provide an additional level of isolation by using the hypervisor to create a separate copy of the operating system kernel for each container. hostile multi-tenent applications, can decide to revert or swap to server container at runtime. Stripped down VM with stripped down Windows.

Docker: What is Docker?

-   Docker is the vessel by which container images are packaged and delivered. https://www.docker.com/resources/what-container Dockerd.exe- The Docker engine, also referred to as a service or daemon, which runs in the background on the Windows computer. Docker.exe- The Docker client, a command shell that you use to create and manage containers. Dockerfiles-Script files containing instructions for thr creation of container images. Docker Hub- A cloud-based registry that enables Docker users to link to image and code repositories, as well as build and store their own images.
    -   SaaS offering (repository) over 80,000 available containers Docker Cloud- A cloud based service you can use to deploy your containerized applications.

## Getting Started with Windows Containers https://docs.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/system-requirements *OS, virtualization and memory Requirements

-   The Windows container feature is only available on Windows Server 2016 (Core and with Desktop Experience), Windows 10 Professional and Enterprise (Anniversary Edition) and later.
-   The Hyper-V role must be installed before running Hyper-V Containers Windows Server Container hosts must have Windows installed to c:. This restriction does not apply if only Hyper-V Containers will be deployed. #If container host is a VM, you first must configure the following: Set-VMprocessor -VMName SVR02 -ExposeVirtualizationExtensions

- Provide 4 GB min of RAM #Disable Dynamic Memory Set-VMMemory -VmName SVR02 -StartupBytes 4GB ` -DynamicMemoryEnabled $false

 -Assign 2 Virtual Processors Set-VMProcessor -VMName SVR02 -Count 2

- Enable MAC Address spoofing Set-VMNetworkAdapter -VMName SVR02 -name "Ethernet2" -MacAddressSpoofing

- If container host is a Nano Server, use the -containers paramater: new-nanoserverimage -deploymenttype guest -edition datacenter `-mediapath D:\ -targetpath C:\Nano\nano1.vhdx -computername nano1` -domainname contoso -compute -containers

- note: The Following steps will enable the Container Feature. #Install the DockerMsftProvider module: Install-module -Name dockermsftprovider -Repository psgallery -Force

- Download and Install Docker: Install-package -Name docker -providername dockermsftprovider -verbose

- Restart the computer: restart-computer -force

- Launch administrative CMD Docker --help

- Verify system is up to date with sconfig
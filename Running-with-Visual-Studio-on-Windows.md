This page covers how to run Project On Containers with Visual Studio on Windows.

## Prerequisites

- Visual Studio 2022 with proper extensions
- Docker Desktop
- Latest .NET 6 SDK from https://dotnet.microsoft.com/en-us/download/dotnet/6.0 installed


### Install Docker Desktop

You can download and install docker from here: [Download Docker](https://docs.docker.com/desktop/windows/install/)

### Install Visual Studio 2022

You can download and install Visual Sudio from here: [Download Visual Studio](https://visualstudio.microsoft.com/vs/)

Required parts:

![Required vs elements](https://user-images.githubusercontent.com/56199357/154097513-c475729f-c989-4128-b544-807e88cca2c1.png)

## Building Project On Containers

At this point you should be able to run Project On Containers with visual studio, to do that you should:

### 1. Create folder for you repository
Go to a directory to clone the repo, something like `C:\Users\<username>\source` will be fine

### 2. Clone [Project On Containers GitHub repo](https://github.com/pavixonpl/projects-on-containers)
`git clone https://github.com/pavixonpl/projects-on-containers.git`

### 3. Open Project On Containers
Below you can see full ProjectOnContainers.sln from `/src` opened in Visual Studio 2022

![Visual studio solution explorer view](https://user-images.githubusercontent.com/56199357/154099954-2a654310-cdaf-4558-99b9-f0af16c29de6.png)

### 4. Build and run the application with F5
**Set docker-compose as the default StartUp project**

****IMPORTANT**:** If the "**docker-compose" project** is not your "by default startup project", right click on the "docker-compose" node and select the "Set as Startup Project" menu option, as shown below:

![running as startup project](https://user-images.githubusercontent.com/56199357/154100724-426e8b4a-9d5f-41a4-bfd2-6353dac27f81.png)

At this point, after waiting sometime for the NuGet packages to be properly restored, you should be able to build the whole solution or even directly deploy/debug it into Docker by simple hitting F5 or pressing the debug "Play" button that now should be labeled as "Docker Compose":

![running docker compose](https://user-images.githubusercontent.com/56199357/154101036-ff77e6b2-f2b6-414f-b166-9f9b09be8346.png)

You can check that containers are running with **"docker ps"** command in console.

![containers](https://user-images.githubusercontent.com/56199357/154235093-258919ae-25d2-4a5a-8bd5-1323a5894c2e.png)

Also you can just enter Webstatus page at address: **"host.docker.internal:5341"** and check whether all statuses are healthy

![webcheck](https://user-images.githubusercontent.com/56199357/154235469-91ef4a92-a334-490d-9eda-541188e92b4d.png)

### 5. Debugging in Visual Studio 2022

Let's create some breakpoints to show, that you can easly debug all services at once.

First break point will be in controller: **TypeOfGroupOfIssuesController** in method **GetTypesOfGroupOfIssues**

![controllerbreakpoint](https://user-images.githubusercontent.com/56199357/154236257-24e3e565-e595-4178-94c3-9fbc9aa24c5a.png)

Second one will be in Grpc Issues service in **GetTypesOfGroupOfIssuesQuery** from Application layer

![applicationlayerbreakpoint](https://user-images.githubusercontent.com/56199357/154236673-f07cdbd8-8fd6-4d6f-a900-709546aeaa7b.png)

First we need to authorize in Web BFFs swagger on address: **"host.docker.internal:15015"**

![webbffswaggerauthorize](https://user-images.githubusercontent.com/56199357/154238292-71b76e4a-2f0f-4f34-b4be-f9f24b5ae956.png)

![authswagger2](https://user-images.githubusercontent.com/56199357/154238505-66b503b6-0699-4001-8f51-8528025b2643.png)

At this stage you will be redirected to Auth service web page, there you can just use **default credentials** to continue

![swagger3](https://user-images.githubusercontent.com/56199357/154238688-1fbcddf5-e660-45e2-b93f-b8aed90d118d.png)

After authorizing to Web BFFs swagger we can invoke method GetTypesOfGroupOfIssues

![execute swagger](https://user-images.githubusercontent.com/56199357/154237107-4b193b96-e5ec-460b-b011-b107e5f875e5.png)

After request send you can see that first breakpoint has been triggered

![triggeredcontroller](https://user-images.githubusercontent.com/56199357/154237370-2a2bcd29-1371-4267-ac4a-6147239036dd.png)

When we click **F5** we will get triggered second breakpoint, in which we can see, for example request properties

![applicationlayertriggered](https://user-images.githubusercontent.com/56199357/154237758-e139fe3f-a5b2-4859-85c5-4d67e76fdc99.png)
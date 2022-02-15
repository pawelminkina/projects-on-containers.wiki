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

Note for me pavixon: checking container statuses with docker ps, going to healtcheck page, simple checking that debugging work with one request going from bff, to auth, to grpc

This page covers the exploration and description of the Project On Containers application and assumes you've already: 

- Setup your development with [Running with Visual Studio 2022 on Windows](https://github.com/pavixonpl/projects-on-containers/wiki/Running-with-Visual-Studio-on-Windows)

## Web Bff Swagger

There you will find informations how to navigate with swagger, to see all application features.

First let's open browser with **incognitio window**.

**Note:** There is a problem that swagger can't logut from Identity Server, if you have any ideas, how it can be fixed, feel free to create PR, or just contact me personally on LinkedIn. More about current problem you will find there: [Frequent Erros](https://github.com/pavixonpl/projects-on-containers/wiki/Frequent-Errors)

Enter address **"host.docker.internal:15015"** and select **Authorize**

![webbffswaggerauthorize](https://user-images.githubusercontent.com/56199357/154238292-71b76e4a-2f0f-4f34-b4be-f9f24b5ae956.png)

![authswagger2](https://user-images.githubusercontent.com/56199357/154238505-66b503b6-0699-4001-8f51-8528025b2643.png)

At this moment let's use default credentials on Auth Page

![swagger3](https://user-images.githubusercontent.com/56199357/154238688-1fbcddf5-e660-45e2-b93f-b8aed90d118d.png)

After a moment, you should see page like this

![afterloggingin](https://user-images.githubusercontent.com/56199357/154244812-61cbbc3c-2967-4316-84b5-eb801eb87118.png)

### Creating Organization

Now let's create an organization by selecting organization **POST** method, and typing name for it in field **Name** and click **execute**

![First organization](https://user-images.githubusercontent.com/56199357/154245006-7a79c5c7-6a94-4910-a377-235e6a2d56d5.png)

After execute you should see response like this, copy value from response and place it somewhere, **you will need that** notepad will be ok

![copyval](https://user-images.githubusercontent.com/56199357/154245209-f1d21cab-b6b5-407e-a532-18006eb1e5cb.png)

**Close current incognito window and open the same page "host.docker.internal:15015" in normal window of browser, and click authorize again with selected the same scope as you did earlier**

Now enter you credentials which you received in response of creating organization and click Log In

![log in](https://user-images.githubusercontent.com/56199357/154246143-eecd34df-ba98-445a-b87a-50625f0ab22b.png)

You should see screen like this

![afterloggingin](https://user-images.githubusercontent.com/56199357/154244812-61cbbc3c-2967-4316-84b5-eb801eb87118.png)

### Creating Creating Group of Issues

First let's get id of default Type of group of issues, by retrieving it from **GET TypesOfGroupOfIssues** and **copy it's id**

![copy the id](https://user-images.githubusercontent.com/56199357/154246665-afcbd68c-779d-4c6a-a96d-b139498aaab8.png)

Navigate to **GroupsOfIssues POST** and enter it there, with name and short name **(short name can be 3-5 characters)**

![creatinggroup](https://user-images.githubusercontent.com/56199357/154246965-cf1a06ce-5765-4e2e-b40c-32bf2fd8fc1c.png)

You should see response like that, then let's copy id of create group

![creategroupresponse](https://user-images.githubusercontent.com/56199357/154247091-d83d9095-96c1-46f2-a99e-251190aebdad.png)

### Getting current status flow for created group of issues

Retrieve status flow by created group of issues id, and see which statuses are there

![getting status flows](https://user-images.githubusercontent.com/56199357/154247395-30d3db2d-813e-4a5a-9b56-0e5301d00f0a.png)

As you can see in the response, there are 2 statuses: To Do, Done. Also if you will look in connected statuses ids, you can see, that they are connected, that means, from one status you can change issue to connected status, So from "To Do" status you can change to "Done", and from "Done", you can change to "To Do"

![currentstatuses](https://user-images.githubusercontent.com/56199357/154247996-447fab33-4e6d-4d8a-acc2-15b012831ac7.png)

### Adding new status to flow of created group of issues

Let's copy id of retrieved status flow

![id of status flow](https://user-images.githubusercontent.com/56199357/154248208-1bf4da92-0bbd-45de-831c-fb177c48bf91.png)

Now navigate to **POST method ​/StatusFlows​/status** and enter there flow id and name for new status

![creating status](https://user-images.githubusercontent.com/56199357/154249038-d08fcee5-3d2c-4a86-924a-4b488d02c239.png)

Now check that flow contains new status by retriving it by flow id

![new status](https://user-images.githubusercontent.com/56199357/154249241-68e730b1-e786-4737-945b-3dc84064534b.png)

### Creating connection between statuses
In this moment we can't change status from for example "To Do" to "Review", first we need to create connection.
Let's select **POST method /StatusFlows/status/{parentStatusInFlowId}/connection/{connectedStatusInFlowId}** and enter there id's of parent status (status from which we want to change) and connected status (status to which parent will be changed)
I want to add two connections, from "Review" to "Done", and from "To Do" to "Review", so first I need ids of all statuses which I can get from last GET status flow response.

![ids of statuses](https://user-images.githubusercontent.com/56199357/154249933-f513e583-654a-485e-a796-633c0be5bc81.png)

Now let's create connection from "To Do" to "Review"

![TODOREVIEWCONNECTION](https://user-images.githubusercontent.com/56199357/154250191-4a40c8c8-8980-4f4b-91f5-15b7f746a815.png)

And from "Review" to "Done"
![REVIEWDOEN](https://user-images.githubusercontent.com/56199357/154250313-be61edad-1ddd-471c-ab2d-a2f00fcde175.png)

After executing this methods you can see in GET status flow response, that new connections has been created

![newconnections](https://user-images.githubusercontent.com/56199357/154250873-3bd418fa-130d-46fa-8d2c-bec2d98beb4f.png)

### Creating Issue
Issue can be created using **/Issues POST metod** with provided name, group of issues id, and text content for issue

![creating issue](https://user-images.githubusercontent.com/56199357/154283012-f07b7ea0-44c5-41c5-90d6-4b4bffa286ff.png)

![createissue response](https://user-images.githubusercontent.com/56199357/154283146-0f1ddb5f-347e-4480-93c4-555e2136ae5c.png)

Now we can see that issue in method **GET Issues/{id}** where id is taken from create issue response

![getissue](https://user-images.githubusercontent.com/56199357/154283931-769ff356-57ca-44b2-b31f-7adeda89a52a.png)

### Changing Issues Text Content

In order to change issues text content we have to use **PUT metod ​/Issues​/{id}​/textContent**, we have to provide new text content in body

![textcontenissue](https://user-images.githubusercontent.com/56199357/154284198-a84a053b-3871-4b5f-ba3e-6d7e4fd44a60.png)

Result should be 204, we can see in GET Issue that new content has been applied

![newtextcontentget](https://user-images.githubusercontent.com/56199357/154284845-40241ba2-9690-47a0-8266-35b2542f3d45.png)

### Changing Issues Status
We can alaso change status in flow from "To Do" to created by us "Review". In order to do that we need to use PUT method **Issues​/{id}​/changestatus**, and provide there id of issue and id of new status in flow id, that mean id of review status, we can find it in details of GET status flow.

![change stattus](https://user-images.githubusercontent.com/56199357/154285430-79caf3ff-7189-44d3-a74d-4c630b2d97e2.png)

Response should be 204, we can see in GET Issue that new status has been applied

![getisssue](https://user-images.githubusercontent.com/56199357/154285581-7a7d9426-1e19-49be-ac83-00b65e72080b.png)

## NOTES
If you want to create UI feel free to contact me if you have some problems via LinkedIn
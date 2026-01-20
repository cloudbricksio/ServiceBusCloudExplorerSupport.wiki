# Setup and permissions

## Setup for your tenant
To setup Service Bus Cloud Explorer to be used for your tenant; create a `Service Bus Cloud Explorer` resource in Azure Portal or from [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/cloudbricks1626490617482.service_bus_sas_1?tab=Overview). For more details on setup process; please visit: [Setup in your tenant](./Setup-for-your-tenant) page.

## Start the app and login
To start Service Bus Cloud Explorer; you need to navigate to [servicebus.cloudbricks.io](https://servicebus.cloudbricks.io/) and login with your organization (work or school) account. Please note that **personal accounts are not supported** i.e. *@outlook.com or *@hotmail.com. 

### Provide Consent
During the first time any user logs in to the app, a consent screen will show up (if your organization administrator didn't consent on behalf of all users).
Users have to consent on the following:
1. **Access Azure Service Management As you**. This is required as the app users Azure Service Management APIs to load all namespaces, topics, queues and other information like active message counts and dead letter queue counts.
2. **Have full access to Azure Service Bus service** This is required to be able to perform service bus operation on behalf of logged in user like peeking a message off a queue or sending a message to a topic. (**Please note** that App access is limited to the access of the user despite what appears in the title.)
3. **View your basic profile**. This is required to log in users and get access to basic information like user email.
4. **Maintain access to data you have give it access to**. This is required to be able to use refresh tokens to avoid having to log in users every time they use the app.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/161950698-aff5c0d9-2a4a-4ea4-a7e7-fab45e8f212d.PNG">
<img width="50%" src="https://user-images.githubusercontent.com/86273862/161950698-aff5c0d9-2a4a-4ea4-a7e7-fab45e8f212d.PNG" />
</a>
</div>

#### Provide Admin Consent on behalf of users
If your organization prefers not to prompt every user for consent, a Global Administrator (or Privileged Role Administrator) can grant consent once on behalf of all users. Please follow [Provide Admin Consent](./Provide-Admin-Consent) page for how-to instructions to set this up.

## Log out
The name of the logged-in user will appear in the application top bar. To log out; click on user name and click `log out` button from the popup menu.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165924361-ace95e89-c293-488a-83d8-d8ee5b1a7a5c.png">
<img src="https://user-images.githubusercontent.com/86273862/165924361-ace95e89-c293-488a-83d8-d8ee5b1a7a5c.png" />
</a>
</div>

## Authenticate via user identity
The default method to authenticate to Service Bus entities is via user's Azure AD identity. 
<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165916917-aca22da7-8946-48d1-a07c-5d364384748c.png">
<img src="https://user-images.githubusercontent.com/86273862/165916917-aca22da7-8946-48d1-a07c-5d364384748c.png" />
</a>
</div>

A basic read access over Service Bus namespaces is enough to populate all entities in left sidebar.
In addition to that; the following permissions might be needed: 
   - To send messages via user identity; users need `Azure Service Bus Data Sender` permission.
   - To peek or receive messages via user identity; users need `Azure Service Bus Data Receiver` permission.

The following screenshot is showing the permissions applied on a Resource Group level:
<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/161949054-522fa704-762a-447c-a94a-2c20d47dc5a1.png">
<img src="https://user-images.githubusercontent.com/86273862/161949054-522fa704-762a-447c-a94a-2c20d47dc5a1.png" />
</a>
</div>

# Explore Service Bus Entities
On the left sidebar, a tree of all namespaces in which the logged-in user have access to will show up. Users can expand nodes of the tree, which will load selected entities i.e. topics, queues and subscriptions on demand. Multiple namespaces can be expanded at the same time:

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165920481-a7e93d28-10a5-4d24-9326-c57fd0c8c7a9.png">
<img src="https://user-images.githubusercontent.com/86273862/165920481-a7e93d28-10a5-4d24-9326-c57fd0c8c7a9.png" />
</a>
</div>

## Filter entities 
Users can filter topic and queues by name to narrow down the tree to a subset or a specific entity.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165921667-9a8b118c-e42a-47cb-8657-32b525373b03.png">
<img src="https://user-images.githubusercontent.com/86273862/165921667-9a8b118c-e42a-47cb-8657-32b525373b03.png" />
</a>
</div>

## Message counts
In left sidebar you can see `active` and `dead-lettered` message counts for all entities in the format: `[active], [dead-lettered]`.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165923275-0135c920-285b-4177-be68-04687af83e74.png">
<img src="https://user-images.githubusercontent.com/86273862/165923275-0135c920-285b-4177-be68-04687af83e74.png" />
</a>
</div>
 

## Select entities
Users can set selected entity by clicking a topic, queue or subscription on the left sidebar. Which will reflect on entity information window:

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165922355-808fe684-9c66-4b35-bd19-c0e2fccf4da7.png">
<img src="https://user-images.githubusercontent.com/86273862/165922355-808fe684-9c66-4b35-bd19-c0e2fccf4da7.png" />
</a>
</div>



# Access Service Bus Messages
In the middle of the screen, the tab navigation is showing all the actions that can be performed on Service Bus messages: `Browse`, `Send`, `Peek`, `Receive` and `Replay`.

## Browse Messages
Browse messages enables users to browse all messages in `queues` and `subscriptions` without locking them (i.e. message retry count will not be increased upon reading messages). For more information check [message-browsing](https://docs.microsoft.com/en-us/azure/service-bus-messaging/message-browsing).

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165925599-2fb32f27-819d-4c90-adcc-d7c5df248da4.png">
<img src="https://user-images.githubusercontent.com/86273862/165925599-2fb32f27-819d-4c90-adcc-d7c5df248da4.png" />
</a>
</div>

### Filtering
Use the filtering functionality to filter rows of the grid via a particular criteria. 

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165926540-147b2cab-33ac-42cd-b3d9-ade10822edd2.png">
<img src="https://user-images.githubusercontent.com/86273862/165926540-147b2cab-33ac-42cd-b3d9-ade10822edd2.png" />
</a>
</div>

### Show/Hide columns
Browse messages grid by-default displays few of the most important columns. However, you can use the show/hide column features to control what should be displayed.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165927035-5d982e3d-7203-4e3e-9abd-0e1f845b4ffe.png">
<img src="https://user-images.githubusercontent.com/86273862/165927035-5d982e3d-7203-4e3e-9abd-0e1f845b4ffe.png" />
</a>
</div>

### Ordering
Use the ordering functionality to order by any column ascending or descending.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165927554-3ea7618b-7f4e-46f0-b9fe-f4101243cdc6.png">
<img src="https://user-images.githubusercontent.com/86273862/165927554-3ea7618b-7f4e-46f0-b9fe-f4101243cdc6.png" />
</a>
</div>

### JSON messages support
For messages that contains JSON payloads; users are able to operate on message fields individually which provides lots of benefits when dealing with large number of messages.

#### Ability to display message JSON fields
By default, only default service bus message properties are displayed in the grid. To display message JSON fields, click on `Columns` and select required columns from the available list of JSON fields. All JSON fields will be prefixed with `Body.` to indicate they belong to message body.

![image](https://user-images.githubusercontent.com/1836266/204081078-1d26c889-f217-400f-bac0-0425b122fcb3.png)


#### Ability to filter by message JSON fields
To search/filter but an individual message JSON field, click on `Filters`. You should see all JSON fields (in all object levels) listed in `Columns` and available to be used to filter grid rows. All JSON fields will be prefixed with `Body.` to indicate they belong to message body.

![image](https://user-images.githubusercontent.com/1836266/204080936-57ef4f6f-0da2-4f0e-ab9c-79d79f7ccb39.png)


### Apply limit
If you're dealing with a large number of messages you can use the limit dropdown to define an approximate number of messages to retrieve to save time and resources. 
* Loading messages will `pause` if number of loaded messages equals or more than defined limit. 
* Loading messages will `resume` if number of loaded messages are less than limit. 

In the paging section you can see exactly how many messages loaded in memory.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165928269-872492ea-92ad-4337-ad8f-03dfe8f7638d.png">
<img src="https://user-images.githubusercontent.com/86273862/165928269-872492ea-92ad-4337-ad8f-03dfe8f7638d.png" />
</a>
</div>

### Show Message Details
Click on any row on the grid to select the message and reveal its full details in the right sidebar.
Press `ctrl` and click a selected row to unselect.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165929748-12b5e3a2-f0ca-4291-be06-af9646191e4a.png">
<img src="https://user-images.githubusercontent.com/86273862/165929748-12b5e3a2-f0ca-4291-be06-af9646191e4a.png" />
</a>
</div>


### Export Messages
Click `Export all` button to export all messages currently loaded in memory in JSON format.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165930021-dca4a9b8-b01e-48c8-b61e-8e45f862620a.png">
<img src="https://user-images.githubusercontent.com/86273862/165930021-dca4a9b8-b01e-48c8-b61e-8e45f862620a.png" />
</a>
</div>

Export functionality exports a JSON array of objects where each object represents a message where message schema is defined [here](https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest).

The following example is for an exported JSON document:
```JSON
[
    {
        "messageId": "631cc5679d4741fe8f2e57b0fea03b81",
        "body": {
            "foo": "bar"
        },
        "timeToLive": 1209600000,
        "deliveryCount": 10,
        "applicationProperties": {
            "DeadLetterReason": "MaxDeliveryCountExceeded",
            "DeadLetterErrorDescription": "Message could not be consumed after 10 delivery attempts."
        },
        "contentType": "application/json",
        "state": "active",
        "enqueuedTimeUtc": "2022-04-15T04:39:52.127Z",
        "lockedUntilUtc": "2022-04-26T06:17:23.204Z",
        "deadLetterReason": "MaxDeliveryCountExceeded",
        "deadLetterErrorDescription": "Message could not be consumed after 10 delivery attempts.",
        "expiresAtUtc": "2022-04-29T04:39:52.127Z"
    }
]
``` 
For documentation on each of those fields, please check relevant properties in [Message Interface](https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest) 

## Send Messages
To send messages switch to `Send` tab. Sending messages requires sender permission on the target entity.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165932313-ed93d3e5-2778-4a15-930a-7f18395f1da4.png">
<img src="https://user-images.githubusercontent.com/86273862/165932313-ed93d3e5-2778-4a15-930a-7f18395f1da4.png" />
</a>
</div>

For documentation on each of those fields, please check relevant properties in [Message Interface](https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest) 

### Import Messages
To send multiple messages you can switch to `Import mode` where you can upload a JSON file with an array of messages following schema defined [here](https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest). 

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165932950-0c53e145-bdfb-42a3-89aa-9003c724ea88.png">
<img src="https://user-images.githubusercontent.com/86273862/165932950-0c53e145-bdfb-42a3-89aa-9003c724ea88.png" />
</a>
</div>

####  `messageId` handling during import
By default even if JSON file includes messages with `messageId` property; the app removes those properties to avoid the chance of having messages with duplicate `messageId` properties. To change that behaviour turn off `Generate Message Ids` option.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/165933522-8c120219-c191-4307-964b-60ef59517650.png">
<img src="https://user-images.githubusercontent.com/86273862/165933522-8c120219-c191-4307-964b-60ef59517650.png" />
</a>
</div>

## Peek Messages
Peeking is a *Non-destructive Read* operation of messages. To peek a single or multiple messages; switch to `peek` tab, select number of messages to peek and click `peek` button.

**Note** this uses the [Peek-Lock message operation](https://docs.microsoft.com/en-us/rest/api/servicebus/peek-lock-message-non-destructive-read). After
reading the message the lock is released via an `abandon` operation which will increase `deliveryCount` and potentially could move the message to `dead-letter` queue if max retry count reached. This could be useful in some testing scenarios, however, if you want to read messages without locking please use [Browse Messages](#browse-messages) instead.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/166083639-6c274919-da3d-4887-b756-96860b27c276.png">
<img src="https://user-images.githubusercontent.com/86273862/166083639-6c274919-da3d-4887-b756-96860b27c276.png" />
</a>
</div>

Peeked messages will show up in `Event Log` view. Click on status or message URLs to see all the details of loaded messages and the entire operation.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/166084115-39d27e90-0f56-484b-9578-6fc0f8db4374.png">
<img src="https://user-images.githubusercontent.com/86273862/166084115-39d27e90-0f56-484b-9578-6fc0f8db4374.png" />
</a>
</div>
 

## Receive Messages
Receiving is a *Destructive Read* operation of messages and will permanently delete the message(s) from Service Bus. To receive/delete a single or multiple messages; switch to `receive` tab, select number of messages to receive and click `receive` button.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/166084351-6d42cf8b-61c1-4925-97d9-9852c247bf87.png">
<img src="https://user-images.githubusercontent.com/86273862/166084351-6d42cf8b-61c1-4925-97d9-9852c247bf87.png" />
</a>
</div>

Received/deleted messages will show up in `Event Log` view. Click on status or message URLs to see all the details of those messages and the entire operation.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/166084396-bf21f238-8781-44cb-acf0-e926c6045326.png">
<img src="https://user-images.githubusercontent.com/86273862/166084396-bf21f238-8781-44cb-acf0-e926c6045326.png" />
</a>
</div>


## Replay Messages
Replay functionality can be used to resubmit messages ended up in `dead-letter` queues and submitting them to either `queues` or `topics` and optionally delete messages from `dead-letter` queues after being resubmitted. 

**Note** Replaying messages in a `subscription`'s `dead-letter` queue will resubmit messages to subscription's topic. If topic has multiple subscriptions this may -based on filters- end up submitting messages into other subscriptions.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/166084635-59a44099-c430-4cf9-b051-9314fd297203.png">
<img src="https://user-images.githubusercontent.com/86273862/166084635-59a44099-c430-4cf9-b051-9314fd297203.png" />
</a>
</div>
 
All replay operations will be show up in `Event Log` table.

<div>
<a target="_blank" href="https://user-images.githubusercontent.com/86273862/166084900-97caefd6-caa1-43cc-98cb-d83f70f44cc4.png">
<img src="https://user-images.githubusercontent.com/86273862/166084900-97caefd6-caa1-43cc-98cb-d83f70f44cc4.png" />
</a>
</div>

# Authenticate via Azure Active Directory Client Id & Secret
 
In some cases users might want to authenticate via providing an Azure AD Client Id & Secret. This comes very handy when access is being granted to an Azure Active Directory service principal or app registration, where users who own the service principal/app registration would be able to test Service Bus  integrations without being granted any other permissions or share secrets.

To change to Azure Active Directory Client Id & Secret authentication; select `Client Secret` from `Authentication` radio button group. 

**Properties**

- **Tenant Id**: The Id of the Azure Active Directory tenant where the service principal belongs to. By default logged in user sign in tenant id will be populated but users can change to any tenant id.
- **Client Id**: The client id of the service principal that have permissions on Service Bus.
- **Client Secret**: The client secret of the service principal that have permissions on Service Bus.

![image](https://user-images.githubusercontent.com/1836266/204080670-081fce68-766f-4cef-94ba-64e3d8c14f03.png)

# Login using a guest account

In certain situations, users may need to log in to Azure tenants via guest accounts. To support this, users can change the sign-in flow to log into the tenant where they are guest users, instead of the default home tenant. Follow the instructions below if you need to control the tenant to sign in to:

## Option 1 - Via App URL

Simply change the URL that you use to get to the app from `https://servicebus.cloudbricks.io/` to `https://servicebus.cloudbricks.io/?tenantId=<guest directory tenant id>`. Where `<guest directory tenant id>` is the id of the directory you are a guest user in.

Example: `https://servicebus.cloudbricks.io/?tenantId=9331b95f-a1dd-4a21-b122-502fda5dff74`


## Option 2 - Via Microsoft Log-in flow 

1. If needed, logout of your current account via logout button on the top right corner.

2. When prompted to log-in, click `Use another account`:

![image](https://github.com/cloudbricksio/ServiceBusCloudExplorerSupport/assets/1836266/0269e9d7-def2-47a3-9537-2da88e6988b7)

3. Click `Sign-in options`:

![image](https://github.com/cloudbricksio/ServiceBusCloudExplorerSupport/assets/1836266/3d14e702-8845-4114-aa1c-d25b009198d8)

4. Click `Sign in to an organization`

![image](https://github.com/cloudbricksio/ServiceBusCloudExplorerSupport/assets/1836266/de71e1ba-1f93-416f-b2a2-6a4a63966ead)

5. Enter the domain name of the organization you want to sign in to and click `Next`:

![image](https://github.com/cloudbricksio/ServiceBusCloudExplorerSupport/assets/1836266/7015f6e3-eaea-4e82-a0c1-14ec6476505e)

(Tip: In Azure Portal you can get a list of all directories you have access to and the domain of each directory using `settings` icon in the top left corner `Portal settings` -> `Directories + subscriptions`)

6. Finally, select or log-in to your account:

![image](https://github.com/cloudbricksio/ServiceBusCloudExplorerSupport/assets/1836266/4228b737-72e0-43f9-8144-8991170ff78c)

User will be redirected back to the app.



 


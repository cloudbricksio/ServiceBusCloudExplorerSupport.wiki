# Prerequisites
   - Before using the application, users must have at least `Reader` access to the Azure Service Bus namespaces via Access control (IAM), usually this assignment is done on the Subscription or Resource Group level.
   - For users who wants to send messages via user identity, they must be granted at least `Azure Service Bus Data Sender` role on the entity they want to send to.
   - For users who wants to peek/receive messages via user identity, they must be granted at least `Azure Service Bus Data Receiver` role on the entity they want to receive from.

The following screenshot is showing the 3 permissions applied on a Resource Group level:
![Required Permissions](https://user-images.githubusercontent.com/86273862/161949054-522fa704-762a-447c-a94a-2c20d47dc5a1.png)
[[Open Image]](https://user-images.githubusercontent.com/86273862/161949054-522fa704-762a-447c-a94a-2c20d47dc5a1.png)

# Consent
During the first time any user logs in to the app, a consent screen will show up (if your organization administrator didn't consent on behalf of all users).
Users have to consent on the following:
1. **Access Azure Service Management As you**. This is required as the app users Azure Service Management APIs to load all namespaces, topics, queues and other information like active message counts and dead letter queue counts.
2. **Have full access to Azure Service Bus service** This is required to be able to perform service bus operation on behalf of logged in user like peeking a message off a queue or sending a message to a topic. (**Please note** that App access is limited to the access of the user despite what appears in the title.)
3. **View your basic profile**. This is required to log in users and get access to basic information like user email.
4. **Maintain access to data you have give it access to**. This is required to be able to use refresh tokens to avoid having to log in users every time they use the app.

![Consent Screen](https://user-images.githubusercontent.com/86273862/161950698-aff5c0d9-2a4a-4ea4-a7e7-fab45e8f212d.PNG)

[[Open Image]](https://user-images.githubusercontent.com/86273862/161950698-aff5c0d9-2a4a-4ea4-a7e7-fab45e8f212d.PNG)


# Usage
- Navigate to https://servicebus.cloudbricks.io/
- Log in via your organization account if needed.
- On the left-hand side, you should see all Service Bus resources you have access to.
- Select any required entity: topics, topic subscriptions, queues
- On the right-hand side, you should see the actions that can be performed on the entity i.e. send, peek, receive, and replay.

![Service Bus Cloud Explorer UI](https://user-images.githubusercontent.com/86273862/161953774-42eaa60f-c08f-4f7f-8f76-55dce8af3cd1.PNG)
[[Open Image]](https://user-images.githubusercontent.com/86273862/161953774-42eaa60f-c08f-4f7f-8f76-55dce8af3cd1.PNG)


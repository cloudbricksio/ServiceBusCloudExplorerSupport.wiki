# Prerequisites
   - Before using the application, users must have at least `Reader` access to the Azure Service Bus namespaces via Access control (IAM), usually this assignment is done on the Subscription or Resource Group level.
   - For users who wants to send messages via user identity, they must be granted at least `Azure Service Bus Data Sender` role on the entity they want to send to.
   - For users who wants to peek/receive messages via user identity, they must be granted at least `Azure Service Bus Data Receiver` role on the entity they want to receive from.

The following screenshot is showing the 3 permissions applied on a Resource Group level:
![iam](https://user-images.githubusercontent.com/86273862/161949054-522fa704-762a-447c-a94a-2c20d47dc5a1.png)


# Usage
- Navigate to https://servicebus.cloudbricks.io/
- Log in via your organization account if needed.
- On the left-hand side, you should see all Service Bus resources you have access to.
- Select any required entity: topics, topic subscriptions, queues
- On the right-hand side, you should see the actions that can be performed on the entity i.e. send, peek, receive, and replay.

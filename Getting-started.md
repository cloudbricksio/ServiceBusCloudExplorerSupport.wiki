# Prerequisites
   - Before using the application, users must have at least `Reader` access to the Azure Service Bus namespaces via Access control (IAM).
   - For users who wants to send messages via user identity, they must be granted at least `Azure Service Bus Data Sender` role on the entity they want to send to.
   - For users who wants to peek/receive messages via user identity, they must be granted at least `Azure Service Bus Data Receiver` role on the entity they want to receive from.

# Usage
- Navigate to https://servicebus.cloudbricks.io/
- Press `Log In` button and log in via your organization account (Please refer to prerequisites step for required permissions).
- On the left-hand side, you should see all Service Bus resources you have `Reader` access to,
- Select any required entity: topics, topic subscriptions, queues
- On the right-hand side, you should see the actions that can be performed on the entity i.e. send, peek, receive, and replay.

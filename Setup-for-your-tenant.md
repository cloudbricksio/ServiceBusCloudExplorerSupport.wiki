The following steps is showing how to setup your tenant users to have access to Service Bus Cloud Explorer app. Usually these steps are performed by a tenant administrator, however, any user who's able to create `SaaS` resources -usually granted via `Owner` access to any Azure subscription- can perform these steps. Note that these steps need to be performed only once for the organization (per Azure AD tenant).

## Prerequisites
Before installing Service Bus Cloud Explorer you will need the following prerequisites
1- An Azure Subscription and a Resource Group to host the SaaS resource.
2- You will need to register `Microsoft.ServiceBus` provider into any of the Azure Subscriptions in your organization. If you already have any Service Bus namespaces the provider will be registered for you already and you don't have to do anything.

![image](https://user-images.githubusercontent.com/1836266/213411709-74986bbf-13d4-43d9-ad07-79a732698ae6.png)


## Creating SaaS subscription in Azure Portal
First a SaaS subscription need to be created from Azure Portal or Azure Marketplace. The following steps is showing how to create the subscription from Azure Portal.
<br>
<br>
**Step 1 -** Navigate to SaaS resources page in Azure Portal.

![image](https://user-images.githubusercontent.com/86273862/161958705-6119c9d7-9ab3-4f1a-bf51-bc26a4dc7dcc.png)
<br>
<br>
**Step 2 -** Click `Create` to create a new SaaS resource.

![023](https://user-images.githubusercontent.com/86273862/161957614-c5cc2f8b-9d4a-43ea-a621-e0e827faa476.png)
<br>
<br>
**Step 3 -** Locate **Service Bus Cloud Explorer** app and navigate to it. Then click `Subscribe` button.

![024](https://user-images.githubusercontent.com/86273862/161958420-7efa8090-31db-468a-b104-8d7c2f0a8ae2.png)

<br>
<br>

**Step 4 -** Choose the Azure Subscription and the Resource group where the SaaS resource will be created in and provide a name for the SaaS resource and continue to the next step.

![025](https://user-images.githubusercontent.com/86273862/161959513-93453340-183e-4354-8897-bceb1f5d5f21.png)
<br>
<br>
**Step 5 -** Review all details including product, plan, terms of use and cost information. If everything looks good, click `Subscribe`

![image](https://user-images.githubusercontent.com/86273862/161960889-e8a6adf1-c710-47e6-8a78-ca78bde6a518.png)
<br>
<br>
**Step 6-** Wait for few minutes until the button `Configure account now` button is enabled. Then click the button to be redirected to Service Bus Explorer App to finish setup and activate subscription.

![028](https://user-images.githubusercontent.com/86273862/162335786-8d83285c-20eb-4f10-87a3-7d12a01808e4.png)

## Activate subscription in Service Bus Explorer App
**Step 7-** Log in and provide consent if needed.
For more information about Consent process please read: [Consent process](https://github.com/cloudbricksio/ServiceBusCloudExplorerSupport/wiki/User-guide#provide-consent)
<br>
<br>
**Step 8-** In subscription details page, confirm your tenant id that you need to subscribe for and click `Confirm and activate subscription` button.

![026](https://user-images.githubusercontent.com/86273862/161962311-4b19ea1a-e769-4849-97c9-7cb5d14aea2d.png)
<br>
<br>
**All done!** With that the status of your subscription should be `Subscribed` and all your tenant users will be able to use the app. You can now just point your users to [servicebus.cloudbricks.io](https://servicebus.cloudbricks.io/)

![027](https://user-images.githubusercontent.com/86273862/161963170-c42878ee-30a4-4ef2-a47a-b45c72c29cde.png)









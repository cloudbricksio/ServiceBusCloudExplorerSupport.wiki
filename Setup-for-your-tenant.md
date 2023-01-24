The following steps is showing how to setup your tenant users to have access to Service Bus Cloud Explorer app. Usually these steps are performed by a tenant administrator, however, any user who's able to create `SaaS` resources -usually granted via `Owner` access to any Azure subscription- can perform these steps. Note that these steps need to be performed only once for the organization (per Azure AD tenant).

## Prerequisites
Before installing Service Bus Cloud Explorer you will need the following prerequisites
* You will need to register `Microsoft.ServiceBus` provider into any of the Azure Subscriptions in your organization. If you already have any Service Bus Namespaces; the provider will be registered for you already and you don't need to do anything.

   ![image](https://user-images.githubusercontent.com/1836266/213411709-74986bbf-13d4-43d9-ad07-79a732698ae6.png)


## Creating SaaS subscription in Azure Portal
First a SaaS subscription need to be created from Azure Portal or Azure Marketplace. The following steps is showing how to create the subscription from Azure Portal.
<br>
<br>
**Step 1 -** Navigate to Service Bus Cloud Explorer from either Azure Portal by searching for `Service Bus Cloud Explorer` 

![image](https://user-images.githubusercontent.com/1836266/214309743-146dad81-8983-4509-a3d6-d2e21f1d49da.png)


or by visiting this URL in Azure Marketplace: [Service Bus Cloud Explorer](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/cloudbricks1626490617482.service_bus_sas_1?tab=Overview).

**Step 2 -** Click `Subscribe` button in Azure Portal or `Get It Now` in Azure Marketplace.

![024](https://user-images.githubusercontent.com/86273862/161958420-7efa8090-31db-468a-b104-8d7c2f0a8ae2.png)

<br>
<br>

**Step 3 -** Choose the Azure Subscription and the Resource group where the SaaS resource will be created in and provide a name for the SaaS resource and continue to the next step.

![image](https://user-images.githubusercontent.com/1836266/214311575-1fe4655d-a9f6-4976-b5ed-e8bf83e121bb.png)

<br>
<br>

**Step 4 -** Review all details including product, plan, terms of use and cost information. If everything looks good, click `Subscribe`

![image](https://user-images.githubusercontent.com/86273862/161960889-e8a6adf1-c710-47e6-8a78-ca78bde6a518.png)
<br>
<br>

**Step 5-** Wait for few minutes until the button `Configure account now` button is enabled. Then click the button to be redirected to Service Bus Explorer App to finish setup and activate subscription.

![028](https://user-images.githubusercontent.com/86273862/162335786-8d83285c-20eb-4f10-87a3-7d12a01808e4.png)

## Activate subscription in Service Bus Explorer App
**Step 6-** Log in and provide consent if needed.
For more information about Consent process please read: [Consent process](https://github.com/cloudbricksio/ServiceBusCloudExplorerSupport/wiki/User-guide#provide-consent)
<br>
<br>
**Step 7-** In subscription details page, confirm your tenant id that you need to subscribe for and click `Confirm and activate subscription` button.

![026](https://user-images.githubusercontent.com/86273862/161962311-4b19ea1a-e769-4849-97c9-7cb5d14aea2d.png)
<br>
<br>
**All done!** With that the status of your subscription should be `Subscribed` and all your tenant users will be able to use the app. You can now just point your users to [servicebus.cloudbricks.io](https://servicebus.cloudbricks.io/)

![027](https://user-images.githubusercontent.com/86273862/161963170-c42878ee-30a4-4ef2-a47a-b45c72c29cde.png)









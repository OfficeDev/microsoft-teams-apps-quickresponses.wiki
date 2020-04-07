# Cost Estimates

## Assumptions

The estimate below assumes:

-   500 users in the tenant.
-   Each user performs 10 response updates per month.
-   Each user performs 5 company response adds per month.
-   Each user uses messaging extension search up to 20 times per month.

## SKU recommendations
The recommended SKU for a production environment is:

 - App Service: Standard (S1)
 
## [](/wiki/costestimate#estimated-load)Estimated load

**Data storage**: up to 1 GB usage of azure table storage.

**Table data operations**:
- Storage is used to maintain the user and company responses data which eventually is used to show the data to users.
- Total number of read calls in storage = 500 users * 30 user responses updates/user/month = 15000 response updates/month.
- Total number of write calls in storage = 500 users * 15 user responses updates/user/month = 7500 response updates/month.
- Total number of read calls in storage = 500 users * 30 company responses updates/user/month = 15000 response updates/month.
- Total number of write calls in storage = 500 users * 15 company responses updates/user/month = 7500 response updates/month.

## Estimated cost
**IMPORTANT:**  This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the  [Pricing](https://azure.microsoft.com/en-us/pricing/)  on 06 April 2020, for the West US 2 region.

Use the  [Azure Pricing Calculator](https://azure.com/e/f34d2879545b4c9abe9809542d4270bd)  to model different service tiers and usage patterns.
| Resource | Tier |Load|Monthly price|
|--|--|--|--
| Bot Channels Registration | F0 |N/A|Free
| App Service Plan|S1|744 hours|$74.40
| App Service (Messaging Extension)| -|  |(charged to App Service Plan)|
| Application Insights|-|< 5GB data|(free up to 5 GB)
| Storage account (Table)| Standard_LRS|< 1GB data, 45,000 operations|  $0.05 + $0.01 = $0.06 |
|**Total**|||**$74.46**|
# net.crossly.Api.MarketingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateMarketingCampaign**](MarketingApi.md#createmarketingcampaign) | **POST** /v1/marketing/campaigns | Create a draft campaign: &#x60;{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }&#x60;. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
[**CreateMarketingCampaignCancel**](MarketingApi.md#createmarketingcampaigncancel) | **POST** /v1/marketing/campaigns/{id}/cancel | Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
[**CreateMarketingCampaignPreview**](MarketingApi.md#createmarketingcampaignpreview) | **POST** /v1/marketing/campaigns/preview | Preview unsaved campaign content (&#x60;{ edits }&#x60;: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
[**CreateMarketingCampaignPreviewById**](MarketingApi.md#createmarketingcampaignpreviewbyid) | **POST** /v1/marketing/campaigns/{id}/preview | Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). &#x60;{ edits? }&#x60; previews unsaved changes.
[**CreateMarketingCampaignSend**](MarketingApi.md#createmarketingcampaignsend) | **POST** /v1/marketing/campaigns/{id}/send | Send a draft now or schedule it: &#x60;{ scheduledAt? }&#x60; (ISO time, at most 60 days ahead; omitted &#x3D; now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
[**CreateMarketingCampaignTest**](MarketingApi.md#createmarketingcampaigntest) | **POST** /v1/marketing/campaigns/{id}/test | Send the campaign to one address (&#x60;{ email }&#x60;), subject marked [Test], from the store’s own sender.
[**CreateMarketingSegment**](MarketingApi.md#createmarketingsegment) | **POST** /v1/marketing/segments | Create a segment: &#x60;{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }&#x60;. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
[**CreateMarketingSegmentMember**](MarketingApi.md#createmarketingsegmentmember) | **POST** /v1/marketing/segments/{id}/members | Add customers to a segment by hand: &#x60;{ handles?: string[], emails?: string[] }&#x60; (≤ 500 each). They are members whatever the conditions say.
[**CreateMarketingSegmentPreview**](MarketingApi.md#createmarketingsegmentpreview) | **POST** /v1/marketing/segments/preview | Count who a rule set would hold, without saving it: &#x60;{ count, subscribedCount, sample, truncated }&#x60;.
[**CreateMarketingSubscriber**](MarketingApi.md#createmarketingsubscriber) | **POST** /v1/marketing/subscribers | Add one address to the store’s list: &#x60;{ email, name?, tags?, attested: true }&#x60;. &#x60;attested&#x60; confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
[**CreateMarketingSubscriberImport**](MarketingApi.md#createmarketingsubscriberimport) | **POST** /v1/marketing/subscribers/import | Import up to 5,000 addresses: &#x60;{ rows: [{ email, name?, tags? }], tags?, attested: true }&#x60;. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
[**CreateMarketingSubscriberUnsubscribe**](MarketingApi.md#createmarketingsubscriberunsubscribe) | **POST** /v1/marketing/subscribers/{id}/unsubscribe | Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
[**DeleteMarketingCampaign**](MarketingApi.md#deletemarketingcampaign) | **DELETE** /v1/marketing/campaigns/{id} | Delete a draft or canceled campaign. A sent campaign keeps its results.
[**DeleteMarketingSegment**](MarketingApi.md#deletemarketingsegment) | **DELETE** /v1/marketing/segments/{id} | Delete a segment. A discount code kept to it stops applying until another segment is picked.
[**GetMarketingCampaign**](MarketingApi.md#getmarketingcampaign) | **GET** /v1/marketing/campaigns/{id} | One campaign: its content, audience, status and counts.
[**GetMarketingSegment**](MarketingApi.md#getmarketingsegment) | **GET** /v1/marketing/segments/{id} | One segment.
[**ListMarketingCampaignSends**](MarketingApi.md#listmarketingcampaignsends) | **GET** /v1/marketing/campaigns/{id}/sends | The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. &#x60;?status&amp;page&amp;pageSize&#x60; (≤ 200).
[**ListMarketingCampaigns**](MarketingApi.md#listmarketingcampaigns) | **GET** /v1/marketing/campaigns | The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: &#x60;q&#x60; (name), &#x60;status&#x60;, &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**ListMarketingFlows**](MarketingApi.md#listmarketingflows) | **GET** /v1/marketing/flows | The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
[**ListMarketingSegments**](MarketingApi.md#listmarketingsegments) | **GET** /v1/marketing/segments | The store’s segments, newest first, each with its rules and last member count.
[**ListMarketingSubscribers**](MarketingApi.md#listmarketingsubscribers) | **GET** /v1/marketing/subscribers | The store’s email list, newest first. Filters: &#x60;q&#x60; (email or name), &#x60;source&#x60;, &#x60;status&#x60; (subscribed | unsubscribed | all; default subscribed), &#x60;tag&#x60;, &#x60;sort&#x60; (newest | oldest | email), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**UpdateMarketingCampaign**](MarketingApi.md#updatemarketingcampaign) | **PUT** /v1/marketing/campaigns/{id} | Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
[**UpdateMarketingFlow**](MarketingApi.md#updatemarketingflow) | **PUT** /v1/marketing/flows/{kind} | Change a flow: &#x60;{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }&#x60;. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
[**UpdateMarketingSegment**](MarketingApi.md#updatemarketingsegment) | **PUT** /v1/marketing/segments/{id} | Rename a segment or replace its rules: &#x60;{ name?, rules? }&#x60;. The member count is refreshed.
[**UpdateMarketingSubscriberTag**](MarketingApi.md#updatemarketingsubscribertag) | **PUT** /v1/marketing/subscribers/{id}/tags | Replace a subscriber’s tags: &#x60;{ tags: string[] }&#x60; (≤ 20).


<a name="createmarketingcampaign"></a>
# **CreateMarketingCampaign**
> MarketingCampaignResponse CreateMarketingCampaign ()

Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingCampaignExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
                MarketingCampaignResponse result = apiInstance.CreateMarketingCampaign();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingCampaign: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingcampaigncancel"></a>
# **CreateMarketingCampaignCancel**
> MarketingCampaignResponse CreateMarketingCampaignCancel (Guid id)

Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingCampaignCancelExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
                MarketingCampaignResponse result = apiInstance.CreateMarketingCampaignCancel(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingCampaignCancel: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingcampaignpreview"></a>
# **CreateMarketingCampaignPreview**
> CreateMarketingCampaignPreviewResponse CreateMarketingCampaignPreview (CreateMarketingCampaignPreviewRequest createMarketingCampaignPreviewRequest = null)

Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingCampaignPreviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var createMarketingCampaignPreviewRequest = new CreateMarketingCampaignPreviewRequest(); // CreateMarketingCampaignPreviewRequest |  (optional) 

            try
            {
                // Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
                CreateMarketingCampaignPreviewResponse result = apiInstance.CreateMarketingCampaignPreview(createMarketingCampaignPreviewRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingCampaignPreview: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest**|  | [optional] 

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingcampaignpreviewbyid"></a>
# **CreateMarketingCampaignPreviewById**
> CreateMarketingCampaignPreviewResponse CreateMarketingCampaignPreviewById (Guid id, CreateMarketingCampaignPreviewRequest createMarketingCampaignPreviewRequest = null)

Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingCampaignPreviewByIdExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 
            var createMarketingCampaignPreviewRequest = new CreateMarketingCampaignPreviewRequest(); // CreateMarketingCampaignPreviewRequest |  (optional) 

            try
            {
                // Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.
                CreateMarketingCampaignPreviewResponse result = apiInstance.CreateMarketingCampaignPreviewById(id, createMarketingCampaignPreviewRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingCampaignPreviewById: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 
 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest**|  | [optional] 

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingcampaignsend"></a>
# **CreateMarketingCampaignSend**
> MarketingCampaignResponse CreateMarketingCampaignSend (Guid id)

Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingCampaignSendExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
                MarketingCampaignResponse result = apiInstance.CreateMarketingCampaignSend(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingCampaignSend: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingcampaigntest"></a>
# **CreateMarketingCampaignTest**
> CreateMarketingCampaignTestResponse CreateMarketingCampaignTest (Guid id)

Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingCampaignTestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.
                CreateMarketingCampaignTestResponse result = apiInstance.CreateMarketingCampaignTest(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingCampaignTest: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**CreateMarketingCampaignTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingsegment"></a>
# **CreateMarketingSegment**
> MarketingSegmentResponse CreateMarketingSegment ()

Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingSegmentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
                MarketingSegmentResponse result = apiInstance.CreateMarketingSegment();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingSegment: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingsegmentmember"></a>
# **CreateMarketingSegmentMember**
> MarketingSegmentResponse CreateMarketingSegmentMember (Guid id)

Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingSegmentMemberExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.
                MarketingSegmentResponse result = apiInstance.CreateMarketingSegmentMember(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingSegmentMember: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingsegmentpreview"></a>
# **CreateMarketingSegmentPreview**
> CreateMarketingSegmentPreviewResponse CreateMarketingSegmentPreview ()

Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingSegmentPreviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.
                CreateMarketingSegmentPreviewResponse result = apiInstance.CreateMarketingSegmentPreview();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingSegmentPreview: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateMarketingSegmentPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingsubscriber"></a>
# **CreateMarketingSubscriber**
> MarketingSubscriberResponse CreateMarketingSubscriber ()

Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingSubscriberExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
                MarketingSubscriberResponse result = apiInstance.CreateMarketingSubscriber();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingSubscriber: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingsubscriberimport"></a>
# **CreateMarketingSubscriberImport**
> CreateMarketingSubscriberImportResponse CreateMarketingSubscriberImport ()

Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingSubscriberImportExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
                CreateMarketingSubscriberImportResponse result = apiInstance.CreateMarketingSubscriberImport();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingSubscriberImport: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateMarketingSubscriberImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="createmarketingsubscriberunsubscribe"></a>
# **CreateMarketingSubscriberUnsubscribe**
> MarketingSubscriberResponse CreateMarketingSubscriberUnsubscribe (Guid id)

Take a subscriber off the store’s list. Only the person can join again, from the store’s site.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateMarketingSubscriberUnsubscribeExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
                MarketingSubscriberResponse result = apiInstance.CreateMarketingSubscriberUnsubscribe(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.CreateMarketingSubscriberUnsubscribe: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="deletemarketingcampaign"></a>
# **DeleteMarketingCampaign**
> void DeleteMarketingCampaign (Guid id)

Delete a draft or canceled campaign. A sent campaign keeps its results.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteMarketingCampaignExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Delete a draft or canceled campaign. A sent campaign keeps its results.
                apiInstance.DeleteMarketingCampaign(id);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.DeleteMarketingCampaign: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

void (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content — the request succeeded and there is no body. |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="deletemarketingsegment"></a>
# **DeleteMarketingSegment**
> void DeleteMarketingSegment (Guid id)

Delete a segment. A discount code kept to it stops applying until another segment is picked.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteMarketingSegmentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Delete a segment. A discount code kept to it stops applying until another segment is picked.
                apiInstance.DeleteMarketingSegment(id);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.DeleteMarketingSegment: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

void (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content — the request succeeded and there is no body. |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="getmarketingcampaign"></a>
# **GetMarketingCampaign**
> MarketingCampaignResponse GetMarketingCampaign (Guid id)

One campaign: its content, audience, status and counts.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetMarketingCampaignExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // One campaign: its content, audience, status and counts.
                MarketingCampaignResponse result = apiInstance.GetMarketingCampaign(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.GetMarketingCampaign: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="getmarketingsegment"></a>
# **GetMarketingSegment**
> MarketingSegmentResponse GetMarketingSegment (Guid id)

One segment.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetMarketingSegmentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // One segment.
                MarketingSegmentResponse result = apiInstance.GetMarketingSegment(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.GetMarketingSegment: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="listmarketingcampaignsends"></a>
# **ListMarketingCampaignSends**
> ListMarketingCampaignSendsResponse ListMarketingCampaignSends (Guid id)

The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListMarketingCampaignSendsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).
                ListMarketingCampaignSendsResponse result = apiInstance.ListMarketingCampaignSends(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.ListMarketingCampaignSends: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**ListMarketingCampaignSendsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="listmarketingcampaigns"></a>
# **ListMarketingCampaigns**
> ListMarketingCampaignsResponse ListMarketingCampaigns ()

The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListMarketingCampaignsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).
                ListMarketingCampaignsResponse result = apiInstance.ListMarketingCampaigns();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.ListMarketingCampaigns: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingCampaignsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="listmarketingflows"></a>
# **ListMarketingFlows**
> ListMarketingFlowsResponse ListMarketingFlows ()

The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListMarketingFlowsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
                ListMarketingFlowsResponse result = apiInstance.ListMarketingFlows();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.ListMarketingFlows: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingFlowsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="listmarketingsegments"></a>
# **ListMarketingSegments**
> ListMarketingSegmentsResponse ListMarketingSegments ()

The store’s segments, newest first, each with its rules and last member count.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListMarketingSegmentsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // The store’s segments, newest first, each with its rules and last member count.
                ListMarketingSegmentsResponse result = apiInstance.ListMarketingSegments();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.ListMarketingSegments: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingSegmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="listmarketingsubscribers"></a>
# **ListMarketingSubscribers**
> ListMarketingSubscribersResponse ListMarketingSubscribers ()

The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListMarketingSubscribersExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);

            try
            {
                // The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).
                ListMarketingSubscribersResponse result = apiInstance.ListMarketingSubscribers();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.ListMarketingSubscribers: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingSubscribersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="updatemarketingcampaign"></a>
# **UpdateMarketingCampaign**
> MarketingCampaignResponse UpdateMarketingCampaign (Guid id)

Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateMarketingCampaignExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
                MarketingCampaignResponse result = apiInstance.UpdateMarketingCampaign(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.UpdateMarketingCampaign: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="updatemarketingflow"></a>
# **UpdateMarketingFlow**
> UpdateMarketingFlowResponse UpdateMarketingFlow (string kind)

Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateMarketingFlowExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var kind = "abandoned_cart";  // string | 

            try
            {
                // Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
                UpdateMarketingFlowResponse result = apiInstance.UpdateMarketingFlow(kind);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.UpdateMarketingFlow: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **string**|  | 

### Return type

**UpdateMarketingFlowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="updatemarketingsegment"></a>
# **UpdateMarketingSegment**
> MarketingSegmentResponse UpdateMarketingSegment (Guid id)

Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateMarketingSegmentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.
                MarketingSegmentResponse result = apiInstance.UpdateMarketingSegment(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.UpdateMarketingSegment: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

<a name="updatemarketingsubscribertag"></a>
# **UpdateMarketingSubscriberTag**
> MarketingSubscriberResponse UpdateMarketingSubscriberTag (Guid id)

Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateMarketingSubscriberTagExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new MarketingApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).
                MarketingSubscriberResponse result = apiInstance.UpdateMarketingSubscriberTag(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling MarketingApi.UpdateMarketingSubscriberTag: " + e.Message );
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Guid**|  | 

### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Error |  -  |
| **401** | Error |  -  |
| **403** | Error |  -  |
| **404** | Error |  -  |
| **429** | Error |  -  |
| **500** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


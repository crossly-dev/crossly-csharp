# net.crossly.Api.DiscountsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAutomaticDiscount**](DiscountsApi.md#createautomaticdiscount) | **POST** /v1/automatic-discounts | Create an automatic discount.
[**CreateAutomaticDiscountPreview**](DiscountsApi.md#createautomaticdiscountpreview) | **POST** /v1/automatic-discounts/preview | Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
[**CreateDiscountCode**](DiscountsApi.md#creatediscountcode) | **POST** /v1/discount-codes | Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
[**CreateDiscountCodeGenerate**](DiscountsApi.md#creatediscountcodegenerate) | **POST** /v1/discount-codes/{id}/generate | Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
[**CreateDiscountCodePauseAll**](DiscountsApi.md#creatediscountcodepauseall) | **POST** /v1/discount-codes/pause-all | Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
[**CreateDiscountCodeStatus**](DiscountsApi.md#creatediscountcodestatus) | **POST** /v1/discount-codes/{id}/status | Pause, resume (active) or archive a discount code.
[**CreateDiscountGiftCard**](DiscountsApi.md#creatediscountgiftcard) | **POST** /v1/discounts/gift-cards | Issue a store gift card (no payment): &#x60;{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }&#x60;. The code is emailed to the recipient and redeems to credit at the store.
[**CreateDiscountGiftCardResend**](DiscountsApi.md#creatediscountgiftcardresend) | **POST** /v1/discounts/gift-cards/{id}/resend | Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
[**CreateDiscountGiftCardVoid**](DiscountsApi.md#creatediscountgiftcardvoid) | **POST** /v1/discounts/gift-cards/{id}/void | Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
[**CreateDiscountHolder**](DiscountsApi.md#creatediscountholder) | **POST** /v1/discounts/holders | Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
[**CreateDiscountOfferRuleSendNow**](DiscountsApi.md#creatediscountofferrulesendnow) | **POST** /v1/discounts/offer-rules/send-now | Crossly shop: send a percent-off offer to the watchers of every watched live listing (or &#x60;listingIds&#x60;).
[**CreateDiscountSale**](DiscountsApi.md#creatediscountsale) | **POST** /v1/discounts/sales | Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
[**CreateDiscountSaleEnd**](DiscountsApi.md#creatediscountsaleend) | **POST** /v1/discounts/sales/{id}/end | End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
[**CreatePromoRule**](DiscountsApi.md#createpromorule) | **POST** /v1/promo-rules | Create a store promo rule.
[**CreatePromoRulePreview**](DiscountsApi.md#createpromorulepreview) | **POST** /v1/promo-rules/preview | Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
[**CreatePromoRuleStatus**](DiscountsApi.md#createpromorulestatus) | **POST** /v1/promo-rules/{id}/status | Pause, resume or archive a store promo rule.
[**DeleteAutomaticDiscount**](DiscountsApi.md#deleteautomaticdiscount) | **DELETE** /v1/automatic-discounts/{id} | Delete an automatic discount.
[**DeleteDiscountHolder**](DiscountsApi.md#deletediscountholder) | **DELETE** /v1/discounts/holders/{id} | Delete a Collection holders deal. Returns &#x60;{ ok }&#x60;.
[**DeletePromoRule**](DiscountsApi.md#deletepromorule) | **DELETE** /v1/promo-rules/{id} | Delete a store promo rule; carts stop getting it at once.
[**GetDiscountCode**](DiscountsApi.md#getdiscountcode) | **GET** /v1/discount-codes/{id} | One discount code with its rules and usage.
[**GetDiscountCodeShare**](DiscountsApi.md#getdiscountcodeshare) | **GET** /v1/discount-codes/{id}/share | The share link that pre-applies the code at checkout (the store page with ?code&#x3D;) and a QR code of it as a PNG data URL.
[**GetDiscountGiftCardSetting**](DiscountsApi.md#getdiscountgiftcardsetting) | **GET** /v1/discounts/gift-cards/settings | The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null &#x3D; never).
[**GetDiscountHolder**](DiscountsApi.md#getdiscountholder) | **GET** /v1/discounts/holders/{id} | One Collection holders deal with its usage (uses, cents given).
[**GetDiscountOfferRule**](DiscountsApi.md#getdiscountofferrule) | **GET** /v1/discounts/offer-rules | Your \&quot;send offers to interested buyers\&quot; rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
[**GetPromoRule**](DiscountsApi.md#getpromorule) | **GET** /v1/promo-rules/{id} | One store promo rule.
[**ListAutomaticDiscounts**](DiscountsApi.md#listautomaticdiscounts) | **GET** /v1/automatic-discounts | Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
[**ListDiscountCodeRedemptions**](DiscountsApi.md#listdiscountcoderedemptions) | **GET** /v1/discount-codes/{id}/redemptions | A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
[**ListDiscountCodes**](DiscountsApi.md#listdiscountcodes) | **GET** /v1/discount-codes | Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
[**ListDiscountGiftCards**](DiscountsApi.md#listdiscountgiftcards) | **GET** /v1/discounts/gift-cards | The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with &#x60;meta.summary&#x60;: sold, issued, redeemed and the balance outstanding. Codes are never returned.
[**ListDiscountHolders**](DiscountsApi.md#listdiscountholders) | **GET** /v1/discounts/holders | The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
[**ListDiscountOfferRuleActivity**](DiscountsApi.md#listdiscountofferruleactivity) | **GET** /v1/discounts/offer-rules/activity | Run history of the offer-rule workflows (&#x60;page&#x60;, &#x60;pageSize&#x60;).
[**ListDiscountSales**](DiscountsApi.md#listdiscountsales) | **GET** /v1/discounts/sales | Your timed sales, newest first: live, scheduled or ended (&#x60;status&#x60; filters), with the workflow that runs each.
[**ListPromoRules**](DiscountsApi.md#listpromorules) | **GET** /v1/promo-rules | Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
[**UpdateAutomaticDiscount**](DiscountsApi.md#updateautomaticdiscount) | **PUT** /v1/automatic-discounts/{id} | Replace an automatic discount.
[**UpdateDiscountCode**](DiscountsApi.md#updatediscountcode) | **PATCH** /v1/discount-codes/{id} | Update a discount code. The code itself can be renamed only until it is first used.
[**UpdateDiscountGiftCardSetting**](DiscountsApi.md#updatediscountgiftcardsetting) | **PUT** /v1/discounts/gift-cards/settings | Patch the store’s gift card settings: &#x60;{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }&#x60;.
[**UpdateDiscountHolder**](DiscountsApi.md#updatediscountholder) | **PUT** /v1/discounts/holders/{id} | Replace a Collection holders deal.
[**UpdateDiscountOfferRule**](DiscountsApi.md#updatediscountofferrule) | **PUT** /v1/discounts/offer-rules | Save the offer rules.
[**UpdatePromoRule**](DiscountsApi.md#updatepromorule) | **PUT** /v1/promo-rules/{id} | Replace a store promo rule.


<a name="createautomaticdiscount"></a>
# **CreateAutomaticDiscount**
> CreateAutomaticDiscountResponse CreateAutomaticDiscount (CreateAutomaticDiscountRequest createAutomaticDiscountRequest)

Create an automatic discount.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateAutomaticDiscountExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var createAutomaticDiscountRequest = new CreateAutomaticDiscountRequest(); // CreateAutomaticDiscountRequest | 

            try
            {
                // Create an automatic discount.
                CreateAutomaticDiscountResponse result = apiInstance.CreateAutomaticDiscount(createAutomaticDiscountRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateAutomaticDiscount: " + e.Message );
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
 **createAutomaticDiscountRequest** | **CreateAutomaticDiscountRequest**|  | 

### Return type

**CreateAutomaticDiscountResponse**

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

<a name="createautomaticdiscountpreview"></a>
# **CreateAutomaticDiscountPreview**
> CreateAutomaticDiscountPreviewResponse CreateAutomaticDiscountPreview (CreateAutomaticDiscountPreviewRequest createAutomaticDiscountPreviewRequest)

Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateAutomaticDiscountPreviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var createAutomaticDiscountPreviewRequest = new CreateAutomaticDiscountPreviewRequest(); // CreateAutomaticDiscountPreviewRequest | 

            try
            {
                // Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
                CreateAutomaticDiscountPreviewResponse result = apiInstance.CreateAutomaticDiscountPreview(createAutomaticDiscountPreviewRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateAutomaticDiscountPreview: " + e.Message );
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
 **createAutomaticDiscountPreviewRequest** | **CreateAutomaticDiscountPreviewRequest**|  | 

### Return type

**CreateAutomaticDiscountPreviewResponse**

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

<a name="creatediscountcode"></a>
# **CreateDiscountCode**
> DiscountCodeResponse CreateDiscountCode (CreateDiscountCodeRequest createDiscountCodeRequest)

Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountCodeExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var createDiscountCodeRequest = new CreateDiscountCodeRequest(); // CreateDiscountCodeRequest | 

            try
            {
                // Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
                DiscountCodeResponse result = apiInstance.CreateDiscountCode(createDiscountCodeRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountCode: " + e.Message );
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
 **createDiscountCodeRequest** | **CreateDiscountCodeRequest**|  | 

### Return type

**DiscountCodeResponse**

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

<a name="creatediscountcodegenerate"></a>
# **CreateDiscountCodeGenerate**
> CreateDiscountCodeGenerateResponse CreateDiscountCodeGenerate (string id, CreateDiscountCodeGenerateRequest createDiscountCodeGenerateRequest)

Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountCodeGenerateExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 
            var createDiscountCodeGenerateRequest = new CreateDiscountCodeGenerateRequest(); // CreateDiscountCodeGenerateRequest | 

            try
            {
                // Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
                CreateDiscountCodeGenerateResponse result = apiInstance.CreateDiscountCodeGenerate(id, createDiscountCodeGenerateRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountCodeGenerate: " + e.Message );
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
 **id** | **string**|  | 
 **createDiscountCodeGenerateRequest** | **CreateDiscountCodeGenerateRequest**|  | 

### Return type

**CreateDiscountCodeGenerateResponse**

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

<a name="creatediscountcodepauseall"></a>
# **CreateDiscountCodePauseAll**
> CreateDiscountCodePauseAllResponse CreateDiscountCodePauseAll (CreateDiscountCodePauseAllRequest createDiscountCodePauseAllRequest)

Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountCodePauseAllExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var createDiscountCodePauseAllRequest = new CreateDiscountCodePauseAllRequest(); // CreateDiscountCodePauseAllRequest | 

            try
            {
                // Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
                CreateDiscountCodePauseAllResponse result = apiInstance.CreateDiscountCodePauseAll(createDiscountCodePauseAllRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountCodePauseAll: " + e.Message );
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
 **createDiscountCodePauseAllRequest** | **CreateDiscountCodePauseAllRequest**|  | 

### Return type

**CreateDiscountCodePauseAllResponse**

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

<a name="creatediscountcodestatus"></a>
# **CreateDiscountCodeStatus**
> DiscountCodeResponse CreateDiscountCodeStatus (string id, CreatePromoRuleStatusRequest createPromoRuleStatusRequest)

Pause, resume (active) or archive a discount code.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountCodeStatusExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 
            var createPromoRuleStatusRequest = new CreatePromoRuleStatusRequest(); // CreatePromoRuleStatusRequest | 

            try
            {
                // Pause, resume (active) or archive a discount code.
                DiscountCodeResponse result = apiInstance.CreateDiscountCodeStatus(id, createPromoRuleStatusRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountCodeStatus: " + e.Message );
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
 **id** | **string**|  | 
 **createPromoRuleStatusRequest** | **CreatePromoRuleStatusRequest**|  | 

### Return type

**DiscountCodeResponse**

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

<a name="creatediscountgiftcard"></a>
# **CreateDiscountGiftCard**
> DiscountGiftCardResponse CreateDiscountGiftCard ()

Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountGiftCardExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.
                DiscountGiftCardResponse result = apiInstance.CreateDiscountGiftCard();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountGiftCard: " + e.Message );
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

**DiscountGiftCardResponse**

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

<a name="creatediscountgiftcardresend"></a>
# **CreateDiscountGiftCardResend**
> DiscountGiftCardResponse CreateDiscountGiftCardResend (Guid id)

Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountGiftCardResendExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
                DiscountGiftCardResponse result = apiInstance.CreateDiscountGiftCardResend(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountGiftCardResend: " + e.Message );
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

**DiscountGiftCardResponse**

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

<a name="creatediscountgiftcardvoid"></a>
# **CreateDiscountGiftCardVoid**
> DiscountGiftCardResponse CreateDiscountGiftCardVoid (Guid id)

Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountGiftCardVoidExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
                DiscountGiftCardResponse result = apiInstance.CreateDiscountGiftCardVoid(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountGiftCardVoid: " + e.Message );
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

**DiscountGiftCardResponse**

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

<a name="creatediscountholder"></a>
# **CreateDiscountHolder**
> CreateDiscountHolderResponse CreateDiscountHolder ()

Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountHolderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
                CreateDiscountHolderResponse result = apiInstance.CreateDiscountHolder();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountHolder: " + e.Message );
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

**CreateDiscountHolderResponse**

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

<a name="creatediscountofferrulesendnow"></a>
# **CreateDiscountOfferRuleSendNow**
> CreateDiscountOfferRuleSendNowResponse CreateDiscountOfferRuleSendNow ()

Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).

Body `{ percentOff (1-50), expiresInHours? (1-168, default 48), message?, listingIds? }`. A listing whose offer would be under the seller's offer floor is skipped (`skipped`).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountOfferRuleSendNowExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).
                CreateDiscountOfferRuleSendNowResponse result = apiInstance.CreateDiscountOfferRuleSendNow();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountOfferRuleSendNow: " + e.Message );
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

**CreateDiscountOfferRuleSendNowResponse**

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

<a name="creatediscountsale"></a>
# **CreateDiscountSale**
> CreateDiscountSaleResponse CreateDiscountSale ()

Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.

Body `{ name, discountType: \"percent\" | \"fixed_price\", percentOff? (1-75), fixedPriceCents?, startsAt?, endsAt, platforms?, filter?: { tagsAny?, labelsAny?, category?, minAgeDays?, maxAgeDays? }, floorCents? }`. Runs the store's sale workflow once (`runId`); the sale appears in GET /v1/discounts/sales a moment later and its prices go back when it ends. Only marketplaces whose prices can be put back take part.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountSaleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
                CreateDiscountSaleResponse result = apiInstance.CreateDiscountSale();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountSale: " + e.Message );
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

**CreateDiscountSaleResponse**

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

<a name="creatediscountsaleend"></a>
# **CreateDiscountSaleEnd**
> CreateDiscountSaleEndResponse CreateDiscountSaleEnd (string id)

End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDiscountSaleEndExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
                CreateDiscountSaleEndResponse result = apiInstance.CreateDiscountSaleEnd(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreateDiscountSaleEnd: " + e.Message );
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
 **id** | **string**|  | 

### Return type

**CreateDiscountSaleEndResponse**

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

<a name="createpromorule"></a>
# **CreatePromoRule**
> PromoRuleResponse CreatePromoRule (CreatePromoRuleRequest createPromoRuleRequest)

Create a store promo rule.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreatePromoRuleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var createPromoRuleRequest = new CreatePromoRuleRequest(); // CreatePromoRuleRequest | 

            try
            {
                // Create a store promo rule.
                PromoRuleResponse result = apiInstance.CreatePromoRule(createPromoRuleRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreatePromoRule: " + e.Message );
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
 **createPromoRuleRequest** | **CreatePromoRuleRequest**|  | 

### Return type

**PromoRuleResponse**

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

<a name="createpromorulepreview"></a>
# **CreatePromoRulePreview**
> CreatePromoRulePreviewResponse CreatePromoRulePreview (CreatePromoRulePreviewRequest createPromoRulePreviewRequest)

Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreatePromoRulePreviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var createPromoRulePreviewRequest = new CreatePromoRulePreviewRequest(); // CreatePromoRulePreviewRequest | 

            try
            {
                // Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
                CreatePromoRulePreviewResponse result = apiInstance.CreatePromoRulePreview(createPromoRulePreviewRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreatePromoRulePreview: " + e.Message );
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
 **createPromoRulePreviewRequest** | **CreatePromoRulePreviewRequest**|  | 

### Return type

**CreatePromoRulePreviewResponse**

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

<a name="createpromorulestatus"></a>
# **CreatePromoRuleStatus**
> PromoRuleResponse CreatePromoRuleStatus (string id, CreatePromoRuleStatusRequest createPromoRuleStatusRequest)

Pause, resume or archive a store promo rule.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreatePromoRuleStatusExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 
            var createPromoRuleStatusRequest = new CreatePromoRuleStatusRequest(); // CreatePromoRuleStatusRequest | 

            try
            {
                // Pause, resume or archive a store promo rule.
                PromoRuleResponse result = apiInstance.CreatePromoRuleStatus(id, createPromoRuleStatusRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.CreatePromoRuleStatus: " + e.Message );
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
 **id** | **string**|  | 
 **createPromoRuleStatusRequest** | **CreatePromoRuleStatusRequest**|  | 

### Return type

**PromoRuleResponse**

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

<a name="deleteautomaticdiscount"></a>
# **DeleteAutomaticDiscount**
> DeleteLiveClipResponse DeleteAutomaticDiscount (string id)

Delete an automatic discount.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteAutomaticDiscountExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Delete an automatic discount.
                DeleteLiveClipResponse result = apiInstance.DeleteAutomaticDiscount(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.DeleteAutomaticDiscount: " + e.Message );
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
 **id** | **string**|  | 

### Return type

**DeleteLiveClipResponse**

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

<a name="deletediscountholder"></a>
# **DeleteDiscountHolder**
> OkResponse DeleteDiscountHolder (Guid id)

Delete a Collection holders deal. Returns `{ ok }`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteDiscountHolderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Delete a Collection holders deal. Returns `{ ok }`.
                OkResponse result = apiInstance.DeleteDiscountHolder(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.DeleteDiscountHolder: " + e.Message );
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

**OkResponse**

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

<a name="deletepromorule"></a>
# **DeletePromoRule**
> DeleteLiveClipResponse DeletePromoRule (string id)

Delete a store promo rule; carts stop getting it at once.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeletePromoRuleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Delete a store promo rule; carts stop getting it at once.
                DeleteLiveClipResponse result = apiInstance.DeletePromoRule(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.DeletePromoRule: " + e.Message );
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
 **id** | **string**|  | 

### Return type

**DeleteLiveClipResponse**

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

<a name="getdiscountcode"></a>
# **GetDiscountCode**
> GetDiscountCodeResponse GetDiscountCode (string id)

One discount code with its rules and usage.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDiscountCodeExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // One discount code with its rules and usage.
                GetDiscountCodeResponse result = apiInstance.GetDiscountCode(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.GetDiscountCode: " + e.Message );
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
 **id** | **string**|  | 

### Return type

**GetDiscountCodeResponse**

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

<a name="getdiscountcodeshare"></a>
# **GetDiscountCodeShare**
> GetDiscountCodeShareResponse GetDiscountCodeShare (string id)

The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDiscountCodeShareExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.
                GetDiscountCodeShareResponse result = apiInstance.GetDiscountCodeShare(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.GetDiscountCodeShare: " + e.Message );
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
 **id** | **string**|  | 

### Return type

**GetDiscountCodeShareResponse**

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

<a name="getdiscountgiftcardsetting"></a>
# **GetDiscountGiftCardSetting**
> GetDiscountGiftCardSettingResponse GetDiscountGiftCardSetting ()

The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDiscountGiftCardSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).
                GetDiscountGiftCardSettingResponse result = apiInstance.GetDiscountGiftCardSetting();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.GetDiscountGiftCardSetting: " + e.Message );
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

**GetDiscountGiftCardSettingResponse**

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

<a name="getdiscountholder"></a>
# **GetDiscountHolder**
> GetDiscountHolderResponse GetDiscountHolder (Guid id)

One Collection holders deal with its usage (uses, cents given).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDiscountHolderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // One Collection holders deal with its usage (uses, cents given).
                GetDiscountHolderResponse result = apiInstance.GetDiscountHolder(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.GetDiscountHolder: " + e.Message );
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

**GetDiscountHolderResponse**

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

<a name="getdiscountofferrule"></a>
# **GetDiscountOfferRule**
> GetDiscountOfferRuleResponse GetDiscountOfferRule ()

Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDiscountOfferRuleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
                GetDiscountOfferRuleResponse result = apiInstance.GetDiscountOfferRule();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.GetDiscountOfferRule: " + e.Message );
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

**GetDiscountOfferRuleResponse**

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

<a name="getpromorule"></a>
# **GetPromoRule**
> PromoRuleResponse GetPromoRule (string id)

One store promo rule.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetPromoRuleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // One store promo rule.
                PromoRuleResponse result = apiInstance.GetPromoRule(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.GetPromoRule: " + e.Message );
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
 **id** | **string**|  | 

### Return type

**PromoRuleResponse**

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

<a name="listautomaticdiscounts"></a>
# **ListAutomaticDiscounts**
> ListAutomaticDiscountsResponse ListAutomaticDiscounts (string q = null, string status = null, decimal? page = null, decimal? pageSize = null)

Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListAutomaticDiscountsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var q = "q_example";  // string |  (optional) 
            var status = "status_example";  // string |  (optional) 
            var page = 8.14D;  // decimal? |  (optional) 
            var pageSize = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
                ListAutomaticDiscountsResponse result = apiInstance.ListAutomaticDiscounts(q, status, page, pageSize);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListAutomaticDiscounts: " + e.Message );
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
 **q** | **string**|  | [optional] 
 **status** | **string**|  | [optional] 
 **page** | **decimal?**|  | [optional] 
 **pageSize** | **decimal?**|  | [optional] 

### Return type

**ListAutomaticDiscountsResponse**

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

<a name="listdiscountcoderedemptions"></a>
# **ListDiscountCodeRedemptions**
> ListDiscountCodeRedemptionsResponse ListDiscountCodeRedemptions (string id, decimal? limit = null, decimal? offset = null)

A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDiscountCodeRedemptionsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 
            var limit = 8.14D;  // decimal? |  (optional) 
            var offset = 8.14D;  // decimal? |  (optional) 

            try
            {
                // A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
                ListDiscountCodeRedemptionsResponse result = apiInstance.ListDiscountCodeRedemptions(id, limit, offset);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListDiscountCodeRedemptions: " + e.Message );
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
 **id** | **string**|  | 
 **limit** | **decimal?**|  | [optional] 
 **offset** | **decimal?**|  | [optional] 

### Return type

**ListDiscountCodeRedemptionsResponse**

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

<a name="listdiscountcodes"></a>
# **ListDiscountCodes**
> ListDiscountCodesResponse ListDiscountCodes (string q = null, string status = null, decimal? page = null, decimal? pageSize = null)

Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDiscountCodesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var q = "q_example";  // string |  (optional) 
            var status = "status_example";  // string |  (optional) 
            var page = 8.14D;  // decimal? |  (optional) 
            var pageSize = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
                ListDiscountCodesResponse result = apiInstance.ListDiscountCodes(q, status, page, pageSize);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListDiscountCodes: " + e.Message );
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
 **q** | **string**|  | [optional] 
 **status** | **string**|  | [optional] 
 **page** | **decimal?**|  | [optional] 
 **pageSize** | **decimal?**|  | [optional] 

### Return type

**ListDiscountCodesResponse**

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

<a name="listdiscountgiftcards"></a>
# **ListDiscountGiftCards**
> ListDiscountGiftCardsResponse ListDiscountGiftCards ()

The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDiscountGiftCardsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.
                ListDiscountGiftCardsResponse result = apiInstance.ListDiscountGiftCards();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListDiscountGiftCards: " + e.Message );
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

**ListDiscountGiftCardsResponse**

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

<a name="listdiscountholders"></a>
# **ListDiscountHolders**
> ListDiscountHoldersResponse ListDiscountHolders (string q = null, string status = null, decimal? page = null, decimal? pageSize = null)

The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDiscountHoldersExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var q = "q_example";  // string |  (optional) 
            var status = "status_example";  // string |  (optional) 
            var page = 8.14D;  // decimal? |  (optional) 
            var pageSize = 8.14D;  // decimal? |  (optional) 

            try
            {
                // The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
                ListDiscountHoldersResponse result = apiInstance.ListDiscountHolders(q, status, page, pageSize);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListDiscountHolders: " + e.Message );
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
 **q** | **string**|  | [optional] 
 **status** | **string**|  | [optional] 
 **page** | **decimal?**|  | [optional] 
 **pageSize** | **decimal?**|  | [optional] 

### Return type

**ListDiscountHoldersResponse**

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

<a name="listdiscountofferruleactivity"></a>
# **ListDiscountOfferRuleActivity**
> ListWorkflowRunsResponse ListDiscountOfferRuleActivity ()

Run history of the offer-rule workflows (`page`, `pageSize`).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDiscountOfferRuleActivityExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Run history of the offer-rule workflows (`page`, `pageSize`).
                ListWorkflowRunsResponse result = apiInstance.ListDiscountOfferRuleActivity();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListDiscountOfferRuleActivity: " + e.Message );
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

**ListWorkflowRunsResponse**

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

<a name="listdiscountsales"></a>
# **ListDiscountSales**
> ListDiscountSalesResponse ListDiscountSales (string status = null)

Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDiscountSalesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var status = "live";  // string |  (optional) 

            try
            {
                // Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.
                ListDiscountSalesResponse result = apiInstance.ListDiscountSales(status);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListDiscountSales: " + e.Message );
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
 **status** | **string**|  | [optional] 

### Return type

**ListDiscountSalesResponse**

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

<a name="listpromorules"></a>
# **ListPromoRules**
> ListPromoRulesResponse ListPromoRules (bool? archived = null)

Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListPromoRulesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var archived = true;  // bool? |  (optional) 

            try
            {
                // Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
                ListPromoRulesResponse result = apiInstance.ListPromoRules(archived);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.ListPromoRules: " + e.Message );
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
 **archived** | **bool?**|  | [optional] 

### Return type

**ListPromoRulesResponse**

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

<a name="updateautomaticdiscount"></a>
# **UpdateAutomaticDiscount**
> CreateAutomaticDiscountResponse UpdateAutomaticDiscount (string id, CreateAutomaticDiscountRequest createAutomaticDiscountRequest)

Replace an automatic discount.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateAutomaticDiscountExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 
            var createAutomaticDiscountRequest = new CreateAutomaticDiscountRequest(); // CreateAutomaticDiscountRequest | 

            try
            {
                // Replace an automatic discount.
                CreateAutomaticDiscountResponse result = apiInstance.UpdateAutomaticDiscount(id, createAutomaticDiscountRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.UpdateAutomaticDiscount: " + e.Message );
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
 **id** | **string**|  | 
 **createAutomaticDiscountRequest** | **CreateAutomaticDiscountRequest**|  | 

### Return type

**CreateAutomaticDiscountResponse**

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

<a name="updatediscountcode"></a>
# **UpdateDiscountCode**
> DiscountCodeResponse UpdateDiscountCode (string id, UpdateDiscountCodeRequest updateDiscountCodeRequest)

Update a discount code. The code itself can be renamed only until it is first used.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDiscountCodeExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 
            var updateDiscountCodeRequest = new UpdateDiscountCodeRequest(); // UpdateDiscountCodeRequest | 

            try
            {
                // Update a discount code. The code itself can be renamed only until it is first used.
                DiscountCodeResponse result = apiInstance.UpdateDiscountCode(id, updateDiscountCodeRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.UpdateDiscountCode: " + e.Message );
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
 **id** | **string**|  | 
 **updateDiscountCodeRequest** | **UpdateDiscountCodeRequest**|  | 

### Return type

**DiscountCodeResponse**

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

<a name="updatediscountgiftcardsetting"></a>
# **UpdateDiscountGiftCardSetting**
> GetDiscountGiftCardSettingResponse UpdateDiscountGiftCardSetting ()

Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDiscountGiftCardSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.
                GetDiscountGiftCardSettingResponse result = apiInstance.UpdateDiscountGiftCardSetting();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.UpdateDiscountGiftCardSetting: " + e.Message );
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

**GetDiscountGiftCardSettingResponse**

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

<a name="updatediscountholder"></a>
# **UpdateDiscountHolder**
> CreateDiscountHolderResponse UpdateDiscountHolder (Guid id)

Replace a Collection holders deal.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDiscountHolderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Replace a Collection holders deal.
                CreateDiscountHolderResponse result = apiInstance.UpdateDiscountHolder(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.UpdateDiscountHolder: " + e.Message );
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

**CreateDiscountHolderResponse**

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

<a name="updatediscountofferrule"></a>
# **UpdateDiscountOfferRule**
> GetDiscountOfferRuleResponse UpdateDiscountOfferRule ()

Save the offer rules.

Body `{ bands: [{ minCents, maxCents|null, percentOff }], exclusions?: { nwt?, categories?, listedUnderHours?, labels?, skus? }, platforms: [{ platform, enabled, minPercent? }], followUps?: [{ afterDays, extraPercent }] (up to 2, within 7 days), minInterested? }`. Each marketplace's own minimum applies (Poshmark and Mercari 10%, eBay 5% to 50%, Crossly 1% to 50%); no offer goes under the seller's offer floor (net payout floor and break-even). Saved as one workflow per marketplace, active when enabled; their runs are in Automation run history.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDiscountOfferRuleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);

            try
            {
                // Save the offer rules.
                GetDiscountOfferRuleResponse result = apiInstance.UpdateDiscountOfferRule();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.UpdateDiscountOfferRule: " + e.Message );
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

**GetDiscountOfferRuleResponse**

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

<a name="updatepromorule"></a>
# **UpdatePromoRule**
> PromoRuleResponse UpdatePromoRule (string id, CreatePromoRuleRequest createPromoRuleRequest)

Replace a store promo rule.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdatePromoRuleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DiscountsApi(config);
            var id = "id_example";  // string | 
            var createPromoRuleRequest = new CreatePromoRuleRequest(); // CreatePromoRuleRequest | 

            try
            {
                // Replace a store promo rule.
                PromoRuleResponse result = apiInstance.UpdatePromoRule(id, createPromoRuleRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DiscountsApi.UpdatePromoRule: " + e.Message );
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
 **id** | **string**|  | 
 **createPromoRuleRequest** | **CreatePromoRuleRequest**|  | 

### Return type

**PromoRuleResponse**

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


# net.crossly.Api.StoreSettingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateStoreSettingCopy**](StoreSettingsApi.md#createstoresettingcopy) | **POST** /v1/store-settings/copy | Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
[**CreateStoreSettingImport**](StoreSettingsApi.md#createstoresettingimport) | **POST** /v1/store-settings/import | Import a settings file (from the export) into one of your stores.
[**CreateStoreSettingImportPreview**](StoreSettingsApi.md#createstoresettingimportpreview) | **POST** /v1/store-settings/import/preview | Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
[**GetStoreSettingCopyPreview**](StoreSettingsApi.md#getstoresettingcopypreview) | **GET** /v1/store-settings/copy/preview | Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
[**GetStoreSettingExport**](StoreSettingsApi.md#getstoresettingexport) | **GET** /v1/store-settings/export | Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.


<a name="createstoresettingcopy"></a>
# **CreateStoreSettingCopy**
> CreateStoreSettingCopyResponse CreateStoreSettingCopy (CreateStoreSettingCopyRequest createStoreSettingCopyRequest)

Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStoreSettingCopyExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StoreSettingsApi(config);
            var createStoreSettingCopyRequest = new CreateStoreSettingCopyRequest(); // CreateStoreSettingCopyRequest | 

            try
            {
                // Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
                CreateStoreSettingCopyResponse result = apiInstance.CreateStoreSettingCopy(createStoreSettingCopyRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StoreSettingsApi.CreateStoreSettingCopy: " + e.Message );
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
 **createStoreSettingCopyRequest** | **CreateStoreSettingCopyRequest**|  | 

### Return type

**CreateStoreSettingCopyResponse**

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

<a name="createstoresettingimport"></a>
# **CreateStoreSettingImport**
> CreateStoreSettingImportResponse CreateStoreSettingImport (CreateStoreSettingImportRequest createStoreSettingImportRequest)

Import a settings file (from the export) into one of your stores.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStoreSettingImportExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StoreSettingsApi(config);
            var createStoreSettingImportRequest = new CreateStoreSettingImportRequest(); // CreateStoreSettingImportRequest | 

            try
            {
                // Import a settings file (from the export) into one of your stores.
                CreateStoreSettingImportResponse result = apiInstance.CreateStoreSettingImport(createStoreSettingImportRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StoreSettingsApi.CreateStoreSettingImport: " + e.Message );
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
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest**|  | 

### Return type

**CreateStoreSettingImportResponse**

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

<a name="createstoresettingimportpreview"></a>
# **CreateStoreSettingImportPreview**
> CreateStoreSettingImportResponse CreateStoreSettingImportPreview (CreateStoreSettingImportRequest createStoreSettingImportRequest)

Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStoreSettingImportPreviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StoreSettingsApi(config);
            var createStoreSettingImportRequest = new CreateStoreSettingImportRequest(); // CreateStoreSettingImportRequest | 

            try
            {
                // Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
                CreateStoreSettingImportResponse result = apiInstance.CreateStoreSettingImportPreview(createStoreSettingImportRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StoreSettingsApi.CreateStoreSettingImportPreview: " + e.Message );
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
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest**|  | 

### Return type

**CreateStoreSettingImportResponse**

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

<a name="getstoresettingcopypreview"></a>
# **GetStoreSettingCopyPreview**
> CreateStoreSettingCopyResponse GetStoreSettingCopyPreview (Guid fromStorefrontId, string toStorefrontIds, string families = null, string mode = null)

Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStoreSettingCopyPreviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StoreSettingsApi(config);
            var fromStorefrontId = "fromStorefrontId_example";  // Guid | 
            var toStorefrontIds = "toStorefrontIds_example";  // string | Target store ids, comma-separated (at most 50).
            var families = "families_example";  // string | Comma-separated groups, or 'all' (default). (optional) 
            var mode = "merge";  // string |  (optional)  (default to merge)

            try
            {
                // Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
                CreateStoreSettingCopyResponse result = apiInstance.GetStoreSettingCopyPreview(fromStorefrontId, toStorefrontIds, families, mode);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StoreSettingsApi.GetStoreSettingCopyPreview: " + e.Message );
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
 **fromStorefrontId** | **Guid**|  | 
 **toStorefrontIds** | **string**| Target store ids, comma-separated (at most 50). | 
 **families** | **string**| Comma-separated groups, or &#39;all&#39; (default). | [optional] 
 **mode** | **string**|  | [optional] [default to merge]

### Return type

**CreateStoreSettingCopyResponse**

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

<a name="getstoresettingexport"></a>
# **GetStoreSettingExport**
> GetStoreSettingExportResponse GetStoreSettingExport (Guid storefrontId, string families = null)

Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStoreSettingExportExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StoreSettingsApi(config);
            var storefrontId = "storefrontId_example";  // Guid | 
            var families = "families_example";  // string | Comma-separated groups, or 'all' (default). (optional) 

            try
            {
                // Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.
                GetStoreSettingExportResponse result = apiInstance.GetStoreSettingExport(storefrontId, families);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StoreSettingsApi.GetStoreSettingExport: " + e.Message );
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
 **storefrontId** | **Guid**|  | 
 **families** | **string**| Comma-separated groups, or &#39;all&#39; (default). | [optional] 

### Return type

**GetStoreSettingExportResponse**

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


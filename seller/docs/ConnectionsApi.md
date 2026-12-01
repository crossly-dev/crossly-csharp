# net.crossly.Api.ConnectionsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteDevice**](ConnectionsApi.md#deletedevice) | **DELETE** /v1/devices/{id} | Unpair a machine. Its access ends at once and any waiting print job is cancelled.
[**GetConnectionHealth**](ConnectionsApi.md#getconnectionhealth) | **GET** /v1/connection-health | Health of each connected marketplace account, with a plain-English diagnosis.
[**GetDeviceOverview**](ConnectionsApi.md#getdeviceoverview) | **GET** /v1/devices/overview | Everything Crossly runs on: the browser extension, paired computers, the seller app and print agents.
[**GetDeviceSetting**](ConnectionsApi.md#getdevicesetting) | **GET** /v1/devices/{id}/settings | A paired computer&#39;s own controls: keep-warm accounts, backups, printing defaults.
[**ListDeviceActivity**](ConnectionsApi.md#listdeviceactivity) | **GET** /v1/devices/{id}/activity | What a paired computer did: keep-warm visits, backups and print jobs, newest first.
[**ListDevices**](ConnectionsApi.md#listdevices) | **GET** /v1/devices | Machines paired to this account, and what each can do.
[**UpdateDevice**](ConnectionsApi.md#updatedevice) | **PATCH** /v1/devices/{id} | Rename a paired machine.
[**UpdateDeviceSetting**](ConnectionsApi.md#updatedevicesetting) | **PATCH** /v1/devices/{id}/settings | Change a paired computer&#39;s controls. Any subset; null resets a field to Crossly&#39;s default.


<a name="deletedevice"></a>
# **DeleteDevice**
> DeleteDeviceResponse DeleteDevice (string id)

Unpair a machine. Its access ends at once and any waiting print job is cancelled.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteDeviceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Unpair a machine. Its access ends at once and any waiting print job is cancelled.
                DeleteDeviceResponse result = apiInstance.DeleteDevice(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.DeleteDevice: " + e.Message );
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

**DeleteDeviceResponse**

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

<a name="getconnectionhealth"></a>
# **GetConnectionHealth**
> GetConnectionHealthResponse GetConnectionHealth (bool? includeUnconnected = null)

Health of each connected marketplace account, with a plain-English diagnosis.

One entry per ACCOUNT, not per platform — a healthy slot 1 must not speak for a dead slot 2. States that were never measured are reported as \"unknown\" rather than as failures.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetConnectionHealthExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);
            var includeUnconnected = true;  // bool? |  (optional) 

            try
            {
                // Health of each connected marketplace account, with a plain-English diagnosis.
                GetConnectionHealthResponse result = apiInstance.GetConnectionHealth(includeUnconnected);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.GetConnectionHealth: " + e.Message );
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
 **includeUnconnected** | **bool?**|  | [optional] 

### Return type

**GetConnectionHealthResponse**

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

<a name="getdeviceoverview"></a>
# **GetDeviceOverview**
> GetDeviceOverviewResponse GetDeviceOverview ()

Everything Crossly runs on: the browser extension, paired computers, the seller app and print agents.

extension: the newest release, whether a browser is talking to Crossly now, each browser profile with its last heartbeat and build, and the cookie accounts the extension keeps signed in. desktop: the paired computers. phones: the seller-app sign-ins (null when they could not be read) and the phones with alerts on. print: the paired computers that can print.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDeviceOverviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);

            try
            {
                // Everything Crossly runs on: the browser extension, paired computers, the seller app and print agents.
                GetDeviceOverviewResponse result = apiInstance.GetDeviceOverview();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.GetDeviceOverview: " + e.Message );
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

**GetDeviceOverviewResponse**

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

<a name="getdevicesetting"></a>
# **GetDeviceSetting**
> GetDeviceSettingResponse GetDeviceSetting (string id)

A paired computer's own controls: keep-warm accounts, backups, printing defaults.

Also returns what each control may choose from: the connected accounts the computer can keep signed in, its printers, the label sizes it can print, and Crossly’s defaults. A null setting follows the default.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDeviceSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // A paired computer's own controls: keep-warm accounts, backups, printing defaults.
                GetDeviceSettingResponse result = apiInstance.GetDeviceSetting(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.GetDeviceSetting: " + e.Message );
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

**GetDeviceSettingResponse**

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

<a name="listdeviceactivity"></a>
# **ListDeviceActivity**
> ListDeviceActivityResponse ListDeviceActivity (string id, string kind = null, int? limit = null)

What a paired computer did: keep-warm visits, backups and print jobs, newest first.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDeviceActivityExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);
            var id = "id_example";  // string | 
            var kind = "keep_warm";  // string |  (optional) 
            var limit = 56;  // int? |  (optional) 

            try
            {
                // What a paired computer did: keep-warm visits, backups and print jobs, newest first.
                ListDeviceActivityResponse result = apiInstance.ListDeviceActivity(id, kind, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.ListDeviceActivity: " + e.Message );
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
 **kind** | **string**|  | [optional] 
 **limit** | **int?**|  | [optional] 

### Return type

**ListDeviceActivityResponse**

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

<a name="listdevices"></a>
# **ListDevices**
> ListDevicesResponse ListDevices ()

Machines paired to this account, and what each can do.

Capabilities are what the machine DECLARED it can do at pairing — print, scan_watch, browser, cookie_jar, proxy_bind, scale. A machine only declares \"scale\" when one actually answered, never on the assumption that one might.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListDevicesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);

            try
            {
                // Machines paired to this account, and what each can do.
                ListDevicesResponse result = apiInstance.ListDevices();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.ListDevices: " + e.Message );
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

**ListDevicesResponse**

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

<a name="updatedevice"></a>
# **UpdateDevice**
> UpdateDeviceResponse UpdateDevice (string id, UpdateDeviceRequest updateDeviceRequest)

Rename a paired machine.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDeviceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);
            var id = "id_example";  // string | 
            var updateDeviceRequest = new UpdateDeviceRequest(); // UpdateDeviceRequest | 

            try
            {
                // Rename a paired machine.
                UpdateDeviceResponse result = apiInstance.UpdateDevice(id, updateDeviceRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.UpdateDevice: " + e.Message );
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
 **updateDeviceRequest** | **UpdateDeviceRequest**|  | 

### Return type

**UpdateDeviceResponse**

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

<a name="updatedevicesetting"></a>
# **UpdateDeviceSetting**
> UpdateDeviceSettingResponse UpdateDeviceSetting (string id, UpdateDeviceSettingRequest updateDeviceSettingRequest)

Change a paired computer's controls. Any subset; null resets a field to Crossly's default.

keepWarmAccountIds: null = every eligible connected account, [] = none. The computer picks the change up on its next policy refresh (within the hour); print defaults apply to the next job queued.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDeviceSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ConnectionsApi(config);
            var id = "id_example";  // string | 
            var updateDeviceSettingRequest = new UpdateDeviceSettingRequest(); // UpdateDeviceSettingRequest | 

            try
            {
                // Change a paired computer's controls. Any subset; null resets a field to Crossly's default.
                UpdateDeviceSettingResponse result = apiInstance.UpdateDeviceSetting(id, updateDeviceSettingRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ConnectionsApi.UpdateDeviceSetting: " + e.Message );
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
 **updateDeviceSettingRequest** | **UpdateDeviceSettingRequest**|  | 

### Return type

**UpdateDeviceSettingResponse**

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


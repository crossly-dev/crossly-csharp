# net.crossly.Api.IntegrationsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateCrmIntegration**](IntegrationsApi.md#createcrmintegration) | **POST** /v1/crm/integrations | Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
[**CreateCrmIntegrationTest**](IntegrationsApi.md#createcrmintegrationtest) | **POST** /v1/crm/integrations/{id}/test | Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
[**CreateDesignToolImport**](IntegrationsApi.md#createdesigntoolimport) | **POST** /v1/design-tools/import | Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
[**CreateEmailProvider**](IntegrationsApi.md#createemailprovider) | **POST** /v1/email-providers | Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
[**CreateEmailProviderTest**](IntegrationsApi.md#createemailprovidertest) | **POST** /v1/email-providers/{id}/test | Send a real test email through the sender; the result is one sanitized line.
[**CreateEmailProviderWebhookUrl**](IntegrationsApi.md#createemailproviderwebhookurl) | **POST** /v1/email-providers/{id}/webhook-url | Make a new event webhook URL for the sender (the old one stops working). It is returned once.
[**CreateIntegrationLinearIssue**](IntegrationsApi.md#createintegrationlinearissue) | **POST** /v1/integrations/linear/issues | Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection&#39;s team (or &#x60;teamId&#x60;). The body links back to the record in Crossly.
[**CreateIntegrationNotionConnectUrl**](IntegrationsApi.md#createintegrationnotionconnecturl) | **POST** /v1/integrations/notion/connect-url | The Notion consent URL to open in a browser. Share one page in Notion&#39;s picker; Crossly makes its databases there.
[**CreateIntegrationNotionSync**](IntegrationsApi.md#createintegrationnotionsync) | **POST** /v1/integrations/notion/sync | Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).
[**CreateIntegrationQuickbookAccountDefault**](IntegrationsApi.md#createintegrationquickbookaccountdefault) | **POST** /v1/integrations/quickbooks/accounts/defaults | Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.
[**CreateIntegrationQuickbookConnectUrl**](IntegrationsApi.md#createintegrationquickbookconnecturl) | **POST** /v1/integrations/quickbooks/connect-url | Intuit&#39;s consent URL to open in a browser. Connecting lands on the QuickBooks settings page.
[**CreateIntegrationQuickbookDocRepost**](IntegrationsApi.md#createintegrationquickbookdocrepost) | **POST** /v1/integrations/quickbooks/docs/{id}/repost | Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).
[**CreateIntegrationQuickbookStart**](IntegrationsApi.md#createintegrationquickbookstart) | **POST** /v1/integrations/quickbooks/start | Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.
[**CreateIntegrationQuickbookSync**](IntegrationsApi.md#createintegrationquickbooksync) | **POST** /v1/integrations/quickbooks/sync | Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).
[**CreateIntegrationSlackTest**](IntegrationsApi.md#createintegrationslacktest) | **POST** /v1/integrations/slack/{id}/test | Post a test message to the chosen channel.
[**CreateIntegrationSupabaseConnectUrl**](IntegrationsApi.md#createintegrationsupabaseconnecturl) | **POST** /v1/integrations/supabase/connect-url | The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.
[**CreateIntegrationSupabaseSync**](IntegrationsApi.md#createintegrationsupabasesync) | **POST** /v1/integrations/supabase/sync | Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).
[**CreateNotificationIntegration**](IntegrationsApi.md#createnotificationintegration) | **POST** /v1/notification-integrations | Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
[**CreateNotificationIntegrationTest**](IntegrationsApi.md#createnotificationintegrationtest) | **POST** /v1/notification-integrations/{id}/test | Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
[**CreateNotifyAction**](IntegrationsApi.md#createnotifyaction) | **POST** /v1/notify/actions | Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
[**CreatePrintMailCredential**](IntegrationsApi.md#createprintmailcredential) | **POST** /v1/print-mail/credentials | Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
[**CreatePrintMailCredentialTest**](IntegrationsApi.md#createprintmailcredentialtest) | **POST** /v1/print-mail/credentials/test | Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
[**CreatePrintMailCredentialTestById**](IntegrationsApi.md#createprintmailcredentialtestbyid) | **POST** /v1/print-mail/credentials/{id}/test | Re-check a saved Lob or PostGrid key; the result is one sanitized line.
[**DeleteCrmIntegration**](IntegrationsApi.md#deletecrmintegration) | **DELETE** /v1/crm/integrations/{id} | Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
[**DeleteDesignTool**](IntegrationsApi.md#deletedesigntool) | **DELETE** /v1/design-tools/{tool} | Disconnect Figma or Canva for the store.
[**DeleteDiscord**](IntegrationsApi.md#deletediscord) | **DELETE** /v1/discord | Disconnect your Discord account: alerts and store commands stop.
[**DeleteDiscordFeed**](IntegrationsApi.md#deletediscordfeed) | **DELETE** /v1/discord/feeds/{id} | Turn off a store feed you set up in a Discord channel.
[**DeleteEmailProvider**](IntegrationsApi.md#deleteemailprovider) | **DELETE** /v1/email-providers/{id} | Disconnect an email sender. The next newest becomes the default.
[**DeleteIntegrationLinear**](IntegrationsApi.md#deleteintegrationlinear) | **DELETE** /v1/integrations/linear | Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.
[**DeleteIntegrationNotion**](IntegrationsApi.md#deleteintegrationnotion) | **DELETE** /v1/integrations/notion | Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.
[**DeleteIntegrationQuickbook**](IntegrationsApi.md#deleteintegrationquickbook) | **DELETE** /v1/integrations/quickbooks | Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.
[**DeleteIntegrationSentry**](IntegrationsApi.md#deleteintegrationsentry) | **DELETE** /v1/integrations/sentry | Disconnect the store&#39;s Sentry integration (its tokens are deleted).
[**DeleteIntegrationSentryLink**](IntegrationsApi.md#deleteintegrationsentrylink) | **DELETE** /v1/integrations/sentry/links/{id} | Unlink one Sentry issue from its Crossly record.
[**DeleteIntegrationSlack**](IntegrationsApi.md#deleteintegrationslack) | **DELETE** /v1/integrations/slack/{id} | Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.
[**DeleteIntegrationSupabase**](IntegrationsApi.md#deleteintegrationsupabase) | **DELETE** /v1/integrations/supabase | Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.
[**DeleteNotificationIntegration**](IntegrationsApi.md#deletenotificationintegration) | **DELETE** /v1/notification-integrations/{id} | Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
[**DeletePrintMailCredential**](IntegrationsApi.md#deleteprintmailcredential) | **DELETE** /v1/print-mail/credentials/{id} | Remove a print and mail account.
[**GetDesignTool**](IntegrationsApi.md#getdesigntool) | **GET** /v1/design-tools/{tool} | Whether Figma or Canva is connected for the store, and as whom. Never the token.
[**GetDiscord**](IntegrationsApi.md#getdiscord) | **GET** /v1/discord | Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.
[**GetIntegration**](IntegrationsApi.md#getintegration) | **GET** /v1/integrations | Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
[**GetIntegrationLinear**](IntegrationsApi.md#getintegrationlinear) | **GET** /v1/integrations/linear | The store&#39;s Linear connection: workspace, team, project, labels, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Linear app.
[**GetIntegrationNotion**](IntegrationsApi.md#getintegrationnotion) | **GET** /v1/integrations/notion | The store&#39;s Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.
[**GetIntegrationQuickbook**](IntegrationsApi.md#getintegrationquickbook) | **GET** /v1/integrations/quickbooks | The store&#39;s QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.
[**GetIntegrationSentry**](IntegrationsApi.md#getintegrationsentry) | **GET** /v1/integrations/sentry | The store&#39;s Sentry integration: configured, install link, linked org and status.
[**GetIntegrationSlack**](IntegrationsApi.md#getintegrationslack) | **GET** /v1/integrations/slack | The store&#39;s Slack workspaces: channel, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Slack app.
[**GetIntegrationSlackChannel**](IntegrationsApi.md#getintegrationslackchannel) | **GET** /v1/integrations/slack/{id}/channels | Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).
[**GetIntegrationSupabase**](IntegrationsApi.md#getintegrationsupabase) | **GET** /v1/integrations/supabase | Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.
[**GetPrintMailEstimate**](IntegrationsApi.md#getprintmailestimate) | **GET** /v1/print-mail/estimate | Estimate a printed lookbook send: pieces × the seller&#39;s own per-piece price, per format the account&#39;s provider prints.
[**ListCrmIntegrationLogs**](IntegrationsApi.md#listcrmintegrationlogs) | **GET** /v1/crm/integrations/{id}/logs | A CRM connection&#39;s delivery log, newest first, paged; filter by status.
[**ListCrmIntegrations**](IntegrationsApi.md#listcrmintegrations) | **GET** /v1/crm/integrations | The store&#39;s CRM connections: provider, name, sync settings, health. Secrets are redacted.
[**ListIntegrationLinearIssues**](IntegrationsApi.md#listintegrationlinearissues) | **GET** /v1/integrations/linear/issues | Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by &#x60;recordType&#x60; + &#x60;recordId&#x60;, or &#x60;state&#x60;.
[**ListIntegrationLinearTeamLabels**](IntegrationsApi.md#listintegrationlinearteamlabels) | **GET** /v1/integrations/linear/teams/{teamId}/labels | A Linear team&#39;s labels and the workspace&#39;s labels, for &#x60;labelIds&#x60;.
[**ListIntegrationLinearTeamProjects**](IntegrationsApi.md#listintegrationlinearteamprojects) | **GET** /v1/integrations/linear/teams/{teamId}/projects | A Linear team&#39;s projects, for &#x60;projectId&#x60;.
[**ListIntegrationLinearTeams**](IntegrationsApi.md#listintegrationlinearteams) | **GET** /v1/integrations/linear/teams | Teams in the connected Linear workspace, for &#x60;teamId&#x60;.
[**ListIntegrationNotionPages**](IntegrationsApi.md#listintegrationnotionpages) | **GET** /v1/integrations/notion/pages | The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.
[**ListIntegrationQuickbookAccounts**](IntegrationsApi.md#listintegrationquickbookaccounts) | **GET** /v1/integrations/quickbooks/accounts | The QuickBooks company&#39;s active accounts (id, name, type), for the account mapping.
[**ListIntegrationQuickbookDocs**](IntegrationsApi.md#listintegrationquickbookdocs) | **GET** /v1/integrations/quickbooks/docs | Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with &#x60;cursor&#x60;.
[**ListIntegrationQuickbookTaxCodes**](IntegrationsApi.md#listintegrationquickbooktaxcodes) | **GET** /v1/integrations/quickbooks/tax-codes | The QuickBooks company&#39;s tax codes (companies outside the US pick the exempt one every line carries).
[**ListIntegrationSentryActions**](IntegrationsApi.md#listintegrationsentryactions) | **GET** /v1/integrations/sentry/actions | The Sentry Alert Action log: each alert event Crossly acted on and what it did.
[**ListIntegrationSentryLinks**](IntegrationsApi.md#listintegrationsentrylinks) | **GET** /v1/integrations/sentry/links | Sentry issues linked to the store&#39;s listings, orders and workflow runs.
[**ListIntegrationSupabaseProjects**](IntegrationsApi.md#listintegrationsupabaseprojects) | **GET** /v1/integrations/supabase/projects | The connected Supabase account&#39;s projects (ref, name, region, status), to pick one.
[**ListNotificationIntegrations**](IntegrationsApi.md#listnotificationintegrations) | **GET** /v1/notification-integrations | Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
[**ListPrintMailCredentials**](IntegrationsApi.md#listprintmailcredentials) | **GET** /v1/print-mail/credentials | The store&#39;s Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
[**UpdateCrmIntegration**](IntegrationsApi.md#updatecrmintegration) | **PATCH** /v1/crm/integrations/{id} | Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
[**UpdateDesignTool**](IntegrationsApi.md#updatedesigntool) | **PUT** /v1/design-tools/{tool} | Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
[**UpdateDiscordAlert**](IntegrationsApi.md#updatediscordalert) | **PATCH** /v1/discord/alerts | Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.
[**UpdateEmailProvider**](IntegrationsApi.md#updateemailprovider) | **PATCH** /v1/email-providers/{id} | Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
[**UpdateIntegrationLinear**](IntegrationsApi.md#updateintegrationlinear) | **PATCH** /v1/integrations/linear | Set the team issues are filed in (&#x60;teamId&#x60;, null stops automatic issues), the project and labels, and which store events file an issue (&#x60;events&#x60;).
[**UpdateIntegrationNotionPage**](IntegrationsApi.md#updateintegrationnotionpage) | **PUT** /v1/integrations/notion/page | Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.
[**UpdateIntegrationNotionSetting**](IntegrationsApi.md#updateintegrationnotionsetting) | **PATCH** /v1/integrations/notion/settings | Turn the optional Crossly Listings database on or off.
[**UpdateIntegrationQuickbookSetting**](IntegrationsApi.md#updateintegrationquickbooksetting) | **PATCH** /v1/integrations/quickbooks/settings | Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.
[**UpdateIntegrationSlack**](IntegrationsApi.md#updateintegrationslack) | **PATCH** /v1/integrations/slack/{id} | Set the channel Crossly posts to (&#x60;channelId&#x60;, null to stop) and which events it posts (&#x60;notify&#x60;).
[**UpdateIntegrationSupabaseProject**](IntegrationsApi.md#updateintegrationsupabaseproject) | **PUT** /v1/integrations/supabase/project | Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.
[**UpdateNotificationIntegration**](IntegrationsApi.md#updatenotificationintegration) | **PATCH** /v1/notification-integrations/{id} | Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
[**UpdatePrintMailCredential**](IntegrationsApi.md#updateprintmailcredential) | **PATCH** /v1/print-mail/credentials/{id} | Change a print and mail account: label, return address, per-piece prices (cents per format).


<a name="createcrmintegration"></a>
# **CreateCrmIntegration**
> CreateCrmIntegrationResponse CreateCrmIntegration (CreateCrmIntegrationRequest createCrmIntegrationRequest = null)

Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateCrmIntegrationExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var createCrmIntegrationRequest = new CreateCrmIntegrationRequest(); // CreateCrmIntegrationRequest |  (optional) 

            try
            {
                // Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
                CreateCrmIntegrationResponse result = apiInstance.CreateCrmIntegration(createCrmIntegrationRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateCrmIntegration: " + e.Message );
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
 **createCrmIntegrationRequest** | **CreateCrmIntegrationRequest**|  | [optional] 

### Return type

**CreateCrmIntegrationResponse**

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

<a name="createcrmintegrationtest"></a>
# **CreateCrmIntegrationTest**
> CreateCrmIntegrationTestResponse CreateCrmIntegrationTest (string id)

Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateCrmIntegrationTestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
                CreateCrmIntegrationTestResponse result = apiInstance.CreateCrmIntegrationTest(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateCrmIntegrationTest: " + e.Message );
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

**CreateCrmIntegrationTestResponse**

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

<a name="createdesigntoolimport"></a>
# **CreateDesignToolImport**
> CreateDesignToolImportResponse CreateDesignToolImport (CreateDesignToolImportRequest createDesignToolImportRequest = null)

Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateDesignToolImportExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var createDesignToolImportRequest = new CreateDesignToolImportRequest(); // CreateDesignToolImportRequest |  (optional) 

            try
            {
                // Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
                CreateDesignToolImportResponse result = apiInstance.CreateDesignToolImport(createDesignToolImportRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateDesignToolImport: " + e.Message );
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
 **createDesignToolImportRequest** | **CreateDesignToolImportRequest**|  | [optional] 

### Return type

**CreateDesignToolImportResponse**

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

<a name="createemailprovider"></a>
# **CreateEmailProvider**
> CreateEmailProviderResponse CreateEmailProvider (CreateEmailProviderRequest createEmailProviderRequest = null)

Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateEmailProviderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var createEmailProviderRequest = new CreateEmailProviderRequest(); // CreateEmailProviderRequest |  (optional) 

            try
            {
                // Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
                CreateEmailProviderResponse result = apiInstance.CreateEmailProvider(createEmailProviderRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateEmailProvider: " + e.Message );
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
 **createEmailProviderRequest** | **CreateEmailProviderRequest**|  | [optional] 

### Return type

**CreateEmailProviderResponse**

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

<a name="createemailprovidertest"></a>
# **CreateEmailProviderTest**
> CreateEmailProviderTestResponse CreateEmailProviderTest (string id, CreateEmailProviderTestRequest createEmailProviderTestRequest = null)

Send a real test email through the sender; the result is one sanitized line.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateEmailProviderTestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 
            var createEmailProviderTestRequest = new CreateEmailProviderTestRequest(); // CreateEmailProviderTestRequest |  (optional) 

            try
            {
                // Send a real test email through the sender; the result is one sanitized line.
                CreateEmailProviderTestResponse result = apiInstance.CreateEmailProviderTest(id, createEmailProviderTestRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateEmailProviderTest: " + e.Message );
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
 **createEmailProviderTestRequest** | **CreateEmailProviderTestRequest**|  | [optional] 

### Return type

**CreateEmailProviderTestResponse**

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

<a name="createemailproviderwebhookurl"></a>
# **CreateEmailProviderWebhookUrl**
> CreateEmailProviderWebhookUrlResponse CreateEmailProviderWebhookUrl (string id)

Make a new event webhook URL for the sender (the old one stops working). It is returned once.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateEmailProviderWebhookUrlExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Make a new event webhook URL for the sender (the old one stops working). It is returned once.
                CreateEmailProviderWebhookUrlResponse result = apiInstance.CreateEmailProviderWebhookUrl(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateEmailProviderWebhookUrl: " + e.Message );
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

**CreateEmailProviderWebhookUrlResponse**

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

<a name="createintegrationlinearissue"></a>
# **CreateIntegrationLinearIssue**
> CreateIntegrationLinearIssueResponse CreateIntegrationLinearIssue (CreateIntegrationLinearIssueRequest createIntegrationLinearIssueRequest = null)

Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationLinearIssueExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var createIntegrationLinearIssueRequest = new CreateIntegrationLinearIssueRequest(); // CreateIntegrationLinearIssueRequest |  (optional) 

            try
            {
                // Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.
                CreateIntegrationLinearIssueResponse result = apiInstance.CreateIntegrationLinearIssue(createIntegrationLinearIssueRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationLinearIssue: " + e.Message );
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
 **createIntegrationLinearIssueRequest** | **CreateIntegrationLinearIssueRequest**|  | [optional] 

### Return type

**CreateIntegrationLinearIssueResponse**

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

<a name="createintegrationnotionconnecturl"></a>
# **CreateIntegrationNotionConnectUrl**
> IntegrationResponse CreateIntegrationNotionConnectUrl ()

The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationNotionConnectUrlExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.
                IntegrationResponse result = apiInstance.CreateIntegrationNotionConnectUrl();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationNotionConnectUrl: " + e.Message );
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

**IntegrationResponse**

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

<a name="createintegrationnotionsync"></a>
# **CreateIntegrationNotionSync**
> IntegrationResponse2 CreateIntegrationNotionSync ()

Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationNotionSyncExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).
                IntegrationResponse2 result = apiInstance.CreateIntegrationNotionSync();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationNotionSync: " + e.Message );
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

**IntegrationResponse2**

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

<a name="createintegrationquickbookaccountdefault"></a>
# **CreateIntegrationQuickbookAccountDefault**
> CreateIntegrationQuickbookStartResponse CreateIntegrationQuickbookAccountDefault ()

Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationQuickbookAccountDefaultExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.
                CreateIntegrationQuickbookStartResponse result = apiInstance.CreateIntegrationQuickbookAccountDefault();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationQuickbookAccountDefault: " + e.Message );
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

**CreateIntegrationQuickbookStartResponse**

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

<a name="createintegrationquickbookconnecturl"></a>
# **CreateIntegrationQuickbookConnectUrl**
> IntegrationResponse CreateIntegrationQuickbookConnectUrl ()

Intuit's consent URL to open in a browser. Connecting lands on the QuickBooks settings page.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationQuickbookConnectUrlExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Intuit's consent URL to open in a browser. Connecting lands on the QuickBooks settings page.
                IntegrationResponse result = apiInstance.CreateIntegrationQuickbookConnectUrl();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationQuickbookConnectUrl: " + e.Message );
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

**IntegrationResponse**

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

<a name="createintegrationquickbookdocrepost"></a>
# **CreateIntegrationQuickbookDocRepost**
> CreateIntegrationQuickbookDocRepostResponse CreateIntegrationQuickbookDocRepost (string id)

Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationQuickbookDocRepostExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).
                CreateIntegrationQuickbookDocRepostResponse result = apiInstance.CreateIntegrationQuickbookDocRepost(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationQuickbookDocRepost: " + e.Message );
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

**CreateIntegrationQuickbookDocRepostResponse**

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

<a name="createintegrationquickbookstart"></a>
# **CreateIntegrationQuickbookStart**
> CreateIntegrationQuickbookStartResponse CreateIntegrationQuickbookStart ()

Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationQuickbookStartExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.
                CreateIntegrationQuickbookStartResponse result = apiInstance.CreateIntegrationQuickbookStart();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationQuickbookStart: " + e.Message );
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

**CreateIntegrationQuickbookStartResponse**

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

<a name="createintegrationquickbooksync"></a>
# **CreateIntegrationQuickbookSync**
> IntegrationResponse2 CreateIntegrationQuickbookSync ()

Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationQuickbookSyncExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).
                IntegrationResponse2 result = apiInstance.CreateIntegrationQuickbookSync();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationQuickbookSync: " + e.Message );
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

**IntegrationResponse2**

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

<a name="createintegrationslacktest"></a>
# **CreateIntegrationSlackTest**
> CreateIntegrationSlackTestResponse CreateIntegrationSlackTest (string id)

Post a test message to the chosen channel.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationSlackTestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Post a test message to the chosen channel.
                CreateIntegrationSlackTestResponse result = apiInstance.CreateIntegrationSlackTest(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationSlackTest: " + e.Message );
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

**CreateIntegrationSlackTestResponse**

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

<a name="createintegrationsupabaseconnecturl"></a>
# **CreateIntegrationSupabaseConnectUrl**
> IntegrationResponse CreateIntegrationSupabaseConnectUrl ()

The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationSupabaseConnectUrlExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.
                IntegrationResponse result = apiInstance.CreateIntegrationSupabaseConnectUrl();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationSupabaseConnectUrl: " + e.Message );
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

**IntegrationResponse**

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

<a name="createintegrationsupabasesync"></a>
# **CreateIntegrationSupabaseSync**
> IntegrationResponse2 CreateIntegrationSupabaseSync ()

Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateIntegrationSupabaseSyncExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).
                IntegrationResponse2 result = apiInstance.CreateIntegrationSupabaseSync();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateIntegrationSupabaseSync: " + e.Message );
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

**IntegrationResponse2**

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

<a name="createnotificationintegration"></a>
# **CreateNotificationIntegration**
> CreateNotificationIntegrationResponse CreateNotificationIntegration (CreateNotificationIntegrationRequest createNotificationIntegrationRequest)

Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateNotificationIntegrationExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var createNotificationIntegrationRequest = new CreateNotificationIntegrationRequest(); // CreateNotificationIntegrationRequest | 

            try
            {
                // Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
                CreateNotificationIntegrationResponse result = apiInstance.CreateNotificationIntegration(createNotificationIntegrationRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateNotificationIntegration: " + e.Message );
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
 **createNotificationIntegrationRequest** | **CreateNotificationIntegrationRequest**|  | 

### Return type

**CreateNotificationIntegrationResponse**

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

<a name="createnotificationintegrationtest"></a>
# **CreateNotificationIntegrationTest**
> CreateNotificationIntegrationTestResponse CreateNotificationIntegrationTest (Guid id)

Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateNotificationIntegrationTestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
                CreateNotificationIntegrationTestResponse result = apiInstance.CreateNotificationIntegrationTest(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateNotificationIntegrationTest: " + e.Message );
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

**CreateNotificationIntegrationTestResponse**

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

<a name="createnotifyaction"></a>
# **CreateNotifyAction**
> CreateNotifyActionResponse CreateNotifyAction (TokenObject tokenObject)

Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateNotifyActionExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var tokenObject = new TokenObject(); // TokenObject | 

            try
            {
                // Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
                CreateNotifyActionResponse result = apiInstance.CreateNotifyAction(tokenObject);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreateNotifyAction: " + e.Message );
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
 **tokenObject** | **TokenObject**|  | 

### Return type

**CreateNotifyActionResponse**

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

<a name="createprintmailcredential"></a>
# **CreatePrintMailCredential**
> CreatePrintMailCredentialResponse CreatePrintMailCredential (CreatePrintMailCredentialRequest createPrintMailCredentialRequest = null)

Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreatePrintMailCredentialExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var createPrintMailCredentialRequest = new CreatePrintMailCredentialRequest(); // CreatePrintMailCredentialRequest |  (optional) 

            try
            {
                // Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
                CreatePrintMailCredentialResponse result = apiInstance.CreatePrintMailCredential(createPrintMailCredentialRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreatePrintMailCredential: " + e.Message );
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
 **createPrintMailCredentialRequest** | **CreatePrintMailCredentialRequest**|  | [optional] 

### Return type

**CreatePrintMailCredentialResponse**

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

<a name="createprintmailcredentialtest"></a>
# **CreatePrintMailCredentialTest**
> CreatePrintMailCredentialTestResponse CreatePrintMailCredentialTest (CreatePrintMailCredentialTestRequest createPrintMailCredentialTestRequest = null)

Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreatePrintMailCredentialTestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var createPrintMailCredentialTestRequest = new CreatePrintMailCredentialTestRequest(); // CreatePrintMailCredentialTestRequest |  (optional) 

            try
            {
                // Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
                CreatePrintMailCredentialTestResponse result = apiInstance.CreatePrintMailCredentialTest(createPrintMailCredentialTestRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreatePrintMailCredentialTest: " + e.Message );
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
 **createPrintMailCredentialTestRequest** | **CreatePrintMailCredentialTestRequest**|  | [optional] 

### Return type

**CreatePrintMailCredentialTestResponse**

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

<a name="createprintmailcredentialtestbyid"></a>
# **CreatePrintMailCredentialTestById**
> CreatePrintMailCredentialTestByIdResponse CreatePrintMailCredentialTestById (string id)

Re-check a saved Lob or PostGrid key; the result is one sanitized line.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreatePrintMailCredentialTestByIdExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Re-check a saved Lob or PostGrid key; the result is one sanitized line.
                CreatePrintMailCredentialTestByIdResponse result = apiInstance.CreatePrintMailCredentialTestById(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.CreatePrintMailCredentialTestById: " + e.Message );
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

**CreatePrintMailCredentialTestByIdResponse**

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

<a name="deletecrmintegration"></a>
# **DeleteCrmIntegration**
> DeleteLiveClipResponse DeleteCrmIntegration (string id)

Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteCrmIntegrationExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
                DeleteLiveClipResponse result = apiInstance.DeleteCrmIntegration(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteCrmIntegration: " + e.Message );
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

<a name="deletedesigntool"></a>
# **DeleteDesignTool**
> DeleteLiveClipResponse DeleteDesignTool (string tool)

Disconnect Figma or Canva for the store.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteDesignToolExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var tool = "tool_example";  // string | 

            try
            {
                // Disconnect Figma or Canva for the store.
                DeleteLiveClipResponse result = apiInstance.DeleteDesignTool(tool);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteDesignTool: " + e.Message );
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
 **tool** | **string**|  | 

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

<a name="deletediscord"></a>
# **DeleteDiscord**
> DeleteDiscordResponse DeleteDiscord ()

Disconnect your Discord account: alerts and store commands stop.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteDiscordExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Disconnect your Discord account: alerts and store commands stop.
                DeleteDiscordResponse result = apiInstance.DeleteDiscord();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteDiscord: " + e.Message );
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

**DeleteDiscordResponse**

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

<a name="deletediscordfeed"></a>
# **DeleteDiscordFeed**
> DeleteLiveClipResponse DeleteDiscordFeed (string id)

Turn off a store feed you set up in a Discord channel.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteDiscordFeedExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Turn off a store feed you set up in a Discord channel.
                DeleteLiveClipResponse result = apiInstance.DeleteDiscordFeed(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteDiscordFeed: " + e.Message );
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

<a name="deleteemailprovider"></a>
# **DeleteEmailProvider**
> DeleteLiveClipResponse DeleteEmailProvider (string id)

Disconnect an email sender. The next newest becomes the default.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteEmailProviderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Disconnect an email sender. The next newest becomes the default.
                DeleteLiveClipResponse result = apiInstance.DeleteEmailProvider(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteEmailProvider: " + e.Message );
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

<a name="deleteintegrationlinear"></a>
# **DeleteIntegrationLinear**
> DeleteIntegrationLinearResponse DeleteIntegrationLinear ()

Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteIntegrationLinearExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.
                DeleteIntegrationLinearResponse result = apiInstance.DeleteIntegrationLinear();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteIntegrationLinear: " + e.Message );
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

**DeleteIntegrationLinearResponse**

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

<a name="deleteintegrationnotion"></a>
# **DeleteIntegrationNotion**
> IntegrationResponse3 DeleteIntegrationNotion ()

Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteIntegrationNotionExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.
                IntegrationResponse3 result = apiInstance.DeleteIntegrationNotion();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteIntegrationNotion: " + e.Message );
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

**IntegrationResponse3**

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

<a name="deleteintegrationquickbook"></a>
# **DeleteIntegrationQuickbook**
> IntegrationResponse3 DeleteIntegrationQuickbook ()

Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteIntegrationQuickbookExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.
                IntegrationResponse3 result = apiInstance.DeleteIntegrationQuickbook();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteIntegrationQuickbook: " + e.Message );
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

**IntegrationResponse3**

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

<a name="deleteintegrationsentry"></a>
# **DeleteIntegrationSentry**
> DeleteIntegrationSentryResponse DeleteIntegrationSentry ()

Disconnect the store's Sentry integration (its tokens are deleted).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteIntegrationSentryExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Disconnect the store's Sentry integration (its tokens are deleted).
                DeleteIntegrationSentryResponse result = apiInstance.DeleteIntegrationSentry();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteIntegrationSentry: " + e.Message );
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

**DeleteIntegrationSentryResponse**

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

<a name="deleteintegrationsentrylink"></a>
# **DeleteIntegrationSentryLink**
> SuccessResponse DeleteIntegrationSentryLink (string id)

Unlink one Sentry issue from its Crossly record.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteIntegrationSentryLinkExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Unlink one Sentry issue from its Crossly record.
                SuccessResponse result = apiInstance.DeleteIntegrationSentryLink(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteIntegrationSentryLink: " + e.Message );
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

**SuccessResponse**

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

<a name="deleteintegrationslack"></a>
# **DeleteIntegrationSlack**
> OkResponse DeleteIntegrationSlack (string id)

Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteIntegrationSlackExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.
                OkResponse result = apiInstance.DeleteIntegrationSlack(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteIntegrationSlack: " + e.Message );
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

<a name="deleteintegrationsupabase"></a>
# **DeleteIntegrationSupabase**
> IntegrationResponse3 DeleteIntegrationSupabase ()

Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteIntegrationSupabaseExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.
                IntegrationResponse3 result = apiInstance.DeleteIntegrationSupabase();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteIntegrationSupabase: " + e.Message );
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

**IntegrationResponse3**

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

<a name="deletenotificationintegration"></a>
# **DeleteNotificationIntegration**
> OkResponse DeleteNotificationIntegration (Guid id)

Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteNotificationIntegrationExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // Guid | 

            try
            {
                // Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
                OkResponse result = apiInstance.DeleteNotificationIntegration(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeleteNotificationIntegration: " + e.Message );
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

<a name="deleteprintmailcredential"></a>
# **DeletePrintMailCredential**
> DeleteLiveClipResponse DeletePrintMailCredential (string id)

Remove a print and mail account.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeletePrintMailCredentialExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Remove a print and mail account.
                DeleteLiveClipResponse result = apiInstance.DeletePrintMailCredential(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.DeletePrintMailCredential: " + e.Message );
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

<a name="getdesigntool"></a>
# **GetDesignTool**
> GetDesignToolResponse GetDesignTool (string tool)

Whether Figma or Canva is connected for the store, and as whom. Never the token.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDesignToolExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var tool = "tool_example";  // string | 

            try
            {
                // Whether Figma or Canva is connected for the store, and as whom. Never the token.
                GetDesignToolResponse result = apiInstance.GetDesignTool(tool);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetDesignTool: " + e.Message );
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
 **tool** | **string**|  | 

### Return type

**GetDesignToolResponse**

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

<a name="getdiscord"></a>
# **GetDiscord**
> GetDiscordResponse GetDiscord ()

Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetDiscordExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.
                GetDiscordResponse result = apiInstance.GetDiscord();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetDiscord: " + e.Message );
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

**GetDiscordResponse**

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

<a name="getintegration"></a>
# **GetIntegration**
> GetIntegrationResponse GetIntegration ()

Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
                GetIntegrationResponse result = apiInstance.GetIntegration();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegration: " + e.Message );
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

**GetIntegrationResponse**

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

<a name="getintegrationlinear"></a>
# **GetIntegrationLinear**
> GetIntegrationLinearResponse GetIntegrationLinear ()

The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationLinearExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.
                GetIntegrationLinearResponse result = apiInstance.GetIntegrationLinear();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegrationLinear: " + e.Message );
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

**GetIntegrationLinearResponse**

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

<a name="getintegrationnotion"></a>
# **GetIntegrationNotion**
> IntegrationNotionResponse GetIntegrationNotion ()

The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationNotionExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.
                IntegrationNotionResponse result = apiInstance.GetIntegrationNotion();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegrationNotion: " + e.Message );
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

**IntegrationNotionResponse**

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

<a name="getintegrationquickbook"></a>
# **GetIntegrationQuickbook**
> GetIntegrationQuickbookResponse GetIntegrationQuickbook ()

The store's QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationQuickbookExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The store's QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.
                GetIntegrationQuickbookResponse result = apiInstance.GetIntegrationQuickbook();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegrationQuickbook: " + e.Message );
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

**GetIntegrationQuickbookResponse**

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

<a name="getintegrationsentry"></a>
# **GetIntegrationSentry**
> GetIntegrationSentryResponse GetIntegrationSentry ()

The store's Sentry integration: configured, install link, linked org and status.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationSentryExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The store's Sentry integration: configured, install link, linked org and status.
                GetIntegrationSentryResponse result = apiInstance.GetIntegrationSentry();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegrationSentry: " + e.Message );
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

**GetIntegrationSentryResponse**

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

<a name="getintegrationslack"></a>
# **GetIntegrationSlack**
> GetIntegrationSlackResponse GetIntegrationSlack ()

The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationSlackExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.
                GetIntegrationSlackResponse result = apiInstance.GetIntegrationSlack();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegrationSlack: " + e.Message );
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

**GetIntegrationSlackResponse**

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

<a name="getintegrationslackchannel"></a>
# **GetIntegrationSlackChannel**
> GetIntegrationSlackChannelResponse GetIntegrationSlackChannel (string id)

Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationSlackChannelExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).
                GetIntegrationSlackChannelResponse result = apiInstance.GetIntegrationSlackChannel(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegrationSlackChannel: " + e.Message );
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

**GetIntegrationSlackChannelResponse**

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

<a name="getintegrationsupabase"></a>
# **GetIntegrationSupabase**
> GetIntegrationSupabaseResponse GetIntegrationSupabase ()

Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetIntegrationSupabaseExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.
                GetIntegrationSupabaseResponse result = apiInstance.GetIntegrationSupabase();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetIntegrationSupabase: " + e.Message );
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

**GetIntegrationSupabaseResponse**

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

<a name="getprintmailestimate"></a>
# **GetPrintMailEstimate**
> GetPrintMailEstimateResponse GetPrintMailEstimate (string lookbookId, decimal count, string credentialId = null, string format = null)

Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetPrintMailEstimateExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var lookbookId = "lookbookId_example";  // string | 
            var count = 8.14D;  // decimal | 
            var credentialId = "credentialId_example";  // string |  (optional) 
            var format = "postcard_4x6";  // string |  (optional) 

            try
            {
                // Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.
                GetPrintMailEstimateResponse result = apiInstance.GetPrintMailEstimate(lookbookId, count, credentialId, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.GetPrintMailEstimate: " + e.Message );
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
 **lookbookId** | **string**|  | 
 **count** | **decimal**|  | 
 **credentialId** | **string**|  | [optional] 
 **format** | **string**|  | [optional] 

### Return type

**GetPrintMailEstimateResponse**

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

<a name="listcrmintegrationlogs"></a>
# **ListCrmIntegrationLogs**
> ListCrmIntegrationLogsResponse ListCrmIntegrationLogs (string id, decimal? page = null, decimal? pageSize = null, string status = null)

A CRM connection's delivery log, newest first, paged; filter by status.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListCrmIntegrationLogsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 
            var page = 8.14D;  // decimal? |  (optional) 
            var pageSize = 8.14D;  // decimal? |  (optional) 
            var status = "pending";  // string |  (optional) 

            try
            {
                // A CRM connection's delivery log, newest first, paged; filter by status.
                ListCrmIntegrationLogsResponse result = apiInstance.ListCrmIntegrationLogs(id, page, pageSize, status);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListCrmIntegrationLogs: " + e.Message );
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
 **page** | **decimal?**|  | [optional] 
 **pageSize** | **decimal?**|  | [optional] 
 **status** | **string**|  | [optional] 

### Return type

**ListCrmIntegrationLogsResponse**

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

<a name="listcrmintegrations"></a>
# **ListCrmIntegrations**
> ListCrmIntegrationsResponse ListCrmIntegrations ()

The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListCrmIntegrationsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.
                ListCrmIntegrationsResponse result = apiInstance.ListCrmIntegrations();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListCrmIntegrations: " + e.Message );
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

**ListCrmIntegrationsResponse**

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

<a name="listintegrationlinearissues"></a>
# **ListIntegrationLinearIssues**
> ListIntegrationLinearIssuesResponse ListIntegrationLinearIssues (string recordType = null, string recordId = null, string state = null, decimal? limit = null)

Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationLinearIssuesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var recordType = "connection";  // string |  (optional) 
            var recordId = "recordId_example";  // string |  (optional) 
            var state = "open";  // string |  (optional) 
            var limit = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.
                ListIntegrationLinearIssuesResponse result = apiInstance.ListIntegrationLinearIssues(recordType, recordId, state, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationLinearIssues: " + e.Message );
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
 **recordType** | **string**|  | [optional] 
 **recordId** | **string**|  | [optional] 
 **state** | **string**|  | [optional] 
 **limit** | **decimal?**|  | [optional] 

### Return type

**ListIntegrationLinearIssuesResponse**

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

<a name="listintegrationlinearteamlabels"></a>
# **ListIntegrationLinearTeamLabels**
> ListIntegrationLinearTeamLabelsResponse ListIntegrationLinearTeamLabels (string teamId)

A Linear team's labels and the workspace's labels, for `labelIds`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationLinearTeamLabelsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var teamId = "teamId_example";  // string | 

            try
            {
                // A Linear team's labels and the workspace's labels, for `labelIds`.
                ListIntegrationLinearTeamLabelsResponse result = apiInstance.ListIntegrationLinearTeamLabels(teamId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationLinearTeamLabels: " + e.Message );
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
 **teamId** | **string**|  | 

### Return type

**ListIntegrationLinearTeamLabelsResponse**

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

<a name="listintegrationlinearteamprojects"></a>
# **ListIntegrationLinearTeamProjects**
> ListIntegrationQuickbookTaxCodesResponse ListIntegrationLinearTeamProjects (string teamId)

A Linear team's projects, for `projectId`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationLinearTeamProjectsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var teamId = "teamId_example";  // string | 

            try
            {
                // A Linear team's projects, for `projectId`.
                ListIntegrationQuickbookTaxCodesResponse result = apiInstance.ListIntegrationLinearTeamProjects(teamId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationLinearTeamProjects: " + e.Message );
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
 **teamId** | **string**|  | 

### Return type

**ListIntegrationQuickbookTaxCodesResponse**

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

<a name="listintegrationlinearteams"></a>
# **ListIntegrationLinearTeams**
> ListIntegrationLinearTeamsResponse ListIntegrationLinearTeams ()

Teams in the connected Linear workspace, for `teamId`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationLinearTeamsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Teams in the connected Linear workspace, for `teamId`.
                ListIntegrationLinearTeamsResponse result = apiInstance.ListIntegrationLinearTeams();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationLinearTeams: " + e.Message );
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

**ListIntegrationLinearTeamsResponse**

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

<a name="listintegrationnotionpages"></a>
# **ListIntegrationNotionPages**
> ListIntegrationNotionPagesResponse ListIntegrationNotionPages ()

The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationNotionPagesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.
                ListIntegrationNotionPagesResponse result = apiInstance.ListIntegrationNotionPages();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationNotionPages: " + e.Message );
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

**ListIntegrationNotionPagesResponse**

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

<a name="listintegrationquickbookaccounts"></a>
# **ListIntegrationQuickbookAccounts**
> ListIntegrationQuickbookAccountsResponse ListIntegrationQuickbookAccounts ()

The QuickBooks company's active accounts (id, name, type), for the account mapping.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationQuickbookAccountsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The QuickBooks company's active accounts (id, name, type), for the account mapping.
                ListIntegrationQuickbookAccountsResponse result = apiInstance.ListIntegrationQuickbookAccounts();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationQuickbookAccounts: " + e.Message );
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

**ListIntegrationQuickbookAccountsResponse**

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

<a name="listintegrationquickbookdocs"></a>
# **ListIntegrationQuickbookDocs**
> ListIntegrationQuickbookDocsResponse ListIntegrationQuickbookDocs (string status = null, decimal? limit = null, string cursor = null)

Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with `cursor`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationQuickbookDocsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var status = "pending";  // string |  (optional) 
            var limit = 8.14D;  // decimal? |  (optional) 
            var cursor = "cursor_example";  // string |  (optional) 

            try
            {
                // Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with `cursor`.
                ListIntegrationQuickbookDocsResponse result = apiInstance.ListIntegrationQuickbookDocs(status, limit, cursor);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationQuickbookDocs: " + e.Message );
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
 **limit** | **decimal?**|  | [optional] 
 **cursor** | **string**|  | [optional] 

### Return type

**ListIntegrationQuickbookDocsResponse**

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

<a name="listintegrationquickbooktaxcodes"></a>
# **ListIntegrationQuickbookTaxCodes**
> ListIntegrationQuickbookTaxCodesResponse ListIntegrationQuickbookTaxCodes ()

The QuickBooks company's tax codes (companies outside the US pick the exempt one every line carries).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationQuickbookTaxCodesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The QuickBooks company's tax codes (companies outside the US pick the exempt one every line carries).
                ListIntegrationQuickbookTaxCodesResponse result = apiInstance.ListIntegrationQuickbookTaxCodes();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationQuickbookTaxCodes: " + e.Message );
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

**ListIntegrationQuickbookTaxCodesResponse**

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

<a name="listintegrationsentryactions"></a>
# **ListIntegrationSentryActions**
> ListIntegrationSentryActionsResponse ListIntegrationSentryActions ()

The Sentry Alert Action log: each alert event Crossly acted on and what it did.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationSentryActionsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The Sentry Alert Action log: each alert event Crossly acted on and what it did.
                ListIntegrationSentryActionsResponse result = apiInstance.ListIntegrationSentryActions();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationSentryActions: " + e.Message );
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

**ListIntegrationSentryActionsResponse**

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

<a name="listintegrationsentrylinks"></a>
# **ListIntegrationSentryLinks**
> ListIntegrationSentryLinksResponse ListIntegrationSentryLinks (string recordType = null, string recordId = null, decimal? limit = null)

Sentry issues linked to the store's listings, orders and workflow runs.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationSentryLinksExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var recordType = "listing";  // string |  (optional) 
            var recordId = "recordId_example";  // string |  (optional) 
            var limit = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Sentry issues linked to the store's listings, orders and workflow runs.
                ListIntegrationSentryLinksResponse result = apiInstance.ListIntegrationSentryLinks(recordType, recordId, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationSentryLinks: " + e.Message );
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
 **recordType** | **string**|  | [optional] 
 **recordId** | **string**|  | [optional] 
 **limit** | **decimal?**|  | [optional] 

### Return type

**ListIntegrationSentryLinksResponse**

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

<a name="listintegrationsupabaseprojects"></a>
# **ListIntegrationSupabaseProjects**
> ListIntegrationSupabaseProjectsResponse ListIntegrationSupabaseProjects ()

The connected Supabase account's projects (ref, name, region, status), to pick one.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListIntegrationSupabaseProjectsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The connected Supabase account's projects (ref, name, region, status), to pick one.
                ListIntegrationSupabaseProjectsResponse result = apiInstance.ListIntegrationSupabaseProjects();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListIntegrationSupabaseProjects: " + e.Message );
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

**ListIntegrationSupabaseProjectsResponse**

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

<a name="listnotificationintegrations"></a>
# **ListNotificationIntegrations**
> ListNotificationIntegrationsResponse ListNotificationIntegrations ()

Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListNotificationIntegrationsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
                ListNotificationIntegrationsResponse result = apiInstance.ListNotificationIntegrations();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListNotificationIntegrations: " + e.Message );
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

**ListNotificationIntegrationsResponse**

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

<a name="listprintmailcredentials"></a>
# **ListPrintMailCredentials**
> ListPrintMailCredentialsResponse ListPrintMailCredentials ()

The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListPrintMailCredentialsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);

            try
            {
                // The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
                ListPrintMailCredentialsResponse result = apiInstance.ListPrintMailCredentials();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.ListPrintMailCredentials: " + e.Message );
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

**ListPrintMailCredentialsResponse**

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

<a name="updatecrmintegration"></a>
# **UpdateCrmIntegration**
> CreateCrmIntegrationResponse UpdateCrmIntegration (string id, UpdateCrmIntegrationRequest updateCrmIntegrationRequest = null)

Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateCrmIntegrationExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 
            var updateCrmIntegrationRequest = new UpdateCrmIntegrationRequest(); // UpdateCrmIntegrationRequest |  (optional) 

            try
            {
                // Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
                CreateCrmIntegrationResponse result = apiInstance.UpdateCrmIntegration(id, updateCrmIntegrationRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateCrmIntegration: " + e.Message );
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
 **updateCrmIntegrationRequest** | **UpdateCrmIntegrationRequest**|  | [optional] 

### Return type

**CreateCrmIntegrationResponse**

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

<a name="updatedesigntool"></a>
# **UpdateDesignTool**
> UpdateDesignToolResponse UpdateDesignTool (string tool, TokenObject tokenObject = null)

Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDesignToolExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var tool = "tool_example";  // string | 
            var tokenObject = new TokenObject(); // TokenObject |  (optional) 

            try
            {
                // Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
                UpdateDesignToolResponse result = apiInstance.UpdateDesignTool(tool, tokenObject);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateDesignTool: " + e.Message );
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
 **tool** | **string**|  | 
 **tokenObject** | **TokenObject**|  | [optional] 

### Return type

**UpdateDesignToolResponse**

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

<a name="updatediscordalert"></a>
# **UpdateDiscordAlert**
> UpdateDiscordAlertResponse UpdateDiscordAlert (UpdateDiscordAlertRequest updateDiscordAlertRequest = null)

Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateDiscordAlertExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var updateDiscordAlertRequest = new UpdateDiscordAlertRequest(); // UpdateDiscordAlertRequest |  (optional) 

            try
            {
                // Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.
                UpdateDiscordAlertResponse result = apiInstance.UpdateDiscordAlert(updateDiscordAlertRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateDiscordAlert: " + e.Message );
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
 **updateDiscordAlertRequest** | **UpdateDiscordAlertRequest**|  | [optional] 

### Return type

**UpdateDiscordAlertResponse**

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

<a name="updateemailprovider"></a>
# **UpdateEmailProvider**
> UpdateEmailProviderResponse UpdateEmailProvider (string id, UpdateEmailProviderRequest updateEmailProviderRequest = null)

Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateEmailProviderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 
            var updateEmailProviderRequest = new UpdateEmailProviderRequest(); // UpdateEmailProviderRequest |  (optional) 

            try
            {
                // Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
                UpdateEmailProviderResponse result = apiInstance.UpdateEmailProvider(id, updateEmailProviderRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateEmailProvider: " + e.Message );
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
 **updateEmailProviderRequest** | **UpdateEmailProviderRequest**|  | [optional] 

### Return type

**UpdateEmailProviderResponse**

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

<a name="updateintegrationlinear"></a>
# **UpdateIntegrationLinear**
> UpdateIntegrationLinearResponse UpdateIntegrationLinear (UpdateIntegrationLinearRequest updateIntegrationLinearRequest = null)

Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateIntegrationLinearExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var updateIntegrationLinearRequest = new UpdateIntegrationLinearRequest(); // UpdateIntegrationLinearRequest |  (optional) 

            try
            {
                // Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).
                UpdateIntegrationLinearResponse result = apiInstance.UpdateIntegrationLinear(updateIntegrationLinearRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateIntegrationLinear: " + e.Message );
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
 **updateIntegrationLinearRequest** | **UpdateIntegrationLinearRequest**|  | [optional] 

### Return type

**UpdateIntegrationLinearResponse**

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

<a name="updateintegrationnotionpage"></a>
# **UpdateIntegrationNotionPage**
> IntegrationNotionResponse UpdateIntegrationNotionPage (UpdateIntegrationNotionPageRequest updateIntegrationNotionPageRequest = null)

Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateIntegrationNotionPageExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var updateIntegrationNotionPageRequest = new UpdateIntegrationNotionPageRequest(); // UpdateIntegrationNotionPageRequest |  (optional) 

            try
            {
                // Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.
                IntegrationNotionResponse result = apiInstance.UpdateIntegrationNotionPage(updateIntegrationNotionPageRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateIntegrationNotionPage: " + e.Message );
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
 **updateIntegrationNotionPageRequest** | **UpdateIntegrationNotionPageRequest**|  | [optional] 

### Return type

**IntegrationNotionResponse**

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

<a name="updateintegrationnotionsetting"></a>
# **UpdateIntegrationNotionSetting**
> IntegrationNotionResponse UpdateIntegrationNotionSetting (UpdateIntegrationNotionSettingRequest updateIntegrationNotionSettingRequest = null)

Turn the optional Crossly Listings database on or off.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateIntegrationNotionSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var updateIntegrationNotionSettingRequest = new UpdateIntegrationNotionSettingRequest(); // UpdateIntegrationNotionSettingRequest |  (optional) 

            try
            {
                // Turn the optional Crossly Listings database on or off.
                IntegrationNotionResponse result = apiInstance.UpdateIntegrationNotionSetting(updateIntegrationNotionSettingRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateIntegrationNotionSetting: " + e.Message );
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
 **updateIntegrationNotionSettingRequest** | **UpdateIntegrationNotionSettingRequest**|  | [optional] 

### Return type

**IntegrationNotionResponse**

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

<a name="updateintegrationquickbooksetting"></a>
# **UpdateIntegrationQuickbookSetting**
> GetIntegrationQuickbookResponse UpdateIntegrationQuickbookSetting (UpdateIntegrationQuickbookSettingRequest updateIntegrationQuickbookSettingRequest = null)

Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateIntegrationQuickbookSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var updateIntegrationQuickbookSettingRequest = new UpdateIntegrationQuickbookSettingRequest(); // UpdateIntegrationQuickbookSettingRequest |  (optional) 

            try
            {
                // Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.
                GetIntegrationQuickbookResponse result = apiInstance.UpdateIntegrationQuickbookSetting(updateIntegrationQuickbookSettingRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateIntegrationQuickbookSetting: " + e.Message );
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
 **updateIntegrationQuickbookSettingRequest** | **UpdateIntegrationQuickbookSettingRequest**|  | [optional] 

### Return type

**GetIntegrationQuickbookResponse**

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

<a name="updateintegrationslack"></a>
# **UpdateIntegrationSlack**
> UpdateIntegrationSlackResponse UpdateIntegrationSlack (string id, UpdateIntegrationSlackRequest updateIntegrationSlackRequest = null)

Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateIntegrationSlackExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 
            var updateIntegrationSlackRequest = new UpdateIntegrationSlackRequest(); // UpdateIntegrationSlackRequest |  (optional) 

            try
            {
                // Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).
                UpdateIntegrationSlackResponse result = apiInstance.UpdateIntegrationSlack(id, updateIntegrationSlackRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateIntegrationSlack: " + e.Message );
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
 **updateIntegrationSlackRequest** | **UpdateIntegrationSlackRequest**|  | [optional] 

### Return type

**UpdateIntegrationSlackResponse**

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

<a name="updateintegrationsupabaseproject"></a>
# **UpdateIntegrationSupabaseProject**
> GetIntegrationSupabaseResponse UpdateIntegrationSupabaseProject (UpdateIntegrationSupabaseProjectRequest updateIntegrationSupabaseProjectRequest = null)

Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateIntegrationSupabaseProjectExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var updateIntegrationSupabaseProjectRequest = new UpdateIntegrationSupabaseProjectRequest(); // UpdateIntegrationSupabaseProjectRequest |  (optional) 

            try
            {
                // Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.
                GetIntegrationSupabaseResponse result = apiInstance.UpdateIntegrationSupabaseProject(updateIntegrationSupabaseProjectRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateIntegrationSupabaseProject: " + e.Message );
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
 **updateIntegrationSupabaseProjectRequest** | **UpdateIntegrationSupabaseProjectRequest**|  | [optional] 

### Return type

**GetIntegrationSupabaseResponse**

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

<a name="updatenotificationintegration"></a>
# **UpdateNotificationIntegration**
> OkResponse UpdateNotificationIntegration (Guid id, UpdateNotificationIntegrationRequest updateNotificationIntegrationRequest)

Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateNotificationIntegrationExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // Guid | 
            var updateNotificationIntegrationRequest = new UpdateNotificationIntegrationRequest(); // UpdateNotificationIntegrationRequest | 

            try
            {
                // Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
                OkResponse result = apiInstance.UpdateNotificationIntegration(id, updateNotificationIntegrationRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdateNotificationIntegration: " + e.Message );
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
 **updateNotificationIntegrationRequest** | **UpdateNotificationIntegrationRequest**|  | 

### Return type

**OkResponse**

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

<a name="updateprintmailcredential"></a>
# **UpdatePrintMailCredential**
> CreatePrintMailCredentialResponse UpdatePrintMailCredential (string id, UpdatePrintMailCredentialRequest updatePrintMailCredentialRequest = null)

Change a print and mail account: label, return address, per-piece prices (cents per format).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdatePrintMailCredentialExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new IntegrationsApi(config);
            var id = "id_example";  // string | 
            var updatePrintMailCredentialRequest = new UpdatePrintMailCredentialRequest(); // UpdatePrintMailCredentialRequest |  (optional) 

            try
            {
                // Change a print and mail account: label, return address, per-piece prices (cents per format).
                CreatePrintMailCredentialResponse result = apiInstance.UpdatePrintMailCredential(id, updatePrintMailCredentialRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling IntegrationsApi.UpdatePrintMailCredential: " + e.Message );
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
 **updatePrintMailCredentialRequest** | **UpdatePrintMailCredentialRequest**|  | [optional] 

### Return type

**CreatePrintMailCredentialResponse**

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


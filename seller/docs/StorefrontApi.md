# net.crossly.Api.StorefrontApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateStorefrontConsignmentConsignor**](StorefrontApi.md#createstorefrontconsignmentconsignor) | **POST** /v1/storefront/consignment/consignors | Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;.
[**CreateStorefrontConsignmentConsignorAgreement**](StorefrontApi.md#createstorefrontconsignmentconsignoragreement) | **POST** /v1/storefront/consignment/consignors/{id}/agreements | A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on.
[**CreateStorefrontConsignmentConsignorItem**](StorefrontApi.md#createstorefrontconsignmentconsignoritem) | **POST** /v1/storefront/consignment/consignors/{id}/items | Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
[**CreateStorefrontConsignmentConsignorPayout**](StorefrontApi.md#createstorefrontconsignmentconsignorpayout) | **POST** /v1/storefront/consignment/consignors/{id}/payouts | Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made.
[**CreateStorefrontConsignmentIntakeAccept**](StorefrontApi.md#createstorefrontconsignmentintakeaccept) | **POST** /v1/storefront/consignment/intakes/{id}/accept | Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published.
[**CreateStorefrontConsignmentIntakeDecline**](StorefrontApi.md#createstorefrontconsignmentintakedecline) | **POST** /v1/storefront/consignment/intakes/{id}/decline | Decline a lot, with an optional &#x60;reason&#x60;.
[**CreateStorefrontConsignmentItemResolve**](StorefrontApi.md#createstorefrontconsignmentitemresolve) | **POST** /v1/storefront/consignment/items/{id}/resolve | Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
[**CreateStorefrontHighlight**](StorefrontApi.md#createstorefronthighlight) | **POST** /v1/storefront/highlights | Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
[**CreateStorefrontHighlightItem**](StorefrontApi.md#createstorefronthighlightitem) | **POST** /v1/storefront/highlights/{id}/items | Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
[**CreateStorefrontProfileSuggestShelve**](StorefrontApi.md#createstorefrontprofilesuggestshelve) | **POST** /v1/storefront/profile/suggest-shelves | Profile shelves proposed from your top tags and categories (not saved).
[**CreateStorefrontReviewImport**](StorefrontApi.md#createstorefrontreviewimport) | **POST** /v1/storefront/reviews/import | Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running).
[**CreateStorefrontReviewReply**](StorefrontApi.md#createstorefrontreviewreply) | **POST** /v1/storefront/reviews/{id}/reply | Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
[**CreateStorefrontReviewSuggestReply**](StorefrontApi.md#createstorefrontreviewsuggestreply) | **POST** /v1/storefront/reviews/{id}/suggest-reply | Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
[**CreateStorefrontSection**](StorefrontApi.md#createstorefrontsection) | **POST** /v1/storefront/sections | Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
[**CreateStorefrontSitePost**](StorefrontApi.md#createstorefrontsitepost) | **POST** /v1/storefront/site/posts | Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
[**CreateStorefrontSitePostPublish**](StorefrontApi.md#createstorefrontsitepostpublish) | **POST** /v1/storefront/site/posts/{id}/publish | Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
[**CreateStorefrontSitePostUnpublish**](StorefrontApi.md#createstorefrontsitepostunpublish) | **POST** /v1/storefront/site/posts/{id}/unpublish | Take a Journal post down (its draft is kept).
[**CreateStorefrontSitePreview**](StorefrontApi.md#createstorefrontsitepreview) | **POST** /v1/storefront/site/preview | Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
[**CreateStorefrontSitePublish**](StorefrontApi.md#createstorefrontsitepublish) | **POST** /v1/storefront/site/publish | Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
[**CreateStorefrontSiteResolve**](StorefrontApi.md#createstorefrontsiteresolve) | **POST** /v1/storefront/site/resolve | The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
[**CreateStorefrontSiteStarter**](StorefrontApi.md#createstorefrontsitestarter) | **POST** /v1/storefront/site/starter | Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
[**CreateStorefrontSiteSuggest**](StorefrontApi.md#createstorefrontsitesuggest) | **POST** /v1/storefront/site/suggest | Auto-build: website sections proposed from your top tags and categories (not saved).
[**CreateStorefrontSiteVersionRestore**](StorefrontApi.md#createstorefrontsiteversionrestore) | **POST** /v1/storefront/site/versions/{id}/restore | Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
[**CreateStorefrontTradeSitePublish**](StorefrontApi.md#createstorefronttradesitepublish) | **POST** /v1/storefront/trade-site/publish | Publish the trade site draft (a version is kept).
[**CreateStorefrontTradeSiteResolve**](StorefrontApi.md#createstorefronttradesiteresolve) | **POST** /v1/storefront/trade-site/resolve | The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
[**CreateStorefrontTradeSiteStarter**](StorefrontApi.md#createstorefronttradesitestarter) | **POST** /v1/storefront/trade-site/starter | Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
[**CreateStorefrontTradeSiteSuggest**](StorefrontApi.md#createstorefronttradesitesuggest) | **POST** /v1/storefront/trade-site/suggest | Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
[**DeleteStorefrontHighlight**](StorefrontApi.md#deletestorefronthighlight) | **DELETE** /v1/storefront/highlights/{id} | Delete a highlight and its saved stories. The original stories are unaffected.
[**DeleteStorefrontHighlightItem**](StorefrontApi.md#deletestorefronthighlightitem) | **DELETE** /v1/storefront/highlights/{id}/items/{itemId} | Remove one saved story from a highlight.
[**DeleteStorefrontSection**](StorefrontApi.md#deletestorefrontsection) | **DELETE** /v1/storefront/sections/{id} | Remove a section. Listings on a removed shelf stay live.
[**DeleteStorefrontSitePost**](StorefrontApi.md#deletestorefrontsitepost) | **DELETE** /v1/storefront/site/posts/{id} | Delete a Journal post.
[**GetStorefront**](StorefrontApi.md#getstorefront) | **GET** /v1/storefront | Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
[**GetStorefrontConsignmentConsignor**](StorefrontApi.md#getstorefrontconsignmentconsignor) | **GET** /v1/storefront/consignment/consignors/{id} | One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts.
[**GetStorefrontConsignmentConsignorStatement**](StorefrontApi.md#getstorefrontconsignmentconsignorstatement) | **GET** /v1/storefront/consignment/consignors/{id}/statement | A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
[**GetStorefrontConsignmentNeedsYou**](StorefrontApi.md#getstorefrontconsignmentneedsyou) | **GET** /v1/storefront/consignment/needs-you | What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
[**GetStorefrontConsignmentSetting**](StorefrontApi.md#getstorefrontconsignmentsetting) | **GET** /v1/storefront/consignment/settings | Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
[**GetStorefrontMerch**](StorefrontApi.md#getstorefrontmerch) | **GET** /v1/storefront/merch | Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select.
[**GetStorefrontProfile**](StorefrontApi.md#getstorefrontprofile) | **GET** /v1/storefront/profile | Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
[**GetStorefrontReviewSummary**](StorefrontApi.md#getstorefrontreviewsummary) | **GET** /v1/storefront/reviews/summary | The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
[**GetStorefrontShipping**](StorefrontApi.md#getstorefrontshipping) | **GET** /v1/storefront/shipping | Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
[**GetStorefrontSite**](StorefrontApi.md#getstorefrontsite) | **GET** /v1/storefront/site | Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
[**GetStorefrontSitePost**](StorefrontApi.md#getstorefrontsitepost) | **GET** /v1/storefront/site/posts/{id} | One Journal post: its draft, what is live, status and dates.
[**GetStorefrontTradeSite**](StorefrontApi.md#getstorefronttradesite) | **GET** /v1/storefront/trade-site | Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
[**ListStorefrontConsignmentConsignors**](StorefrontApi.md#liststorefrontconsignmentconsignors) | **GET** /v1/storefront/consignment/consignors | Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**ListStorefrontConsignmentIntakes**](StorefrontApi.md#liststorefrontconsignmentintakes) | **GET** /v1/storefront/consignment/intakes | Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;.
[**ListStorefrontHighlights**](StorefrontApi.md#liststorefronthighlights) | **GET** /v1/storefront/highlights | Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
[**ListStorefrontReviews**](StorefrontApi.md#liststorefrontreviews) | **GET** /v1/storefront/reviews | Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**ListStorefrontSections**](StorefrontApi.md#liststorefrontsections) | **GET** /v1/storefront/sections | Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
[**ListStorefrontSitePosts**](StorefrontApi.md#liststorefrontsiteposts) | **GET** /v1/storefront/site/posts | Your website&#39;s Journal posts (drafts and published), newest change first.
[**ListStorefrontSiteVersions**](StorefrontApi.md#liststorefrontsiteversions) | **GET** /v1/storefront/site/versions | Saved versions of the website, newest first (publish, restore and template points; up to 30).
[**ListStorefrontStoryArchive**](StorefrontApi.md#liststorefrontstoryarchive) | **GET** /v1/storefront/stories/archive | Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page.
[**UpdateStorefront**](StorefrontApi.md#updatestorefront) | **PUT** /v1/storefront | Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront.
[**UpdateStorefrontConsignmentConsignor**](StorefrontApi.md#updatestorefrontconsignmentconsignor) | **PATCH** /v1/storefront/consignment/consignors/{id} | Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;).
[**UpdateStorefrontConsignmentSetting**](StorefrontApi.md#updatestorefrontconsignmentsetting) | **PATCH** /v1/storefront/consignment/settings | Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }.
[**UpdateStorefrontHighlight**](StorefrontApi.md#updatestorefronthighlight) | **PATCH** /v1/storefront/highlights/{id} | Rename a highlight or change its cover (coverUrl null &#x3D; use the first story).
[**UpdateStorefrontHighlightItemOrder**](StorefrontApi.md#updatestorefronthighlightitemorder) | **PUT** /v1/storefront/highlights/{id}/items/order | Set the order of a highlight’s saved stories: every item id, first to last.
[**UpdateStorefrontHighlightOrder**](StorefrontApi.md#updatestorefronthighlightorder) | **PUT** /v1/storefront/highlights/order | Set the highlight order in one call: every highlight id, first to last.
[**UpdateStorefrontProfile**](StorefrontApi.md#updatestorefrontprofile) | **PUT** /v1/storefront/profile | Replace your shop profile (a complete ShopProfile). Saved straight away.
[**UpdateStorefrontReview**](StorefrontApi.md#updatestorefrontreview) | **PATCH** /v1/storefront/reviews/{id} | Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating.
[**UpdateStorefrontSection**](StorefrontApi.md#updatestorefrontsection) | **PATCH** /v1/storefront/sections/{id} | Rename, show/hide, refill (listings shelves) or reconfigure a section.
[**UpdateStorefrontSectionReorder**](StorefrontApi.md#updatestorefrontsectionreorder) | **PUT** /v1/storefront/sections/reorder | Set the section order in one atomic call: every section id, top to bottom.
[**UpdateStorefrontShipping**](StorefrontApi.md#updatestorefrontshipping) | **PUT** /v1/storefront/shipping | Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
[**UpdateStorefrontSiteDraft**](StorefrontApi.md#updatestorefrontsitedraft) | **PUT** /v1/storefront/site/draft | Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
[**UpdateStorefrontSiteEnabled**](StorefrontApi.md#updatestorefrontsiteenabled) | **PUT** /v1/storefront/site/enabled | Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
[**UpdateStorefrontSitePost**](StorefrontApi.md#updatestorefrontsitepost) | **PUT** /v1/storefront/site/posts/{id} | Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
[**UpdateStorefrontTradeSiteDraft**](StorefrontApi.md#updatestorefronttradesitedraft) | **PUT** /v1/storefront/trade-site/draft | Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
[**UpdateStorefrontTradeSiteEnabled**](StorefrontApi.md#updatestorefronttradesiteenabled) | **PUT** /v1/storefront/trade-site/enabled | Switch the trade site on (needs a publish first) or off.
[**UpdateStorefrontTradeSiteGating**](StorefrontApi.md#updatestorefronttradesitegating) | **PUT** /v1/storefront/trade-site/gating | Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).


<a name="createstorefrontconsignmentconsignor"></a>
# **CreateStorefrontConsignmentConsignor**
> CreateStorefrontConsignmentConsignorResponse CreateStorefrontConsignmentConsignor (CreateStorefrontConsignmentConsignorRequest createStorefrontConsignmentConsignorRequest = null)

Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontConsignmentConsignorExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontConsignmentConsignorRequest = new CreateStorefrontConsignmentConsignorRequest(); // CreateStorefrontConsignmentConsignorRequest |  (optional) 

            try
            {
                // Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.
                CreateStorefrontConsignmentConsignorResponse result = apiInstance.CreateStorefrontConsignmentConsignor(createStorefrontConsignmentConsignorRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontConsignmentConsignor: " + e.Message );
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
 **createStorefrontConsignmentConsignorRequest** | **CreateStorefrontConsignmentConsignorRequest**|  | [optional] 

### Return type

**CreateStorefrontConsignmentConsignorResponse**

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

<a name="createstorefrontconsignmentconsignoragreement"></a>
# **CreateStorefrontConsignmentConsignorAgreement**
> CreateStorefrontConsignmentConsignorAgreementResponse CreateStorefrontConsignmentConsignorAgreement (string id, CreateStorefrontConsignmentConsignorAgreementRequest createStorefrontConsignmentConsignorAgreementRequest = null)

A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontConsignmentConsignorAgreementExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontConsignmentConsignorAgreementRequest = new CreateStorefrontConsignmentConsignorAgreementRequest(); // CreateStorefrontConsignmentConsignorAgreementRequest |  (optional) 

            try
            {
                // A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.
                CreateStorefrontConsignmentConsignorAgreementResponse result = apiInstance.CreateStorefrontConsignmentConsignorAgreement(id, createStorefrontConsignmentConsignorAgreementRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontConsignmentConsignorAgreement: " + e.Message );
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
 **createStorefrontConsignmentConsignorAgreementRequest** | **CreateStorefrontConsignmentConsignorAgreementRequest**|  | [optional] 

### Return type

**CreateStorefrontConsignmentConsignorAgreementResponse**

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

<a name="createstorefrontconsignmentconsignoritem"></a>
# **CreateStorefrontConsignmentConsignorItem**
> DeleteLiveClipResponse CreateStorefrontConsignmentConsignorItem (string id, ListVaultMarketSupplyDeclaredValuesItem listVaultMarketSupplyDeclaredValuesItem = null)

Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontConsignmentConsignorItemExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var listVaultMarketSupplyDeclaredValuesItem = new ListVaultMarketSupplyDeclaredValuesItem(); // ListVaultMarketSupplyDeclaredValuesItem |  (optional) 

            try
            {
                // Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
                DeleteLiveClipResponse result = apiInstance.CreateStorefrontConsignmentConsignorItem(id, listVaultMarketSupplyDeclaredValuesItem);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontConsignmentConsignorItem: " + e.Message );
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
 **listVaultMarketSupplyDeclaredValuesItem** | **ListVaultMarketSupplyDeclaredValuesItem**|  | [optional] 

### Return type

**DeleteLiveClipResponse**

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

<a name="createstorefrontconsignmentconsignorpayout"></a>
# **CreateStorefrontConsignmentConsignorPayout**
> CreateStorefrontConsignmentConsignorPayoutResponse CreateStorefrontConsignmentConsignorPayout (string id, CreateStorefrontConsignmentConsignorPayoutRequest createStorefrontConsignmentConsignorPayoutRequest = null)

Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontConsignmentConsignorPayoutExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontConsignmentConsignorPayoutRequest = new CreateStorefrontConsignmentConsignorPayoutRequest(); // CreateStorefrontConsignmentConsignorPayoutRequest |  (optional) 

            try
            {
                // Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.
                CreateStorefrontConsignmentConsignorPayoutResponse result = apiInstance.CreateStorefrontConsignmentConsignorPayout(id, createStorefrontConsignmentConsignorPayoutRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontConsignmentConsignorPayout: " + e.Message );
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
 **createStorefrontConsignmentConsignorPayoutRequest** | **CreateStorefrontConsignmentConsignorPayoutRequest**|  | [optional] 

### Return type

**CreateStorefrontConsignmentConsignorPayoutResponse**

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

<a name="createstorefrontconsignmentintakeaccept"></a>
# **CreateStorefrontConsignmentIntakeAccept**
> CreateStorefrontConsignmentIntakeAcceptResponse CreateStorefrontConsignmentIntakeAccept (string id, CreateStorefrontConsignmentIntakeAcceptRequest createStorefrontConsignmentIntakeAcceptRequest = null)

Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontConsignmentIntakeAcceptExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontConsignmentIntakeAcceptRequest = new CreateStorefrontConsignmentIntakeAcceptRequest(); // CreateStorefrontConsignmentIntakeAcceptRequest |  (optional) 

            try
            {
                // Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.
                CreateStorefrontConsignmentIntakeAcceptResponse result = apiInstance.CreateStorefrontConsignmentIntakeAccept(id, createStorefrontConsignmentIntakeAcceptRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontConsignmentIntakeAccept: " + e.Message );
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
 **createStorefrontConsignmentIntakeAcceptRequest** | **CreateStorefrontConsignmentIntakeAcceptRequest**|  | [optional] 

### Return type

**CreateStorefrontConsignmentIntakeAcceptResponse**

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

<a name="createstorefrontconsignmentintakedecline"></a>
# **CreateStorefrontConsignmentIntakeDecline**
> CreateStorefrontConsignmentIntakeDeclineResponse CreateStorefrontConsignmentIntakeDecline (string id, CreateStorefrontConsignmentIntakeDeclineRequest createStorefrontConsignmentIntakeDeclineRequest = null)

Decline a lot, with an optional `reason`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontConsignmentIntakeDeclineExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontConsignmentIntakeDeclineRequest = new CreateStorefrontConsignmentIntakeDeclineRequest(); // CreateStorefrontConsignmentIntakeDeclineRequest |  (optional) 

            try
            {
                // Decline a lot, with an optional `reason`.
                CreateStorefrontConsignmentIntakeDeclineResponse result = apiInstance.CreateStorefrontConsignmentIntakeDecline(id, createStorefrontConsignmentIntakeDeclineRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontConsignmentIntakeDecline: " + e.Message );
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
 **createStorefrontConsignmentIntakeDeclineRequest** | **CreateStorefrontConsignmentIntakeDeclineRequest**|  | [optional] 

### Return type

**CreateStorefrontConsignmentIntakeDeclineResponse**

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

<a name="createstorefrontconsignmentitemresolve"></a>
# **CreateStorefrontConsignmentItemResolve**
> CreateStorefrontConsignmentItemResolveResponse CreateStorefrontConsignmentItemResolve (string id, CreateStorefrontConsignmentItemResolveRequest createStorefrontConsignmentItemResolveRequest = null)

Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontConsignmentItemResolveExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontConsignmentItemResolveRequest = new CreateStorefrontConsignmentItemResolveRequest(); // CreateStorefrontConsignmentItemResolveRequest |  (optional) 

            try
            {
                // Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
                CreateStorefrontConsignmentItemResolveResponse result = apiInstance.CreateStorefrontConsignmentItemResolve(id, createStorefrontConsignmentItemResolveRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontConsignmentItemResolve: " + e.Message );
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
 **createStorefrontConsignmentItemResolveRequest** | **CreateStorefrontConsignmentItemResolveRequest**|  | [optional] 

### Return type

**CreateStorefrontConsignmentItemResolveResponse**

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

<a name="createstorefronthighlight"></a>
# **CreateStorefrontHighlight**
> CreateStorefrontHighlightResponse CreateStorefrontHighlight (CreateStorefrontHighlightRequest createStorefrontHighlightRequest = null)

Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontHighlightExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontHighlightRequest = new CreateStorefrontHighlightRequest(); // CreateStorefrontHighlightRequest |  (optional) 

            try
            {
                // Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
                CreateStorefrontHighlightResponse result = apiInstance.CreateStorefrontHighlight(createStorefrontHighlightRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontHighlight: " + e.Message );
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
 **createStorefrontHighlightRequest** | **CreateStorefrontHighlightRequest**|  | [optional] 

### Return type

**CreateStorefrontHighlightResponse**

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

<a name="createstorefronthighlightitem"></a>
# **CreateStorefrontHighlightItem**
> StorefrontHighlightResponse CreateStorefrontHighlightItem (string id, CreateStorefrontHighlightItemRequest createStorefrontHighlightItemRequest = null)

Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontHighlightItemExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontHighlightItemRequest = new CreateStorefrontHighlightItemRequest(); // CreateStorefrontHighlightItemRequest |  (optional) 

            try
            {
                // Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
                StorefrontHighlightResponse result = apiInstance.CreateStorefrontHighlightItem(id, createStorefrontHighlightItemRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontHighlightItem: " + e.Message );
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
 **createStorefrontHighlightItemRequest** | **CreateStorefrontHighlightItemRequest**|  | [optional] 

### Return type

**StorefrontHighlightResponse**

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

<a name="createstorefrontprofilesuggestshelve"></a>
# **CreateStorefrontProfileSuggestShelve**
> CreateStorefrontProfileSuggestShelveResponse CreateStorefrontProfileSuggestShelve ()

Profile shelves proposed from your top tags and categories (not saved).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontProfileSuggestShelveExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Profile shelves proposed from your top tags and categories (not saved).
                CreateStorefrontProfileSuggestShelveResponse result = apiInstance.CreateStorefrontProfileSuggestShelve();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontProfileSuggestShelve: " + e.Message );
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

**CreateStorefrontProfileSuggestShelveResponse**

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

<a name="createstorefrontreviewimport"></a>
# **CreateStorefrontReviewImport**
> CreateStorefrontReviewImportResponse CreateStorefrontReviewImport (CreateStorefrontReviewImportRequest createStorefrontReviewImportRequest = null)

Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontReviewImportExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontReviewImportRequest = new CreateStorefrontReviewImportRequest(); // CreateStorefrontReviewImportRequest |  (optional) 

            try
            {
                // Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).
                CreateStorefrontReviewImportResponse result = apiInstance.CreateStorefrontReviewImport(createStorefrontReviewImportRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontReviewImport: " + e.Message );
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
 **createStorefrontReviewImportRequest** | **CreateStorefrontReviewImportRequest**|  | [optional] 

### Return type

**CreateStorefrontReviewImportResponse**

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

<a name="createstorefrontreviewreply"></a>
# **CreateStorefrontReviewReply**
> UpdateStorefrontReviewResponse CreateStorefrontReviewReply (string id, BodyRequest bodyRequest = null)

Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontReviewReplyExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var bodyRequest = new BodyRequest(); // BodyRequest |  (optional) 

            try
            {
                // Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
                UpdateStorefrontReviewResponse result = apiInstance.CreateStorefrontReviewReply(id, bodyRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontReviewReply: " + e.Message );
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
 **bodyRequest** | **BodyRequest**|  | [optional] 

### Return type

**UpdateStorefrontReviewResponse**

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

<a name="createstorefrontreviewsuggestreply"></a>
# **CreateStorefrontReviewSuggestReply**
> CreateStorefrontReviewSuggestReplyResponse CreateStorefrontReviewSuggestReply (string id, CreateStorefrontReviewSuggestReplyRequest createStorefrontReviewSuggestReplyRequest = null)

Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontReviewSuggestReplyExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontReviewSuggestReplyRequest = new CreateStorefrontReviewSuggestReplyRequest(); // CreateStorefrontReviewSuggestReplyRequest |  (optional) 

            try
            {
                // Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
                CreateStorefrontReviewSuggestReplyResponse result = apiInstance.CreateStorefrontReviewSuggestReply(id, createStorefrontReviewSuggestReplyRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontReviewSuggestReply: " + e.Message );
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
 **createStorefrontReviewSuggestReplyRequest** | **CreateStorefrontReviewSuggestReplyRequest**|  | [optional] 

### Return type

**CreateStorefrontReviewSuggestReplyResponse**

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

<a name="createstorefrontsection"></a>
# **CreateStorefrontSection**
> StorefrontSectionResponse CreateStorefrontSection (CreateStorefrontSectionRequest createStorefrontSectionRequest = null)

Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSectionExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontSectionRequest = new CreateStorefrontSectionRequest(); // CreateStorefrontSectionRequest |  (optional) 

            try
            {
                // Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
                StorefrontSectionResponse result = apiInstance.CreateStorefrontSection(createStorefrontSectionRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSection: " + e.Message );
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
 **createStorefrontSectionRequest** | **CreateStorefrontSectionRequest**|  | [optional] 

### Return type

**StorefrontSectionResponse**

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

<a name="createstorefrontsitepost"></a>
# **CreateStorefrontSitePost**
> StorefrontSitePostResponse CreateStorefrontSitePost (CreateStorefrontSitePostRequest createStorefrontSitePostRequest = null)

Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSitePostExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontSitePostRequest = new CreateStorefrontSitePostRequest(); // CreateStorefrontSitePostRequest |  (optional) 

            try
            {
                // Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
                StorefrontSitePostResponse result = apiInstance.CreateStorefrontSitePost(createStorefrontSitePostRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSitePost: " + e.Message );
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
 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest**|  | [optional] 

### Return type

**StorefrontSitePostResponse**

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

<a name="createstorefrontsitepostpublish"></a>
# **CreateStorefrontSitePostPublish**
> StorefrontSitePostResponse CreateStorefrontSitePostPublish (string id)

Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSitePostPublishExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
                StorefrontSitePostResponse result = apiInstance.CreateStorefrontSitePostPublish(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSitePostPublish: " + e.Message );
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

**StorefrontSitePostResponse**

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

<a name="createstorefrontsitepostunpublish"></a>
# **CreateStorefrontSitePostUnpublish**
> StorefrontSitePostResponse CreateStorefrontSitePostUnpublish (string id)

Take a Journal post down (its draft is kept).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSitePostUnpublishExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Take a Journal post down (its draft is kept).
                StorefrontSitePostResponse result = apiInstance.CreateStorefrontSitePostUnpublish(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSitePostUnpublish: " + e.Message );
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

**StorefrontSitePostResponse**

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

<a name="createstorefrontsitepreview"></a>
# **CreateStorefrontSitePreview**
> CreateStorefrontSitePreviewResponse CreateStorefrontSitePreview ()

Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSitePreviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
                CreateStorefrontSitePreviewResponse result = apiInstance.CreateStorefrontSitePreview();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSitePreview: " + e.Message );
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

**CreateStorefrontSitePreviewResponse**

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

<a name="createstorefrontsitepublish"></a>
# **CreateStorefrontSitePublish**
> StorefrontResponse2 CreateStorefrontSitePublish ()

Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSitePublishExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
                StorefrontResponse2 result = apiInstance.CreateStorefrontSitePublish();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSitePublish: " + e.Message );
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

**StorefrontResponse2**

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

<a name="createstorefrontsiteresolve"></a>
# **CreateStorefrontSiteResolve**
> CreateStorefrontSiteResolveResponse CreateStorefrontSiteResolve ()

The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSiteResolveExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
                CreateStorefrontSiteResolveResponse result = apiInstance.CreateStorefrontSiteResolve();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSiteResolve: " + e.Message );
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

**CreateStorefrontSiteResolveResponse**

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

<a name="createstorefrontsitestarter"></a>
# **CreateStorefrontSiteStarter**
> StorefrontResponse2 CreateStorefrontSiteStarter ()

Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSiteStarterExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
                StorefrontResponse2 result = apiInstance.CreateStorefrontSiteStarter();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSiteStarter: " + e.Message );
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

**StorefrontResponse2**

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

<a name="createstorefrontsitesuggest"></a>
# **CreateStorefrontSiteSuggest**
> CreateStorefrontSiteSuggestResponse CreateStorefrontSiteSuggest ()

Auto-build: website sections proposed from your top tags and categories (not saved).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSiteSuggestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Auto-build: website sections proposed from your top tags and categories (not saved).
                CreateStorefrontSiteSuggestResponse result = apiInstance.CreateStorefrontSiteSuggest();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSiteSuggest: " + e.Message );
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

**CreateStorefrontSiteSuggestResponse**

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

<a name="createstorefrontsiteversionrestore"></a>
# **CreateStorefrontSiteVersionRestore**
> StorefrontResponse3 CreateStorefrontSiteVersionRestore (string id)

Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontSiteVersionRestoreExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
                StorefrontResponse3 result = apiInstance.CreateStorefrontSiteVersionRestore(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontSiteVersionRestore: " + e.Message );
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

**StorefrontResponse3**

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

<a name="createstorefronttradesitepublish"></a>
# **CreateStorefrontTradeSitePublish**
> StorefrontResponse2 CreateStorefrontTradeSitePublish (CreateStorefrontTradeSitePublishRequest createStorefrontTradeSitePublishRequest = null)

Publish the trade site draft (a version is kept).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontTradeSitePublishExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontTradeSitePublishRequest = new CreateStorefrontTradeSitePublishRequest(); // CreateStorefrontTradeSitePublishRequest |  (optional) 

            try
            {
                // Publish the trade site draft (a version is kept).
                StorefrontResponse2 result = apiInstance.CreateStorefrontTradeSitePublish(createStorefrontTradeSitePublishRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontTradeSitePublish: " + e.Message );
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
 **createStorefrontTradeSitePublishRequest** | **CreateStorefrontTradeSitePublishRequest**|  | [optional] 

### Return type

**StorefrontResponse2**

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

<a name="createstorefronttradesiteresolve"></a>
# **CreateStorefrontTradeSiteResolve**
> CreateStorefrontSiteResolveResponse CreateStorefrontTradeSiteResolve (CreateStorefrontTradeSiteResolveRequest createStorefrontTradeSiteResolveRequest = null)

The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontTradeSiteResolveExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontTradeSiteResolveRequest = new CreateStorefrontTradeSiteResolveRequest(); // CreateStorefrontTradeSiteResolveRequest |  (optional) 

            try
            {
                // The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
                CreateStorefrontSiteResolveResponse result = apiInstance.CreateStorefrontTradeSiteResolve(createStorefrontTradeSiteResolveRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontTradeSiteResolve: " + e.Message );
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
 **createStorefrontTradeSiteResolveRequest** | **CreateStorefrontTradeSiteResolveRequest**|  | [optional] 

### Return type

**CreateStorefrontSiteResolveResponse**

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

<a name="createstorefronttradesitestarter"></a>
# **CreateStorefrontTradeSiteStarter**
> StorefrontResponse2 CreateStorefrontTradeSiteStarter (CreateStorefrontTradeSiteStarterRequest createStorefrontTradeSiteStarterRequest = null)

Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontTradeSiteStarterExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createStorefrontTradeSiteStarterRequest = new CreateStorefrontTradeSiteStarterRequest(); // CreateStorefrontTradeSiteStarterRequest |  (optional) 

            try
            {
                // Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
                StorefrontResponse2 result = apiInstance.CreateStorefrontTradeSiteStarter(createStorefrontTradeSiteStarterRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontTradeSiteStarter: " + e.Message );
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
 **createStorefrontTradeSiteStarterRequest** | **CreateStorefrontTradeSiteStarterRequest**|  | [optional] 

### Return type

**StorefrontResponse2**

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

<a name="createstorefronttradesitesuggest"></a>
# **CreateStorefrontTradeSiteSuggest**
> CreateStorefrontSiteSuggestResponse CreateStorefrontTradeSiteSuggest ()

Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class CreateStorefrontTradeSiteSuggestExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
                CreateStorefrontSiteSuggestResponse result = apiInstance.CreateStorefrontTradeSiteSuggest();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.CreateStorefrontTradeSiteSuggest: " + e.Message );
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

**CreateStorefrontSiteSuggestResponse**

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

<a name="deletestorefronthighlight"></a>
# **DeleteStorefrontHighlight**
> DeleteStoryResponse DeleteStorefrontHighlight (string id)

Delete a highlight and its saved stories. The original stories are unaffected.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteStorefrontHighlightExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Delete a highlight and its saved stories. The original stories are unaffected.
                DeleteStoryResponse result = apiInstance.DeleteStorefrontHighlight(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.DeleteStorefrontHighlight: " + e.Message );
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

**DeleteStoryResponse**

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

<a name="deletestorefronthighlightitem"></a>
# **DeleteStorefrontHighlightItem**
> StorefrontHighlightResponse DeleteStorefrontHighlightItem (string id, string itemId)

Remove one saved story from a highlight.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteStorefrontHighlightItemExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var itemId = "itemId_example";  // string | 

            try
            {
                // Remove one saved story from a highlight.
                StorefrontHighlightResponse result = apiInstance.DeleteStorefrontHighlightItem(id, itemId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.DeleteStorefrontHighlightItem: " + e.Message );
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
 **itemId** | **string**|  | 

### Return type

**StorefrontHighlightResponse**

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

<a name="deletestorefrontsection"></a>
# **DeleteStorefrontSection**
> DeleteLiveClipResponse DeleteStorefrontSection (string id)

Remove a section. Listings on a removed shelf stay live.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteStorefrontSectionExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Remove a section. Listings on a removed shelf stay live.
                DeleteLiveClipResponse result = apiInstance.DeleteStorefrontSection(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.DeleteStorefrontSection: " + e.Message );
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

<a name="deletestorefrontsitepost"></a>
# **DeleteStorefrontSitePost**
> DeleteLiveClipResponse DeleteStorefrontSitePost (string id)

Delete a Journal post.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class DeleteStorefrontSitePostExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // Delete a Journal post.
                DeleteLiveClipResponse result = apiInstance.DeleteStorefrontSitePost(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.DeleteStorefrontSitePost: " + e.Message );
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

<a name="getstorefront"></a>
# **GetStorefront**
> GetStorefrontResponse GetStorefront ()

Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
                GetStorefrontResponse result = apiInstance.GetStorefront();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefront: " + e.Message );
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

**GetStorefrontResponse**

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

<a name="getstorefrontconsignmentconsignor"></a>
# **GetStorefrontConsignmentConsignor**
> GetStorefrontConsignmentConsignorResponse GetStorefrontConsignmentConsignor (string id)

One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontConsignmentConsignorExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.
                GetStorefrontConsignmentConsignorResponse result = apiInstance.GetStorefrontConsignmentConsignor(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontConsignmentConsignor: " + e.Message );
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

**GetStorefrontConsignmentConsignorResponse**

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

<a name="getstorefrontconsignmentconsignorstatement"></a>
# **GetStorefrontConsignmentConsignorStatement**
> GetStorefrontConsignmentConsignorStatementResponse GetStorefrontConsignmentConsignorStatement (string id, string month)

A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontConsignmentConsignorStatementExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var month = "month_example";  // string | 

            try
            {
                // A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
                GetStorefrontConsignmentConsignorStatementResponse result = apiInstance.GetStorefrontConsignmentConsignorStatement(id, month);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontConsignmentConsignorStatement: " + e.Message );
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
 **month** | **string**|  | 

### Return type

**GetStorefrontConsignmentConsignorStatementResponse**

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

<a name="getstorefrontconsignmentneedsyou"></a>
# **GetStorefrontConsignmentNeedsYou**
> GetStorefrontConsignmentNeedsYouResponse GetStorefrontConsignmentNeedsYou (decimal? limit = null)

What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontConsignmentNeedsYouExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var limit = 8.14D;  // decimal? |  (optional) 

            try
            {
                // What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
                GetStorefrontConsignmentNeedsYouResponse result = apiInstance.GetStorefrontConsignmentNeedsYou(limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontConsignmentNeedsYou: " + e.Message );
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
 **limit** | **decimal?**|  | [optional] 

### Return type

**GetStorefrontConsignmentNeedsYouResponse**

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

<a name="getstorefrontconsignmentsetting"></a>
# **GetStorefrontConsignmentSetting**
> GetStorefrontConsignmentSettingResponse GetStorefrontConsignmentSetting ()

Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontConsignmentSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
                GetStorefrontConsignmentSettingResponse result = apiInstance.GetStorefrontConsignmentSetting();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontConsignmentSetting: " + e.Message );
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

**GetStorefrontConsignmentSettingResponse**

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

<a name="getstorefrontmerch"></a>
# **GetStorefrontMerch**
> GetStorefrontMerchResponse GetStorefrontMerch ()

Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontMerchExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.
                GetStorefrontMerchResponse result = apiInstance.GetStorefrontMerch();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontMerch: " + e.Message );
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

**GetStorefrontMerchResponse**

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

<a name="getstorefrontprofile"></a>
# **GetStorefrontProfile**
> GetStorefrontProfileResponse GetStorefrontProfile ()

Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontProfileExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
                GetStorefrontProfileResponse result = apiInstance.GetStorefrontProfile();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontProfile: " + e.Message );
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

**GetStorefrontProfileResponse**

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

<a name="getstorefrontreviewsummary"></a>
# **GetStorefrontReviewSummary**
> GetStorefrontReviewSummaryResponse GetStorefrontReviewSummary ()

The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontReviewSummaryExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
                GetStorefrontReviewSummaryResponse result = apiInstance.GetStorefrontReviewSummary();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontReviewSummary: " + e.Message );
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

**GetStorefrontReviewSummaryResponse**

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

<a name="getstorefrontshipping"></a>
# **GetStorefrontShipping**
> GetStorefrontShippingResponse GetStorefrontShipping ()

Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontShippingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
                GetStorefrontShippingResponse result = apiInstance.GetStorefrontShipping();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontShipping: " + e.Message );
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

**GetStorefrontShippingResponse**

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

<a name="getstorefrontsite"></a>
# **GetStorefrontSite**
> StorefrontResponse3 GetStorefrontSite ()

Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontSiteExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
                StorefrontResponse3 result = apiInstance.GetStorefrontSite();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontSite: " + e.Message );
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

**StorefrontResponse3**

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

<a name="getstorefrontsitepost"></a>
# **GetStorefrontSitePost**
> StorefrontSitePostResponse GetStorefrontSitePost (string id)

One Journal post: its draft, what is live, status and dates.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontSitePostExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 

            try
            {
                // One Journal post: its draft, what is live, status and dates.
                StorefrontSitePostResponse result = apiInstance.GetStorefrontSitePost(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontSitePost: " + e.Message );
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

**StorefrontSitePostResponse**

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

<a name="getstorefronttradesite"></a>
# **GetStorefrontTradeSite**
> StorefrontResponse3 GetStorefrontTradeSite ()

Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class GetStorefrontTradeSiteExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
                StorefrontResponse3 result = apiInstance.GetStorefrontTradeSite();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.GetStorefrontTradeSite: " + e.Message );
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

**StorefrontResponse3**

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

<a name="liststorefrontconsignmentconsignors"></a>
# **ListStorefrontConsignmentConsignors**
> ListStorefrontConsignmentConsignorsResponse ListStorefrontConsignmentConsignors (string q = null, string status = null, string owed = null, decimal? page = null, decimal? pageSize = null)

Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontConsignmentConsignorsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var q = "q_example";  // string |  (optional) 
            var status = "active";  // string |  (optional) 
            var owed = "all";  // string | owed = something is owed to them right now. (optional) 
            var page = 8.14D;  // decimal? |  (optional) 
            var pageSize = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).
                ListStorefrontConsignmentConsignorsResponse result = apiInstance.ListStorefrontConsignmentConsignors(q, status, owed, page, pageSize);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontConsignmentConsignors: " + e.Message );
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
 **owed** | **string**| owed &#x3D; something is owed to them right now. | [optional] 
 **page** | **decimal?**|  | [optional] 
 **pageSize** | **decimal?**|  | [optional] 

### Return type

**ListStorefrontConsignmentConsignorsResponse**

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

<a name="liststorefrontconsignmentintakes"></a>
# **ListStorefrontConsignmentIntakes**
> ListStorefrontConsignmentIntakesResponse ListStorefrontConsignmentIntakes (string status = null, decimal? page = null, decimal? pageSize = null)

Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontConsignmentIntakesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var status = "all";  // string |  (optional) 
            var page = 8.14D;  // decimal? |  (optional) 
            var pageSize = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.
                ListStorefrontConsignmentIntakesResponse result = apiInstance.ListStorefrontConsignmentIntakes(status, page, pageSize);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontConsignmentIntakes: " + e.Message );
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
 **page** | **decimal?**|  | [optional] 
 **pageSize** | **decimal?**|  | [optional] 

### Return type

**ListStorefrontConsignmentIntakesResponse**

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

<a name="liststorefronthighlights"></a>
# **ListStorefrontHighlights**
> ListStorefrontHighlightsResponse ListStorefrontHighlights ()

Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontHighlightsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
                ListStorefrontHighlightsResponse result = apiInstance.ListStorefrontHighlights();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontHighlights: " + e.Message );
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

**ListStorefrontHighlightsResponse**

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

<a name="liststorefrontreviews"></a>
# **ListStorefrontReviews**
> ListStorefrontReviewsResponse ListStorefrontReviews (string q = null, string source = null, string rating = null, string reply = null, string visibility = null, string sort = null, decimal? page = null, decimal? pageSize = null)

Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontReviewsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var q = "q_example";  // string |  (optional) 
            var source = "all";  // string | REVIEW_SOURCES, or all. (optional) 
            var rating = "all";  // string |  (optional) 
            var reply = "all";  // string | needs = no reply yet; replied = has one. (optional) 
            var visibility = "all";  // string | shown = on the showcase; hidden = taken off it; featured = pinned. (optional) 
            var sort = "newest";  // string |  (optional) 
            var page = 8.14D;  // decimal? |  (optional) 
            var pageSize = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).
                ListStorefrontReviewsResponse result = apiInstance.ListStorefrontReviews(q, source, rating, reply, visibility, sort, page, pageSize);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontReviews: " + e.Message );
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
 **source** | **string**| REVIEW_SOURCES, or all. | [optional] 
 **rating** | **string**|  | [optional] 
 **reply** | **string**| needs &#x3D; no reply yet; replied &#x3D; has one. | [optional] 
 **visibility** | **string**| shown &#x3D; on the showcase; hidden &#x3D; taken off it; featured &#x3D; pinned. | [optional] 
 **sort** | **string**|  | [optional] 
 **page** | **decimal?**|  | [optional] 
 **pageSize** | **decimal?**|  | [optional] 

### Return type

**ListStorefrontReviewsResponse**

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

<a name="liststorefrontsections"></a>
# **ListStorefrontSections**
> StorefrontResponse4 ListStorefrontSections ()

Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontSectionsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
                StorefrontResponse4 result = apiInstance.ListStorefrontSections();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontSections: " + e.Message );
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

**StorefrontResponse4**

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

<a name="liststorefrontsiteposts"></a>
# **ListStorefrontSitePosts**
> ListStorefrontSitePostsResponse ListStorefrontSitePosts ()

Your website's Journal posts (drafts and published), newest change first.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontSitePostsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Your website's Journal posts (drafts and published), newest change first.
                ListStorefrontSitePostsResponse result = apiInstance.ListStorefrontSitePosts();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontSitePosts: " + e.Message );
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

**ListStorefrontSitePostsResponse**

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

<a name="liststorefrontsiteversions"></a>
# **ListStorefrontSiteVersions**
> ListStorefrontSiteVersionsResponse ListStorefrontSiteVersions ()

Saved versions of the website, newest first (publish, restore and template points; up to 30).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontSiteVersionsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Saved versions of the website, newest first (publish, restore and template points; up to 30).
                ListStorefrontSiteVersionsResponse result = apiInstance.ListStorefrontSiteVersions();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontSiteVersions: " + e.Message );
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

**ListStorefrontSiteVersionsResponse**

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

<a name="liststorefrontstoryarchive"></a>
# **ListStorefrontStoryArchive**
> ListStorefrontStoryArchiveResponse ListStorefrontStoryArchive (string before = null, decimal? limit = null)

Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class ListStorefrontStoryArchiveExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var before = "before_example";  // string |  (optional) 
            var limit = 8.14D;  // decimal? |  (optional) 

            try
            {
                // Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.
                ListStorefrontStoryArchiveResponse result = apiInstance.ListStorefrontStoryArchive(before, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.ListStorefrontStoryArchive: " + e.Message );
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
 **before** | **string**|  | [optional] 
 **limit** | **decimal?**|  | [optional] 

### Return type

**ListStorefrontStoryArchiveResponse**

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

<a name="updatestorefront"></a>
# **UpdateStorefront**
> GetStorefrontResponse UpdateStorefront (UpdateStorefrontRequest updateStorefrontRequest = null)

Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var updateStorefrontRequest = new UpdateStorefrontRequest(); // UpdateStorefrontRequest |  (optional) 

            try
            {
                // Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.
                GetStorefrontResponse result = apiInstance.UpdateStorefront(updateStorefrontRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefront: " + e.Message );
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
 **updateStorefrontRequest** | **UpdateStorefrontRequest**|  | [optional] 

### Return type

**GetStorefrontResponse**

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

<a name="updatestorefrontconsignmentconsignor"></a>
# **UpdateStorefrontConsignmentConsignor**
> CreateStorefrontConsignmentConsignorResponse UpdateStorefrontConsignmentConsignor (string id, UpdateStorefrontConsignmentConsignorRequest updateStorefrontConsignmentConsignorRequest = null)

Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontConsignmentConsignorExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var updateStorefrontConsignmentConsignorRequest = new UpdateStorefrontConsignmentConsignorRequest(); // UpdateStorefrontConsignmentConsignorRequest |  (optional) 

            try
            {
                // Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).
                CreateStorefrontConsignmentConsignorResponse result = apiInstance.UpdateStorefrontConsignmentConsignor(id, updateStorefrontConsignmentConsignorRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontConsignmentConsignor: " + e.Message );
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
 **updateStorefrontConsignmentConsignorRequest** | **UpdateStorefrontConsignmentConsignorRequest**|  | [optional] 

### Return type

**CreateStorefrontConsignmentConsignorResponse**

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

<a name="updatestorefrontconsignmentsetting"></a>
# **UpdateStorefrontConsignmentSetting**
> GetStorefrontConsignmentSettingResponse UpdateStorefrontConsignmentSetting (UpdateStorefrontConsignmentSettingRequest updateStorefrontConsignmentSettingRequest = null)

Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontConsignmentSettingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var updateStorefrontConsignmentSettingRequest = new UpdateStorefrontConsignmentSettingRequest(); // UpdateStorefrontConsignmentSettingRequest |  (optional) 

            try
            {
                // Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.
                GetStorefrontConsignmentSettingResponse result = apiInstance.UpdateStorefrontConsignmentSetting(updateStorefrontConsignmentSettingRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontConsignmentSetting: " + e.Message );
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
 **updateStorefrontConsignmentSettingRequest** | **UpdateStorefrontConsignmentSettingRequest**|  | [optional] 

### Return type

**GetStorefrontConsignmentSettingResponse**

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

<a name="updatestorefronthighlight"></a>
# **UpdateStorefrontHighlight**
> StorefrontHighlightResponse UpdateStorefrontHighlight (string id, UpdateStorefrontHighlightRequest updateStorefrontHighlightRequest = null)

Rename a highlight or change its cover (coverUrl null = use the first story).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontHighlightExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var updateStorefrontHighlightRequest = new UpdateStorefrontHighlightRequest(); // UpdateStorefrontHighlightRequest |  (optional) 

            try
            {
                // Rename a highlight or change its cover (coverUrl null = use the first story).
                StorefrontHighlightResponse result = apiInstance.UpdateStorefrontHighlight(id, updateStorefrontHighlightRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontHighlight: " + e.Message );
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
 **updateStorefrontHighlightRequest** | **UpdateStorefrontHighlightRequest**|  | [optional] 

### Return type

**StorefrontHighlightResponse**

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

<a name="updatestorefronthighlightitemorder"></a>
# **UpdateStorefrontHighlightItemOrder**
> StorefrontHighlightResponse UpdateStorefrontHighlightItemOrder (string id, CreateSaleBulkDeleteRequest createSaleBulkDeleteRequest = null)

Set the order of a highlight’s saved stories: every item id, first to last.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontHighlightItemOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createSaleBulkDeleteRequest = new CreateSaleBulkDeleteRequest(); // CreateSaleBulkDeleteRequest |  (optional) 

            try
            {
                // Set the order of a highlight’s saved stories: every item id, first to last.
                StorefrontHighlightResponse result = apiInstance.UpdateStorefrontHighlightItemOrder(id, createSaleBulkDeleteRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontHighlightItemOrder: " + e.Message );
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
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  | [optional] 

### Return type

**StorefrontHighlightResponse**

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

<a name="updatestorefronthighlightorder"></a>
# **UpdateStorefrontHighlightOrder**
> ListStorefrontHighlightsResponse UpdateStorefrontHighlightOrder (CreateSaleBulkDeleteRequest createSaleBulkDeleteRequest = null)

Set the highlight order in one call: every highlight id, first to last.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontHighlightOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createSaleBulkDeleteRequest = new CreateSaleBulkDeleteRequest(); // CreateSaleBulkDeleteRequest |  (optional) 

            try
            {
                // Set the highlight order in one call: every highlight id, first to last.
                ListStorefrontHighlightsResponse result = apiInstance.UpdateStorefrontHighlightOrder(createSaleBulkDeleteRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontHighlightOrder: " + e.Message );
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
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  | [optional] 

### Return type

**ListStorefrontHighlightsResponse**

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

<a name="updatestorefrontprofile"></a>
# **UpdateStorefrontProfile**
> UpdateStorefrontProfileResponse UpdateStorefrontProfile ()

Replace your shop profile (a complete ShopProfile). Saved straight away.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontProfileExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Replace your shop profile (a complete ShopProfile). Saved straight away.
                UpdateStorefrontProfileResponse result = apiInstance.UpdateStorefrontProfile();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontProfile: " + e.Message );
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

**UpdateStorefrontProfileResponse**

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

<a name="updatestorefrontreview"></a>
# **UpdateStorefrontReview**
> UpdateStorefrontReviewResponse UpdateStorefrontReview (string id, UpdateStorefrontReviewRequest updateStorefrontReviewRequest = null)

Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontReviewExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var updateStorefrontReviewRequest = new UpdateStorefrontReviewRequest(); // UpdateStorefrontReviewRequest |  (optional) 

            try
            {
                // Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.
                UpdateStorefrontReviewResponse result = apiInstance.UpdateStorefrontReview(id, updateStorefrontReviewRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontReview: " + e.Message );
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
 **updateStorefrontReviewRequest** | **UpdateStorefrontReviewRequest**|  | [optional] 

### Return type

**UpdateStorefrontReviewResponse**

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

<a name="updatestorefrontsection"></a>
# **UpdateStorefrontSection**
> StorefrontSectionResponse UpdateStorefrontSection (string id, UpdateStorefrontSectionRequest updateStorefrontSectionRequest = null)

Rename, show/hide, refill (listings shelves) or reconfigure a section.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontSectionExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var updateStorefrontSectionRequest = new UpdateStorefrontSectionRequest(); // UpdateStorefrontSectionRequest |  (optional) 

            try
            {
                // Rename, show/hide, refill (listings shelves) or reconfigure a section.
                StorefrontSectionResponse result = apiInstance.UpdateStorefrontSection(id, updateStorefrontSectionRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontSection: " + e.Message );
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
 **updateStorefrontSectionRequest** | **UpdateStorefrontSectionRequest**|  | [optional] 

### Return type

**StorefrontSectionResponse**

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

<a name="updatestorefrontsectionreorder"></a>
# **UpdateStorefrontSectionReorder**
> StorefrontResponse4 UpdateStorefrontSectionReorder (CreateSaleBulkDeleteRequest createSaleBulkDeleteRequest)

Set the section order in one atomic call: every section id, top to bottom.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontSectionReorderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var createSaleBulkDeleteRequest = new CreateSaleBulkDeleteRequest(); // CreateSaleBulkDeleteRequest | 

            try
            {
                // Set the section order in one atomic call: every section id, top to bottom.
                StorefrontResponse4 result = apiInstance.UpdateStorefrontSectionReorder(createSaleBulkDeleteRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontSectionReorder: " + e.Message );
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
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  | 

### Return type

**StorefrontResponse4**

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

<a name="updatestorefrontshipping"></a>
# **UpdateStorefrontShipping**
> GetStorefrontShippingResponse UpdateStorefrontShipping (UpdateStorefrontShippingRequest updateStorefrontShippingRequest)

Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontShippingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var updateStorefrontShippingRequest = new UpdateStorefrontShippingRequest(); // UpdateStorefrontShippingRequest | 

            try
            {
                // Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
                GetStorefrontShippingResponse result = apiInstance.UpdateStorefrontShipping(updateStorefrontShippingRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontShipping: " + e.Message );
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
 **updateStorefrontShippingRequest** | **UpdateStorefrontShippingRequest**|  | 

### Return type

**GetStorefrontShippingResponse**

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

<a name="updatestorefrontsitedraft"></a>
# **UpdateStorefrontSiteDraft**
> StorefrontResponse2 UpdateStorefrontSiteDraft ()

Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontSiteDraftExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
                StorefrontResponse2 result = apiInstance.UpdateStorefrontSiteDraft();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontSiteDraft: " + e.Message );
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

**StorefrontResponse2**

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

<a name="updatestorefrontsiteenabled"></a>
# **UpdateStorefrontSiteEnabled**
> StorefrontResponse3 UpdateStorefrontSiteEnabled ()

Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontSiteEnabledExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);

            try
            {
                // Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
                StorefrontResponse3 result = apiInstance.UpdateStorefrontSiteEnabled();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontSiteEnabled: " + e.Message );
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

**StorefrontResponse3**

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

<a name="updatestorefrontsitepost"></a>
# **UpdateStorefrontSitePost**
> StorefrontSitePostResponse UpdateStorefrontSitePost (string id, CreateStorefrontSitePostRequest createStorefrontSitePostRequest = null)

Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontSitePostExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var id = "id_example";  // string | 
            var createStorefrontSitePostRequest = new CreateStorefrontSitePostRequest(); // CreateStorefrontSitePostRequest |  (optional) 

            try
            {
                // Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
                StorefrontSitePostResponse result = apiInstance.UpdateStorefrontSitePost(id, createStorefrontSitePostRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontSitePost: " + e.Message );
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
 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest**|  | [optional] 

### Return type

**StorefrontSitePostResponse**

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

<a name="updatestorefronttradesitedraft"></a>
# **UpdateStorefrontTradeSiteDraft**
> StorefrontResponse2 UpdateStorefrontTradeSiteDraft (UpdateStorefrontTradeSiteDraftRequest updateStorefrontTradeSiteDraftRequest = null)

Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontTradeSiteDraftExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var updateStorefrontTradeSiteDraftRequest = new UpdateStorefrontTradeSiteDraftRequest(); // UpdateStorefrontTradeSiteDraftRequest |  (optional) 

            try
            {
                // Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
                StorefrontResponse2 result = apiInstance.UpdateStorefrontTradeSiteDraft(updateStorefrontTradeSiteDraftRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontTradeSiteDraft: " + e.Message );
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
 **updateStorefrontTradeSiteDraftRequest** | **UpdateStorefrontTradeSiteDraftRequest**|  | [optional] 

### Return type

**StorefrontResponse2**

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

<a name="updatestorefronttradesiteenabled"></a>
# **UpdateStorefrontTradeSiteEnabled**
> StorefrontResponse3 UpdateStorefrontTradeSiteEnabled (EnabledRequest enabledRequest = null)

Switch the trade site on (needs a publish first) or off.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontTradeSiteEnabledExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var enabledRequest = new EnabledRequest(); // EnabledRequest |  (optional) 

            try
            {
                // Switch the trade site on (needs a publish first) or off.
                StorefrontResponse3 result = apiInstance.UpdateStorefrontTradeSiteEnabled(enabledRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontTradeSiteEnabled: " + e.Message );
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
 **enabledRequest** | **EnabledRequest**|  | [optional] 

### Return type

**StorefrontResponse3**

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

<a name="updatestorefronttradesitegating"></a>
# **UpdateStorefrontTradeSiteGating**
> StorefrontResponse3 UpdateStorefrontTradeSiteGating (UpdateStorefrontTradeSiteGatingRequest updateStorefrontTradeSiteGatingRequest = null)

Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using net.crossly.Api;
using net.crossly.Client;
using net.crossly.Model;

namespace Example
{
    public class UpdateStorefrontTradeSiteGatingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://crossly.net/api";
            // Configure Bearer token for authorization: PersonalAccessToken
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new StorefrontApi(config);
            var updateStorefrontTradeSiteGatingRequest = new UpdateStorefrontTradeSiteGatingRequest(); // UpdateStorefrontTradeSiteGatingRequest |  (optional) 

            try
            {
                // Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).
                StorefrontResponse3 result = apiInstance.UpdateStorefrontTradeSiteGating(updateStorefrontTradeSiteGatingRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling StorefrontApi.UpdateStorefrontTradeSiteGating: " + e.Message );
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
 **updateStorefrontTradeSiteGatingRequest** | **UpdateStorefrontTradeSiteGatingRequest**|  | [optional] 

### Return type

**StorefrontResponse3**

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


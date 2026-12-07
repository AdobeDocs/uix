---
title: Universal Editor Custom Content Advisor
description: Create a configurable, custom content advisor for Universal Editor that is tailored to your need by simply providing a JSON configuration file.
contributors:
  - AdobeDocs/uix
---

# Universal Editor Custom Content Advisor

This extension allows creating a configurable, custom content advisor for Universal Editor that is tailored to your need by simply providing a JSON configuration file. Relevant crosswalk project needs to follow certain guidelines.

It's useful in case where we want to enable authors to select assets of certain file types only from specified repositories etc.

See [Content Advisor latest documentation](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/manage/content-advisor-adobe-applications) (Experience League).

**Note:** Content Advisor in Universal Editor does not include every feature covered in that guide. For what is supported in UE versus other Adobe applications, see the **Content Advisor feature support across Adobe applications** table at the bottom of the [same Experience League page](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/manage/content-advisor-adobe-applications).

## Extension Overview

<Embed slots="video" />

Custom Content Advisor UE.mp4

This extension enhances [Universal Editor](../../../services/aem-universal-editor/index.md) properties panel for media elements. It replaces the standard content advisor with a custom version, with provided configuration applied while selecting assets. 

The extension will enable you to list the repositories your authors will be able to pick from.

Configuration also supports following types of filters:
- File type (Images, Video etc.)
- Repository type (author, delivery)

## Configuration in Edge Delivery Site

Adding a component for author in crosswalk site is like adding any other custom component, with some added fields. A sample custom component's definition requires updates in `component-model.json` and a new `component-definition.json`. See examples below:

### A new Component Model in `component-models.json`

This model is necessary for Universal Editor to use the Custom Content Advisor.

For assets hosted in AEM Assets, the component model can be configured to use [Dynamic Media with OpenAPI capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/dynamic-media-open-apis/dynamic-media-open-apis-overview) via [URL references](https://www.aem.live/docs/media#approach-b-asset-management-delivery), or [Edge Delivery Media Bus](https://www.aem.live/docs/media#approach-a-built-in-media-bus-delivery).

#### Configure `component-models.json` to leverage Dynamic Media with OpenAPI Delivery

```
[
...
	{
	    "id": "custom-asset-one",
	    "fields": [
	      {
	        "component": "custom-asset-namespace:custom-asset",
	        "name": "image",
	        "label": "Image",
	        "configUrl": "https://main--xwalk-test-gems--githubusername.aem.page/tools/assets-selector/image.config.json",
	        "valueType": "string"
	      },
	      {
	        "component": "text",
	        "name": "imageTitle",
	        "label": "Alt Text",
	        "valueType": "string"
	      }
	    ]
	  }
]
```
- `id`: can be any value. In the example above it is called `custom-asset-one`. This identifier will be used in `component-definition.json` and `component-filters.json` to refer to this component.
  > :information_source: If you'd rather add the Custom Asset Picker to an existing component, you can use the existing component's id here.
- `fields[name="image"].component`: MUST have `custom-asset-namespace:custom-asset` as value, because it has been overridden in the extension to display customized asset selector popup.
- `fields[name="image"].configUrl`: points to JSON configuration file, can be hosted anywhere you prefer. Must be accessible to the extension, which runs in author's web browser. It can be hosted on same AEM environment as well and relative path (for example `/content/dam/assets/asset-selector.json`) can be used. Extension will fetch this JSON file and configure asset picker for this component accordingly.
- `fields[name="imageTitle"]`: Optional. For Dynamic Media delivery, anchor tag is being generated in the markup. To add alt text for such images in the markup, title property of the anchor tag can be leveraged. For assets not using Dynamic Media with Open API delivery, the regular picture element property i.e `imageAlt` should be used.
  > :information_source: If your project uses [`aem-assets-plugin`](https://github.com/adobe-rnd/aem-assets-plugin) to decorate these anchor tags client-side into `<picture>` elements, alt text is resolved automatically without needing `imageTitle` to be set: if the anchor's `title` attribute is present, it's used as the alt text; otherwise, the anchor's own display text is used, unless that text is just the raw URL (e.g. a pasted link with no author-supplied text), in which case alt text is left empty.

#### Configure `component-models.json` to leverage Edge Delivery Media Bus

```
[
	{
	    "id": "custom-asset-one",
	    "fields": [
	      {
	        "name": "image",
	        "component": "custom-asset-namespace:custom-asset",
	        "label": "Image",
	        "configUrl": "https://main--xwalk-test-gems--githubusername.aem.page/tools/assets-selector/image.config.json",
	        "valueType": "string"
	      },
	      {
	        "name": "imageMimeType",
	        "component": "custom-asset-namespace:custom-asset-mimetype",
	        "valueType": "string"
	      },
	      {
	        "name": "imageAlt",
	        "label": "Alt Text",
	        "component": "text",
	        "valueType": "string"
	      }
	    ]
	}
]
```
In addition to the component model definition for Dynamic Media with OpenAPI Delivery, an opt-in component definition for `imageMimeType` ensures that the Edge Delivery Media Bus is used for media delivery.
- `fields[name="imageMimeType"].component`: MUST have `custom-asset-namespace:custom-asset-mimetype` as value, it has been overridden in the extension to contain selected asset MIME Type. If mime type is set to `image/*` or for relative paths that resolve to an asset in AEM and is known to be an image, the asset is rendered using edge delivery services. If the mime type is missing, the generated markup will contain an anchor tag with Dynamic Media with OpenAPI delivery URL.

### A New Definition in `component-definition.json`
> :information_source: This step is only necessary if you are adding a new component. If you are adding the Custom Asset Picker to an existing component, you can skip this step.

```
{
  "groups": [
    …
    {
      "title": "Blocks",
      "id": "blocks",
      "components": [
       …
        {
          "title": "Custom Image One",
          "id": "custom-asset-one",
          "plugins": {
            "xwalk": {
              "page": {
                "resourceType": "core/franklin/components/block/v1/block",
                "template": {
                  "name": "Custom Image One",
                  "model": "custom-asset-one"
                }
              }
            }
          }
        }
      ]
    }
  ]
}
```

Note that the value of model is the id of model we created in `component-models.json`.
- `title` will show up as component name in `➕` (add component) button menu present on right side panel of universal editor.

## Entry in `component-filters.json`
> :information_source: This step is only necessary if you are adding a new component. If you are adding the Custom Asset Picker to an existing component, you can skip this step.


```
[
  …
  {
    "id": "section",
    "components": [
      "text",
      "image",
      "button",
      …
      "custom-asset-one"
    ]
  }
]
```
## Overriding name of component for using custom content advisor
in `component-models.json` file, the component property need to have component as `custom-asset-namespace:custom-asset` and `custom-asset-namespace:custom-asset-mimetype`. 
If desired, this can be overridden by following method: 
- [Adding a parameter in extension configuration](https://developer.adobe.com/uix/docs/extension-manager/feature-highlights/#configuring-extension-parameters) with key as `asset-namespace` and any desired value (e.g. `my-namespace`). 
- Use `my-namespace:custom-asset` and `my-namespace:custom-asset-mimetype` instead of above values in `component-models.json`.


## Configuration File
This is a sample content advisor configuration file that allows filtering assets. Following are the fields that can be configured:
- `repoNames`: List of AEM environments from which assets can be picked. These will show up in the selector dropdown.
- `aemTierType`: It allows you to select whether you want to show assets from delivery tier, author tier, or both.
- `expiryOptions`: It allows you to select whether you want enable/disable expired assets to be selected in the content advisor.
- `filterSchema`: List of filters that can be applied when the content advisor is rendered.
- `filterSchemaMapping`: It allows to apply different filter schemas to different repositories.
- `rootPath`: It allows definining rootpath from where the assets would be shown. Its applicable for author view. If this config is unset then default is Assets ROOT i.e. content/dam
- `assetDomainMapping`: It allows mapping between repo name and its corresponding custom assets delivery domain.
- `vanityPath`: Replaces the default `/adobe` path segment in the generated delivery URL (`https://{repoId}/{vanityPath}/assets/{assetId}`). Defaults to `"adobe"` when unset — existing configurations without this key see no change in behavior. Set it to a custom string to match a vanity path configured on your delivery domain, or to an empty string (`""`) to omit the segment entirely. Leading/trailing slashes are stripped automatically.
- `alwaysUseDMDelivery`: If this configuration is set to true, the Delivery URL will be returned even when the Author repository is selected, provided that a corresponding Delivery repository is enabled for that Author repository.
- `useVanityId`: If set to `true`, the generated Dynamic Media with OpenAPI delivery URL uses the asset's vanity ID (`urn:avid:aem:<vanity-id>`) instead of the asset ID (`urn:aaid:aem:<uuid>`), e.g. `https://{repoId}/{vanityPath}/assets/urn:avid:aem:<vanity-id>/as/<name>.<ext>`. Defaults to `false` when unset — existing configurations without this key see no change in behavior. Assets without a vanity ID fall back to the asset ID. Can be combined with `vanityPath` and `assetDomainMapping`.

> :information_source: **Note on `useVanityId`:**
> - Vanity URLs must be configured on the AEM Assets environment, including the `ASSET_DELIVERY_VANITY_ID` Cloud Manager environment variable and a vanity ID set on the assets. See [Vanity URLs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/dynamic-media-open-apis/vanity-urls).
> - It applies to **delivery** tier asset selection only. Selections from an author repository (including with `alwaysUseDMDelivery`) use the asset ID.
> - If your project uses [`aem-assets-plugin`](https://github.com/adobe-rnd/aem-assets-plugin), use a version that recognizes `urn:avid:aem:` URLs.


```
{
    "repoNames": [
      "author-pxxxxxx-eyyyyyy.adobeaemcloud.com",
      "delivery-pxxxxxx-eyyyyyy.adobeaemcloud.com",
    ],
   "aemTierType": [
        "delivery",
        "author"
    ],
    "expiryOptions": {
        "allowSelectionAndDrag": false,
    },
    "filterSchema": [
        {
          "fields": [
            {
              "defaultValue": ["image/*"],
              "element": "checkbox",
              "name": "type",
              "options": [
                {
                  "label": "Image",
                  "readOnly": true,
                  "value": "image/*"
                }
              ]
            }
          ],
          "groupKey": "FileTypeGroup",
          "header": "File Type"
        },
        {
          "fields": [
            {
              "columns": 3,
              "defaultValue": ["arena"],
              "element": "taggroup",
              "name": "property=xcm:keywords.id=",
              "options": [
                {
                  "label": "Demo",
                  "value": "demo"
                }
              ]
            }
          ],
          "groupKey": "AssetTagsGroup",
          "header": "Assets Tags"
        }
      ],
    "filterSchemaMapping": {
      "author-pxxxxxx-eyyyyyy.adobeaemcloud.com": [
        {
          "fields": [
            {
              "defaultValue": ["image/*"],
              "element": "checkbox",
              "name": "type",
              "options": [
                {
                  "label": "Image",
                  "readOnly": true,
                  "value": "image/*"
                }
              ]
            }
          ],
          "groupKey": "FileTypeGroup",
          "header": "File Type"
        },
        {
          "fields": [
            {
              "defaultValue": ["dam:assetStatus==approved"],
              "element": "radiogroup",
              "name": "property",
              "options": [
                {
                  "label": "Approved",
                  "value": "dam:assetStatus==approved"
                }
              ],
              "readOnly": true
            }
          ],
          "groupKey": "StatusGroup",
          "header": "Approval Status"
        },
        {
          "fields": [
            {
              "columns": 3,
              "defaultValue": ["arena"],
              "element": "taggroup",
              "name": "property=xcm:keywords.id=",
              "options": [
                {
                  "label": "arena",
                  "value": "arena"
                }
              ]
            }
          ],
          "groupKey": "AssetTagsGroup",
          "header": "Assets Tags"
        }
      ],
      "author-pxxxxxx-eyyyyyy.adobeaemcloud.com": []
    },
    "alwaysUseDMDelivery": true,
    "vanityPath": "adobe",
    "useVanityId": false,

    "assetDomainMapping": {
    	  "delivery-pxxxxxx-eyyyyyy.adobeaemcloud.com":"mediapreprod.store.testdomain.com",
        "delivery-pxxxxxx-eyyyyyy.adobeaemcloud.com": "media.store.testdomain.com",
        "delivery-pxxxxxx-eyyyyyy.adobeaemcloud.com": "mediauat.store.testdomain.com"
        "delivery-pxxxxxx-eyyyyyy.adobeaemcloud.com": "mediaqa.store.testdomain.com"
 	  },
    "rootPath": "/content/dam"
}
```

## Same site delivery for Dynamic Media with OpenAPI Assets

> :information_source: This setup applies to an EDS site configured to host on the Adobe Managed CDN option.

This lets Dynamic Media with OpenAPI asset URLs be served from the same custom domain as your EDS site, instead of a separate `adobeaemcloud.com` domain, avoiding the cross-origin connection overhead of a separate domain.

### Prerequisites

1. Your EDS site is onboarded on Cloud Manager (see [Introduction to Edge Delivery Services](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/edge-delivery-sites/introduction-to-edge-delivery-services)) and mapped to a custom domain with the Adobe Managed CDN option (see [BYO CDN: Adobe Managed](https://www.aem.live/docs/byo-cdn-adobe-managed)).
2. An Edge Delivery configuration pipeline is configured for this site. See [Configuring CDN Traffic](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/content-delivery/cdn-configuring-traffic).
3. The AEM Assets environment has a custom domain mapped to its delivery tier - for example, `assets-custom.adobeaemcloud.com`. See [Configure a Custom Domain for Dynamic Media with OpenAPI](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/dynamic-media-open-apis/configure-custom-domain).

### Steps

1. In the Content Advisor configuration file, set `assetDomainMapping` to your EDS site's own custom domain from prerequisite 1 - not the assets environment's delivery tier domain from prerequisite 3. This makes the authored asset URL land on the same domain as the EDS site itself, e.g. `delivery-pxx-eyy.adobeaemcloud.com` → `<eds-site-custom-domain>`. The assets delivery tier's own custom domain (`assets-custom.adobeaemcloud.com`) is used later, in step 4, purely as the backend origin the CDN routes to internally - it never appears in the authored URL.
2. In the same configuration file, set `vanityPath` to your custom vanity path, e.g. `"customer"`. Asset delivery URLs on the site's pages will now look like `/customer/assets/urn:aaid:aem:...`.
3. Deploy a CDN configuration file, `cdn.yaml`, with the Edge Delivery configuration pipeline (see [Configuring CDN Traffic](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/content-delivery/cdn-configuring-traffic)). It should contain a request transformation rule such as:

   ```yaml
   requestTransformations:
     rules:
       - name: rewrite-adobe-assets-to-custom-assets
         when:
           allOf:
             - reqProperty: domain
               equals: <eds-site-custom-domain>
             - anyOf:
                 - reqProperty: originalPath
                   matches: ^/customer/assets(/.*)?$
         actions:
           - type: transform
             reqProperty: path
             op: replace
             match: ^/customer/assets(.*)$
             replacement: '/adobe/assets\1'
   ```

   This rule transforms an incoming URL like `/customer/assets/urn:aaid:aem:...` to `/adobe/assets/urn:aaid:aem:...`.

4. `cdn.yaml` should also contain an `originSelectors` rule such as:

   ```yaml
   originSelectors:
     rules:
       - name: route-assets-at-eds-to-delivery
         when:
           allOf:
             - reqProperty: domain
               equals: <eds-site-custom-domain>
             - reqProperty: path
               matches: ^/adobe/assets/.*
         action:
           type: selectOrigin
           originName: assets-dynamic-media-openapi-origin
     origins:
       - name: assets-dynamic-media-openapi-origin
         domain: assets-custom.adobeaemcloud.com
   ```

5. Commit `cdn.yaml` to git, then run the Edge Delivery configuration pipeline to deploy these rules.

## Troubleshooting

### CORS Issues

**Problem:**
The Content Advisor doesn't behave as configured (missing filters, unexpected AEM repositories, undesirable selection actions, etc. - essentially any/everything defined in [this configuration file](https://developer.adobe.com/uix/docs/extension-manager/extension-developed-by-adobe/configurable-asset-picker/#configuration-file) not be honored)

**Diagnosis:**
The most common issue behind the behaviour above is [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS/Errors) (Cross-Origin Resource Sharing) errors when fetching the configuration file.

**When to check for CORS errors:**
- The configuration is not being applied correctly
- You see network errors in the browser console when the extension tries to load

**How to identify CORS errors:**
1. Open your browser's Developer Tools (F12)
2. Check the Console tab for errors like:
   - `Access to fetch at '...' from origin '...' has been blocked by CORS policy`
   - `No 'Access-Control-Allow-Origin' header is present on the requested resource`

**Common Causes:**

Configuration files hosted on third-party domains (from the perspective of `experience.adobe.com` where Universal Editor runs) may trigger CORS errors.

**Sample Use Case - Resolving CORS for EDS-hosted Configuration:**

If your configuration file is being served from an Edge Delivery Services (EDS) site with `*.aem.page` domain (e.g., `https://main--xwalk-test-gems--githubusername.aem.page/tools/assets-selector/image.config.json`), you need to add the appropriate CORS headers to allow the Universal Editor to fetch the configuration.

Add the [required headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin) to your EDS site by following the instructions in the [AEM Custom HTTP Response Headers documentation](https://www.aem.live/docs/custom-headers).

Issue the following `curl` and note the presence of `Access-Control-Allow-Origin: https://experience.adobe.com` in the [response headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin). e.g., if the `configUrl` is https://main--xwalk-test-gems--githubusername.aem.page/tools/assets-selector/image.config.json, the execution of the command below on a terminal-window should look like:

```
# curl -sD- 'https://main--xwalk-test-gems--githubusername.aem.page/tools/assets-selector/image.config.json' | grep -i "access-control"
access-control-allow-origin: https://experience.adobe.com
```

## Limitations
- This custom content advisor can only be opened by clicking on selector in its properties panel. Unlike the default content advisor, we can't click the asset to open it.

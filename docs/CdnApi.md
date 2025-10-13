# CdnApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**list**](#list) | **GET** /v1/cdns | list|
|[**publish**](#publish) | **PUT** /v1/cdns/{cdnId}/publish | publish|
|[**unPublish**](#unpublish) | **PUT** /v1/cdns/{cdnId}/unpublish | unPublish|

# **list**
> Array<CDN> list()

list

### Example

```typescript
import {
    CdnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new CdnApi(configuration);

let gridId: string; //gridId (default to undefined)
let offset: number; //offset (optional) (default to 0)
let limit: number; //limit (optional) (default to 128)
let ids: Array<string>; //ids (optional) (default to undefined)
let published: boolean; //published (optional) (default to undefined)

const { status, data } = await apiInstance.list(
    gridId,
    offset,
    limit,
    ids,
    published
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|
| **offset** | [**number**] | offset | (optional) defaults to 0|
| **limit** | [**number**] | limit | (optional) defaults to 128|
| **ids** | **Array&lt;string&gt;** | ids | (optional) defaults to undefined|
| **published** | [**boolean**] | published | (optional) defaults to undefined|


### Return type

**Array<CDN>**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **publish**
> CDN publish()

publish

### Example

```typescript
import {
    CdnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new CdnApi(configuration);

let cdnId: string; //cdnId (default to undefined)

const { status, data } = await apiInstance.publish(
    cdnId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cdnId** | [**string**] | cdnId | defaults to undefined|


### Return type

**CDN**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unPublish**
> CDN unPublish()

unPublish

### Example

```typescript
import {
    CdnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new CdnApi(configuration);

let cdnId: string; //cdnId (default to undefined)

const { status, data } = await apiInstance.unPublish(
    cdnId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cdnId** | [**string**] | cdnId | defaults to undefined|


### Return type

**CDN**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


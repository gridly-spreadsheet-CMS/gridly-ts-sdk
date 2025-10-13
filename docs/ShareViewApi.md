# ShareViewApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/views/{viewId}/shares | delete|
|[**create**](#create) | **PUT** /v1/views/{viewId}/shares | create|
|[**get**](#get) | **GET** /v1/views/{viewId}/shares | get|

# **_delete**
> _delete()

delete

### Example

```typescript
import {
    ShareViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ShareViewApi(configuration);

let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance._delete(
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No Content |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create**
> ShareView create(createShareView)

create

### Example

```typescript
import {
    ShareViewApi,
    Configuration,
    CreateShareView
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ShareViewApi(configuration);

let viewId: string; //viewId (default to undefined)
let createShareView: CreateShareView; //

const { status, data } = await apiInstance.create(
    viewId,
    createShareView
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createShareView** | **CreateShareView**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**ShareView**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get**
> ShareView get()

get

### Example

```typescript
import {
    ShareViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ShareViewApi(configuration);

let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance.get(
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**ShareView**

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


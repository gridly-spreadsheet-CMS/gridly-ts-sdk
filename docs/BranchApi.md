# BranchApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/branches/{branchId} | delete|
|[**create**](#create) | **POST** /v1/branches | create|
|[**createDiffCheck**](#creatediffcheck) | **POST** /v1/branches/diffcheck | createDiffCheck|
|[**get**](#get) | **GET** /v1/branches/{branchId} | get|
|[**getDiffCheck**](#getdiffcheck) | **GET** /v1/branches/diffcheck/{taskId} | getDiffCheck|
|[**list**](#list) | **GET** /v1/branches | list|
|[**merge**](#merge) | **POST** /v1/branches/{branchId}/merge | merge|

# **_delete**
> _delete()

delete

### Example

```typescript
import {
    BranchApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new BranchApi(configuration);

let branchId: string; //branchId (default to undefined)

const { status, data } = await apiInstance._delete(
    branchId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **branchId** | [**string**] | branchId | defaults to undefined|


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
> Branch create(createBranch)

create

### Example

```typescript
import {
    BranchApi,
    Configuration,
    CreateBranch
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new BranchApi(configuration);

let createBranch: CreateBranch; //
let gridId: string; //gridId (optional) (default to undefined)
let branchId: string; //branchId (optional) (default to undefined)

const { status, data } = await apiInstance.create(
    createBranch,
    gridId,
    branchId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createBranch** | **CreateBranch**|  | |
| **gridId** | [**string**] | gridId | (optional) defaults to undefined|
| **branchId** | [**string**] | branchId | (optional) defaults to undefined|


### Return type

**Branch**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createDiffCheck**
> Task createDiffCheck()

createDiffCheck

### Example

```typescript
import {
    BranchApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new BranchApi(configuration);

let sourceViewId: string; //sourceViewId (default to undefined)
let destinationViewId: string; //destinationViewId (default to undefined)

const { status, data } = await apiInstance.createDiffCheck(
    sourceViewId,
    destinationViewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sourceViewId** | [**string**] | sourceViewId | defaults to undefined|
| **destinationViewId** | [**string**] | destinationViewId | defaults to undefined|


### Return type

**Task**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get**
> Branch get()

get

### Example

```typescript
import {
    BranchApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new BranchApi(configuration);

let branchId: string; //branchId (default to undefined)

const { status, data } = await apiInstance.get(
    branchId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **branchId** | [**string**] | branchId | defaults to undefined|


### Return type

**Branch**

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

# **getDiffCheck**
> Array<BranchDiffRecord> getDiffCheck()

getDiffCheck

### Example

```typescript
import {
    BranchApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new BranchApi(configuration);

let taskId: string; //taskId (default to undefined)
let mergeRecordOptions: Array<'add' | 'update' | 'delete' | 'override'>; //mergeRecordOptions (optional) (default to undefined)
let query: string; //query (optional) (default to '{}')
let page: string; //page (optional) (default to '{}')

const { status, data } = await apiInstance.getDiffCheck(
    taskId,
    mergeRecordOptions,
    query,
    page
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **taskId** | [**string**] | taskId | defaults to undefined|
| **mergeRecordOptions** | **Array<&#39;add&#39; &#124; &#39;update&#39; &#124; &#39;delete&#39; &#124; &#39;override&#39;>** | mergeRecordOptions | (optional) defaults to undefined|
| **query** | [**string**] | query | (optional) defaults to '{}'|
| **page** | [**string**] | page | (optional) defaults to '{}'|


### Return type

**Array<BranchDiffRecord>**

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

# **list**
> Array<Branch> list()

list

### Example

```typescript
import {
    BranchApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new BranchApi(configuration);

let gridId: string; //gridId (default to undefined)

const { status, data } = await apiInstance.list(
    gridId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|


### Return type

**Array<Branch>**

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

# **merge**
> Task merge(mergeBranchRequest)

merge

### Example

```typescript
import {
    BranchApi,
    Configuration,
    MergeBranchRequest
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new BranchApi(configuration);

let branchId: string; //branchId (default to undefined)
let destinationBranchId: string; //destinationBranchId (default to undefined)
let mergeBranchRequest: MergeBranchRequest; //
let mergeRecordOptions: Array<'add' | 'update' | 'delete' | 'override'>; //mergeRecordOptions (optional) (default to undefined)

const { status, data } = await apiInstance.merge(
    branchId,
    destinationBranchId,
    mergeBranchRequest,
    mergeRecordOptions
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mergeBranchRequest** | **MergeBranchRequest**|  | |
| **branchId** | [**string**] | branchId | defaults to undefined|
| **destinationBranchId** | [**string**] | destinationBranchId | defaults to undefined|
| **mergeRecordOptions** | **Array<&#39;add&#39; &#124; &#39;update&#39; &#124; &#39;delete&#39; &#124; &#39;override&#39;>** | mergeRecordOptions | (optional) defaults to undefined|


### Return type

**Task**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


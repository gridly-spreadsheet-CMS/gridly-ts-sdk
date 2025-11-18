# ViewApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/views/{viewId} | delete|
|[**_export**](#_export) | **GET** /v1/views/{viewId}/export | export|
|[**create**](#create) | **POST** /v1/views | create|
|[**get**](#get) | **GET** /v1/views/{viewId} | get|
|[**getStatistic**](#getstatistic) | **GET** /v1/views/{viewId}/statistic | getStatistic|
|[**importView**](#importview) | **POST** /v1/views/{viewId}/import | importView|
|[**list**](#list) | **GET** /v1/views | list|
|[**merge**](#merge) | **POST** /v1/views/{viewId}/merge | merge|

# **_delete**
> _delete()

delete

### Example

```typescript
import {
    ViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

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

# **_export**
> File _export()

export

### Example

```typescript
import {
    ViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

let viewId: string; //viewId (default to undefined)
let columnIds: Array<string>; //columnIds (optional) (default to undefined)
let fileHeader: ExportFileHeader; //fileHeader (optional) (default to undefined)
let query: string; //query (optional) (default to '{}')
let sort: string; //sort (optional) (default to '{}')
let type: FileType; //type (optional) (default to undefined)

const { status, data } = await apiInstance._export(
    viewId,
    columnIds,
    fileHeader,
    query,
    sort,
    type
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **columnIds** | **Array&lt;string&gt;** | columnIds | (optional) defaults to undefined|
| **fileHeader** | **ExportFileHeader** | fileHeader | (optional) defaults to undefined|
| **query** | [**string**] | query | (optional) defaults to '{}'|
| **sort** | [**string**] | sort | (optional) defaults to '{}'|
| **type** | **FileType** | type | (optional) defaults to undefined|


### Return type

**File**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create**
> View create(createView)

create

### Example

```typescript
import {
    ViewApi,
    Configuration,
    CreateView
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

let createView: CreateView; //

const { status, data } = await apiInstance.create(
    createView
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createView** | **CreateView**|  | |


### Return type

**View**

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

# **get**
> View get()

get

### Example

```typescript
import {
    ViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

let viewId: string; //viewId (default to undefined)
let columnIds: Array<string>; //columnIds (optional) (default to undefined)
let include: Array<'records'>; //include (optional) (default to undefined)
let page: string; //page (optional) (default to '{}')
let query: string; //query (optional) (default to '{}')
let sort: string; //sort (optional) (default to '{}')

const { status, data } = await apiInstance.get(
    viewId,
    columnIds,
    include,
    page,
    query,
    sort
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **columnIds** | **Array&lt;string&gt;** | columnIds | (optional) defaults to undefined|
| **include** | **Array<&#39;records&#39;>** | include | (optional) defaults to undefined|
| **page** | [**string**] | page | (optional) defaults to '{}'|
| **query** | [**string**] | query | (optional) defaults to '{}'|
| **sort** | [**string**] | sort | (optional) defaults to '{}'|


### Return type

**View**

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

# **getStatistic**
> ViewStatistic getStatistic()

getStatistic

### Example

```typescript
import {
    ViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

let viewId: string; //viewId (default to undefined)
let columnIds: Array<string>; //columnIds (optional) (default to undefined)

const { status, data } = await apiInstance.getStatistic(
    viewId,
    columnIds
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **columnIds** | **Array&lt;string&gt;** | columnIds | (optional) defaults to undefined|


### Return type

**ViewStatistic**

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

# **importView**
> importView()

importView

### Example

```typescript
import {
    ViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

let viewId: string; //viewId (default to undefined)
let file: File; //The following file types are supported: csv, tsv, xls, xlsx and json (default to undefined)
let importRequest: string; //importRequest (optional) (default to '{}')
let type: FileType; //type (optional) (default to undefined)

const { status, data } = await apiInstance.importView(
    viewId,
    file,
    importRequest,
    type
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **file** | [**File**] | The following file types are supported: csv, tsv, xls, xlsx and json | defaults to undefined|
| **importRequest** | [**string**] | importRequest | (optional) defaults to '{}'|
| **type** | **FileType** | type | (optional) defaults to undefined|


### Return type

void (empty response body)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list**
> Array<View> list()

list

### Example

```typescript
import {
    ViewApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

let branchId: string; //branchId (optional) (default to undefined)
let gridId: string; //gridId (optional) (default to undefined)
let type: 'defaultView' | 'accessView' | 'userView' | 'workflowView' | 'widgetView'; //type (optional) (default to undefined)

const { status, data } = await apiInstance.list(
    branchId,
    gridId,
    type
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **branchId** | [**string**] | branchId | (optional) defaults to undefined|
| **gridId** | [**string**] | gridId | (optional) defaults to undefined|
| **type** | [**&#39;defaultView&#39; | &#39;accessView&#39; | &#39;userView&#39; | &#39;workflowView&#39; | &#39;widgetView&#39;**]**Array<&#39;defaultView&#39; &#124; &#39;accessView&#39; &#124; &#39;userView&#39; &#124; &#39;workflowView&#39; &#124; &#39;widgetView&#39;>** | type | (optional) defaults to undefined|


### Return type

**Array<View>**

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
    ViewApi,
    Configuration,
    MergeBranchRequest
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewApi(configuration);

let destinationViewId: string; //destinationViewId (default to undefined)
let viewId: string; //viewId (default to undefined)
let mergeBranchRequest: MergeBranchRequest; //
let mergeRecordOptions: Array<'add' | 'update' | 'delete' | 'override'>; //mergeRecordOptions (optional) (default to undefined)

const { status, data } = await apiInstance.merge(
    destinationViewId,
    viewId,
    mergeBranchRequest,
    mergeRecordOptions
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mergeBranchRequest** | **MergeBranchRequest**|  | |
| **destinationViewId** | [**string**] | destinationViewId | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|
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


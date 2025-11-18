# PathApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/views/{viewId}/paths | delete|
|[**create**](#create) | **POST** /v1/views/{viewId}/paths | create|
|[**list**](#list) | **GET** /v1/views/{viewId}/paths/tree | list|
|[**move**](#move) | **POST** /v1/views/{viewId}/paths/move | move|
|[**update**](#update) | **PUT** /v1/views/{viewId}/paths/{path} | update|
|[**updatePathNode**](#updatepathnode) | **PUT** /v1/views/{viewId}/paths | updatePathNode|

# **_delete**
> _delete(deletePath)

delete

### Example

```typescript
import {
    PathApi,
    Configuration,
    DeletePath
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new PathApi(configuration);

let viewId: string; //viewId (default to undefined)
let deletePath: DeletePath; //

const { status, data } = await apiInstance._delete(
    viewId,
    deletePath
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **deletePath** | **DeletePath**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No Content |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create**
> PathList create(createPath)

create

### Example

```typescript
import {
    PathApi,
    Configuration,
    CreatePath
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new PathApi(configuration);

let viewId: string; //viewId (default to undefined)
let createPath: CreatePath; //

const { status, data } = await apiInstance.create(
    viewId,
    createPath
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createPath** | **CreatePath**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**PathList**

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

# **list**
> Array<PathNode> list()

list

### Example

```typescript
import {
    PathApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new PathApi(configuration);

let viewId: string; //viewId (default to undefined)
let rootPath: string; //rootPath (optional) (default to undefined)

const { status, data } = await apiInstance.list(
    viewId,
    rootPath
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **rootPath** | [**string**] | rootPath | (optional) defaults to undefined|


### Return type

**Array<PathNode>**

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

# **move**
> PathList move(movePath)

move

### Example

```typescript
import {
    PathApi,
    Configuration,
    MovePath
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new PathApi(configuration);

let viewId: string; //viewId (default to undefined)
let movePath: MovePath; //

const { status, data } = await apiInstance.move(
    viewId,
    movePath
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **movePath** | **MovePath**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**PathList**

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

# **update**
> PathSingle update(updatePath)

update

### Example

```typescript
import {
    PathApi,
    Configuration,
    UpdatePath
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new PathApi(configuration);

let viewId: string; //viewId (default to undefined)
let path: string; //path (default to undefined)
let updatePath: UpdatePath; //

const { status, data } = await apiInstance.update(
    viewId,
    path,
    updatePath
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updatePath** | **UpdatePath**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|
| **path** | [**string**] | path | defaults to undefined|


### Return type

**PathSingle**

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

# **updatePathNode**
> PathSingle updatePathNode(updatePath)

updatePathNode

### Example

```typescript
import {
    PathApi,
    Configuration,
    UpdatePath
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new PathApi(configuration);

let viewId: string; //viewId (default to undefined)
let updatePath: UpdatePath; //

const { status, data } = await apiInstance.updatePathNode(
    viewId,
    updatePath
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updatePath** | **UpdatePath**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**PathSingle**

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


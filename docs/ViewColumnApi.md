# ViewColumnApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/views/{viewId}/columns/{columnId} | delete|
|[**add**](#add) | **POST** /v1/views/{viewId}/columns/{columnId}/add | add|
|[**bulkCreate**](#bulkcreate) | **POST** /v1/views/{viewId}/columns/bulk | bulkCreate|
|[**create**](#create) | **POST** /v1/views/{viewId}/columns | create|
|[**get**](#get) | **GET** /v1/views/{viewId}/columns/{columnId} | get|
|[**remove**](#remove) | **POST** /v1/views/{viewId}/columns/{columnId}/remove | remove|
|[**update**](#update) | **PATCH** /v1/views/{viewId}/columns/{columnId} | update|

# **_delete**
> _delete()

delete

### Example

```typescript
import {
    ViewColumnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewColumnApi(configuration);

let columnId: string; //columnId (default to undefined)
let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance._delete(
    columnId,
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **columnId** | [**string**] | columnId | defaults to undefined|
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

# **add**
> ViewColumn add()

add

### Example

```typescript
import {
    ViewColumnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewColumnApi(configuration);

let columnId: string; //columnId (default to undefined)
let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance.add(
    columnId,
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **columnId** | [**string**] | columnId | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**ViewColumn**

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

# **bulkCreate**
> Array<ViewColumn> bulkCreate(createColumn)

bulkCreate

### Example

```typescript
import {
    ViewColumnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewColumnApi(configuration);

let viewId: string; //viewId (default to undefined)
let createColumn: Array<CreateColumn>; //

const { status, data } = await apiInstance.bulkCreate(
    viewId,
    createColumn
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createColumn** | **Array<CreateColumn>**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**Array<ViewColumn>**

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

# **create**
> ViewColumn create(createColumn)

Create a Column

### Example

```typescript
import {
    ViewColumnApi,
    Configuration,
    CreateColumn
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewColumnApi(configuration);

let viewId: string; //viewId (default to undefined)
let createColumn: CreateColumn; //

const { status, data } = await apiInstance.create(
    viewId,
    createColumn
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createColumn** | **CreateColumn**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**ViewColumn**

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
> ViewColumn get()

get

### Example

```typescript
import {
    ViewColumnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewColumnApi(configuration);

let columnId: string; //columnId (default to undefined)
let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance.get(
    columnId,
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **columnId** | [**string**] | columnId | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**ViewColumn**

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

# **remove**
> remove()

remove

### Example

```typescript
import {
    ViewColumnApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewColumnApi(configuration);

let columnId: string; //columnId (default to undefined)
let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance.remove(
    columnId,
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **columnId** | [**string**] | columnId | defaults to undefined|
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
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update**
> ViewColumn update(updateColumn)

update

### Example

```typescript
import {
    ViewColumnApi,
    Configuration,
    UpdateColumn
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewColumnApi(configuration);

let columnId: string; //columnId (default to undefined)
let viewId: string; //viewId (default to undefined)
let updateColumn: UpdateColumn; //

const { status, data } = await apiInstance.update(
    columnId,
    viewId,
    updateColumn
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateColumn** | **UpdateColumn**|  | |
| **columnId** | [**string**] | columnId | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**ViewColumn**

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


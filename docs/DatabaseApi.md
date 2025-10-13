# DatabaseApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/databases/{dbId} | delete|
|[**create**](#create) | **POST** /v1/databases | create|
|[**duplicate**](#duplicate) | **POST** /v1/databases/{dbId}/duplicate | duplicate|
|[**get**](#get) | **GET** /v1/databases/{dbId} | get|
|[**list**](#list) | **GET** /v1/databases | list|
|[**update**](#update) | **PUT** /v1/databases/{dbId} | update|

# **_delete**
> _delete()


### Example

```typescript
import {
    DatabaseApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new DatabaseApi(configuration);

let dbId: string; //dbId (default to undefined)

const { status, data } = await apiInstance._delete(
    dbId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dbId** | [**string**] | dbId | defaults to undefined|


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
> Database create(body)


### Example

```typescript
import {
    DatabaseApi,
    Configuration,
    CreateDatabase
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new DatabaseApi(configuration);

let projectId: number; //projectId (default to undefined)
let body: CreateDatabase; //body

const { status, data } = await apiInstance.create(
    projectId,
    body
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **body** | **CreateDatabase**| body | |
| **projectId** | [**number**] | projectId | defaults to undefined|


### Return type

**Database**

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

# **duplicate**
> Database duplicate(body)


### Example

```typescript
import {
    DatabaseApi,
    Configuration,
    CreateDatabase
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new DatabaseApi(configuration);

let dbId: string; //dbId (default to undefined)
let projectId: number; //projectId (default to undefined)
let body: CreateDatabase; //body

const { status, data } = await apiInstance.duplicate(
    dbId,
    projectId,
    body
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **body** | **CreateDatabase**| body | |
| **dbId** | [**string**] | dbId | defaults to undefined|
| **projectId** | [**number**] | projectId | defaults to undefined|


### Return type

**Database**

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
> Database get()


### Example

```typescript
import {
    DatabaseApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new DatabaseApi(configuration);

let dbId: string; //dbId (default to undefined)

const { status, data } = await apiInstance.get(
    dbId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dbId** | [**string**] | dbId | defaults to undefined|


### Return type

**Database**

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
> Array<Database> list()


### Example

```typescript
import {
    DatabaseApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new DatabaseApi(configuration);

let expand: Array<'grid' | 'view'>; //expand (optional) (default to undefined)
let page: string; //page (optional) (default to '')
let projectId: number; //projectId (optional) (default to undefined)
let search: string; //search (optional) (default to undefined)
let sort: string; //sort (optional) (default to '')

const { status, data } = await apiInstance.list(
    expand,
    page,
    projectId,
    search,
    sort
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **expand** | **Array<&#39;grid&#39; &#124; &#39;view&#39;>** | expand | (optional) defaults to undefined|
| **page** | [**string**] | page | (optional) defaults to ''|
| **projectId** | [**number**] | projectId | (optional) defaults to undefined|
| **search** | [**string**] | search | (optional) defaults to undefined|
| **sort** | [**string**] | sort | (optional) defaults to ''|


### Return type

**Array<Database>**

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

# **update**
> Database update(body)


### Example

```typescript
import {
    DatabaseApi,
    Configuration,
    UpdateDatabase
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new DatabaseApi(configuration);

let dbId: string; //dbId (default to undefined)
let body: UpdateDatabase; //body

const { status, data } = await apiInstance.update(
    dbId,
    body
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **body** | **UpdateDatabase**| body | |
| **dbId** | [**string**] | dbId | defaults to undefined|


### Return type

**Database**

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


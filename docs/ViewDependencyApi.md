# ViewDependencyApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/views/{viewId}/dependencies | delete|
|[**create**](#create) | **POST** /v1/views/{viewId}/dependencies | create|
|[**deleteById**](#deletebyid) | **DELETE** /v1/views/{viewId}/dependencies/{dependencyId} | deleteById|
|[**get**](#get) | **GET** /v1/views/{viewId}/dependencies/{dependencyId} | get|
|[**list**](#list) | **GET** /v1/views/{viewId}/dependencies | list|
|[**update**](#update) | **PUT** /v1/views/{viewId}/dependencies/{dependencyId} | update|

# **_delete**
> _delete(deleteDependency)

delete

### Example

```typescript
import {
    ViewDependencyApi,
    Configuration,
    DeleteDependency
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewDependencyApi(configuration);

let viewId: string; //viewId (default to undefined)
let deleteDependency: DeleteDependency; //

const { status, data } = await apiInstance._delete(
    viewId,
    deleteDependency
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **deleteDependency** | **DeleteDependency**|  | |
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
> Dependency create(createDependency)

create

### Example

```typescript
import {
    ViewDependencyApi,
    Configuration,
    CreateDependency
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewDependencyApi(configuration);

let viewId: string; //viewId (default to undefined)
let createDependency: CreateDependency; //

const { status, data } = await apiInstance.create(
    viewId,
    createDependency
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createDependency** | **CreateDependency**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**Dependency**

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

# **deleteById**
> deleteById()

deleteById

### Example

```typescript
import {
    ViewDependencyApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewDependencyApi(configuration);

let viewId: string; //viewId (default to undefined)
let dependencyId: string; //dependencyId (default to undefined)

const { status, data } = await apiInstance.deleteById(
    viewId,
    dependencyId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **dependencyId** | [**string**] | dependencyId | defaults to undefined|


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

# **get**
> Dependency get()

get

### Example

```typescript
import {
    ViewDependencyApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewDependencyApi(configuration);

let dependencyId: string; //dependencyId (default to undefined)
let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance.get(
    dependencyId,
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dependencyId** | [**string**] | dependencyId | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**Dependency**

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
> Array<Dependency> list()

list

### Example

```typescript
import {
    ViewDependencyApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewDependencyApi(configuration);

let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance.list(
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**Array<Dependency>**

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
> Dependency update(updateDependency)

update

### Example

```typescript
import {
    ViewDependencyApi,
    Configuration,
    UpdateDependency
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewDependencyApi(configuration);

let dependencyId: string; //dependencyId (default to undefined)
let viewId: string; //viewId (default to undefined)
let updateDependency: UpdateDependency; //

const { status, data } = await apiInstance.update(
    dependencyId,
    viewId,
    updateDependency
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateDependency** | **UpdateDependency**|  | |
| **dependencyId** | [**string**] | dependencyId | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**Dependency**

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


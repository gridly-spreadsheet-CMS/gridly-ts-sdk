# ProjectApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/projects/{projectId} | delete|
|[**create**](#create) | **POST** /v1/projects | create|
|[**findOne**](#findone) | **GET** /v1/projects/{projectId} | findOne|
|[**list**](#list) | **GET** /v1/projects | list|
|[**update**](#update) | **PUT** /v1/projects/{projectId} | update|

# **_delete**
> _delete()


### Example

```typescript
import {
    ProjectApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ProjectApi(configuration);

let projectId: number; //projectId (default to undefined)

const { status, data } = await apiInstance._delete(
    projectId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**number**] | projectId | defaults to undefined|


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

# **create**
> Project create(createProject)


### Example

```typescript
import {
    ProjectApi,
    Configuration,
    CreateProject
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ProjectApi(configuration);

let createProject: CreateProject; //

const { status, data } = await apiInstance.create(
    createProject
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createProject** | **CreateProject**|  | |


### Return type

**Project**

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

# **findOne**
> ProjectDetail findOne()


### Example

```typescript
import {
    ProjectApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ProjectApi(configuration);

let projectId: number; //projectId (default to undefined)

const { status, data } = await apiInstance.findOne(
    projectId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**number**] | projectId | defaults to undefined|


### Return type

**ProjectDetail**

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
> Array<Project> list()


### Example

```typescript
import {
    ProjectApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ProjectApi(configuration);

const { status, data } = await apiInstance.list();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<Project>**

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
> Project update(updateProject)


### Example

```typescript
import {
    ProjectApi,
    Configuration,
    UpdateProject
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ProjectApi(configuration);

let projectId: number; //projectId (default to undefined)
let updateProject: UpdateProject; //

const { status, data } = await apiInstance.update(
    projectId,
    updateProject
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateProject** | **UpdateProject**|  | |
| **projectId** | [**number**] | projectId | defaults to undefined|


### Return type

**Project**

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


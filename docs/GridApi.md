# GridApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/grids/{gridId} | delete|
|[**create**](#create) | **POST** /v1/grids | create|
|[**createCategory**](#createcategory) | **POST** /v1/grids/{gridId}/settings/categories | createCategory|
|[**deleteCategory**](#deletecategory) | **DELETE** /v1/grids/{gridId}/settings/categories/{categoryId} | deleteCategory|
|[**deleteFile**](#deletefile) | **DELETE** /v1/grids/{gridId}/settings/categories/{categoryId}/files/{fileId} | deleteFile|
|[**get**](#get) | **GET** /v1/grids/{gridId} | get|
|[**getSetting**](#getsetting) | **GET** /v1/grids/{gridId}/settings | getSetting|
|[**list**](#list) | **GET** /v1/grids | list|
|[**listFiles**](#listfiles) | **GET** /v1/grids/{gridId}/settings/files | listFiles|
|[**listTemplateGrids**](#listtemplategrids) | **GET** /v1/template-grids | listTemplateGrids|
|[**update**](#update) | **PATCH** /v1/grids/{gridId} | update|
|[**updateCategory**](#updatecategory) | **PUT** /v1/grids/{gridId}/settings/categories/{categoryId} | updateCategory|
|[**updateSetting**](#updatesetting) | **PATCH** /v1/grids/{gridId}/settings | updateSetting|
|[**uploadSettingFile**](#uploadsettingfile) | **POST** /v1/grids/{gridId}/settings/categories/{categoryId}/files | uploadSettingFile|

# **_delete**
> _delete()

Delete a Grid

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)

const { status, data } = await apiInstance._delete(
    gridId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|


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
> Grid create(createGrid)

Create a Grid

### Example

```typescript
import {
    GridApi,
    Configuration,
    CreateGrid
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let dbId: string; //dbId (default to undefined)
let createGrid: CreateGrid; //

const { status, data } = await apiInstance.create(
    dbId,
    createGrid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createGrid** | **CreateGrid**|  | |
| **dbId** | [**string**] | dbId | defaults to undefined|


### Return type

**Grid**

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

# **createCategory**
> FileCategory createCategory(createFileCategory)

createCategory

### Example

```typescript
import {
    GridApi,
    Configuration,
    CreateFileCategory
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let createFileCategory: CreateFileCategory; //

const { status, data } = await apiInstance.createCategory(
    gridId,
    createFileCategory
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createFileCategory** | **CreateFileCategory**|  | |
| **gridId** | [**string**] | gridId | defaults to undefined|


### Return type

**FileCategory**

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

# **deleteCategory**
> deleteCategory()

deleteCategory

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let categoryId: string; //categoryId (default to undefined)

const { status, data } = await apiInstance.deleteCategory(
    gridId,
    categoryId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|
| **categoryId** | [**string**] | categoryId | defaults to undefined|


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

# **deleteFile**
> deleteFile()

deleteFile

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let categoryId: string; //categoryId (default to undefined)
let fileId: string; //fileId (default to undefined)

const { status, data } = await apiInstance.deleteFile(
    gridId,
    categoryId,
    fileId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|
| **categoryId** | [**string**] | categoryId | defaults to undefined|
| **fileId** | [**string**] | fileId | defaults to undefined|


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
> Grid get()

Get a Grid

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)

const { status, data } = await apiInstance.get(
    gridId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|


### Return type

**Grid**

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

# **getSetting**
> GridSetting getSetting()

getSetting

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)

const { status, data } = await apiInstance.getSetting(
    gridId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|


### Return type

**GridSetting**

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
> Array<Grid> list()

Get a Grid

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let dbId: string; //dbId (default to undefined)
let query: string; //query (optional) (default to '{}')

const { status, data } = await apiInstance.list(
    dbId,
    query
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dbId** | [**string**] | dbId | defaults to undefined|
| **query** | [**string**] | query | (optional) defaults to '{}'|


### Return type

**Array<Grid>**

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

# **listFiles**
> Array<SettingFile> listFiles()

listFiles

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let categoryId: Array<string>; //categoryId (optional) (default to undefined)

const { status, data } = await apiInstance.listFiles(
    gridId,
    categoryId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gridId** | [**string**] | gridId | defaults to undefined|
| **categoryId** | **Array&lt;string&gt;** | categoryId | (optional) defaults to undefined|


### Return type

**Array<SettingFile>**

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

# **listTemplateGrids**
> Array<Grid> listTemplateGrids()

listTemplateGrids

### Example

```typescript
import {
    GridApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

const { status, data } = await apiInstance.listTemplateGrids();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<Grid>**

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
> Grid update(updateGrid)

Update a Grid

### Example

```typescript
import {
    GridApi,
    Configuration,
    UpdateGrid
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let updateGrid: UpdateGrid; //

const { status, data } = await apiInstance.update(
    gridId,
    updateGrid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateGrid** | **UpdateGrid**|  | |
| **gridId** | [**string**] | gridId | defaults to undefined|


### Return type

**Grid**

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

# **updateCategory**
> FileCategory updateCategory(updateCategory)

updateCategory

### Example

```typescript
import {
    GridApi,
    Configuration,
    UpdateCategory
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let categoryId: string; //categoryId (default to undefined)
let updateCategory: UpdateCategory; //

const { status, data } = await apiInstance.updateCategory(
    gridId,
    categoryId,
    updateCategory
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateCategory** | **UpdateCategory**|  | |
| **gridId** | [**string**] | gridId | defaults to undefined|
| **categoryId** | [**string**] | categoryId | defaults to undefined|


### Return type

**FileCategory**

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

# **updateSetting**
> GridSetting updateSetting(updateGridSetting)

updateSetting

### Example

```typescript
import {
    GridApi,
    Configuration,
    UpdateGridSetting
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let updateGridSetting: UpdateGridSetting; //

const { status, data } = await apiInstance.updateSetting(
    gridId,
    updateGridSetting
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateGridSetting** | **UpdateGridSetting**|  | |
| **gridId** | [**string**] | gridId | defaults to undefined|


### Return type

**GridSetting**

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

# **uploadSettingFile**
> UploadedFile uploadSettingFile(uploadSettingFileRequest)

uploadSettingFile

### Example

```typescript
import {
    GridApi,
    Configuration,
    UploadSettingFileRequest
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GridApi(configuration);

let gridId: string; //gridId (default to undefined)
let categoryId: string; //categoryId (default to undefined)
let uploadSettingFileRequest: UploadSettingFileRequest; //

const { status, data } = await apiInstance.uploadSettingFile(
    gridId,
    categoryId,
    uploadSettingFileRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uploadSettingFileRequest** | **UploadSettingFileRequest**|  | |
| **gridId** | [**string**] | gridId | defaults to undefined|
| **categoryId** | [**string**] | categoryId | defaults to undefined|


### Return type

**UploadedFile**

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


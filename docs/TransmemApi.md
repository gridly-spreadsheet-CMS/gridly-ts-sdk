# TransmemApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/transmems/{tmId} | Delete a translation memory by id|
|[**_export**](#_export) | **GET** /v1/transmems/{tmId}/export | Export translation memory tmx file|
|[**cleanup**](#cleanup) | **PUT** /v1/transmems/{tmId}/cleanup | Erases all the translation data of the provided tmId|
|[**create**](#create) | **POST** /v1/transmems | Create a new translation memory|
|[**createWithFile**](#createwithfile) | **POST** /v1/transmems/upload | Create a new translation memory by uploading tmx file|
|[**get**](#get) | **GET** /v1/transmems/{tmId} | Get translation memory info by id|
|[**importTmx**](#importtmx) | **POST** /v1/transmems/{tmId}/import | Import a translation memory from tmx file|
|[**listTM**](#listtm) | **GET** /v1/transmems | List all available translation memories or create default one if there is no translation memory|
|[**update**](#update) | **PUT** /v1/transmems/{tmId} | Update a translation memory|

# **_delete**
> TransMem _delete()


### Example

```typescript
import {
    TransmemApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let tmId: string; // (default to undefined)

const { status, data } = await apiInstance._delete(
    tmId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tmId** | [**string**] |  | defaults to undefined|


### Return type

**TransMem**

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

# **_export**
> File _export()


### Example

```typescript
import {
    TransmemApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let tmId: string; // (default to undefined)
let format: ExportTransMemFormat; // (optional) (default to undefined)
let sourceLang: string; // (optional) (default to undefined)
let targetLangs: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance._export(
    tmId,
    format,
    sourceLang,
    targetLangs
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tmId** | [**string**] |  | defaults to undefined|
| **format** | **ExportTransMemFormat** |  | (optional) defaults to undefined|
| **sourceLang** | [**string**] |  | (optional) defaults to undefined|
| **targetLangs** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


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
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cleanup**
> cleanup()


### Example

```typescript
import {
    TransmemApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let tmId: string; // (default to undefined)

const { status, data } = await apiInstance.cleanup(
    tmId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tmId** | [**string**] |  | defaults to undefined|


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
> TransMem create(createTransMem)


### Example

```typescript
import {
    TransmemApi,
    Configuration,
    CreateTransMem
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let createTransMem: CreateTransMem; //

const { status, data } = await apiInstance.create(
    createTransMem
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createTransMem** | **CreateTransMem**|  | |


### Return type

**TransMem**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Create a new translation memory successful ! |  -  |
|**400** | Bad Request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createWithFile**
> TransMem createWithFile()


### Example

```typescript
import {
    TransmemApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let file: File; // (default to undefined)

const { status, data } = await apiInstance.createWithFile(
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **file** | [**File**] |  | defaults to undefined|


### Return type

**TransMem**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Create a new translation memory based on provided tmx file successfully ! |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get**
> TransMem get()


### Example

```typescript
import {
    TransmemApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let tmId: string; // (default to undefined)

const { status, data } = await apiInstance.get(
    tmId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tmId** | [**string**] |  | defaults to undefined|


### Return type

**TransMem**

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

# **importTmx**
> importTmx()


### Example

```typescript
import {
    TransmemApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let tmId: string; // (default to undefined)
let file: File; // (default to undefined)

const { status, data } = await apiInstance.importTmx(
    tmId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tmId** | [**string**] |  | defaults to undefined|
| **file** | [**File**] |  | defaults to undefined|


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
|**200** | Import tmx file successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listTM**
> Array<TransMem> listTM()


### Example

```typescript
import {
    TransmemApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let projectId: number; // (optional) (default to undefined)

const { status, data } = await apiInstance.listTM(
    projectId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**number**] |  | (optional) defaults to undefined|


### Return type

**Array<TransMem>**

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
> TransMem update(updateTransMem)


### Example

```typescript
import {
    TransmemApi,
    Configuration,
    UpdateTransMem
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TransmemApi(configuration);

let tmId: string; // (default to undefined)
let updateTransMem: UpdateTransMem; //

const { status, data } = await apiInstance.update(
    tmId,
    updateTransMem
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateTransMem** | **UpdateTransMem**|  | |
| **tmId** | [**string**] |  | defaults to undefined|


### Return type

**TransMem**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**400** | Bad Request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


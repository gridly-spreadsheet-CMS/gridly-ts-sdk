# GlossaryApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/glossaries/{id} | Delete a glossary|
|[**create**](#create) | **POST** /v1/glossaries | Create a new glossary|
|[**exportFile**](#exportfile) | **GET** /v1/glossaries/{id}/export | Export a glossary|
|[**get**](#get) | **GET** /v1/glossaries/{id} | Get glossary info|
|[**getAll**](#getall) | **GET** /v1/glossaries | List all glossaries|
|[**importFile**](#importfile) | **POST** /v1/glossaries/{id}/import | Import a glossary from file|
|[**update**](#update) | **PUT** /v1/glossaries/{id} | Update glossary info|

# **_delete**
> _delete()


### Example

```typescript
import {
    GlossaryApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GlossaryApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance._delete(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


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
> Glossary create(createGlossary)


### Example

```typescript
import {
    GlossaryApi,
    Configuration,
    CreateGlossary
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GlossaryApi(configuration);

let createGlossary: CreateGlossary; //

const { status, data } = await apiInstance.create(
    createGlossary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createGlossary** | **CreateGlossary**|  | |


### Return type

**Glossary**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** |  |  -  |
|**400** | Bad Request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **exportFile**
> File exportFile()


### Example

```typescript
import {
    GlossaryApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GlossaryApi(configuration);

let id: string; // (default to undefined)
let fields: Array<string>; // (optional) (default to undefined)
let format: ExportGlossaryFormat; // (optional) (default to undefined)
let langs: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.exportFile(
    id,
    fields,
    format,
    langs
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **fields** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **format** | **ExportGlossaryFormat** |  | (optional) defaults to undefined|
| **langs** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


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
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get**
> Glossary get()


### Example

```typescript
import {
    GlossaryApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GlossaryApi(configuration);

let id: string; // (default to undefined)

const { status, data } = await apiInstance.get(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|


### Return type

**Glossary**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAll**
> Array<Glossary> getAll()


### Example

```typescript
import {
    GlossaryApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GlossaryApi(configuration);

const { status, data } = await apiInstance.getAll();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<Glossary>**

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

# **importFile**
> importFile()


### Example

```typescript
import {
    GlossaryApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GlossaryApi(configuration);

let id: string; // (default to undefined)
let importOption: ImportGlossaryOption; // (optional) (default to undefined)
let file: File; // (optional) (default to undefined)

const { status, data } = await apiInstance.importFile(
    id,
    importOption,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] |  | defaults to undefined|
| **importOption** | **ImportGlossaryOption** |  | (optional) defaults to undefined|
| **file** | [**File**] |  | (optional) defaults to undefined|


### Return type

void (empty response body)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update**
> Glossary update(updateGlossary)


### Example

```typescript
import {
    GlossaryApi,
    Configuration,
    UpdateGlossary
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new GlossaryApi(configuration);

let id: string; // (default to undefined)
let updateGlossary: UpdateGlossary; //

const { status, data } = await apiInstance.update(
    id,
    updateGlossary
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateGlossary** | **UpdateGlossary**|  | |
| **id** | [**string**] |  | defaults to undefined|


### Return type

**Glossary**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**400** | Bad Request |  -  |
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


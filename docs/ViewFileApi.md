# ViewFileApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/views/{viewId}/files | delete|
|[**download**](#download) | **GET** /v1/views/{viewId}/files/{fileId} | download|
|[**upload**](#upload) | **POST** /v1/views/{viewId}/files | upload|
|[**uploadZip**](#uploadzip) | **POST** /v1/views/{viewId}/files/zip | uploadZip|

# **_delete**
> _delete(deleteFile)

delete

### Example

```typescript
import {
    ViewFileApi,
    Configuration,
    DeleteFile
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewFileApi(configuration);

let columnId: string; //columnId (default to undefined)
let recordId: string; //recordId (default to undefined)
let viewId: string; //viewId (default to undefined)
let deleteFile: DeleteFile; //

const { status, data } = await apiInstance._delete(
    columnId,
    recordId,
    viewId,
    deleteFile
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **deleteFile** | **DeleteFile**|  | |
| **columnId** | [**string**] | columnId | defaults to undefined|
| **recordId** | [**string**] | recordId | defaults to undefined|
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

# **download**
> File download()

download

### Example

```typescript
import {
    ViewFileApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewFileApi(configuration);

let fileId: string; //fileId (default to undefined)
let viewId: string; //viewId (default to undefined)

const { status, data } = await apiInstance.download(
    fileId,
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **fileId** | [**string**] | fileId | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|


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

# **upload**
> UploadedFile upload()

upload

### Example

```typescript
import {
    ViewFileApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewFileApi(configuration);

let viewId: string; //viewId (default to undefined)
let columnId: string; //columnId (default to undefined)
let recordId: string; //recordId (default to undefined)
let file: File; // (default to undefined)

const { status, data } = await apiInstance.upload(
    viewId,
    columnId,
    recordId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **columnId** | [**string**] | columnId | defaults to undefined|
| **recordId** | [**string**] | recordId | defaults to undefined|
| **file** | [**File**] |  | defaults to undefined|


### Return type

**UploadedFile**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **uploadZip**
> Array<Record> uploadZip()

uploadZip

### Example

```typescript
import {
    ViewFileApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new ViewFileApi(configuration);

let viewId: string; //viewId (default to undefined)
let columnId: string; // (default to undefined)
let fileMappings: string; // (default to undefined)
let file: File; // (default to undefined)

const { status, data } = await apiInstance.uploadZip(
    viewId,
    columnId,
    fileMappings,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **columnId** | [**string**] |  | defaults to undefined|
| **fileMappings** | [**string**] |  | defaults to undefined|
| **file** | [**File**] |  | defaults to undefined|


### Return type

**Array<Record>**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**0** | default response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


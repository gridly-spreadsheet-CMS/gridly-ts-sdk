# RecordApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**_delete**](#_delete) | **DELETE** /v1/views/{viewId}/records | delete|
|[**create**](#create) | **POST** /v1/views/{viewId}/records | create|
|[**downloadRecordHistories**](#downloadrecordhistories) | **GET** /v1/views/{viewId}/record-histories/export/{taskId} | downloadRecordHistories|
|[**exportRecordHistories**](#exportrecordhistories) | **POST** /v1/views/{viewId}/record-histories/export | exportRecordHistories|
|[**fetch**](#fetch) | **GET** /v1/views/{viewId}/records | fetch|
|[**fetchHistories**](#fetchhistories) | **GET** /v1/views/{viewId}/records/{recordId}/histories | fetchHistories|
|[**update**](#update) | **PATCH** /v1/views/{viewId}/records | update|
|[**updateRecord**](#updaterecord) | **PATCH** /v1/views/{viewId}/records/{id} | updateRecord|

# **_delete**
> _delete(deleteRecord)

delete

### Example

```typescript
import {
    RecordApi,
    Configuration,
    DeleteRecord
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let viewId: string; //viewId (default to undefined)
let deleteRecord: DeleteRecord; //

const { status, data } = await apiInstance._delete(
    viewId,
    deleteRecord
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **deleteRecord** | **DeleteRecord**|  | |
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
> Array<Record> create(createRecords)

create

### Example

```typescript
import {
    RecordApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let viewId: string; //viewId (default to undefined)
let createRecords: Array<SetRecord>; //createRecords

const { status, data } = await apiInstance.create(
    viewId,
    createRecords
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createRecords** | **Array<SetRecord>**| createRecords | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**Array<Record>**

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

# **downloadRecordHistories**
> File downloadRecordHistories()

downloadRecordHistories

### Example

```typescript
import {
    RecordApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let viewId: string; //viewId (default to undefined)
let taskId: string; //taskId (default to undefined)

const { status, data } = await apiInstance.downloadRecordHistories(
    viewId,
    taskId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **taskId** | [**string**] | taskId | defaults to undefined|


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

# **exportRecordHistories**
> Task exportRecordHistories(exportRecordHistory)

exportRecordHistories

### Example

```typescript
import {
    RecordApi,
    Configuration,
    ExportRecordHistory
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let viewId: string; //viewId (default to undefined)
let exportRecordHistory: ExportRecordHistory; //

const { status, data } = await apiInstance.exportRecordHistories(
    viewId,
    exportRecordHistory
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **exportRecordHistory** | **ExportRecordHistory**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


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
|**201** | Created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fetch**
> Array<Record> fetch()

fetch

### Example

```typescript
import {
    RecordApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let viewId: string; //viewId (default to undefined)
let columnIds: Array<string>; //columnIds (optional) (default to undefined)
let page: string; //page (optional) (default to '{}')
let query: string; //query (optional) (default to '{}')
let sort: string; //sort (optional) (default to '{}')
let fetchFileOption: FetchFileOption; //fetchFileOption (optional) (default to undefined)
let afterRecordId: string; //afterRecordId (optional) (default to undefined)
let beforeRecordId: string; //beforeRecordId (optional) (default to undefined)

const { status, data } = await apiInstance.fetch(
    viewId,
    columnIds,
    page,
    query,
    sort,
    fetchFileOption,
    afterRecordId,
    beforeRecordId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **columnIds** | **Array&lt;string&gt;** | columnIds | (optional) defaults to undefined|
| **page** | [**string**] | page | (optional) defaults to '{}'|
| **query** | [**string**] | query | (optional) defaults to '{}'|
| **sort** | [**string**] | sort | (optional) defaults to '{}'|
| **fetchFileOption** | **FetchFileOption** | fetchFileOption | (optional) defaults to undefined|
| **afterRecordId** | [**string**] | afterRecordId | (optional) defaults to undefined|
| **beforeRecordId** | [**string**] | beforeRecordId | (optional) defaults to undefined|


### Return type

**Array<Record>**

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

# **fetchHistories**
> Array<RecordHistory> fetchHistories()

fetchHistories

### Example

```typescript
import {
    RecordApi,
    Configuration,
    FetchRecordHistoryRequest
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let viewId: string; //viewId (default to undefined)
let recordId: string; //recordId (default to undefined)
let fetchRequest: FetchRecordHistoryRequest; //fetchRequest (default to undefined)

const { status, data } = await apiInstance.fetchHistories(
    viewId,
    recordId,
    fetchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **recordId** | [**string**] | recordId | defaults to undefined|
| **fetchRequest** | **FetchRecordHistoryRequest** | fetchRequest | defaults to undefined|


### Return type

**Array<RecordHistory>**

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
> Array<Record> update(setRecord)

update

### Example

```typescript
import {
    RecordApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let viewId: string; //viewId (default to undefined)
let setRecord: Array<SetRecord>; //

const { status, data } = await apiInstance.update(
    viewId,
    setRecord
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **setRecord** | **Array<SetRecord>**|  | |
| **viewId** | [**string**] | viewId | defaults to undefined|


### Return type

**Array<Record>**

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

# **updateRecord**
> Record updateRecord(setRecord)

updateRecord

### Example

```typescript
import {
    RecordApi,
    Configuration,
    SetRecord
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new RecordApi(configuration);

let id: string; //id (default to undefined)
let viewId: string; //viewId (default to undefined)
let setRecord: SetRecord; //
let path: string; //path (optional) (default to undefined)

const { status, data } = await apiInstance.updateRecord(
    id,
    viewId,
    setRecord,
    path
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **setRecord** | **SetRecord**|  | |
| **id** | [**string**] | id | defaults to undefined|
| **viewId** | [**string**] | viewId | defaults to undefined|
| **path** | [**string**] | path | (optional) defaults to undefined|


### Return type

**Record**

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


# TaskApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**get**](#get) | **GET** /v1/tasks/{taskId} | get|

# **get**
> Task get()

get

### Example

```typescript
import {
    TaskApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new TaskApi(configuration);

let taskId: string; //taskId (default to undefined)

const { status, data } = await apiInstance.get(
    taskId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **taskId** | [**string**] | taskId | defaults to undefined|


### Return type

**Task**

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


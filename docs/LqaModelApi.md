# LqaModelApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getLQAModel**](#getlqamodel) | **GET** /v1/lqa-models | Get default lqa model|

# **getLQAModel**
> LQAModelResponse getLQAModel()


### Example

```typescript
import {
    LqaModelApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new LqaModelApi(configuration);

let projectId: number; // (optional) (default to undefined)

const { status, data } = await apiInstance.getLQAModel(
    projectId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**number**] |  | (optional) defaults to undefined|


### Return type

**LQAModelResponse**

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


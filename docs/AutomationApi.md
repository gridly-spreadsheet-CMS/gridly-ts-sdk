# AutomationApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkTrigger**](#bulktrigger) | **POST** /v1/automations/trigger | |
|[**get**](#get) | **GET** /v1/automations/{automationId} | |
|[**getExecution**](#getexecution) | **GET** /v1/automations/{automationId}/executions/{executionId} | |
|[**getExecutions**](#getexecutions) | **GET** /v1/automations/{automationId}/executions | |
|[**list**](#list) | **GET** /v1/automations | |
|[**trigger**](#trigger) | **POST** /v1/automations/{automationId}/trigger | |

# **bulkTrigger**
> Array<ExecutionResponse> bulkTrigger(bulkExecutionTriggerRequest)


### Example

```typescript
import {
    AutomationApi,
    Configuration,
    BulkExecutionTriggerRequest
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new AutomationApi(configuration);

let bulkExecutionTriggerRequest: BulkExecutionTriggerRequest; //

const { status, data } = await apiInstance.bulkTrigger(
    bulkExecutionTriggerRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **bulkExecutionTriggerRequest** | **BulkExecutionTriggerRequest**|  | |


### Return type

**Array<ExecutionResponse>**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get**
> Automation get()


### Example

```typescript
import {
    AutomationApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new AutomationApi(configuration);

let automationId: string; // (default to undefined)

const { status, data } = await apiInstance.get(
    automationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **automationId** | [**string**] |  | defaults to undefined|


### Return type

**Automation**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getExecution**
> ExecutionResponse getExecution()


### Example

```typescript
import {
    AutomationApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new AutomationApi(configuration);

let automationId: string; // (default to undefined)
let executionId: string; // (default to undefined)

const { status, data } = await apiInstance.getExecution(
    automationId,
    executionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **automationId** | [**string**] |  | defaults to undefined|
| **executionId** | [**string**] |  | defaults to undefined|


### Return type

**ExecutionResponse**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getExecutions**
> Array<ExecutionResponse> getExecutions()


### Example

```typescript
import {
    AutomationApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new AutomationApi(configuration);

let automationId: string; // (default to undefined)
let page: number; // (optional) (default to 0)
let size: number; // (optional) (default to 10)

const { status, data } = await apiInstance.getExecutions(
    automationId,
    page,
    size
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **automationId** | [**string**] |  | defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 0|
| **size** | [**number**] |  | (optional) defaults to 10|


### Return type

**Array<ExecutionResponse>**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list**
> Array<Automation> list()


### Example

```typescript
import {
    AutomationApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new AutomationApi(configuration);

let viewId: string; // (default to undefined)

const { status, data } = await apiInstance.list(
    viewId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **viewId** | [**string**] |  | defaults to undefined|


### Return type

**Array<Automation>**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **trigger**
> ExecutionResponse trigger(executionTriggerRequest)


### Example

```typescript
import {
    AutomationApi,
    Configuration,
    ExecutionTriggerRequest
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new AutomationApi(configuration);

let automationId: string; // (default to undefined)
let executionTriggerRequest: ExecutionTriggerRequest; //

const { status, data } = await apiInstance.trigger(
    automationId,
    executionTriggerRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **executionTriggerRequest** | **ExecutionTriggerRequest**|  | |
| **automationId** | [**string**] |  | defaults to undefined|


### Return type

**ExecutionResponse**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


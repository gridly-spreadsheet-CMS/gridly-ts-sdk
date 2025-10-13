# LocaleApi

All URIs are relative to *https://api.gridly.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**create**](#create) | **GET** /v1/locales/all | create|

# **create**
> { [key: string]: string; } create()

create

### Example

```typescript
import {
    LocaleApi,
    Configuration
} from '@gridly/client';

const configuration = new Configuration();
const apiInstance = new LocaleApi(configuration);

const { status, data } = await apiInstance.create();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: string; }**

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


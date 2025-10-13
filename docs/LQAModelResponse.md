# LQAModelResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**isDefault** | **boolean** |  | [optional] [default to undefined]
**isSystem** | **boolean** |  | [optional] [default to undefined]
**status** | [**LQAModelStatus**](LQAModelStatus.md) |  | [optional] [default to undefined]
**categories** | [**Array&lt;LQAModelCategoryResponse&gt;**](LQAModelCategoryResponse.md) |  | [optional] [default to undefined]
**severities** | [**Array&lt;LQAModelSeverityResponse&gt;**](LQAModelSeverityResponse.md) |  | [optional] [default to undefined]
**projects** | [**Array&lt;LQAModelProjectResponse&gt;**](LQAModelProjectResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LQAModelResponse } from '@gridly/client';

const instance: LQAModelResponse = {
    id,
    name,
    isDefault,
    isSystem,
    status,
    categories,
    severities,
    projects,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

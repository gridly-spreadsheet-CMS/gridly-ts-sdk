# Glossary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**langs** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**projects** | [**Array&lt;GlossaryProject&gt;**](GlossaryProject.md) |  | [optional] [default to undefined]
**projectIds** | **Array&lt;number&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { Glossary } from '@gridly/client';

const instance: Glossary = {
    id,
    name,
    description,
    langs,
    projects,
    projectIds,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

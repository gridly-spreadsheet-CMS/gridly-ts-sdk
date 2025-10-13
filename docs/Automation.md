# Automation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**active** | **boolean** |  | [optional] [default to undefined]
**completed** | **boolean** |  | [optional] [default to undefined]
**triggers** | [**Array&lt;AutomationTrigger&gt;**](AutomationTrigger.md) |  | [optional] [default to undefined]
**actions** | [**Array&lt;AutomationNode&gt;**](AutomationNode.md) |  | [optional] [default to undefined]

## Example

```typescript
import { Automation } from '@gridly/client';

const instance: Automation = {
    id,
    title,
    description,
    active,
    completed,
    triggers,
    actions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

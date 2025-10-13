# Database


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**projectId** | **number** |  | [optional] [default to undefined]
**grids** | [**Array&lt;Grid&gt;**](Grid.md) |  | [optional] [default to undefined]
**views** | [**Array&lt;View&gt;**](View.md) |  | [optional] [default to undefined]
**project** | [**Project**](Project.md) |  | [optional] [default to undefined]
**groups** | [**Set&lt;Group&gt;**](Group.md) |  | [optional] [default to undefined]

## Example

```typescript
import { Database } from '@gridly/client';

const instance: Database = {
    id,
    name,
    description,
    projectId,
    grids,
    views,
    project,
    groups,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

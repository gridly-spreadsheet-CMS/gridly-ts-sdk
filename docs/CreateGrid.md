# CreateGrid


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [default to undefined]
**templateGridId** | **string** |  | [optional] [default to undefined]
**metadata** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**recordIdentifierType** | **string** |  | [default to RecordIdentifierType_RecordId]
**columns** | [**Array&lt;CreateColumn&gt;**](CreateColumn.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CreateGrid } from '@gridly/client';

const instance: CreateGrid = {
    id,
    name,
    templateGridId,
    metadata,
    recordIdentifierType,
    columns,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

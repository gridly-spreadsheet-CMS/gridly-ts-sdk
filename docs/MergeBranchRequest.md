# MergeBranchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mergeRecordOptions** | [**Array&lt;MergeRecordOption&gt;**](MergeRecordOption.md) |  | [optional] [default to undefined]
**mergeRecordConflicts** | [**Array&lt;MergeRecordConflict&gt;**](MergeRecordConflict.md) |  | [optional] [default to undefined]
**useLastMergeResolve** | **boolean** |  | [optional] [default to undefined]
**checkMismatchedColumnType** | **boolean** |  | [optional] [default to undefined]
**query** | [**Array&lt;FilterField&gt;**](FilterField.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MergeBranchRequest } from '@gridly/client';

const instance: MergeBranchRequest = {
    mergeRecordOptions,
    mergeRecordConflicts,
    useLastMergeResolve,
    checkMismatchedColumnType,
    query,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

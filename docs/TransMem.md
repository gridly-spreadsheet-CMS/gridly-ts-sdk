# TransMem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] [default to undefined]
**projectIds** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**isDisabled** | **boolean** |  | [optional] [default to undefined]
**isPausedConsuming** | **boolean** |  | [optional] [default to undefined]
**populateTranslationStatus** | [**TranslationStatus**](TranslationStatus.md) |  | [optional] [default to undefined]
**contextLookup** | **boolean** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**fuzzyMatch** | **boolean** |  | [optional] [default to undefined]
**allowAlternative** | **boolean** |  | [optional] [default to undefined]
**allowAlternativeHasSameRecordId** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { TransMem } from '@gridly/client';

const instance: TransMem = {
    id,
    projectIds,
    isDisabled,
    isPausedConsuming,
    populateTranslationStatus,
    contextLookup,
    name,
    description,
    fuzzyMatch,
    allowAlternative,
    allowAlternativeHasSameRecordId,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

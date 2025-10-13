# CreateColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**type** | **string** |  | [default to undefined]
**editable** | **boolean** |  | [optional] [default to undefined]
**languageCode** | **string** |  | [optional] [default to undefined]
**localizationType** | **string** |  | [optional] [default to undefined]
**numberFormat** | [**NumberFormat**](NumberFormat.md) |  | [optional] [default to undefined]
**selectionOptions** | **Array&lt;string&gt;** | Please use selection | [optional] [default to undefined]
**selection** | [**Selection**](Selection.md) |  | [optional] [default to undefined]
**reference** | [**Reference**](Reference.md) |  | [optional] [default to undefined]
**formula** | [**Formula**](Formula.md) |  | [optional] [default to undefined]
**dateTimeFormat** | [**DateTimeFormat**](DateTimeFormat.md) |  | [optional] [default to undefined]
**lengthLimitSetting** | [**LengthLimitSetting**](LengthLimitSetting.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CreateColumn } from '@gridly/client';

const instance: CreateColumn = {
    id,
    name,
    description,
    type,
    editable,
    languageCode,
    localizationType,
    numberFormat,
    selectionOptions,
    selection,
    reference,
    formula,
    dateTimeFormat,
    lengthLimitSetting,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

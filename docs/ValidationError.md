# ValidationError
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Loc** | [**ValidationErrorLocInner[]**](ValidationErrorLocInner.md) |  | 
**Msg** | **String** |  | 
**Type** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$ValidationError = Initialize-vcenter_lookup_bridge_clientValidationError  -Loc null `
 -Msg null `
 -Type null
```

- Convert the resource to JSON
```powershell
$ValidationError | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


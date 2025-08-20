# HTTPValidationError
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Detail** | [**ValidationError[]**](ValidationError.md) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$HTTPValidationError = Initialize-vcenter_lookup_bridge_clientHTTPValidationError  -Detail null
```

- Convert the resource to JSON
```powershell
$HTTPValidationError | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


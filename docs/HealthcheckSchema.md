# HealthcheckSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **String** | サービスのステータスを示します。(ok|ng) | 
**VcenterServiceInstances** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$HealthcheckSchema = Initialize-vcenter_lookup_bridge_clientHealthcheckSchema  -Status ok `
 -VcenterServiceInstances null
```

- Convert the resource to JSON
```powershell
$HealthcheckSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


# PortgroupResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Hosts** | **String[]** |  | 
**Name** | **String** | ポートグループの名前を示します。 | 
**TagCategory** | **String** |  | 
**Tags** | **String[]** |  | 
**Vcenter** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$PortgroupResponseSchema = Initialize-vcenter_lookup_bridge_clientPortgroupResponseSchema  -Hosts null `
 -Name pg01 `
 -TagCategory null `
 -Tags null `
 -Vcenter null
```

- Convert the resource to JSON
```powershell
$PortgroupResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


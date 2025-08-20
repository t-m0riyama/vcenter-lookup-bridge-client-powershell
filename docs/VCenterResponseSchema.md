# VCenterResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **String** | このvCenterの説明を示します。 | 
**HostName** | **String** | vCenterのホスト名を示します。 | 
**Name** | **String** |  | 
**Port** | **Int32** | vCenterのポート番号を示します。 | 

## Examples

- Prepare the resource
```powershell
$VCenterResponseSchema = Initialize-vcenter_lookup_bridge_clientVCenterResponseSchema  -Description vcenter01の説明 `
 -HostName vcenter01.example.com `
 -Name null `
 -Port 443
```

- Convert the resource to JSON
```powershell
$VCenterResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


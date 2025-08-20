# VmFolderResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | 仮想マシンフォルダの名前を示します。 | 
**Vcenter** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$VmFolderResponseSchema = Initialize-vcenter_lookup_bridge_clientVmFolderResponseSchema  -Name folder01 `
 -Vcenter null
```

- Convert the resource to JSON
```powershell
$VmFolderResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


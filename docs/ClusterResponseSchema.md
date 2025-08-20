# ClusterResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Hosts** | **String[]** | クラスタに所属するホストの名前を示します。 | 
**Name** | **String** | 仮想マシンフォルダの名前を示します。 | 
**Status** | **String** | クラスタのステータスを示します。 | 
**Vcenter** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$ClusterResponseSchema = Initialize-vcenter_lookup_bridge_clientClusterResponseSchema  -Hosts [host01, host02] `
 -Name folder01 `
 -Status green `
 -Vcenter null
```

- Convert the resource to JSON
```powershell
$ClusterResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


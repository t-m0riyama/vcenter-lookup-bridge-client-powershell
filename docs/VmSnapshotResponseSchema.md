# VmSnapshotResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreateTime** | **String** | スナップショットの作成日時を示します。 | 
**Datacenter** | **String** | 仮想マシンのデータセンターを示します。 | 
**Description** | **String** |  | 
**HasChild** | **Boolean** | このスナップショットを元とした子スナップショットが存在する場合はTrue、存在しない場合はFalseがセットされます。 | 
**Id** | **Int32** |  | 
**Name** | **String** | スナップショットの名前を示します。 | 
**ParentId** | **Int32** |  | 
**Vcenter** | **String** |  | 
**VmFolder** | **String** |  | 
**VmInstanceUuid** | **String** | 仮想マシンのインスタンスUUIDを示します。 | 
**VmName** | **String** | 仮想マシンの名前を示します。 | 

## Examples

- Prepare the resource
```powershell
$VmSnapshotResponseSchema = Initialize-vcenter_lookup_bridge_clientVmSnapshotResponseSchema  -CreateTime 2025/01/01 12:00:00 `
 -Datacenter DC01 `
 -Description null `
 -HasChild false `
 -Id null `
 -Name Snapshot 01 `
 -ParentId null `
 -Vcenter null `
 -VmFolder null `
 -VmInstanceUuid 50131f3e-4ec1-2bce-10eb-23456789abcd `
 -VmName example-vm01
```

- Convert the resource to JSON
```powershell
$VmSnapshotResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


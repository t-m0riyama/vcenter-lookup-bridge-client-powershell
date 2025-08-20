# DatastoreResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CapacityGB** | **Int32** | データストアの容量(GB)を示します。 | 
**FreeSpaceGB** | **Int32** | データストアの空き容量(GB)を示します。 | 
**Hosts** | **String[]** | データストアをマウント済みのESXiホストを示します。 | 
**Name** | **String** | データストアの名前を示します。 | 
**TagCategory** | **String** |  | 
**Tags** | **String[]** |  | 
**Type** | **String** | データストアのタイプ（VMFS, NFS, ...）を示します。 | 
**Vcenter** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$DatastoreResponseSchema = Initialize-vcenter_lookup_bridge_clientDatastoreResponseSchema  -CapacityGB 2048 `
 -FreeSpaceGB 512 `
 -Hosts [host-01, host-02] `
 -Name ds01 `
 -TagCategory null `
 -Tags null `
 -Type VMFS `
 -Vcenter null
```

- Convert the resource to JSON
```powershell
$DatastoreResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


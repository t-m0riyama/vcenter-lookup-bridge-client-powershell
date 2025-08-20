# VmSnapshotListResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **String** |  | [optional] 
**Pagination** | [**PaginationInfo**](PaginationInfo.md) |  | [optional] 
**RequestId** | **String** |  | [optional] 
**Results** | [**VmSnapshotResponseSchema[]**](VmSnapshotResponseSchema.md) | 実際のデータ | 
**Success** | **Boolean** | 処理成功フラグ (true|false) | 
**Timestamp** | **String** | レスポンス生成時刻 | 
**VcenterWsSessions** | [**SystemCollectionsHashtable**](.md) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$VmSnapshotListResponseSchema = Initialize-vcenter_lookup_bridge_clientVmSnapshotListResponseSchema  -Message null `
 -Pagination null `
 -RequestId null `
 -Results null `
 -Success true `
 -Timestamp 2025-07-24T10:00:00.000000+09:00 `
 -VcenterWsSessions null
```

- Convert the resource to JSON
```powershell
$VmSnapshotListResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


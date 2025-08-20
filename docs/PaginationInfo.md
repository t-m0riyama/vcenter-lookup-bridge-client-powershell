# PaginationInfo
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HasNext** | **Boolean** | 次のページが存在するか | 
**HasPrevious** | **Boolean** | 前のページが存在するか | 
**Limit** | **Int32** | 取得件数制限 | 
**Offset** | **Int32** | 現在のオフセット | 
**TotalCount** | **Int32** | 総件数 | 

## Examples

- Prepare the resource
```powershell
$PaginationInfo = Initialize-vcenter_lookup_bridge_clientPaginationInfo  -HasNext null `
 -HasPrevious null `
 -Limit null `
 -Offset null `
 -TotalCount null
```

- Convert the resource to JSON
```powershell
$PaginationInfo | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


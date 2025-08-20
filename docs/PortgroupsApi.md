# vcenter_lookup_bridge_client.vcenter_lookup_bridge_client\Api.PortgroupsApi

All URIs are relative to *http://localhost/vcenter-lookup-bridge/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Invoke-ListPortgroups**](PortgroupsApi.md#Invoke-ListPortgroups) | **GET** /portgroups/ | List Portgroups


<a id="Invoke-ListPortgroups"></a>
# **Invoke-ListPortgroups**
> PortgroupListResponseSchema Invoke-ListPortgroups<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-TagCategory] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Tags] <String[]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Offset] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-MaxResults] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Vcenter] <String><br>

List Portgroups

タグを指定して、同タグが付与されたポートグループ一覧を取得します。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"

$TagCategory = "cat1" # String | タグのカテゴリを指定します。
$Tags = "MyTags" # String[] | タグの名前を指定します。
$Offset = 56 # Int32 | ポートグループ一覧を取得する際の開始位置を指定します。 (optional)
$MaxResults = 56 # Int32 | ポートグループ一覧を取得する際の最大件数を指定します。 (optional)
$Vcenter = "vcenter01" # String | vCenterの名前を指定します。 (optional)

# List Portgroups
try {
    $Result = Invoke-ListPortgroups -TagCategory $TagCategory -Tags $Tags -Offset $Offset -MaxResults $MaxResults -Vcenter $Vcenter
} catch {
    Write-Host ("Exception occurred when calling Invoke-ListPortgroups: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **TagCategory** | **String**| タグのカテゴリを指定します。 | 
 **Tags** | [**String[]**](String.md)| タグの名前を指定します。 | 
 **Offset** | **Int32**| ポートグループ一覧を取得する際の開始位置を指定します。 | [optional] 
 **MaxResults** | **Int32**| ポートグループ一覧を取得する際の最大件数を指定します。 | [optional] 
 **Vcenter** | **String**| vCenterの名前を指定します。 | [optional] 

### Return type

[**PortgroupListResponseSchema**](PortgroupListResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


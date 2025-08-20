# vcenter_lookup_bridge_client.vcenter_lookup_bridge_client\Api.VcentersApi

All URIs are relative to *http://localhost/vcenter-lookup-bridge/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Invoke-ListVcenters**](VcentersApi.md#Invoke-ListVcenters) | **GET** /vcenters/ | List Vcenters


<a id="Invoke-ListVcenters"></a>
# **Invoke-ListVcenters**
> VCenterListResponseSchema Invoke-ListVcenters<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Offset] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-MaxResults] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Vcenter] <String><br>

List Vcenters

接続先のvCenter一覧を取得します。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"

$Offset = 0 # Int32 | vCenterを取得する際の開始位置を指定します。 (optional) (default to 0)
$MaxResults = 100 # Int32 | vCenterを取得する際の最大件数を指定します。 (optional) (default to 100)
$Vcenter = "vcenter01" # String | vCenterの名前を指定します。 (optional)

# List Vcenters
try {
    $Result = Invoke-ListVcenters -Offset $Offset -MaxResults $MaxResults -Vcenter $Vcenter
} catch {
    Write-Host ("Exception occurred when calling Invoke-ListVcenters: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Offset** | **Int32**| vCenterを取得する際の開始位置を指定します。 | [optional] [default to 0]
 **MaxResults** | **Int32**| vCenterを取得する際の最大件数を指定します。 | [optional] [default to 100]
 **Vcenter** | **String**| vCenterの名前を指定します。 | [optional] 

### Return type

[**VCenterListResponseSchema**](VCenterListResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


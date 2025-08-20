# vcenter_lookup_bridge_client.vcenter_lookup_bridge_client\Api.VmsApi

All URIs are relative to *http://localhost/vcenter-lookup-bridge/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Get-Vm**](VmsApi.md#Get-Vm) | **GET** /vms/{vm_instance_uuid} | Get Vm
[**Invoke-ListVms**](VmsApi.md#Invoke-ListVms) | **GET** /vms/ | List Vms


<a id="Get-Vm"></a>
# **Get-Vm**
> VmGetResponseSchema Get-Vm<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-VmInstanceUuid] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Vcenter] <String><br>

Get Vm

インスタンスUUIDを指定して、単一の仮想マシンの情報を取得します。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"

$VmInstanceUuid = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" # String | インスタンスUUIDを指定します。※格納されている仮想マシンフォルダに関係なく、vmFolder属性はnullを返します。
$Vcenter = "vcenter01" # String | vCenterの名前を指定します。

# Get Vm
try {
    $Result = Get-Vm -VmInstanceUuid $VmInstanceUuid -Vcenter $Vcenter
} catch {
    Write-Host ("Exception occurred when calling Get-Vm: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **VmInstanceUuid** | **String**| インスタンスUUIDを指定します。※格納されている仮想マシンフォルダに関係なく、vmFolder属性はnullを返します。 | 
 **Vcenter** | **String**| vCenterの名前を指定します。 | 

### Return type

[**VmGetResponseSchema**](VmGetResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="Invoke-ListVms"></a>
# **Invoke-ListVms**
> VmListResponseSchema Invoke-ListVms<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-VmFolders] <String[]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Offset] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-MaxResults] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Vcenter] <String><br>

List Vms

仮想マシンフォルダを指定して、同フォルダ中の仮想マシン一覧を取得します。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"

$VmFolders = "MyVmFolders" # String[] | 仮想マシンフォルダの名前を指定します。
$Offset = 0 # Int32 | 仮想マシンフォルダ中の仮想マシンを取得する際の開始位置を指定します。 (optional) (default to 0)
$MaxResults = 100 # Int32 | 仮想マシンフォルダ中の仮想マシンを取得する際の最大件数を指定します。 (optional) (default to 100)
$Vcenter = "vcenter01" # String | vCenterの名前を指定します。 (optional)

# List Vms
try {
    $Result = Invoke-ListVms -VmFolders $VmFolders -Offset $Offset -MaxResults $MaxResults -Vcenter $Vcenter
} catch {
    Write-Host ("Exception occurred when calling Invoke-ListVms: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **VmFolders** | [**String[]**](String.md)| 仮想マシンフォルダの名前を指定します。 | 
 **Offset** | **Int32**| 仮想マシンフォルダ中の仮想マシンを取得する際の開始位置を指定します。 | [optional] [default to 0]
 **MaxResults** | **Int32**| 仮想マシンフォルダ中の仮想マシンを取得する際の最大件数を指定します。 | [optional] [default to 100]
 **Vcenter** | **String**| vCenterの名前を指定します。 | [optional] 

### Return type

[**VmListResponseSchema**](VmListResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


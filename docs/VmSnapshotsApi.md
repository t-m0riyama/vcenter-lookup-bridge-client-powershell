# vcenter_lookup_bridge_client.vcenter_lookup_bridge_client\Api.VmSnapshotsApi

All URIs are relative to *http://localhost/vcenter-lookup-bridge/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Get-VmSnapshots**](VmSnapshotsApi.md#Get-VmSnapshots) | **GET** /vm_snapshots/{vm_instance_uuid} | Get Vm Snapshots
[**Invoke-ListVmSnapshots**](VmSnapshotsApi.md#Invoke-ListVmSnapshots) | **GET** /vm_snapshots/ | List Vm Snapshots


<a id="Get-VmSnapshots"></a>
# **Get-VmSnapshots**
> VmSnapshotListResponseSchema Get-VmSnapshots<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-VmInstanceUuid] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Vcenter] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Offset] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-MaxResults] <System.Nullable[Int32]><br>

Get Vm Snapshots

インスタンスUUIDを指定して、単一の仮想マシンが持つスナップショット一覧を取得します。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"

$VmInstanceUuid = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" # String | インスタンスUUIDを指定します。※格納されている仮想マシンフォルダに関係なく、vmFolder属性はnullを返します。
$Vcenter = "vcenter01" # String | vCenterの名前を指定します。vCenter管理下の仮想マシン一覧を取得します。
$Offset = 0 # Int32 | 仮想マシンのスナップショットを取得する際の開始位置を指定します。 (optional) (default to 0)
$MaxResults = 100 # Int32 | 仮想マシンのスナップショットを取得する際の最大件数を指定します。 (optional) (default to 100)

# Get Vm Snapshots
try {
    $Result = Get-VmSnapshots -VmInstanceUuid $VmInstanceUuid -Vcenter $Vcenter -Offset $Offset -MaxResults $MaxResults
} catch {
    Write-Host ("Exception occurred when calling Get-VmSnapshots: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **VmInstanceUuid** | **String**| インスタンスUUIDを指定します。※格納されている仮想マシンフォルダに関係なく、vmFolder属性はnullを返します。 | 
 **Vcenter** | **String**| vCenterの名前を指定します。vCenter管理下の仮想マシン一覧を取得します。 | 
 **Offset** | **Int32**| 仮想マシンのスナップショットを取得する際の開始位置を指定します。 | [optional] [default to 0]
 **MaxResults** | **Int32**| 仮想マシンのスナップショットを取得する際の最大件数を指定します。 | [optional] [default to 100]

### Return type

[**VmSnapshotListResponseSchema**](VmSnapshotListResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="Invoke-ListVmSnapshots"></a>
# **Invoke-ListVmSnapshots**
> VmSnapshotListResponseSchema Invoke-ListVmSnapshots<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-VmFolders] <String[]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Offset] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-MaxResults] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Vcenter] <String><br>

List Vm Snapshots

仮想マシンフォルダを指定して、同フォルダ中の仮想マシンが持つスナップショット一覧を取得します。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"

$VmFolders = "MyVmFolders" # String[] | 仮想マシンフォルダの名前を指定します。
$Offset = 0 # Int32 | 仮想マシンのスナップショットを取得する際の開始位置を指定します。 (optional) (default to 0)
$MaxResults = 100 # Int32 | 仮想マシンのスナップショットを取得する際の最大件数を指定します。 (optional) (default to 100)
$Vcenter = "vcenter01" # String | vCenterの名前を指定します。vCenter管理下の仮想マシン一覧を取得します。 (optional)

# List Vm Snapshots
try {
    $Result = Invoke-ListVmSnapshots -VmFolders $VmFolders -Offset $Offset -MaxResults $MaxResults -Vcenter $Vcenter
} catch {
    Write-Host ("Exception occurred when calling Invoke-ListVmSnapshots: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **VmFolders** | [**String[]**](String.md)| 仮想マシンフォルダの名前を指定します。 | 
 **Offset** | **Int32**| 仮想マシンのスナップショットを取得する際の開始位置を指定します。 | [optional] [default to 0]
 **MaxResults** | **Int32**| 仮想マシンのスナップショットを取得する際の最大件数を指定します。 | [optional] [default to 100]
 **Vcenter** | **String**| vCenterの名前を指定します。vCenter管理下の仮想マシン一覧を取得します。 | [optional] 

### Return type

[**VmSnapshotListResponseSchema**](VmSnapshotListResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


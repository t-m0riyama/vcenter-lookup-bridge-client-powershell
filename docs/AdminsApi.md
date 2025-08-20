# vcenter_lookup_bridge_client.vcenter_lookup_bridge_client\Api.AdminsApi

All URIs are relative to *http://localhost/vcenter-lookup-bridge/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Clear-Caches**](AdminsApi.md#Clear-Caches) | **POST** /admins/cache/flush | Flush Caches
[**Reset-WsSession**](AdminsApi.md#Reset-WsSession) | **POST** /admins/ws_session/reset | Reset Ws Session


<a id="Clear-Caches"></a>
# **Clear-Caches**
> AdminResponseSchema Clear-Caches<br>

Flush Caches

キャッシュ済みの全てのレスポンスをクリアします。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"


# Flush Caches
try {
    $Result = Clear-Caches
} catch {
    Write-Host ("Exception occurred when calling Clear-Caches: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**AdminResponseSchema**](AdminResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="Reset-WsSession"></a>
# **Reset-WsSession**
> AdminResponseSchema Reset-WsSession<br>

Reset Ws Session

全てのvCenterのダウンマークをクリアします。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"


# Reset Ws Session
try {
    $Result = Reset-WsSession
} catch {
    Write-Host ("Exception occurred when calling Reset-WsSession: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**AdminResponseSchema**](AdminResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


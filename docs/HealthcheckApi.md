# vcenter_lookup_bridge_client.vcenter_lookup_bridge_client\Api.HealthcheckApi

All URIs are relative to *http://localhost/vcenter-lookup-bridge/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Get-ServiceStatus**](HealthcheckApi.md#Get-ServiceStatus) | **GET** /healthcheck/ | Get Service Status


<a id="Get-ServiceStatus"></a>
# **Get-ServiceStatus**
> HealthcheckResponseSchema Get-ServiceStatus<br>

Get Service Status

サービスのステータスを返却します。

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure HTTP basic authorization: basicAuth
$Configuration.Username = "YOUR_USERNAME"
$Configuration.Password = "YOUR_PASSWORD"


# Get Service Status
try {
    $Result = Get-ServiceStatus
} catch {
    Write-Host ("Exception occurred when calling Get-ServiceStatus: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**HealthcheckResponseSchema**](HealthcheckResponseSchema.md) (PSCustomObject)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


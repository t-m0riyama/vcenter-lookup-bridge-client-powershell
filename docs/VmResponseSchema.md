# VmResponseSchema
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cluster** | **String** |  | 
**Datacenter** | **String** | 仮想マシンのデータセンターを示します。 | 
**DiskDevices** | [**AnyType[]**](AnyType.md) |  | 
**EsxiHostname** | **String** |  | 
**GuestFullName** | **String** | 仮想マシンのゲストOSの種別をフルネームを示します。 | 
**Hostname** | **String** |  | 
**HwVersion** | **String** | 仮想マシンのハードウェアバージョンを示します。 | 
**InstanceUuid** | **String** | 仮想マシンのインスタンスUUIDを示します。 | 
**IpAddress** | **String** |  | 
**MemorySizeMB** | **Int32** | 仮想マシンのメモリサイズ(MB)を示します。 | 
**Name** | **String** | 仮想マシンの名前を示します。 | 
**NetworkDevices** | [**AnyType[]**](AnyType.md) |  | 
**NumCpu** | **Int32** | 仮想マシンのCPU数を示します。 | 
**PowerState** | **String** | 仮想マシンの電源の状態を示します。 | 
**Template** | **Boolean** | 仮想マシンがテンプレートかどうかを示します。 | 
**Uuid** | **String** | 仮想マシンのUUIDを示します。 | 
**Vcenter** | **String** |  | 
**VmFolder** | **String** |  | 
**VmPathName** | **String** | 仮想マシンのVMXファイルのパスを示します。 | 

## Examples

- Prepare the resource
```powershell
$VmResponseSchema = Initialize-vcenter_lookup_bridge_clientVmResponseSchema  -Cluster null `
 -Datacenter DC01 `
 -DiskDevices null `
 -EsxiHostname null `
 -GuestFullName Ubuntu Linux (64-bit) `
 -Hostname null `
 -HwVersion vmx-15 `
 -InstanceUuid 50131f3e-4ec1-2bce-10eb-23456789abcd `
 -IpAddress null `
 -MemorySizeMB 2048 `
 -Name example-vm01 `
 -NetworkDevices null `
 -NumCpu 2 `
 -PowerState poweredOn `
 -Template false `
 -Uuid 421d0f07-b177-f71b-9723-123456789abc `
 -Vcenter null `
 -VmFolder null `
 -VmPathName [datastore01] example-vm01/nexample-vm01.vmx
```

- Convert the resource to JSON
```powershell
$VmResponseSchema | ConvertTo-JSON
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


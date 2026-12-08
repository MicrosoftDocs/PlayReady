---
title: What's New in PlayReady Version 4.9
description: This section provides an overview of changes from PlayReady version 4.8 to PlayReady version 4.9.
ms.assetid: "28BC6A76-980D-48BF-A2DD-17C9FD5C2A10"
keywords: playready overview version changes 4.8 4.9
ms.date: 12/07/2026
ms.topic: whats-new
---

# What's New in PlayReady Version 4.9

This page provides an overview of the most significant changes between PlayReady version 4.8 and PlayReady version 4.9.

## General Changes in PlayReady Version 4.9

### Certificate Soft Deprecation

Starting with PlayReady 4.9, the PlayReady Server SDK supports a certificate soft-deprecation list. A match in this list can reduce a device certificate's effective security level without revoking the device. When `RMSDKConfig.AllowDeviceSecurityDowngrade` is enabled, a match anywhere in the device certificate chain caps the leaf certificate's effective security level at 2000, without increasing lower security levels. This option is disabled by default and does not override standard certificate revocation checks.

PlayReady Server SDK 4.9 requires revocation data that includes the soft-deprecation list, even when device security downgrade is disabled. All future releases of the PlayReady Revocation Data will include this CRL as well as the ones for certificate revocation checks. Continue downloading the revocation data from https://go.microsoft.com/fwlink/?LinkId=2359173 or https://aka.ms/revinfo2 and no additional work is required to receive this new soft-deprecation list. A failure to download the revocation data from those links or using an older version of the revocation data that predates the addition of the soft-deprecation list will result in an error to be thrown. PlayReady Server SDKs using version 4.8 will simply ignore the soft-deprecation list.

### Custom Revocation Data Providers

Starting with PlayReady 4.9, applications can customize how the Server SDK obtains revocation data and allow lists by implementing `IRevocationDataProvider`. The default file-based provider continues to load and monitor the configured XML files and is used automatically by `AddRMSDK`. No application changes are required for partners that continue to use this default implementation.

To use a custom provider, register your implementation as a singleton before calling `AddRMSDK`:

```csharp
services.AddSingleton<IRevocationDataProvider, MyRevocationDataProvider>();
services.AddRMSDK(configuration);
```

`AddRMSDK` does not replace an existing provider registration. The custom provider should return current data from `GetSnapshot` and raise `RevocationDataChanged` whenever its data changes, so the SDK can refresh its cached revocation information without restarting the server. The provider is responsible for retrieving updated data.

Providers that own disposable resources should implement `IDisposable`; the dependency injection container will dispose of the provider when the root service provider is disposed.

### PlayReady Certificate Request Kit Tool Updates

#### CRL Viewing Tool

`CrlDump.exe` has been added to the PlayReady Certificate Request Kit for viewing Certificate Revocation List (CRL) contents. To inspect a downloaded PlayReady Revocation Data XML file, run:

```console
CrlDump.exe -xml RevocationData.xml
```

The tool displays revocation information on the command line, including list identifiers, versions, entry counts, and entry hashes. It also accepts binary (`-b`), Base64 (`-b64`), and legacy revocation-container (`-blob`) input files.

`CrlDump.exe` is strictly a viewing tool. Its output can help you make informed decisions about entries in your revocation allow list (`RMSDKConfig.RevocationAllowFile`), but it does not modify the CRL or your allow list.

> [!IMPORTANT]
> Using `CrlDump.exe` does not remove the requirement to update PlayReady Revocation Data at least once per week. This requirement also applies when using a revocation allow list. For more information, see the [revocation-data update requirements](../revocation.md#requirement-for-playready-servers).

#### Certificate Generation Tooling

`GenerateModelCert` supports an updated XML template schema for the revised certificate metadata naming conventions. The new schema replaces `NAME` with `MODELNAME` and replaces the free-form `MODEL` value with a `MODELNUMBER` element containing fields such as `OEM` (manufacturer identifier), `DTYPE` (device type), `YYYY` (model year), and `SOC` (SoC vendor identifier). The tool validates these fields and combines them into the required hyphen-separated model number.

A more detailed description of the Certificate Metadata Naming convention including descriptions of each ModelNumber field can be found on the PlayReady Documentation Pack. An example of the new schema can be found in the Samples subdirectory of the Device Porting Kit.

The previous schema remains supported for backward compatibility, so existing templates can still be used with the updated tool. The tool displays a deprecation warning when a legacy template is used.

## Changes in PlayReady Server SDK Version 4.9

### General Server Changes

* The .NET Core SDK has been migrated to .NET version 10.0.
* Added ARM64 support on Windows and Linux, alongside the existing x64 support.
* Added certificate soft-deprecation support, which caps the effective security level of affected devices at 2000 when enforced.
* Added optional default license settings through `RMSDKConfig.UseDefaultLicenseSettings`.
  * For settings that have not been explicitly configured, defaults include an uncompressed digital video Output Protection Level (OPL) of 300, HDCP Type 1, and a digital-only restriction on media-license play rights.
  * Explicitly configured settings are preserved. This option is disabled by default.
* License Server Time responses can now use a server-supplied UTC time.
  * Added a `ServerTime` query syntax argument to the CfgHandler for testing License Server Time responses.
* Added support for custom revocation data providers.
* SOAP fault responses no longer include the optional `faultactor` element.
* Various bug fixes and security improvements.

### Server API Changes

This is merely an overview. Refer to the [Server API documentation](/dotnet/api/Microsoft.Media.Drm) for more information.

The following APIs were added:

* `LicenseResponse.ServerTime` is a nullable `DateTime` property that specifies the UTC time to include in a License Server Time response. When it is not set, the current UTC time is used.
* `RMSDKConfig.UseDefaultLicenseSettings` enables default license settings.
* `RMSDKConfig.AllowDeviceSecurityDowngrade` enables security-level reduction for certificates matched by the soft-deprecation list.
* `Certificate.OriginalSecurityLevel` exposes the security level declared in the certificate before any soft-deprecation adjustment.
* The `IRevocationDataProvider` interface was added to support custom revocation data sources. It defines the `GetSnapshot` method, which returns a `RevocationDataSnapshot` containing revocation lists and allow-list entries, and the `RevocationDataChanged` event, which notifies the SDK when the underlying data changes.
* `RevocationDataSnapshot`, `RevocationEntry`, `RevocationInfoDocument`, and `RevocationAllowInfoDocument` represent revocation data and allow lists for use by revocation data providers.
* `ServerCertificateData`, `ECCKeyPair`, and `KeyPair` provide typed representations of server authorization certificates and key material, including key-pair history.
* `PlayReadyServerAuthorization.CheckServerAuthorization` has a new overload that accepts `ServerCertificateData`.

The following APIs were changed:

* `IServerAuthorization` now uses a `ServerCertificate` property returning `ServerCertificateData` instead of the `GetServerAuthorizationCertificate`, `GetServerAuthorizationKeyPair`, `GetServerAuthorizationKeyPairHistory`, and `GetServerAuthorizationCertificateVersion` methods. Existing implementations must be updated to return the same non-null snapshot while the data is unchanged, and a new snapshot when the certificate or key data changes.
* The `PlayReadyServerAuthorization.CheckServerAuthorization` overloads that take separate certificate and key-pair arguments now accept `ECCKeyPair` and `ECCKeyPair[]` instead of XML key-pair strings.
* `Certificate.SecurityLevel` reports the effective security level used by the server, including any soft-deprecation adjustment. Use `Certificate.OriginalSecurityLevel` to obtain the level declared in the certificate.

## Changes in PlayReady Device Porting Kit Version 4.9

### General Device Porting Kit changes

* Improved performance when retrieving device certificate information by reducing redundant certificate processing.
* Improved TEE context cache management.
* Added the `CrlDump` tool and source code for viewing revocation information. `CrlDump.exe` is also included in the PlayReady Certificate Request Kit.
* Updated `GenerateModelCert` to support the revised certificate metadata template schema while retaining support for legacy templates.
* Improved clock handling in the Test PK for more reliable License Server Time testing.
* Various bug fixes, build improvements, and security improvements.

### Device Porting Kit API changes

This is merely an overview. Refer to the API documentation provided in the associated code comments in the [PlayReady Device Porting Kit](/playready/overview/device-porting-kit) for more information.

The following TEE property was removed:

* `DRM_TEE_PROPERTY_REQUIRES_MINIMAL_REVOCATION_DATA`. The corresponding `fREQUIRES_MINIMAL_REVOCATION_DATA` field has also been removed from `DRM_DGP_TEE_PROPERTY_LIST_4_3`.
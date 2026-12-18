# Apple, Swift, and Xcode Boundary

## Apple PKI

Apple PKI publishes root and intermediate certificates, certificate revocation information, Certificate Policies, Certification Practice Statements, and audit references. Project trust decisions must validate the intended certificate purpose, chain, validity, revocation behavior, and applicable Apple policy. An Apple certificate does not by itself authorize an AegisAI action.

## Swift <img width="50" src="https://raw.githubusercontent.com/LuCIA-Trustworks-LLC/.Global-Strategy/refs/heads/main/Swift.jpg">

Swift is the preferred implementation language for the Apple-facing security, endpoint, traffic, and virtualization components. Swift is general-purpose and supports Apple platforms, Linux, and Windows. The upstream Swift project is distributed under Apache License 2.0 with a Runtime Library Exception; dependencies retain their own licenses.

Swift language safety reduces certain programming errors but is not proof of system security. Unsafe interfaces, C/C++ interoperability, concurrency, cryptography, network parsing, authorization, and data handling still require explicit review and tests.

The following Swift code demonstrates how to initialize a basic virtual machine configuration with custom CPU counts and memory allocation:

```swift
let configuration = VZVirtualMachineConfiguration()
configuration.cpuCount = 4
configuration.memorySize = 4 * 1024 * 1024 * 1024
configuration.bootLoader = VZEFIBootLoader()

try configuration.validate()
let virtualMachine = VZVirtualMachine(configuration: configuration)
```


## Xcode <img width="50" src="https://raw.githubusercontent.com/LuCIA-Trustworks-LLC/.Global-Strategy/refs/heads/main/Xcode.jpg">

Xcode is the Apple-platform development environment for building, testing, profiling, debugging, simulation, signing workflows, and distribution. Xcode Cloud may perform CI/CD builds and parallel tests under its service terms. 

Xcode Instruments can observe CPU, GPU, disk, memory, and performance behavior. These are measurement capabilities, not authorization or compliance decisions.

## Virtualization

Apple's Virtualization framework can support isolated macOS or Linux guest environments on compatible systems. A virtual machine is an isolation boundary with its own image provenance, patching, identity, network, storage, logging, and resource limits; it is not automatically trusted.

```swift
var isSupported: Bool { get }
```


## Storage boundary

Git is for reviewable source and small text evidence. Large datasets, VM images, model weights, build products, and raw telemetry must not enter ordinary Git history. Use an approved artifact/data store or Git LFS only after classification, retention, encryption, cost, access, provenance, and deletion requirements are defined. GitHub and Xcode are not treated as unlimited archival storage.

## HTTPS boundary

HTTPS protects transport when correctly configured; it does not establish business authorization. Certificate validation, hostname verification, modern TLS, key protection, revocation strategy, API authentication, replay defense, request binding, rate limits, and audit remain separate controls.

# NSRequiresNIAPTLSPackageVersion

A string that indicates the version to use for the NIAP Functional Package for TLS.

## Discussion

App Transport Security (ATS) allows you to further restrict default TLS client behavior to help meet requirements outlined by the United States government’s National Information Assurance Partnership (NIAP) Functional Package for Transport Layer Security.
This compliance mode is opt-in only and provides additional options to help developers create NIAP-compliant modes of operations for their apps.

The value of this key is a string, which can have the following values:

- `none`: Apply no additional requirements. This value results in the default ATS behavior.
- `FCP_v2.1`: Make your default client connections enforce additional requirements (described below) as specified in the [Functional Package for Transport Layer Security (TLS) Version 2.1](https://www.niap-ccevs.org/static_html/protection-profile/519/PKG_TLS_V2.1.html).
- `recommended`: Use the recommended version of the NIAP functional package for the operating system version your app is running on. Currently, this is equivalent to `FCP_v2.1`.

The `FCP_v2.1` value adds the following requirements on top of standard ATS:

- The client offers the same TLS 1.3 ciphersuites as the default ATS policy. For TLS 1.2, the client offers only perfect forward secret (using ECDHE), AES-GCM ciphersuites with a SHA-256 or greater pseudorandom function (PRF).
- The client no longer offers the signature algorithm `rsa_pkcs15_sha1`, as specified in [FCS_TLSC_EXT.1.4](https://www.niap-ccevs.org/static_html/protection-profile/519/PKG_TLS_V2.1.html#FCS_TLSC_EXT.1.4).
- The server’s certificate signature  must use a signature algorithm offered in the client hello, as defined in [RFC 8446 Section 4.2.3](https://datatracker.ietf.org/doc/html/rfc8446#section-4.2.3) and [RFC 5246 Section 7.4.2](https://datatracker.ietf.org/doc/html/rfc5246#section-7.4.2).
- TLS 1.2 connections must negotiate the Extended Master Secret extension, as specified in [RFC 7627](https://datatracker.ietf.org/doc/html/rfc7627).

Use this key to opt in to the compliance behavior globally, as shown in the following example.

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSRequiresNIAPTLSPackageVersion</key>
    <string>FCP_v2.1</string>
</dict>
```

You can use the [`NSExceptionRequiresNIAPTLSPackageVersion`](https://developer.apple.com/documentation/BundleResources/Information-Property-List/NSExceptionRequiresNIAPTLSPackageVersion) key within the [`NSExceptionDomains`](https://developer.apple.com/documentation/BundleResources/Information-Property-List/NSAppTransportSecurity/NSExceptionDomains) dictionary to carve out behavior exceptions for specific domains.

---

## Messaging a Web Extension's Native App

- Communicate between your Safari web extension and its       containing app.

# Overview

•	Note: This sample code project is associated with 
  WWDC20 session 10665: Meet Safari Web Extensions.

# Configure the Sample Code Project

Before you run the sample code project in Xcode:

1.	Open Safari and choose Develop > Allow Unsigned Extensions.
2.	In the project settings in Xcode, select the Native Messaging Demo target.
3.	Click the Signing & Capabilities tab.
4.	For Signing Certificate, choose Sign to Run Locally. (Leave Team set to None.)
5.	Repeat steps 3 and 4 for the Native Messaging Demo Extension target.

# Apple・Swift・Xcodeの適用範囲

SwiftとXcodeは、Apple向けクライアントの開発、ビルド、署名、
実機検証に使用します。

| 項目 | 運用 |
| --- | --- |
| クライアント | UI、端末連携、認可済みAPIへの接続を担当する |
| AegisAI | 操作の認可はKernel、認可後の実行はRuntimeが担当する |
| ビルドと署名 | 使用したXcodeの版、対象OS、検証結果を記録する |
| 認証情報 | APIキーや署名用の秘密情報は実行環境の秘密管理から供給する |

端末機能や外部連携を追加する変更では、必要な権限とデータの送信先をレビューします。


Copyright © 2025 Apple Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.




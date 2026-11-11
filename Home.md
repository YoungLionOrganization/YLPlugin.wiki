# YLPlugin Wiki

**0.1.3 additions:** [direct metadata-only reads](https://github.com/YoungLionOrganization/YLPlugin/wiki/Metadata-Only-Reads)
request only the 128-byte header and YLSpec frame. TOC, payload and signature
regions are not read. Discovery returns unverified metadata; validation and host
preflight remain separate. Python/npm now bundle the native CLI alongside the
core; Java/Kotlin supply a Java CLI entry point. See
[core/CLI installation and PATH behavior](https://github.com/YoungLionOrganization/YLPlugin/blob/main/docs/installation-cli.md).
These additions are available from 0.1.3.

YLPlugin is a standalone plugin container and a native SDK for inspecting,
building, validating and selecting components before a host activates them.
The container embeds YLSpec metadata and indexes its own resources. The core is
C++20 with a public C ABI, Node-API JavaScript/TypeScript bindings, JNI Java/Kotlin
bindings and a Python ctypes facade.

**SDK baseline: 0.1.3.** Container/profile
1.0, C ABI version 1, runtime ABI and the host application's API are independently
versioned. Original project material is LGPL-3.0-only.

## Start here

| Your goal | Read |
|---|---|
| Read a real package in a few minutes | [Getting Started](https://github.com/YoungLionOrganization/YLPlugin/wiki/Getting-Started) |
| Select packages/toolchains for your platform | [Installation and Builds](https://github.com/YoungLionOrganization/YLPlugin/wiki/Installation-and-Builds) |
| Understand the byte layout and metadata | [Container and Profile](https://github.com/YoungLionOrganization/YLPlugin/wiki/Container-and-Profile) |
| Author a portable data component | [Authoring Plugins](https://github.com/YoungLionOrganization/YLPlugin/wiki/Authoring-Plugins) |
| Build a host integration | [Host Integration](https://github.com/YoungLionOrganization/YLPlugin/wiki/Host-Integration) |
| Understand compatibility and grants | [Permissions and Preflight](https://github.com/YoungLionOrganization/YLPlugin/wiki/Permissions-and-Preflight) |
| Use a language SDK | [Python](https://github.com/YoungLionOrganization/YLPlugin/wiki/Python-SDK), [JS/TS](https://github.com/YoungLionOrganization/YLPlugin/wiki/JavaScript-and-TypeScript), [Java/Kotlin](https://github.com/YoungLionOrganization/YLPlugin/wiki/Java-and-Kotlin) |
| Authenticate or encrypt a package | [Signing and Encryption](https://github.com/YoungLionOrganization/YLPlugin/wiki/Signing-and-Encryption) |
| Run a command-line workflow | [CLI Cookbook](https://github.com/YoungLionOrganization/YLPlugin/wiki/CLI-Cookbook) |
| Integrate runtime lifecycle or Qt resources | [Runtime Adapters](https://github.com/YoungLionOrganization/YLPlugin/wiki/Runtime-Adapters), [Qt RCC and Migration](https://github.com/YoungLionOrganization/YLPlugin/wiki/Qt-RCC-and-Migration) |
| Investigate limits or performance | [Performance and Limits](https://github.com/YoungLionOrganization/YLPlugin/wiki/Performance-and-Limits) |
| Diagnose a failure | [Troubleshooting](https://github.com/YoungLionOrganization/YLPlugin/wiki/Troubleshooting), [FAQ](https://github.com/YoungLionOrganization/YLPlugin/wiki/FAQ) |
| Maintain the project | [Testing and Contributing](https://github.com/YoungLionOrganization/YLPlugin/wiki/Testing-and-Contributing), [Publishing](https://github.com/YoungLionOrganization/YLPlugin/wiki/Publishing-and-Maintenance) |
| Redistribute or rebuild the library | [Licensing and Sources](https://github.com/YoungLionOrganization/YLPlugin/wiki/Licensing-and-Sources) |
| Support development or join maintenance | [Support and Community](https://github.com/YoungLionOrganization/YLPlugin/wiki/Support-and-Community) |

## Architecture and authority

```mermaid
flowchart LR
    File[".ylplugin"] --> Core["C++20 core"]
    Core --> Metadata["YLSpec profile"]
    Core --> Resources["Indexed resources"]
    Core --> Bindings["C / Node-API / JNI / ctypes"]
    Metadata --> Policy["Host preflight and grants"]
    Resources --> Policy
    Policy --> Approval["Explicit host approval"]
    Approval --> Runtime["Selected runtime adapter"]
```

Opening, inspecting or validating a package does not execute plugin code. Hash
validation, signature trust, content decryption and permission grants answer
different questions. Native execution is not sandboxed. The host owns runtime
registration, API versions, budgets and decisions about reviewed publishers/code.

## What is available

The released language SDKs cover Linux x86_64/ARM64, macOS x86_64/ARM64 and
Windows x86_64. Python platform wheels include a native runtime; npm carries Node
prebuilds; Maven supplies Java, Kotlin and a native runtime JAR. Linux wheels
require glibc 2.39. Node 20+, Python 3.11+ and JVM 11+ are the language baselines.

The core supports indexed store/Zstd records, SHA256, Ed25519, AES-256-GCM,
host-scoped permissions, preflight and controlled POSIX extraction. Runtime
adapters implement data, approved native libraries and optional Qt RCC mounting.
WASM execution in the example is supplied explicitly by its Node host; there is
no automatic Python execution adapter, Android AAR, installer or dependency solver.

## 0.1.4 development and planned plugin front pages

The [catalog contract](https://github.com/YoungLionOrganization/YLPlugin/blob/main/docs/presentation-catalog.md) now has an experimental C++
declaration validator and schema on main. The source SDK is 0.1.4; installation
examples stay on release 0.1.3. Native/facade versions must match.


The [roadmap](https://github.com/YoungLionOrganization/YLPlugin/wiki/Roadmap) describes automatic icon/README/license/security file
selection, descriptor-only metadata and explicit reads of individual assets.
The [architecture proposal](https://github.com/YoungLionOrganization/YLPlugin/blob/main/docs/design/presentation-assets.md) uses the existing
container layout and explains stable locator generation. These are planned
features, distinct from the implemented metadata-only API.

## Evidence and document status

The 0.1.4 catalog foundation at `bb21a5fc6fe8df11d4467e4d0dfe815e9cc71bb8`
passed all thirteen [core](https://github.com/YoungLionOrganization/YLPlugin/actions/runs/42976535690)
and [SDK/package](https://github.com/YoungLionOrganization/YLPlugin/actions/runs/42976535599) jobs.
It includes 41 native declaration checks and 34 structural schema vectors.
These are development artifacts, not a 0.1.4 release.


Metadata discovery and bundled CLI implementation:
`e1b2ed7a8638e825cbdb9989c342276703405f36`. Its
[five-platform SDK and packaging CI](https://github.com/YoungLionOrganization/YLPlugin/actions/runs/42125664789)
passed all six jobs, including fresh wheel installs and actual npm/JVM package
checks. The [core workflow](https://github.com/YoungLionOrganization/YLPlugin/actions/runs/42125664950)
passed all seven jobs: four desktop platforms, sanitizers, fuzz and source-asset
packaging. Together the workflows passed all thirteen jobs.

Earlier performance and Unicode work at
`cca0c717309857d2223421e547b29bd4a077527e` passed all thirteen jobs across
[core CI](https://github.com/YoungLionOrganization/YLPlugin/actions/runs/41889748794)
and [SDK CI](https://github.com/YoungLionOrganization/YLPlugin/actions/runs/41889749475).
GitHub, PyPI and Maven 0.1.3 publication succeeded; npm is awaiting token permissions.
See the [publication record](https://github.com/YoungLionOrganization/YLPlugin/blob/main/docs/publishing.md#version-013-publication).

The Wiki is an explanatory guide. [The specification](https://github.com/YoungLionOrganization/YLPlugin/blob/main/docs/specification.md) and
[profile](https://github.com/YoungLionOrganization/YLPlugin/blob/main/docs/profile.md) define the normative byte/metadata contract. Versioned
Wiki sources live in `docs/wiki`; the main README links both guides and release evidence.

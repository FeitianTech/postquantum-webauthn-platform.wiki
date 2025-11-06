# Post-Quantum Cryptography Failures

<cite>
**Referenced Files in This Document**
- [server/server/pqc.py](file://server/server/pqc.py)
- [fido2/cose.py](file://fido2/cose.py)
- [fido2/features.py](file://fido2/features.py)
- [tests/test_mldsa_registration_authentication.py](file://tests/test_mldsa_registration_authentication.py)
- [server/server/attestation.py](file://server/server/attestation.py)
- [fido2/attestation/base.py](file://fido2/attestation/base.py)
- [fido2/attestation/packed.py](file://fido2/attestation/packed.py)
- [server/server/config.py](file://server/server/config.py)
- [prebuilt_liboqs/linux-x86_64/include/oqs/common.h](file://prebuilt_liboqs/linux-x86_64/include/oqs/common.h)
- [prebuilt_liboqs/linux-x86_64/include/oqs/oqsconfig.h](file://prebuilt_liboqs/linux-x86_64/include/oqs/oqsconfig.h)
- [prebuilt_liboqs/linux-x86_64/include/oqs/oqs.h](file://prebuilt_liboqs/linux-x86_64/include/oqs/oqs.h)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [System Architecture Overview](#system-architecture-overview)
3. [Core Components Analysis](#core-components-analysis)
4. [Common Failure Scenarios](#common-failure-scenarios)
5. [Diagnostic Tools and Techniques](#diagnostic-tools-and-techniques)
6. [Troubleshooting Workflows](#troubleshooting-workflows)
7. [Validation Testing Suite](#validation-testing-suite)
8. [Debug Logging Configuration](#debug-logging-configuration)
9. [Performance Considerations](#performance-considerations)
10. [Resolution Strategies](#resolution-strategies)

## Introduction

The post-quantum cryptography (PQC) implementation in this WebAuthn platform focuses on ML-DSA (Module-Lattice Digital Signature Algorithm) integration through the liboqs library. This document provides comprehensive guidance for diagnosing, understanding, and resolving PQC-related failures that commonly occur in production environments.

ML-DSA represents one of the leading candidates for post-quantum cryptography standardization, offering resistance against quantum computing attacks while maintaining reasonable performance characteristics. However, its integration presents unique challenges that require specialized troubleshooting approaches.

## System Architecture Overview

The PQC implementation follows a layered architecture that separates concerns between cryptographic operations, algorithm negotiation, and platform integration:

```mermaid
graph TB
subgraph "Application Layer"
WebApp[Web Application]
Server[Fido2Server]
end
subgraph "Crypto Abstraction Layer"
COSE[COSE Key Management]
PQC[PQC Detection & Selection]
Features[Feature Flags]
end
subgraph "LibOQS Integration Layer"
OQS[liboqs Bindings]
SigMech[Signature Mechanisms]
AlgNeg[Algorithm Negotiation]
end
subgraph "Platform Layer"
CertMgr[Certificate Management]
Attestation[Attestation Verification]
Logging[Debug Logging]
end
WebApp --> Server
Server --> COSE
COSE --> PQC
PQC --> Features
COSE --> OQS
OQS --> SigMech
PQC --> AlgNeg
Server --> CertMgr
CertMgr --> Attestation
Attestation --> Logging
```

**Diagram sources**
- [server/server/pqc.py](file://server/server/pqc.py#L1-L158)
- [fido2/cose.py](file://fido2/cose.py#L1-L1374)
- [server/server/attestation.py](file://server/server/attestation.py#L1-L200)

**Section sources**
- [server/server/pqc.py](file://server/server/pqc.py#L1-L158)
- [fido2/cose.py](file://fido2/cose.py#L1-L1374)

## Core Components Analysis

### PQC Algorithm Detection and Selection

The PQC detection system operates through a sophisticated mechanism that validates liboqs availability and enumerates supported algorithms:

```mermaid
flowchart TD
Start([Algorithm Detection Start]) --> LoadOQS["Load liboqs Module"]
LoadOQS --> OQSExists{"liboqs Available?"}
OQSExists --> |No| ImportError["Raise ImportError"]
OQSExists --> |Yes| GetMechs["Query Enabled Mechanisms"]
GetMechs --> MechFunc{"get_enabled_sig_mechanisms<br/>Available?"}
MechFunc --> |Yes| EnumMechs["Enumerate Mechanisms"]
MechFunc --> |No| FallbackMechs["Use Signature.algorithms"]
EnumMechs --> FilterPQC["Filter ML-DSA Algorithms"]
FallbackMechs --> FilterPQC
FilterPQC --> ValidateSupport["Validate Algorithm Support"]
ValidateSupport --> Success["Return Available IDs"]
ImportError --> ErrorMsg["Return Error Message"]
Success --> End([Detection Complete])
ErrorMsg --> End
```

**Diagram sources**
- [server/server/pqc.py](file://server/server/pqc.py#L22-L42)
- [server/server/pqc.py](file://server/server/pqc.py#L45-L83)

The core detection logic handles multiple scenarios including missing dependencies, version compatibility issues, and partial algorithm support configurations.

**Section sources**
- [server/server/pqc.py](file://server/server/pqc.py#L22-L83)

### COSE Key Encoding and Validation

The COSE (CBOR Object Signing and Encryption) implementation provides robust handling of ML-DSA keys with comprehensive error checking:

```mermaid
classDiagram
class CoseKey {
+verify(message, signature) void
+set_assertion_debug_data(auth_data, client_data) void
+_log_signature_debug(alg_label, msg_bytes, sig_bytes, pub_key_bytes) void
+from_cryptography_key(public_key) CoseKey
}
class MLDSA44 {
+ALGORITHM : -48
+_HASH_ALG : SHA256
+verify(message, signature) void
+from_cryptography_key(public_key) MLDSA44
}
class MLDSA65 {
+ALGORITHM : -49
+_HASH_ALG : SHA256
+verify(message, signature) void
+from_cryptography_key(public_key) MLDSA65
}
class MLDSA87 {
+ALGORITHM : -50
+_HASH_ALG : SHA256
+verify(message, signature) void
+from_cryptography_key(public_key) MLDSA87
}
CoseKey <|-- MLDSA44
CoseKey <|-- MLDSA65
CoseKey <|-- MLDSA87
```

**Diagram sources**
- [fido2/cose.py](file://fido2/cose.py#L879-L1005)

Each ML-DSA variant implements specific validation logic including parameter set verification, public key format checking, and signature structure validation.

**Section sources**
- [fido2/cose.py](file://fido2/cose.py#L879-L1005)

### Certificate-Based Attestation

The attestation system provides comprehensive ML-DSA certificate validation with fallback mechanisms:

```mermaid
sequenceDiagram
participant Client as Client Device
participant Server as WebAuthn Server
participant OQS as liboqs Library
participant Cert as Certificate Chain
Client->>Server : Registration Request
Server->>Server : Generate Challenge
Server->>Client : Challenge Response
Client->>Server : Attestation Object
Server->>Cert : Parse Certificate
Cert->>Server : Extract Public Key Info
Server->>Server : Verify OID Mapping
Server->>OQS : Initialize Signature Context
OQS->>Server : Algorithm Ready
Server->>OQS : Verify Certificate Signature
OQS->>Server : Verification Result
Server->>Server : Validate Trust Path
Server->>Client : Registration Response
```

**Diagram sources**
- [fido2/attestation/base.py](file://fido2/attestation/base.py#L122-L178)
- [server/server/attestation.py](file://server/server/attestation.py#L514-L633)

**Section sources**
- [fido2/attestation/base.py](file://fido2/attestation/base.py#L122-L178)
- [server/server/attestation.py](file://server/server/attestation.py#L514-L633)

## Common Failure Scenarios

### Algorithm Negotiation Failures

Algorithm negotiation failures typically manifest as:

1. **Missing liboqs Installation**: When the required Python bindings for liboqs are not installed
2. **Partial Algorithm Support**: When only some ML-DSA variants are available
3. **Version Compatibility Issues**: When the installed liboqs version doesn't support required features

**Symptom Patterns:**
- `RuntimeError: ML-DSA verification requires the 'oqs' package`
- `ImportError: oqs bindings are unavailable`
- Algorithm selection falling back to classical algorithms unexpectedly

### Signature Verification Errors

Signature verification failures often occur due to:

1. **Incorrect Parameter Sets**: Using mismatched ML-DSA parameter configurations
2. **Malformed Public Keys**: Improperly encoded or corrupted public key data
3. **Invalid Signature Structures**: Non-compliant signature formats

**Symptom Patterns:**
- `ValueError: Invalid ML-DSA signature`
- `ValueError: Missing ML-DSA public key`
- `ValueError: Unsupported ML-DSA parameter`

### liboqs Integration Problems

Integration issues commonly involve:

1. **Library Loading Failures**: Dynamic library loading problems
2. **Function Symbol Resolution**: Missing or incompatible function exports
3. **Memory Management Issues**: Resource cleanup and allocation problems

**Symptom Patterns:**
- `ImportError: cannot import name 'Signature' from 'oqs'`
- `OSError: liboqs library not found`
- `AttributeError: 'NoneType' has no attribute 'verify'`

**Section sources**
- [fido2/cose.py](file://fido2/cose.py#L55-L63)
- [fido2/cose.py](file://fido2/cose.py#L964-L1005)

## Diagnostic Tools and Techniques

### PQC Algorithm Detection Diagnostics

The diagnostic system provides comprehensive algorithm availability reporting:

```mermaid
flowchart TD
DetectAlgs["detect_available_pqc_algorithms()"] --> TryLoad["Try Load liboqs"]
TryLoad --> LoadSuccess{"Load Successful?"}
LoadSuccess --> |No| NoOQS["Return Empty Set + Error"]
LoadSuccess --> |Yes| EnumMechs["Enumerate Mechanisms"]
EnumMechs --> CheckSupport["Check Against Expected"]
CheckSupport --> AllPresent{"All Algorithms Present?"}
AllPresent --> |Yes| Success["Return Full Set + None"]
AllPresent --> |No| Missing["Identify Missing Algorithms"]
Missing --> BuildError["Build Error Message"]
BuildError --> PartialFail["Return Partial Set + Error"]
NoOQS --> End([Diagnostic Complete])
Success --> End
PartialFail --> End
```

**Diagram sources**
- [server/server/pqc.py](file://server/server/pqc.py#L45-L83)

### COSE Key Encoding Problem Diagnosis

COSE key validation employs multiple diagnostic layers:

1. **Format Validation**: Ensuring proper CBOR structure
2. **Parameter Verification**: Checking algorithm identifiers and parameters
3. **Public Key Extraction**: Validating key format and length
4. **Signature Structure Analysis**: Verifying signature encoding compliance

**Section sources**
- [fido2/cose.py](file://fido2/cose.py#L684-L724)
- [fido2/cose.py](file://fido2/cose.py#L184-L234)

### Feature Flag Configuration Analysis

The feature flag system provides controlled access to PQC functionality:

```mermaid
classDiagram
class _Feature {
-_enabled : Optional[bool]
-_name : str
-_desc : str
+enabled : bool
+require(state : bool) void
+warn() void
}
class FeatureNotEnabledError {
+message : str
}
_Feature --> FeatureNotEnabledError : raises
```

**Diagram sources**
- [fido2/features.py](file://fido2/features.py#L34-L97)

**Section sources**
- [fido2/features.py](file://fido2/features.py#L34-L97)

## Troubleshooting Workflows

### Initial Diagnosis Workflow

When encountering PQC-related issues, follow this systematic approach:

1. **Verify Dependencies**: Confirm liboqs installation and accessibility
2. **Check Algorithm Availability**: Validate supported ML-DSA variants
3. **Test Basic Functionality**: Perform simple signature operations
4. **Analyze Error Context**: Examine error messages and stack traces
5. **Review Configuration**: Verify feature flag settings

### liboqs Library Loading Troubleshooting

```mermaid
flowchart TD
Start([Start liboqs Troubleshooting]) --> CheckImport["Check 'import oqs'"]
CheckImport --> ImportError{"Import Error?"}
ImportError --> |Yes| CheckInstallation["Check Installation Status"]
ImportError --> |No| CheckFunctions["Check Function Availability"]
CheckInstallation --> PipInstall["pip install python-fido2-webauthn-test[pqc]"]
PipInstall --> CheckFunctions
CheckFunctions --> FuncAvailable{"Functions Available?"}
FuncAvailable --> |No| CheckVersion["Check liboqs Version"]
FuncAvailable --> |Yes| CheckSymbols["Check Symbol Resolution"]
CheckVersion --> RebuildLiboqs["Rebuild with ML-DSA Support"]
RebuildLiboqs --> CheckSymbols
CheckSymbols --> SymbolOK{"Symbols Resolved?"}
SymbolOK --> |No| CheckLibraryPath["Check Library Path"]
SymbolOK --> |Yes| Success["liboqs Working"]
CheckLibraryPath --> FixPath["Fix LD_LIBRARY_PATH"]
FixPath --> Success
Success --> End([Troubleshooting Complete])
```

**Diagram sources**
- [server/server/pqc.py](file://server/server/pqc.py#L25-L42)

### CBOR Encoding Problem Resolution

For CBOR-related issues, implement these validation steps:

1. **Structure Validation**: Verify CBOR object integrity
2. **Parameter Consistency**: Ensure algorithm parameter alignment
3. **Key Format Compliance**: Validate public key encoding standards
4. **Signature Format Verification**: Check signature structure correctness

**Section sources**
- [fido2/cose.py](file://fido2/cose.py#L130-L234)
- [fido2/cose.py](file://fido2/cose.py#L684-L724)

### Fallback Mechanism Activation

The system implements graceful degradation when PQC features are unavailable:

```mermaid
sequenceDiagram
participant App as Application
participant PQC as PQC Module
participant Fallback as Fallback Handler
participant Logger as Logger
App->>PQC : Request PQC Operation
PQC->>PQC : Check liboqs Availability
PQC->>Logger : Log Algorithm Selection
alt liboqs Unavailable
PQC->>Fallback : Activate Fallback
Fallback->>Logger : Log Fallback Activation
Fallback->>App : Return Classical Algorithm
else liboqs Available
PQC->>PQC : Execute PQC Operation
PQC->>App : Return PQC Result
end
```

**Diagram sources**
- [server/server/pqc.py](file://server/server/pqc.py#L131-L156)

**Section sources**
- [server/server/pqc.py](file://server/server/pqc.py#L131-L156)

## Validation Testing Suite

The test suite provides comprehensive validation of ML-DSA functionality:

### End-to-End Registration and Authentication Tests

The test framework validates complete ML-DSA workflows:

```mermaid
sequenceDiagram
participant Test as Test Suite
participant Server as Fido2Server
participant Mock as Mock Objects
participant Validator as Signature Validator
Test->>Server : Register Begin
Server->>Mock : Generate Challenge
Test->>Mock : Create Credential
Test->>Server : Register Complete
Server->>Validator : Validate Signature
Validator->>Test : Verification Result
Test->>Server : Authenticate Begin
Server->>Mock : Generate Assertion
Test->>Mock : Stub Verify Method
Test->>Server : Authenticate Complete
Server->>Test : Authentication Result
```

**Diagram sources**
- [tests/test_mldsa_registration_authentication.py](file://tests/test_mldsa_registration_authentication.py#L25-L116)

### Multi-Variant Testing Coverage

The test suite covers all supported ML-DSA variants:

| Algorithm Variant | COSE ID | Public Key Length | Signature Length |
|-------------------|---------|-------------------|------------------|
| ML-DSA-44 | -48 | 1312 bytes | 2420 bytes |
| ML-DSA-65 | -49 | 1952 bytes | 3293 bytes |
| ML-DSA-87 | -50 | 2592 bytes | 4595 bytes |

**Section sources**
- [tests/test_mldsa_registration_authentication.py](file://tests/test_mldsa_registration_authentication.py#L18-L24)

## Debug Logging Configuration

### Enabling Debug Logging for Cryptographic Operations

Configure comprehensive logging for PQC operations:

```python
# Enable debug logging for PQC operations
import logging
from server.server import app

# Configure logger level
app.logger.setLevel(logging.DEBUG)

# Enable specific PQC debug categories
logging.getLogger('fido2.cose').setLevel(logging.DEBUG)
logging.getLogger('server.server.pqc').setLevel(logging.DEBUG)
logging.getLogger('server.server.attestation').setLevel(logging.DEBUG)
```

### Algorithm Selection Logging

The system provides detailed algorithm selection logging:

```mermaid
flowchart LR
Stage[Registration/Auth Stage] --> CheckAlg{Algorithm Type?}
CheckAlg --> |PQC| PQCLoad["Log PQC Algorithm Usage"]
CheckAlg --> |Classical| ClassicLoad["Log Classical Algorithm Usage"]
PQCLoad --> LogEntry["INFO: Using post-quantum algorithm ML-DSA-65 (COSE -49) during registration"]
ClassicLoad --> LogEntry2["INFO: Using classical algorithm ES256 (COSE -7) during authentication"]
```

**Diagram sources**
- [server/server/pqc.py](file://server/server/pqc.py#L131-L156)

### Signature Debug Information

The COSE key implementation provides comprehensive debug output:

```mermaid
flowchart TD
VerifyCall[verify() Called] --> ExtractData["Extract Message, Signature, Public Key"]
ExtractData --> LogDebug["Log Debug Information"]
LogDebug --> PrintAuthData["Print Authenticator Data"]
PrintAuthData --> PrintClientData["Print Client Data JSON"]
PrintClientData --> PrintMessage["Print Message Bytes"]
PrintMessage --> PrintSignature["Print Signature Bytes"]
PrintSignature --> PrintPublicKey["Print Public Key Bytes"]
PrintPublicKey --> Complete[Debug Output Complete]
```

**Diagram sources**
- [fido2/cose.py](file://fido2/cose.py#L761-L785)

**Section sources**
- [server/server/pqc.py](file://server/server/pqc.py#L131-L156)
- [fido2/cose.py](file://fido2/cose.py#L761-L785)

## Performance Considerations

### Algorithm Performance Characteristics

ML-DSA algorithms exhibit different performance profiles:

| Algorithm Variant | Key Generation | Signature Creation | Signature Verification |
|-------------------|----------------|-------------------|----------------------|
| ML-DSA-44 | Fast | Moderate | Fast |
| ML-DSA-65 | Moderate | Slow | Moderate |
| ML-DSA-87 | Slow | Very Slow | Slow |

### Memory Usage Patterns

PQC operations require careful memory management:

1. **Key Storage**: Large public/private key pairs
2. **Signature Buffers**: Variable-length signature structures
3. **Certificate Chains**: Hierarchical certificate validation
4. **Temporary Buffers**: Algorithm-specific intermediate data

### Optimization Strategies

1. **Pre-allocation**: Reserve memory for large operations
2. **Batch Processing**: Group multiple operations
3. **Resource Pooling**: Reuse expensive initialization
4. **Lazy Loading**: Defer expensive operations until needed

## Resolution Strategies

### Dependency Management

Ensure proper dependency installation:

```bash
# Install PQC-enabled dependencies
pip install python-fido2-webauthn-test[pqc]

# Verify liboqs installation
python -c "import oqs; print(oqs.get_enabled_sig_mechanisms())"
```

### Configuration Validation

Verify system configuration:

1. **Environment Variables**: Check `LD_LIBRARY_PATH` for liboqs
2. **Python Path**: Ensure proper module discovery
3. **Feature Flags**: Confirm PQC features are enabled
4. **Logging Configuration**: Verify debug output settings

### Recovery Procedures

When failures occur, implement these recovery steps:

1. **Graceful Degradation**: Fall back to classical algorithms
2. **Error Reporting**: Collect comprehensive diagnostic information
3. **State Cleanup**: Proper resource deallocation
4. **Retry Logic**: Implement exponential backoff for transient failures

### Monitoring and Alerting

Establish monitoring for PQC operations:

1. **Availability Metrics**: Track algorithm detection success rates
2. **Performance Indicators**: Monitor operation timing
3. **Error Rates**: Track failure frequencies by category
4. **Resource Usage**: Monitor memory and CPU consumption

**Section sources**
- [server/server/pqc.py](file://server/server/pqc.py#L45-L83)
- [fido2/cose.py](file://fido2/cose.py#L55-L63)
# FIDO2 Protocol Implementation

<cite>
**Referenced Files in This Document**
- [fido2/ctap2/__init__.py](file://fido2/ctap2/__init__.py)
- [fido2/webauthn.py](file://fido2/webauthn.py)
- [fido2/cbor.py](file://fido2/cbor.py)
- [fido2/ctap.py](file://fido2/ctap.py)
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py)
- [fido2/ctap2/bio.py](file://fido2/ctap2/bio.py)
- [fido2/ctap2/pin.py](file://fido2/ctap2/pin.py)
- [fido2/ctap2/blob.py](file://fido2/ctap2/blob.py)
- [fido2/ctap2/config.py](file://fido2/ctap2/config.py)
- [fido2/ctap2/extensions.py](file://fido2/ctap2/extensions.py)
- [fido2/hid/base.py](file://fido2/hid/base.py)
- [tests/test_ctap2.py](file://tests/test_ctap2.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Architecture Overview](#architecture-overview)
3. [CTAP2 Command Set](#ctap2-command-set)
4. [CBOR Encoding/Decoding](#cbor-encodingdecoding)
5. [WebAuthn Data Model](#webauthn-data-model)
6. [Extension Support](#extension-support)
7. [Protocol Flows](#protocol-flows)
8. [Error Handling](#error-handling)
9. [Authenticator State Management](#authenticator-state-management)
10. [Hardware vs Software Authenticators](#hardware-vs-software-authenticators)
11. [Implementation Details](#implementation-details)
12. [Testing and Validation](#testing-and-validation)

## Introduction

The FIDO2/CTAP2 protocol implementation provides a comprehensive framework for implementing WebAuthn standards in Python. This implementation supports both software and hardware authenticators through a unified interface, offering complete CTAP2 command coverage, CBOR-based message encoding, and extensive extension support.

The implementation is designed around the FIDO Alliance's Client-to-Authenticator Protocol (CTAP2) specification, providing robust support for modern authentication scenarios including biometric enrollment, PIN/UV authentication, large blob storage, and authenticator configuration.

## Architecture Overview

The FIDO2 implementation follows a layered architecture that separates concerns between protocol handling, data modeling, and transport mechanisms.

```mermaid
graph TB
subgraph "Application Layer"
WebAuthn[WebAuthn API]
Extensions[Extension Handlers]
end
subgraph "Protocol Layer"
CTAP2[CTAP2 Base]
Commands[CTAP2 Commands]
CBOR[CBOR Encoder/Decoder]
end
subgraph "Transport Layer"
HID[HID Transport]
Platform[Platform Devices]
Hardware[Hardware Authenticators]
end
subgraph "Data Layer"
WebAuthnData[WebAuthn Data Models]
Attestation[Attestation Objects]
AuthenticatorData[Authenticator Data]
end
WebAuthn --> CTAP2
Extensions --> CTAP2
CTAP2 --> Commands
Commands --> CBOR
Commands --> HID
HID --> Platform
HID --> Hardware
WebAuthnData --> Attestation
WebAuthnData --> AuthenticatorData
CTAP2 --> WebAuthnData
```

**Diagram sources**
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L210-L634)
- [fido2/webauthn.py](file://fido2/webauthn.py#L1-L687)
- [fido2/cbor.py](file://fido2/cbor.py#L1-L197)

**Section sources**
- [fido2/ctap2/__init__.py](file://fido2/ctap2/__init__.py#L28-L40)
- [fido2/webauthn.py](file://fido2/webauthn.py#L46-L687)

## CTAP2 Command Set

The implementation provides comprehensive support for all major CTAP2 commands, organized into functional categories for ease of use and maintenance.

### Core Commands

| Command | Purpose | Implementation |
|---------|---------|----------------|
| `MAKE_CREDENTIAL` | Register new credentials | [`make_credential()`](file://fido2/ctap2/base.py#L365-L418) |
| `GET_ASSERTION` | Authenticate using existing credentials | [`get_assertion()`](file://fido2/ctap2/base.py#L419-L462) |
| `GET_INFO` | Retrieve authenticator capabilities | [`get_info()`](file://fido2/ctap2/base.py#L293-L298) |
| `CLIENT_PIN` | Manage PIN/UV authentication | [`client_pin()`](file://fido2/ctap2/base.py#L300-L331) |
| `RESET` | Erase all credentials and PIN | [`reset()`](file://fido2/ctap2/base.py#L350-L363) |
| `GET_NEXT_ASSERTION` | Retrieve additional assertions | [`get_next_assertion()`](file://fido2/ctap2/base.py#L464-L469) |

### Advanced Commands

| Command | Purpose | Implementation |
|---------|---------|----------------|
| `BIO_ENROLLMENT` | Biometric enrollment management | [`bio_enrollment()`](file://fido2/ctap2/base.py#L517-L563) |
| `CREDENTIAL_MGMT` | Resident credential management | [`credential_mgmt()`](file://fido2/ctap2/base.py#L483-L516) |
| `LARGE_BLOBS` | Large blob storage operations | [`large_blobs()`](file://fido2/ctap2/base.py#L582-L608) |
| `CONFIG` | Authenticator configuration | [`config()`](file://fido2/ctap2/base.py#L610-L630) |

```mermaid
sequenceDiagram
participant Client as "Client Application"
participant CTAP2 as "CTAP2 Handler"
participant Device as "Authenticator Device"
participant CBOR as "CBOR Encoder"
Client->>CTAP2 : make_credential(rp, user, params)
CTAP2->>CBOR : encode command data
CBOR-->>CTAP2 : CBOR encoded payload
CTAP2->>Device : send_cbor(MAKE_CREDENTIAL, data)
Device-->>CTAP2 : CBOR response
CTAP2->>CBOR : decode response
CBOR-->>CTAP2 : decoded data
CTAP2-->>Client : AttestationResponse
```

**Diagram sources**
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L365-L418)
- [fido2/cbor.py](file://fido2/cbor.py#L170-L197)

**Section sources**
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L218-L230)
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L365-L418)

## CBOR Encoding/Decoding

The CBOR (Concise Binary Object Representation) implementation provides efficient binary serialization for CTAP2 messages, supporting the subset of CBOR types required for FIDO2 functionality.

### Supported Types

The implementation supports the following CBOR types:

| Type Category | Support Level | Description |
|---------------|---------------|-------------|
| Primitive Types | Full | Boolean, integers, text strings, byte strings |
| Collection Types | Full | Arrays, maps/dictionaries |
| Extended Types | Partial | Custom types for specific FIDO2 use cases |

### Encoding Process

```mermaid
flowchart TD
Start([Input Data]) --> TypeCheck{Determine Type}
TypeCheck --> |Boolean| BoolEncode[Dump Boolean]
TypeCheck --> |Integer| IntEncode[Dump Integer]
TypeCheck --> |String| TextEncode[Dump Text]
TypeCheck --> |Bytes| BytesEncode[Dump Bytes]
TypeCheck --> |Mapping| DictEncode[Dump Dictionary]
TypeCheck --> |Sequence| ListEncode[Dump List]
BoolEncode --> Serialize[Serialize to Bytes]
IntEncode --> Serialize
TextEncode --> Serialize
BytesEncode --> Serialize
DictEncode --> Serialize
ListEncode --> Serialize
Serialize --> Output([CBOR Byte String])
```

**Diagram sources**
- [fido2/cbor.py](file://fido2/cbor.py#L97-L104)
- [fido2/cbor.py](file://fido2/cbor.py#L170-L176)

### Decoding Process

The decoding process handles CBOR deserialization with validation for canonical form compliance:

```mermaid
flowchart TD
Input([CBOR Bytes]) --> Header[Parse Header Byte]
Header --> TypeClass{Type Class}
TypeClass --> |0| IntDecode[Load Integer]
TypeClass --> |1| NIntDecode[Load Negative Integer]
TypeClass --> |2| BytesDecode[Load Bytes]
TypeClass --> |3| TextDecode[Load Text]
TypeClass --> |4| ArrayDecode[Load Array]
TypeClass --> |5| MapDecode[Load Map]
TypeClass --> |7| BoolDecode[Load Boolean]
IntDecode --> Validate[Validate Canonical Form]
NIntDecode --> Validate
BytesDecode --> Validate
TextDecode --> Validate
ArrayDecode --> Validate
MapDecode --> Validate
BoolDecode --> Validate
Validate --> Output([Decoded Object])
```

**Diagram sources**
- [fido2/cbor.py](file://fido2/cbor.py#L159-L168)
- [fido2/cbor.py](file://fido2/cbor.py#L178-L197)

**Section sources**
- [fido2/cbor.py](file://fido2/cbor.py#L46-L197)

## WebAuthn Data Model

The WebAuthn data model implementation provides comprehensive support for all WebAuthn specification data structures, enabling seamless integration with web applications.

### Core Data Structures

#### PublicKeyCredentialCreationOptions

The creation options define the parameters for registering new credentials:

| Parameter | Type | Purpose |
|-----------|------|---------|
| `rp` | `PublicKeyCredentialRpEntity` | Relying party information |
| `user` | `PublicKeyCredentialUserEntity` | User identity information |
| `challenge` | `bytes` | Cryptographic challenge |
| `pub_key_cred_params` | `Sequence[PublicKeyCredentialParameters]` | Accepted key types |
| `timeout` | `Optional[int]` | Operation timeout |
| `exclude_credentials` | `Optional[Sequence[PublicKeyCredentialDescriptor]]` | Credentials to exclude |
| `authenticator_selection` | `Optional[AuthenticatorSelectionCriteria]` | Authenticator preferences |
| `attestation` | `Optional[AttestationConveyancePreference]` | Attestation preference |
| `extensions` | `Optional[Mapping[str, Any]]` | Extension parameters |

#### PublicKeyCredentialRequestOptions

Authentication options for verifying existing credentials:

| Parameter | Type | Purpose |
|-----------|------|---------|
| `challenge` | `bytes` | Cryptographic challenge |
| `timeout` | `Optional[int]` | Operation timeout |
| `rp_id` | `Optional[str]` | Relying party identifier |
| `allow_credentials` | `Optional[Sequence[PublicKeyCredentialDescriptor]]` | Allowed credentials |
| `user_verification` | `Optional[UserVerificationRequirement]` | Verification requirement |
| `extensions` | `Optional[Mapping[str, Any]]` | Extension parameters |

### Authenticator Data Structure

The authenticator data encapsulates authentication metadata:

```mermaid
classDiagram
class AuthenticatorData {
+bytes rp_id_hash
+FLAG flags
+int counter
+Optional~AttestedCredentialData~ credential_data
+Optional~Mapping~ extensions
+is_user_present() bool
+is_user_verified() bool
+is_backup_eligible() bool
+is_backed_up() bool
+is_attested() bool
+has_extension_data() bool
}
class FLAG {
UP : 0x01
UV : 0x04
BE : 0x08
BS : 0x10
AT : 0x40
ED : 0x80
}
class AttestedCredentialData {
+Aaguid aaguid
+bytes credential_id
+CoseKey public_key
+create(aaguid, cred_id, pubkey) AttestedCredentialData
+unpack_from(data) Tuple~AttestedCredentialData, bytes~
}
AuthenticatorData --> FLAG
AuthenticatorData --> AttestedCredentialData
```

**Diagram sources**
- [fido2/webauthn.py](file://fido2/webauthn.py#L160-L276)
- [fido2/webauthn.py](file://fido2/webauthn.py#L82-L144)

**Section sources**
- [fido2/webauthn.py](file://fido2/webauthn.py#L535-L555)
- [fido2/webauthn.py](file://fido2/webauthn.py#L557-L576)

## Extension Support

The implementation provides comprehensive support for WebAuthn extensions, enabling advanced authentication scenarios beyond basic credential management.

### Available Extensions

#### Biometric Enrollment (`bio.py`)

Supports fingerprint enrollment and management:

| Feature | Capability |
|---------|------------|
| Enrollment | Multi-sample fingerprint capture |
| Template Management | CRUD operations on fingerprint templates |
| Sensor Information | Device capability discovery |
| Feedback | Real-time capture quality feedback |

#### PIN/UV Authentication (`pin.py`)

Provides secure authentication mechanisms:

| Protocol Version | Features |
|------------------|----------|
| PIN Protocol v1 | Basic PIN authentication |
| PIN Protocol v2 | Enhanced security with HKDF |

#### Large Blob Storage (`blob.py`)

Enables storage of arbitrary data associated with credentials:

| Operation | Purpose |
|-----------|---------|
| Read | Retrieve stored data |
| Write | Store new data |
| Delete | Remove existing data |
| Encryption | AES-GCM encryption with AEAD |

#### Authenticator Configuration (`config.py`)

Allows runtime configuration of authenticator behavior:

| Setting | Control |
|---------|---------|
| Enterprise Attestation | Enable/disable enterprise attestation |
| Always UV | Require user verification for assertions |
| PIN Length Policy | Configure minimum PIN requirements |

```mermaid
classDiagram
class ExtensionProcessor {
<<abstract>>
+permissions ClientPin.PERMISSION
+prepare_inputs(pin_token) dict
+prepare_outputs(response, pin_token) dict
}
class RegistrationExtensionProcessor {
+prepare_inputs(pin_token) dict
+prepare_outputs(response, pin_token) dict
}
class AuthenticationExtensionProcessor {
+prepare_inputs(selected, pin_token) dict
+prepare_outputs(response, pin_token) dict
}
class HmacSecretExtension {
+NAME "hmac-secret"
+is_supported(ctap) bool
+make_credential(ctap, options, protocol) Processor
+get_assertion(ctap, options, protocol) Processor
}
class LargeBlobExtension {
+NAME "largeBlobKey"
+is_supported(ctap) bool
+make_credential(ctap, options, protocol) Processor
+get_assertion(ctap, options, protocol) Processor
}
ExtensionProcessor <|-- RegistrationExtensionProcessor
ExtensionProcessor <|-- AuthenticationExtensionProcessor
ExtensionProcessor <|-- HmacSecretExtension
ExtensionProcessor <|-- LargeBlobExtension
```

**Diagram sources**
- [fido2/ctap2/extensions.py](file://fido2/ctap2/extensions.py#L48-L116)
- [fido2/ctap2/extensions.py](file://fido2/ctap2/extensions.py#L253-L371)

**Section sources**
- [fido2/ctap2/bio.py](file://fido2/ctap2/bio.py#L44-L355)
- [fido2/ctap2/pin.py](file://fido2/ctap2/pin.py#L63-L444)
- [fido2/ctap2/blob.py](file://fido2/ctap2/blob.py#L86-L222)
- [fido2/ctap2/config.py](file://fido2/ctap2/config.py#L39-L126)

## Protocol Flows

The implementation supports complete authentication workflows from registration through authentication, with proper error handling and state management.

### Registration Flow

```mermaid
sequenceDiagram
participant Client as "Client Application"
participant Server as "Web Server"
participant Authenticator as "Authenticator"
participant Extensions as "Extension Handlers"
Client->>Server : Begin Registration
Server-->>Client : PublicKeyCredentialCreationOptions
Client->>Authenticator : make_credential(options)
Authenticator->>Extensions : Process Extensions
Extensions-->>Authenticator : Extension Results
Authenticator-->>Client : AttestationResponse
Client->>Server : Send Attestation
Server->>Server : Verify Attestation
Server-->>Client : Registration Complete
```

**Diagram sources**
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L365-L418)
- [fido2/ctap2/extensions.py](file://fido2/ctap2/extensions.py#L277-L324)

### Authentication Flow

```mermaid
sequenceDiagram
participant Client as "Client Application"
participant Server as "Web Server"
participant Authenticator as "Authenticator"
participant Extensions as "Extension Handlers"
Client->>Server : Begin Authentication
Server-->>Client : PublicKeyCredentialRequestOptions
Client->>Authenticator : get_assertion(options)
Authenticator->>Extensions : Process Extensions
Extensions-->>Authenticator : Extension Results
Authenticator-->>Client : AssertionResponse
Client->>Server : Send Assertion
Server->>Server : Verify Assertion
Server-->>Client : Authentication Complete
```

**Diagram sources**
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L419-L462)
- [fido2/ctap2/extensions.py](file://fido2/ctap2/extensions.py#L325-L371)

**Section sources**
- [tests/test_ctap2.py](file://tests/test_ctap2.py#L219-L249)

## Error Handling

The implementation provides comprehensive error handling through the CTAP2 error code system, with proper mapping to Python exceptions.

### Error Categories

| Category | Range | Examples |
|----------|-------|----------|
| Success | 0x00 | Operation completed successfully |
| Client Errors | 0x01-0x06 | Invalid parameters, timeouts |
| Authenticator Errors | 0x21-0x40 | User verification required, PIN errors |
| Vendor Errors | 0xF0-0xFF | Device-specific errors |

### Status Code Mapping

```mermaid
flowchart TD
CTAPError[CTAP Error Code] --> Success{Success?}
Success --> |0x00| SuccessOp[Operation Successful]
Success --> |Other| ErrorType{Error Type}
ErrorType --> |0x01-0x06| ClientError[Client Error]
ErrorType --> |0x21-0x40| AuthError[Authenticator Error]
ErrorType --> |0xF0-0xFF| VendorError[Vendor Error]
ClientError --> ClientException[CtapError.ERR]
AuthError --> AuthException[CtapError.ERR]
VendorError --> VendorException[CtapError.ERR]
```

**Diagram sources**
- [fido2/ctap.py](file://fido2/ctap.py#L111-L182)

### Error Handling Patterns

The implementation follows consistent error handling patterns:

```python
# Example error handling pattern
try:
    response = ctap.make_credential(...)
except CtapError as e:
    if e.code == CtapError.ERR.PIN_INVALID:
        # Handle PIN authentication failure
        pass
    elif e.code == CtapError.ERR.USER_ACTION_TIMEOUT:
        # Handle timeout scenarios
        pass
    else:
        # Handle other errors
        raise
```

**Section sources**
- [fido2/ctap.py](file://fido2/ctap.py#L111-L182)

## Authenticator State Management

The implementation manages authenticator state through the Info object and maintains counters for operation tracking.

### State Components

| Component | Purpose | Management |
|-----------|---------|------------|
| Capabilities | Supported features | Retrieved via GET_INFO |
| Counters | Operation tracking | Incremented per operation |
| Permissions | Access control | Managed via PIN/UV tokens |
| Configuration | Runtime settings | Modified via CONFIG command |

### Counter Handling

Authenticator counters track operation history and prevent replay attacks:

```mermaid
stateDiagram-v2
[*] --> Initialized
Initialized --> Registration : make_credential()
Registration --> Assertion : get_assertion()
Assertion --> Registration : make_credential()
Assertion --> Assertion : get_next_assertion()
Assertion --> Reset : reset()
Reset --> Initialized : All data cleared
note right of Registration : Counter++ for each credential
note right of Assertion : Counter++ for each assertion
```

**Diagram sources**
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L178-L186)

**Section sources**
- [fido2/ctap2/base.py](file://fido2/ctap2/base.py#L68-L116)

## Hardware vs Software Authenticators

The implementation supports both hardware and software authenticators through a unified HID transport layer.

### Transport Abstraction

```mermaid
classDiagram
class CtapHidConnection {
<<abstract>>
+read_packet() bytes
+write_packet(data) void
+close() void
}
class FileCtapHidConnection {
+handle int
+descriptor HidDescriptor
+read_packet() bytes
+write_packet(data) void
+close() void
}
class WinCtapHidConnection {
+device_handle HANDLE
+read_packet() bytes
+write_packet(data) void
+close() void
}
class MacCtapHidConnection {
+io_service IOHIDDeviceRef
+read_packet() bytes
+write_packet(data) void
+close() void
}
CtapHidConnection <|-- FileCtapHidConnection
CtapHidConnection <|-- WinCtapHidConnection
CtapHidConnection <|-- MacCtapHidConnection
```

**Diagram sources**
- [fido2/hid/base.py](file://fido2/hid/base.py#L50-L80)

### Platform Support

| Platform | Implementation | Features |
|----------|----------------|----------|
| Windows | WinCtapHidConnection | Native HID API |
| macOS | MacCtapHidConnection | IOHIDManager |
| Linux | LinuxCtapHidConnection | libudev |
| FreeBSD | FreeBSDCtapHidConnection | HIDAPI |
| OpenBSD | OpenBsdCtapHidConnection | HIDAPI |
| NetBSD | NetBSDCtapHidConnection | HIDAPI |

**Section sources**
- [fido2/hid/base.py](file://fido2/hid/base.py#L50-L135)

## Implementation Details

### Security Considerations

The implementation incorporates multiple security layers:

1. **Cryptographic Protocols**: Support for multiple PIN/UV protocols with strong encryption
2. **Input Validation**: Comprehensive validation of all inputs and responses
3. **Secure Memory Handling**: Proper cleanup of sensitive data
4. **Canonical CBOR**: Strict validation of CBOR encoding

### Performance Optimizations

| Optimization | Benefit | Implementation |
|--------------|---------|----------------|
| Lazy Loading | Reduced memory usage | On-demand parsing |
| Batch Operations | Improved throughput | Bulk operations for large blobs |
| Connection Pooling | Reduced latency | Reuse of transport connections |
| Compression | Bandwidth savings | ZLIB compression for large blobs |

### Extensibility

The modular design enables easy extension:

```python
# Custom extension example
class CustomExtension(Ctap2Extension):
    NAME = "custom-extension"
    
    def is_supported(self, ctap):
        return self.NAME in ctap.info.extensions
    
    def make_credential(self, ctap, options, pin_protocol):
        # Custom registration logic
        pass
    
    def get_assertion(self, ctap, options, pin_protocol):
        # Custom authentication logic
        pass
```

**Section sources**
- [fido2/ctap2/extensions.py](file://fido2/ctap2/extensions.py#L118-L148)

## Testing and Validation

The implementation includes comprehensive test coverage through the test suite.

### Test Coverage Areas

| Test Area | Coverage | Purpose |
|-----------|----------|---------|
| Protocol Commands | All CTAP2 commands | Functional testing |
| Error Conditions | All error scenarios | Robustness testing |
| Extension Support | All extensions | Feature validation |
| Transport Layer | All platforms | Cross-platform compatibility |
| Data Validation | Input/output validation | Security testing |

### Test Execution

Tests can be executed using the standard Python testing framework:

```bash
# Run CTAP2 tests
python -m unittest tests.test_ctap2

# Run extension tests
python -m unittest tests.test_bioenroll
python -m unittest tests.test_clientpin
python -m unittest tests.test_largeblobs
```

**Section sources**
- [tests/test_ctap2.py](file://tests/test_ctap2.py#L1-L360)
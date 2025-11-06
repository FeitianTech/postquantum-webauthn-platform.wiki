# Post-Quantum WebAuthn Platform

> Build and evaluate WebAuthn authentication flows with post-quantum resilience.

## Start Here
- [Project Overview](Project-Overview) — understand the platform goals, architecture, and scope.
- [Installation & Setup](Installation-&-Setup) — bootstrap a local environment in minutes.
- [Technology Stack & Dependencies](Technology-Stack-&-Dependencies) — review language, framework, and tooling decisions.
- [Developer Guide](Developer-Guide) — align on coding standards, workflows, and contribution expectations.
- [Testing Strategy](Testing-Strategy) — learn how the project validates protocol and cryptographic changes.

## Architecture & Cryptography
- [Core Architecture](Core-Architecture) and [System Overview](System-Overview) describe how components interact across the stack.
- [Data Flow Architecture](Data-Flow-Architecture) and [Component Interaction Model](Component-Interaction-Model) map request lifecycles end to end.
- [Design Patterns and Abstractions](Design-Patterns-and-Abstractions) covers the guiding principles behind shared modules.
- [Post-Quantum Cryptography Implementation](Post-Quantum-Cryptography-Implementation) details PQC integration, with deep dives into [ML DSA Algorithm Integration](ML-DSA-Algorithm-Integration) and [PQC Algorithm Detection and Selection](PQC-Algorithm-Detection-and-Selection).
- [Security and Performance Considerations](Security-and-Performance-Considerations) curates PQC-specific risk guidance alongside platform-wide [Security Considerations](Security-Considerations).

## Implementation Tracks
### Authentication & Protocol
- [FIDO2 Protocol Implementation](FIDO2-Protocol-Implementation) and supporting [CTAP2 Commands](CTAP2-Commands).
- Flow guides for [Authentication Flows](Authentication-Flows), [Simple Authentication Interface](Simple-Authentication-Interface), and [Advanced Authentication Interface](Advanced-Authentication-Interface).
- Capability references for [Authenticator Configuration](Authenticator-Configuration), [PIN_UV Authentication](PIN_UV-Authentication), [Large Blob Storage](Large-Blob-Storage), and [Extension Support](Extension-Support).

### Server Platform
- [Server Implementation](Server-Implementation) and [Flask Application Structure](Flask-Application-Structure) explain the runtime topology.
- [Route Handlers](Route-Handlers), [Shared Utilities & General Endpoints](Shared-Utilities-&-General-Endpoints), and [Configuration Management](Configuration-Management) document server behavior.

### Frontend Platform
- [Frontend Implementation](Frontend-Implementation) and [JavaScript Architecture](JavaScript-Architecture) frame browser-side responsibilities.
- UI and state are covered in [Template Structure](Template-Structure), [CSS Styling System](CSS-Styling-System), [UI Components](UI-Components), [UI Interaction Utilities](UI-Interaction-Utilities), and [State Management System](State-Management-System).
- [Shared Client Utilities](Shared-Client-Utilities), [Form Handling and Input Validation](Form-Handling-and-Input-Validation), and [Local Storage Implementation](Local-Storage-Implementation) focus on operational tooling.
- [Client Interfaces](Client-Interfaces) and [Client Integration](Client-Integration) guide embedding with external applications.

### Metadata Service (MDS)
- Start with [Metadata Service (MDS) Integration](Metadata-Service-(MDS)-Integration) and [MDS Integration](MDS-Integration).
- Deep-dives include [MDS3 Implementation](MDS3-Implementation), [MDS Data Loading and Caching](MDS-Data-Loading-and-Caching), [MDS Filtering and Search](MDS-Filtering-and-Search), and [Custom Metadata Management](Custom-Metadata-Management).
- Operational guides: [MDS Snapshot Update Process](MDS-Snapshot-Update-Process), [MDS UI State Management](MDS-UI-State-Management), and [MDS Validation Errors](MDS-Validation-Errors).

### Storage & Data
- [Storage & Persistence](Storage-&-Persistence), [Storage Backend](Storage-Backend), and [Credential Artifacts Management](Credential-Artifacts-Management).
- Cloud, session, and schema coverage: [Google Cloud Storage Integration](Google-Cloud-Storage-Integration), [Session Metadata Store](Session-Metadata-Store), and [Data Schemas](Data-Schemas).
- Encoding references: [Data Encoding & Transformation](Data-Encoding-&-Transformation), [Data Encoding Utilities](Data-Encoding-Utilities), and [CBOR Encoding_Decoding](CBOR-Encoding_Decoding).

### Cross-Platform & HID
- Platform-specific notes for [Cross Platform Support](Cross-Platform-Support), [Linux HID Implementation](Linux-HID-Implementation), [macOS HID Implementation](macOS-HID-Implementation), [Windows HID Implementation](Windows-HID-Implementation), and [BSD HID Implementations](BSD-HID-Implementations).
- Transport diagnostics: [HID Transport Layer](HID-Transport-Layer) and [HID Communication Failures](HID-Communication-Failures).

## Reference & Support
- [API Reference](API-Reference) consolidates endpoint contracts, with dedicated sections for [Server Endpoints](Server-Endpoints), [Simple Authentication Flow Endpoints](Simple-Authentication-Flow-Endpoints), [Advanced Configuration Flow Endpoints](Advanced-Configuration-Flow-Endpoints), and [General Application Endpoints](General-Application-Endpoints).
- Resilience resources: [Deployment & Operations](Deployment-&-Operations), [Troubleshooting](Troubleshooting), [FIDO2 Error Handling](FIDO2-Error-Handling), [Client Errors](Client-Errors), and [WebAuthn Specific Errors](WebAuthn-Specific-Errors).
- Terminology: [Glossary & References](Glossary-&-References).

---

Use the sidebar to drill into any topic, or jump directly into the areas above for curated entry points. Every guide now opens without redundant reference blocks so you can focus on the material that matters.

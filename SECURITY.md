# Security Policy

## Architectural Security Model

**BIGF Executive Search & Runtime Simulator** is a client-side interactive control-plane and 3D WebGL simulation (`index.html`, `engine-3d.html`) illustrating deterministic runtime governance under the **Business Impact Governance Framework (BIGF v3.0)**.

- **Client-Side Execution:** All simulations run locally in the browser without external backend dependencies or telemetry collection.
- **Demonstrated Control Mechanics:** Models deterministic telemetry trust evaluation ($\theta < 0.8000$), cryptographic Ed25519 proof verification, and fail-closed `403 HARD HALT` transitions.

## Reporting a Vulnerability

If you discover a security flaw or client-side vulnerability in the simulator files, please report it responsibly via GitHub Issues or contact the maintainer directly.

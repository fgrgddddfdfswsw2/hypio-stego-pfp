# Hypio PFP Engine & LSB Steganography Verifier

Client-side generative avatar mixer with built-in cryptographic trait DNA hashing (`SHA-256`) and Least Significant Bit (LSB) steganography for image integrity verification.

🔗 **Live Demo:** `https://github.io`

## Security & Architecture Features
- **Cryptographic Trait DNA (`SHA-256`)**: Computes a real-time deterministic hash of the active trait configuration using the browser's native Web Crypto API.
- **LSB Steganography Engine**: Embeds a hidden binary payload (`HYPIO_SEC::DNA_<hash>::TS_<timestamp>`) into the Least Significant Bit of the Blue RGB channel upon PNG export without visual distortion.
- **Integrity Verifier**: Extracts and validates embedded LSB metadata from uploaded PNG files to detect tampering, re-compression, or unauthorized modifications.
- **Zero-Dependency Client Rendering**: Pure HTML5 Canvas layer composition with asynchronous asset preloading and strict coordinate mapping.

## Threat Model & Security Limitations
Because canvas rendering and LSB payload embedding occur entirely client-side, an attacker with DevTools access can inspect, modify, or bypass the signing logic before export. 

In a production environment, mitigation requires:
1. Offloading image composition and signing to a trusted backend service.
2. Replacing plaintext metadata strings with asymmetric cryptographic signatures (e.g., `Ed25519` or `ECDSA`) verified against a public key.

## Tech Stack
- **Frontend**: Vanilla HTML5, CSS3, JavaScript (ES6+), HTML5 Canvas API, Web Crypto API
- **Asset Pipeline**: Python (`Pillow`) for automated alpha-channel extraction and dimension normalization

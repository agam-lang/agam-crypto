# agam-crypto

> Cryptography primitives for Agam — hashing, encryption, signing, TLS, and secure random.

[![CI](https://github.com/agam-lang/agam-crypto/actions/workflows/ci.yml/badge.svg)](https://github.com/agam-lang/agam-crypto/actions)
[![License: MIT/Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

## Overview

`agam-crypto` provides safe, auditable cryptographic primitives for Agam. Designed with misuse resistance — APIs guide developers toward secure defaults while offering expert-level control when needed.

## Features

### Hashing
- SHA-2 (SHA-256, SHA-384, SHA-512), SHA-3, BLAKE3
- HMAC, HKDF, PBKDF2, Argon2id

### Symmetric Encryption
- AES-256-GCM, ChaCha20-Poly1305
- Authenticated encryption with associated data (AEAD)

### Asymmetric Encryption
- RSA (OAEP, PSS), Ed25519, X25519
- ECDSA (P-256, P-384), ECDH

### Digital Signatures
- Ed25519, RSA-PSS, ECDSA
- Certificate creation and verification

### TLS
- TLS 1.3 client and server
- Certificate management, ACME support

### Secure Random
- Cryptographically secure random number generation
- Secure token and UUID generation

## Quick Start

```agam
import crypto

fn main():
    # Hashing
    let hash = crypto.sha256("Hello, Agam!")
    print(hash.hex())

    # Password hashing
    let hashed = crypto.argon2id.hash("my_password")
    assert crypto.argon2id.verify("my_password", hashed)

    # Symmetric encryption
    let key = crypto.random_bytes(32)
    let encrypted = crypto.aes_gcm.encrypt(key, "secret message")
    let decrypted = crypto.aes_gcm.decrypt(key, encrypted)

    # Digital signatures
    let (private_key, public_key) = crypto.ed25519.keygen()
    let signature = crypto.ed25519.sign(private_key, "document")
    assert crypto.ed25519.verify(public_key, "document", signature)

    # Secure random
    let token = crypto.random_hex(32)
    let uuid = crypto.uuid4()
```

## Security

- Constant-time comparisons to prevent timing attacks
- Automatic zeroization of sensitive memory
- No unsafe code in the public API
- Regular security audits planned

## License

MIT / Apache 2.0

# Cryptography Labs

University cryptography laboratory works — classical and modern algorithms, cryptanalysis, and practical validation.

**Author:** Abdulatif Yusupov  
**Direction:** Cybersecurity Engineering  
**Universities:** Fergana State Technical University → UPJS (Košice, Slovakia)

---

## Overview

This repository contains implementations and analysis of cryptographic algorithms studied in university coursework. Focus is on understanding how classical and modern schemes work, how they break, and how they should be used correctly.

## Labs

| File | Description |
|------|-------------|
| `Lab1_Cryptography_Yusupov_A.ipynb` | Classical substitution ciphers (monoalphabetic, affine, polygraphic, Atbash) |
| `Lab2_Vigenere_Shift_Yusupov_A.py` | Vigenère and shift cipher implementations |
| `Lab3_Cryptography_Yusupov_A.ipynb` | LFSR-based stream ciphers + Berlekamp-Massey cryptanalysis |
| `Lab4_Cryptography_Yusupov_A.ipynb` | Stream & block cipher validation (RC4, ChaCha20, ChaCha20-Poly1305, DES) + avalanche effect |
| `Lab5_Cryptography_Yusupov_A.ipynb` | Padding schemes, mode-of-operation analysis (ECB/CBC/CFB/OFB/CTR), AEAD (AES-GCM, CCM, EAX, SIV) |
| `Lab6_Cryptography_Yusupov_A.ipynb` | Hash functions (MD5, SHA-1/224, RIPEMD, etc.), avalanche effect analysis, HMAC (RFC 2104 & RFC 4231) |
| `Lab7_Cryptography_Yusupov_A.ipynb` | RSA decryption + Shamir's three-pass protocol |
| `Lab8_Cryptography_Yusupov_A.ipynb` | Finding generator of ℤ*ₚ, ElGamal encryption/decryption, elliptic curve order computation |
| `Lab9_Cryptography_Yusupov_A.ipynb` | DSA digital signatures (key generation, signing, verification with SHA-256) |
| `Lab10_Cryptography_Yusupov_A.ipynb` | Shamir's Secret Sharing: (k,n)-threshold for PIN + hierarchical weighted shares for safe deposit |

## Topics covered

- Classical substitution and polyalphabetic ciphers
- Affine and polygraphic cipher analysis
- Linear Feedback Shift Registers (LFSR)
- Stream cipher cryptanalysis (Berlekamp-Massey)
- Known-plaintext attacks
- Modern stream/block cipher test vectors
- Avalanche effect analysis
- Padding schemes (PKCS#7, ISO 7816, X.923)
- Block cipher modes of operation
- Authenticated Encryption with Associated Data (AEAD)
- Cryptographic hash functions and their properties
- HMAC construction and RFC test vectors
- RSA and Shamir three-pass protocol
- Discrete logarithm / generator finding in ℤ*ₚ
- ElGamal public-key encryption
- Elliptic curve point counting (order of Eₚ(a, b))
- DSA digital signatures
- Shamir's Secret Sharing (threshold + hierarchical/weighted schemes)

## Requirements

```bash
pip install pycryptodome sympy cryptography
```

- Python 3.x
- Jupyter Notebook / JupyterLab

## Note

Educational repository for coursework purposes only.

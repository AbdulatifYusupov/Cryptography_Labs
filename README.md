# Cryptography Labs

This repository contains a series of university cryptography laboratory exercises focused on both classical and modern cryptographic algorithms. The work explores theoretical concepts, practical implementations, and attack/validation techniques commonly covered in cybersecurity and cryptography coursework.

## Overview

The labs in this repository cover:

- Classical ciphers and substitution techniques
- Vigenère and shift cipher implementations
- Stream cipher design and cryptanalysis
- Linear Feedback Shift Registers (LFSR)
- Block cipher behavior and mode-of-operation analysis
- Padding schemes and implementation pitfalls
- Authentication and AEAD constructions
- Test vectors and avalanche effect analysis

## Repository contents

| File | Description |
|------|-------------|
| `Lab1_Cryptography_Yusupov_A.ipynb` | Classical substitution ciphers, including monoalphabetic, affine, polygraphic, and Atbash schemes |
| `Lab2_Vigenere_Shift_Yusupov_A.py` | Python implementations of Vigenère and shift ciphers |
| `Lab3_Cryptography_Yusupov_A.ipynb` | LFSR-based stream cipher analysis and Berlekamp-Massey-related cryptanalysis |
| `Lab4_Cryptography_Yusupov_A.ipynb` | Validation of stream and block ciphers using known vectors, including RC4, ChaCha20, ChaCha20-Poly1305, DES, and avalanche-effect tests |
| `Lab5_Cryptography_Yusupov_A.ipynb` | Block cipher padding modes, error propagation across modes, and modern AEAD schemes such as AES-GCM, CCM, EAX, and SIV |
| `Lab7_Cryptography_Yusupov_A.ipynb` | Additional cryptography work included in the coursework collection |

## Topics covered

- Classical substitution ciphers
- Affine and polygraphic cipher analysis
- Vigenère and shift ciphers
- Linear Feedback Shift Registers (LFSR)
- Stream cipher cryptanalysis
- Known-plaintext attack techniques
- Modern stream and block cipher validation
- Avalanche effect analysis
- Block cipher padding modes (PKCS#7, ISO 7816, X.923)
- CBC/ECB/OFB/CFB/CTR/OpenPGP mode behavior
- Authenticated Encryption with Associated Data (AEAD)

## Requirements

To run the notebooks and scripts in this repository, install:

- Python 3.x
- Jupyter Notebook or JupyterLab
- `pycryptodome` (or `pycryptodomex`)

Install the required dependency with:

```bash
pip install pycryptodome
```

## Usage

1. Clone the repository.
2. Open the Jupyter notebooks in JupyterLab or Jupyter Notebook.
3. Run the cells in order to reproduce the laboratory work.
4. For the Python script, execute it directly with Python:

```bash
python Lab2_Vigenere_Shift_Yusupov_A.py
```

## Author

Abdulatif Yusupov
Cybersecurity Engineering

## Note

This repository is intended for educational and coursework purposes, demonstrating practical implementations and analysis of cryptographic algorithms.

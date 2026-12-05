Lab 03: SHA-256 and Four-Leaf Merkle Trees

Introduction

This lab demonstrates the SHA-256 cryptographic hash function and Four-Leaf Merkle Trees using Python.

Objectives

- Understand SHA-256 hashing.
- Generate hash digests using Python.
- Observe the Avalanche Effect.
- Verify hashes using Linux sha256sum.
- Construct a Four-Leaf Merkle Tree.
- Understand how changing data affects the Merkle Root.

Technologies Used

- Python 3
- Google Colab
- Linux
- GitHub

Lab Implementation

1. SHA-256 Hashing

Generated a SHA-256 hash for the sample text: Certificate: C-001.

2. Linux Verification

Compared the Python-generated hash with Linux sha256sum.

3. Avalanche Effect

Changed one character in the original text and observed the difference in hash bits.

4. Four-Leaf Merkle Tree

Used four transactions:

1. issue C-001
2. issue C-002
3. revoke C-001
4. issue C-003

5. Merkle Root

Combined transaction hashes to generate intermediate hashes and the final Merkle Root.

6. Transaction Modification

Modified one transaction and generated a new Merkle Root to observe the change.

Files Included

- Lab_03_Solved_Python_Code.py
- hash_sample.txt
- README.md

How to Run

python Lab_03_Solved_Python_Code.py

Verify the file:

sha256sum hash_sample.txt

Expected Results

- Python and Linux SHA-256 hashes match.
- One-character change produces a different hash.
- Four Merkle leaves are generated.
- Editing a transaction changes the Merkle Root.
- Program displays a PASS message.

Conclusion

This lab explains SHA-256 hashing, the Avalanche Effect, Linux hash verification, and Four-Leaf Merkle Tree construction.


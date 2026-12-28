# Introduction to Cryptology — My Notes

**Platform:** LetsDefend
**Status:** Completed on December 28, 2026, including the final quiz

## Lessons completed

- Introduction to Cryptology
- Basic Concepts of Cryptology
- Types of Cryptography
- Symmetric Algorithms
- Historical Ciphers
- Objectives of Cryptography
- Random Number Generators
- Base64 Encoding/Decoding
- Hash Functions
- Digital Signatures
- SSL/TLS Protocol
- Cryptographic Attacks
- Final quiz

## Key ideas I learned

### Encryption basics

- **Plaintext** is readable data; **ciphertext** is the encrypted, unreadable form.
- **Symmetric encryption** uses the same key to encrypt and decrypt. It is fast, but the key must be shared safely.
- **Asymmetric encryption** uses a key pair: a public key anyone can know, and a private key that must stay secret.
- **Encoding is not encryption.** Encoding (for example Base64) only changes the format and anyone can reverse it. It gives no secrecy.

### Hash functions

- A hash function turns data of any size into a fixed-size fingerprint called a hash.
- Hashing is one-way: you cannot turn a hash back into the original data.
- Hashes are used for **integrity**: if even one byte of a file changes, its hash changes completely.
- **MD5** produces a 128-bit hash, but it is old and weak because collisions (two different inputs with the same hash) can be created. Stronger hashes like SHA-256 are preferred today.
- For a defender, comparing a file's hash against a known-good hash is a quick way to check whether it was tampered with, and known malicious hashes are used as indicators in investigations.

### Digital signatures

- A digital signature proves who created something and that it was not changed afterwards.
- Signing uses the signer's **private key**; anyone can verify with the matching **public key**.
- Signed executables help defenders check whether a program really came from its publisher and whether it was modified after signing.
- An unsigned or wrongly signed program on a company system is a reason to investigate.

### Cryptographic attacks

- Weak or old methods can be broken: a Caesar cipher, which shifts letters by a fixed number, falls quickly to **brute-force** (trying every key) or **letter frequency analysis**.
- Randomness quality matters for keys; predictable random numbers make encryption breakable.
- Modern protection comes from strong, current standards, for example TLS 1.3 for encrypted web traffic (HTTPS).
- For a defender, seeing old or weak cryptography in traffic or software is a finding worth reporting.

## My takeaway

Cryptology is the reason defenders can trust some things and question others: hashes prove a file did not change, signatures prove who made it, and encryption keeps data private. Knowing which tool gives which protection makes investigations much clearer.

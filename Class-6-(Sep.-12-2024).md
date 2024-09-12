Asymmetric Cryptographic Algorithms (aka Public Key Cryptography)
* Symmetric has issue with making / distributing / maintaining secure keys
* Asymmetric uses two mathematically related keys- public and private
* Each party has a public key and a private key. They use their public key to encrypt and the receiver uses their private key + the other party's public key to decrypt

Digital Signature Algorithm (DSA) creates a digital signature which can do the following:
* Verify sender, prevent sender from disowning the message, verify identity

File encryption:
* Used to en/decrypt files one by one
* Third party tools: GNU Privacy Guard (GnuPG), AxCrypt, Folder Lock, and VeraCrypt
* Microsoft Windows Encrypting File System (EFS) is integrated into Windows commercial versions
* Full-disk encryption (FDE) protects all data on a hard drive (Ex: Bitlocker)
* Volume-level encryption protects a volume, which is a section / partition of a drive

Attacks on Cryptography:
* Collision Attack: Attempt to find two input strings of a hash function that provide the same result
* Birthday Attack: 
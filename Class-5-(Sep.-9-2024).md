Stenography
* Hides data
* Image, audio, video file can contain hidden message embedded in the file
* Done by dividing data and hiding in unused portions of the file
* Common scheme is to hide data in the file header that describes the file, between sections of metadata

---

Cryptography: Practice of scrambling data so it cant be read easily
* Transposition: Each letter is rearranged
* Substitution: Each letter is replaced

* Plaintext: Normal text
* Ciphertext: Unreadable scrambled data, output of encryption
* Cleartext: Unencrypted data that is not meant to be encrypted

Key: Password to encrypt or decrypt. Mathematical value entered into the algorithm to produce ciphertext, or vice versa.

Benefits:
* Confidentiality: Ensures only authorized parties can view it
* Integrity: Ensures information is correct and unaltered
* Authentication: Ensures sender can be verified
* Nonrepudiation: Proves a user performed an action
* Obfuscation: Making something unclear

* Stream Cipher: Takes one character and replaces it with another
* Block Cipher: Manipulates entire blocks of plaintext at a time

Hash algorithm: Creates a unique fingerprint for a set of data which represents the contents. One way. Check if hash has been changed, if it has, file has been changed.

Symmetric Encryption: Same key is used to encrypt and decrypt
* Blowfish
* Twofish

Asymmetric Encryption: Different keys are used
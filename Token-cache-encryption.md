# Token cache encryption

Discord requires an authentication **token** for all API calls. It can be obtained from a special API call using and **email** and a **password**, but to reduce strain on the servers the Discord devs said that tokens should be cached if possible. I'm using the following encryption scheme to securely store the token on the disk without it or the password being readable, and the token only being readable if you have the password:

## Encrypting the token
1. Two cryptographically random salt values are generated, `verify_salt` and `encrypt_salt`, both 32 bytes long.
2. Using PBKDF2 (300,000 iterations) with a SHA256 digest HMAC and the `verify_salt`, the password is hashed and saved as `password_hash`.
3. A 256-bit encryption key is generated using PBKDF2 (300,000 iterations as well) with a SHA1 HMAC and the `encrypt_salt`.
4. A cryptographically random AES-256 IV is generated and saved as `iv`.
5. The token is encrypted using AES-256 with the encryption key and the `iv`.
6. The two salts, the `password_hash`, the `iv` and the encrypted token are stored in a JSON file (encoded with base64).

## Decrypting the token
1. The JSON file is opened and base64 decoded.
2. The same PBKDF2 SHA256 HMAC hash as before is generated from the password and `verify_salt`. If it doesn't match the stored `password_hash`, then the decryption will be terminated.
3. The encryption key is generated from the password and the stored `encrypt_salt` using the same method as before.
4. Decrypt the stored encrypted token using the generated key and the stored `iv`.
5. Check whether the token is correct by making a test API call.

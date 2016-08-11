The actual implementation of RC4, not visible to users. Instead, use [`rc4_encrypt`](https://github.com/jaskamiin/Crypto/wiki/rc4_encrypt) or [`rc4_decrypt`](https://github.com/jaskamiin/Crypto/wiki/rc4_encrypt).

## Definition
`static char* rc4(const char* message, const char* key, bool encrypted);`

## Parameters
`message` : The message to be encrypted/decrypted.

`key` : the key to use for the process

`encrypted` : `true` to encrypt `message`, `false` to decrypt `message`.

## Return value
 
The encrypted/decrypted string.
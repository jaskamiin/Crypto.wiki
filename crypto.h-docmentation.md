
## RC4

The `rc4` implementation contains both encryption (`rc4_encrypt`) and decryption (`rc4_encrypt`) functions. Both functions work exactly the same, and are very straightforward. Both are effectively aliases for the actual implementation, `rc4`.

Replace "XX" with "en" or "de" for encryption/decryption.

### `char* rc4_XXcrypt(const char* message, const char* key)`
**Parameters**:
* `message` : the message to be encrypted/decrypted
* `key` : the key to use for the process

**Return value**:
 
The encrypted/decrypted string.
  
**Example**:

```C
char* encrypted = rc4_encrypt("Hello, World!", "1234567890");
char* decrypted = rc4_decrypt(encrypted, "1234567890");
```


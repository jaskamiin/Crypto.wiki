# rc4_encrypt
`char* rc4_XXcrypt(const char* message, const char* key)`


## Parameters
* `message` : the message to be encrypted/decrypted
* `key` : the key to use for the process

## Return value
 
The encrypted/decrypted string.
  
## Example

```C
char* encrypted = rc4_encrypt("Hello, World!", "1234567890");
char* decrypted = rc4_decrypt(encrypted, "1234567890");
```

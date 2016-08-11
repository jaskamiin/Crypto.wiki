Used to specify encryption to `rc4`, as opposed to decryption.

## Definition
`char* rc4_encrypt(const char* message, const char* key);`

## Parameters
`message` : 
The message to be encrypted/decrypted

`key` : the key to use for the process

## Return value
 
The encrypted/decrypted string.
  
## Example

```C
#include ""

char* encrypted = rc4_encrypt("Hello, World!", "1234567890");
char* decrypted = rc4_decrypt(encrypted, "1234567890");
```

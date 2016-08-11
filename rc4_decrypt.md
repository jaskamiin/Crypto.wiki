Used to specify decryption to `rc4`, as opposed to [encryption](https://github.com/jaskamiin/Crypto/wiki/rc4_encrypt).

## Definition
`char* rc4_decrypt(const char* message, const char* key);`

## Parameters
`message` : The message to be decrypted.

`key` : the key to use for the process

## Return value
 
The decrypted string.
  
## Example

```C
#include "crypto.h"

int main()
{
    char* encrypted = rc4_encrypt("Hello, World!", "1234567890");
    char* decrypted = rc4_decrypt(encrypted, "1234567890");

    printf("Encrypt 'Hello, World!' with key '1234567890':\n\t%s\n", encrypted);
    printf("The encrypted string %s actually contains the message:\n\t'%s'\n", decrypted);

    free(encrypted);
    free(decrypted);

    return 0;
}
```

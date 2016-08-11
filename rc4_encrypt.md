Used to specify encryption to `rc4`, as opposed to [decryption](https://github.com/jaskamiin/Crypto/wiki/rc4_decrypt).

## Definition
`char* rc4_encrypt(const char* message, const char* key);`

## Parameters
`message` : The message to be encrypted

`key` : the key to use for the process

## Return value
 
The encrypted string.
  
## Example

```C
#include "crypto.h"

int main()
{
    char* encrypted = rc4_encrypt("Hello, World!", "1234567890");

    printf("Encrypting 'Hello, World!' with key '1234567890' gives:\n\t'%s'\n", encrypted);

    free(encrypted);

    return 0;
}
```

Output: 

```
Encrypting 'Hello, World!' with key '1234567890' gives:
    8249996D37763216ABfB750D29
```

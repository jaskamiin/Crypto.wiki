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
    //Message encrypted using key '1234567890'
    char* message = "8249996D37763216ABfB750D29";

    char* decrypted = rc4_decrypt(message, "1234567890");

    printf("The encrypted string %s actually contains the message:\n\t'%s'\n", decrypted);

    free(decrypted);

    return 0;
}
```

Output: 

```
The encrypted string %s actually contains the message:
    'Hello, World!'
```

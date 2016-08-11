## General Information


### How to Install or Compile
* Download executable from `rc4/bin/` and place in system PATH
* Or compile by hand:
  * Use makefile included (not tested yet)
  * GCC (tested): `$ gcc -std=c99 -O3 -o rc4 -Wall -Wextra -pedantic argutils.c rc4.c`

### Using the command
Usage: `$ rc4 -m message -k key [-o outputFile] [-d -h] `

Required switches:
* `-m`: Message on which to use cipher. Can be:
  * a filename, like `-m messageToEncrypt.txt`. So far only supports .txt format.
  * explicitly given, like `-m Please Encrypt this Message for me boss`. 
* `-k`: Specify the key to use for encryption. Can be:
  * a filename, like `-k test_key.key`. So far only supports .txt and .key format.
  * explicitly given, like `-k A key for your thoughts, sir.`

Optional:
* `-d` : Specify to decrypt the message instead of (default) encrypt
* `-o` : Specify output file. If left out, default is a file called `out` (no extension) in current directory.
* `-h` : Output will be printed to console instead of a file

### Examples
* `$ rc4 -m Encrypt this message. -k mykey -o outfile.txt`
* `$ rc4 -k TiXsd32UooF8xiu -m message.txt`
* `$ rc4 -k keyfile.key -m message.txt -o output.txt`
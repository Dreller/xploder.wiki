> **Please, feel free to [create an issue](https://github.com/Dreller/xploder/issues/new?labels=suggestion) to suggest enhancements to protect or deconstruct the file !**

This first edition of `xploder` deconstruct a file like that:
1. If a `key` is provided to the `boom()` function, the file is encrypted using:
   * openSSL AES-256-CBC
   * Initialization Vector of the key, transformed by `crypt` and hashed sha3-512.
1. The file is then exploded in _n_ parts by the `split` command.

At this point, even if you have one part of the file, you cannot do anything with it: you have to rebuild the whole file and decrypt it using the same key and sequence of hashes.

Of course, the reversal function `rebuild()` do the reverse operation.
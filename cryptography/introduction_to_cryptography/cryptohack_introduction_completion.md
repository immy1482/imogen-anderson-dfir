### ୨୧ Introduction to CryptoHack ୨୧

**COURSE COMPLETED** ♡

⋆‧°𓏲ּ𝄢 ⋆˚꩜｡.𖥔 ݁ ˖
------------------------------------------------------------------------

## ✧ Course details

  --------------------- ---------------------------------------
  **Platform**          [CryptoHack](https://cryptohack.org/)
  **Course**            Introduction to CryptoHack
  **Status**            Completed ✓
  **Completion date**   1 December 2026
  **Focus**             Cryptography fundamentals and Python
  --------------------- ---------------------------------------

## 𖥔 ݁ ˖ What I worked through

During this introduction, I explored the foundations of representing,
converting and manipulating data, then used those ideas to solve
practical XOR challenges.

-   **ASCII and character encoding** --- converting characters into
    their numerical representations and back again.
-   **Hexadecimal encoding** --- understanding how bytes can be
    represented as hex, and decoding hex strings into bytes.
-   **Integer and byte conversion** --- converting large integers back
    into byte strings.
-   **XOR fundamentals** --- learning how bitwise XOR works on binary
    values and character data.
-   **XOR properties** --- using commutativity, associativity, identity
    and self-inverse properties to reason about encryption.
-   **Recovering XOR-encrypted data** --- using known information and
    brute force to investigate ciphertext.
-   **Repeating-key XOR** --- using a known plaintext prefix to help
    recover a repeating key and decrypt a message.

## ⋆˚꩜｡ Python toolkit

Some of the Python functions and libraries I used along the way:

  -----------------------------------------------------------------------
  Function / library                  What it does
  ----------------------------------- -----------------------------------
  `ord()`                             Converts a character into its
                                      Unicode code point.

  `chr()`                             Converts an integer into its
                                      corresponding character.

  `bytes.fromhex()`                   Converts a hexadecimal string into
                                      bytes.

  `.hex()`                            Converts bytes into a hexadecimal
                                      string.

  `bytes_to_long()`                   Converts bytes into a long integer.

  `long_to_bytes()`                   Converts an integer into bytes.

  `^`                                 Performs a bitwise XOR operation.

  `Crypto.Util.number`                PyCryptodome utilities for number
                                      and byte conversions.

  `pwn.xor()`                         Pwntools helper for XORing data.
  -----------------------------------------------------------------------

## ✧ Key things I learned

-   Encoded data is not necessarily encrypted data. Encoding changes its
    representation; encryption uses a key to protect information.
-   Bytes can be represented in different ways, including hexadecimal
    and large decimal integers.
-   XOR is reversible when the same key is applied again.
-   A known plaintext prefix can reveal the corresponding part of an XOR
    key.
-   A short single-byte key can be tested with brute force.
-   Python is useful for automating cryptography challenges and handling
    byte-level operations.

## ♡ A little reflection

This course gave me a first practical introduction to cryptography
through small, hands-on challenges. I got to practise using Python to
convert between characters, bytes, hexadecimal and integers, as well as
experiment with XOR encryption and decryption.

I also became more comfortable working with byte strings, importing
cryptography-related libraries and breaking a problem down into smaller
steps rather than trying to guess the answer.

**Big takeaway:** understanding how data is represented is an important
first step towards understanding how it can be protected, encrypted and
recovered.

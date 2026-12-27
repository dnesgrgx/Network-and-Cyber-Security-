# Title: Implementation of Caesar Cipher

# Objectives

- To understand the concept of a monoalphabetic substitution cipher.
- To implement the Caesar Cipher using Python.
- To perform encryption and decryption using a fixed shift value.
- To understand the use of modular arithmetic in cryptography.

 # Theory

The Caesar Cipher is one of the simplest and oldest encryption techniques. It is a type of monoalphabetic substitution cipher in which each character of the plaintext is replaced by another character at a fixed position in the English alphabet.

In this cipher, a numerical value called the shift key is used to shift each alphabet character. For example, if the shift value is 3, the letter A becomes D, B becomes E, and so on.

The encryption and decryption processes are performed using modular arithmetic.

Encryption Formula:

C = (P + K) mod 26

Decryption Formula:

P = (C - K) mod 26

Where:

* P = Position of plaintext character.
* C = Position of ciphertext character.
* K = Fixed shift key.
* 26 = Total number of letters in the English alphabet.

# Procedure

1. First, two functions named encrypt() and decrypt() are defined to perform encryption and decryption.
2. The encryption function takes plaintext and a numerical shift value as input.
3. A loop is used to read each character of the plaintext.
4. If the character is uppercase, its ASCII value is converted into a numerical position and shifted using the encryption formula.
5. Similarly, lowercase characters are encrypted while maintaining their original case.
6. Spaces, numbers, and special characters remain unchanged.
7. The encrypted characters are combined to generate the ciphertext.
8. For decryption, the same encryption function is called with a negative shift value to reverse the encryption process.
9. Finally, the user enters plaintext and a shift value. The program displays the encrypted text and the decrypted text.

# Conclusion

In this lab, we successfully implemented the Caesar Cipher using Python. We learned how to encrypt and decrypt messages using a fixed numerical shift value and modular arithmetic. We also understood the working principle of a monoalphabetic substitution cipher, where each plaintext character is replaced by another character based on a fixed substitution rule.

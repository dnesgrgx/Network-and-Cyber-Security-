# Title: Implementation of Polyalphabetic Cipher (Vigenère Cipher)

# Objectives

- To understand the concept of a polyalphabetic cipher.
- To implement encryption and decryption using the Vigenère cipher in Python.
- To understand how a repeating key is used to encrypt and decrypt plaintext.
- To study the mathematical formulas used in encryption and decryption.

# Theory

A polyalphabetic cipher is a type of substitution cipher that uses multiple substitution alphabets to encrypt plaintext. Unlike a monoalphabetic cipher, where each character is replaced by the same corresponding character, a polyalphabetic cipher uses different substitution rules depending on the key.

The Vigenère cipher is a popular example of a polyalphabetic cipher. It uses a secret key to determine the shifting position of each plaintext character.

The key is repeated until it matches the length of the plaintext. Each character of the plaintext is then shifted according to the corresponding key character.

Encryption Formula:

C = (Pi + Ki) mod 26

Decryption Formula:

Pi = (Ci - Ki) mod 26

Where:

* Pi = Position of plaintext character.
* Ki = Position of key character.
* Ci = Position of ciphertext character.
* 26 = Total number of letters in the English alphabet.

# Procedure

1. First, two functions named encrypt() and decrypt() are defined to perform encryption and decryption.
2. The encryption function takes plaintext and a secret key as input.
3. The key is converted into uppercase letters to make the encryption process consistent.
4. A loop is used to read each character of the plaintext.
5. If the character is an alphabet, its corresponding key character is selected using the modulo operator. This allows the key to repeat when necessary.
6. The ASCII value of the key character is converted into a numerical shift value.
7. The plaintext character is encrypted using the formula C = (Pi + Ki) mod 26.
8. Similarly, the decryption function reverses the process using the formula Pi = (Ci - Ki) mod 26.
9. Finally, the user enters plaintext and a secret key. The program displays the encrypted text and then decrypts it to obtain the original plaintext.

# Conclusion

In this lab, we successfully implemented a polyalphabetic cipher (Vigenère cipher) using Python. We learned how to encrypt and decrypt messages using a repeating secret key and mathematical modular arithmetic. We also understood how a polyalphabetic cipher differs from a monoalphabetic cipher by using multiple substitution alphabets.

# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```
#include <stdio.h>
int main()
{
int p = 23, g = 5;
int x = 6, k = 3;
int m =10;
int y = 1, c1 = 1, c2 = 1;
int s = 1, decrypted;
// Key Generation
for(int i = 0; i < x; i++)
y =(y * g) %p;
printf("Public Key: (%d, %d, %d)\n", p, g, y);
printf("Private Key: %d\n", x);
// Encryption
for(int i = 0; i < k; i++)
c1 = (c1 * g) % p;
int temp = 1;
for(int i = 0; i < k; i++)
temp = (temp * y)% p;
c2 = (m*temp) %p;
printf("Ciphertext: (%d, %d)\n", c1, c2);
// Decryption
for(int i = 0; i < x; i++)
s = (s * c1) %p;
// Modular inverse of s
int inv = 1;
while((s * inv) % p != 1)
inv++;
decrypted = (c2 * inv) % p;
printf("Decrypted Message: %d\n", decrypted);
return 0;
}
```

## Output:
<img width="126" height="86" alt="image" src="https://github.com/user-attachments/assets/f6cbbc89-60c9-4779-8fba-a75878faf0f1" />


## Result:
The program is executed successfully.

## Formal definition
A blockcipher is a function of the form
```
E: {0,1}^k x {0,1}^n -> {0,1}^n
```
where the first argument is the key, the second is the plaintext, and the output is the ciphertext. `k` is known as the key length, and `n` is known as the block length. A blockcipher is a special case of a PRF, where the output is required to be a permutation of the message, and `E` is required to be bijective.

## DES Blockcipher
DES is an old standard and on the way out, but it remains the most widely used blockciphers.

### Params
- __Key length__ = 56
- __Block length__ = 64

### Algorithm
The DES blockcipher algorithm employs a few subroutines:
1. `KeySchedule(K)` - Takes an initial key and generates 16 48-bit long subkeys
2. `IP(M)` - Initial permutation function. This is a fixed mapping for a 64-bit message.
3. `IPinv(M)` - The inverse of the IP mapping.
4. `f(Kr, R)` - A subroutine used in something called a _Feistel round_. `Kr` is the subkey for round `r` (there are 16).

The details of the subroutines will be gone over later.

The definition of DES is as follows:
```python
def DES(K, M):
    (K0, ..., K15) = KeySchedule(K)       # use KeySchedule to generate subkeys
    M = IP(M)                             # apply an initial permutation on M
    L, R = M[:32], M[32:]                 # split M into two halves, L and R
    for i in range(16):
        last_L = L
        last_R = R
        L = last_R                        # bleh, hard to do notation here. use R to update L
        R = xor(f(K[r], last_R), last_L)  # use f to update R, each round uses a different K
    C = IPinv(L + R)                      # in the notes, this is L16 and R16
    return C
```

### `f` subroutine
```python
def f(J, R):                                # J is the key for the current round
    R = E(R)                                # E is a fixed expansion function
    R = xor(R, J)                           # Expanded R is XOR-ed with J
    (R0, ..., R7) = (R[:6], ..., R[42:48])  # Split 48-bit R into 8 x 6-bit groups
    for i in range(8):
        Ri = Si(Ri)                         # Si is the i-th S-box table (this is fixed)
    R = R0 + ... + R7                       # Combine the strings back to 32 bits.
    R = P(R)                                # P is another fixed permutation function
    return R
```

### `KeySchedule` subroutine
```python
def KeySchedule(K):
    K = PC1(K)                           # PC1 is a fixed permutation function
    C, D = K                             # Split K into two halves
    K = [0] * 16                         # Initialize 16-space array
    for r in range(16):
        j = 1 if r in [0,1,8,15] else 2  # Add some flavor I guess?
        C = bit_rotate_left(C, j)        # This round's C is last round's C rotated
        D = bit_rotate_left(D, j)        # Same with D
        K[r] = PC2(C + D)                # PC2 is a permutation from 56 bits to 48
    return K                             # Return all 16 subkeys
```

## Key-recovery attacks
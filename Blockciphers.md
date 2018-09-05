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

### `KeySchedule` subroutine

## Key-recovery attacks
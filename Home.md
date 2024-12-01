Welcome to the Lab8 wiki!
**Booth Multiplication Process Table**

Consider the multiplication of two 8-bit numbers using Booth's algorithm:
- Multiplicand (M) = 01001101 (77 in decimal)
- Multiplier (Q) = 10010000 (-112 in decimal)

We initialize registers P, Q, and F:
- **P**: Stores partial products, initialized to all zeros.
- **Q**: Stores the multiplier (Q = 10010000).
- **F**: Initially set to 0, this helps track changes in the Q register.

The following table shows the changing contents of registers P, Q, and F for each operation.

| Step | Operation | P (Partial Product) | Q (Multiplier) | F |
|------|-----------|---------------------|----------------|---|
| 0    | Initialize| 00000000            | 10010000       | 0 |
| 1    | +M        | 01001101            | 10010000       | 0 |
| 2    | Shift     | 00100110            | 01001000       | 0 |
| 3    | +M        | 01110011            | 01001000       | 0 |
| 4    | Shift     | 00111001            | 00100100       | 0 |
| 5    | -M        | 11000100            | 00100100       | 1 |
| 6    | Shift     | 11100010            | 10010010       | 1 |
| 7    | +M        | 10110111            | 10010010       | 1 |
| 8    | Shift     | 11011011            | 01001001       | 1 |
| 9    | -M        | 01111110            | 01001001       | 1 |
| 10   | Shift     | 10111111            | 00100100       | 1 |
| 11   | +M        | 01001101            | 00100100       | 0 |
| 12   | Shift     | 10100110            | 10010010       | 0 |

**Final Result**: The content of P and Q is `1101110101101000`, which corresponds to `-6624` in decimal.

### Comments and Explanation:
1. **Initialization**: P is all zeros, Q holds the multiplier, and F is set to 0.
2. **+M or -M Operations**: These operations add or subtract the multiplicand to/from P based on the value of the least significant bit of Q and F.
3. **Shifting**: After addition or subtraction, a right arithmetic shift is performed on the concatenated registers P, Q, and F.

Each operation step-by-step follows the Booth algorithm rules, aiming to produce the correct result for signed multiplication.


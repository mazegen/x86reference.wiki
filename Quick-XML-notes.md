Shall be organized in another document in future.

### entry@mod vs. syntax@mod

Intel abused the `mod` field because it wasn't meant to be used this way originally. The `mod` actually sometimes works also like an opcode extension because it doesn't only switch r/m operand but changes the meaning of the primary opcode. However, the `syntax` level in the XML reference means the primary opcode maps to a specific instruction but it can have more syntaxes.

For example in case of `0FAE /5 LFENCE` vs. `0FAE /5 XRSTOR`, the whole entry must be indicated as depending on `mod` because the `mod` completely changes the meaning of the opcode, not just the instruction syntax.

So the use of `entry@mod` vs. `syntax@mod` is not arbitrary in reference. They are used for different purposes.

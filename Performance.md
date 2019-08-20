Performance
-----------

Performance has been tested on MacBook Pro 2017, using Rust 1.37 and tinystr 0.2.0.

###### FromStr

| Char Limit  |   String  |  TinyStr4 |  TinyStr8 | TinyStr16 |
| ----------: | --------: | --------: | --------: | --------: |
|          4  |  1.078 us |  31.51 ns |  98.67 ns | 115.47 ns |
|          8  |  1.009 us |           | 101.77 ns | 119.43 ns |
|         16  |  1.081 us |           |           | 122.64 ns |

###### to_ascii_lowercase

| Char Limit  |   String  |  TinyStr4 |  TinyStr8 | TinyStr16 |
| ----------: | --------: | --------: | --------: | --------: |
|          4  |  1.088 us |  20.70 ns |  26.93 ns |  32.07 ns |
|          8  |  1.105 us |           |  27.00 ns |  31.60 ns |
|         16  |  1.238 us |           |           |  31.72 ns |

###### to_ascii_uppercase

| Char Limit  |   String  |  TinyStr4 |  TinyStr8 | TinyStr16 |
| ----------: | --------: | --------: | --------: | --------: |
|          4  |  1.087 us |  20.79 ns |  27.36 ns |  33.85 ns |
|          8  |  1.097 us |           |  27.14 ns |  33.22 ns |
|         16  |  1.109 us |           |           |  33.19 ns |

###### to_ascii_titlecase

| Char Limit  |   String  |  TinyStr4 |  TinyStr8 | TinyStr16 |
| ----------: | --------: | --------: | --------: | --------: |
|          4  |  1.139 us |  23.80 ns |  26.90 ns |  42.27 ns |
|          8  |  1.165 us |           |  27.01 ns |  42.39 ns |
|         16  |  1.173 us |           |           |  42.15 ns |

###### is_ascii_alphanumeric

| Char Limit  |   String  |  TinyStr4 |  TinyStr8 | TinyStr16 |
| ----------: | --------: | --------: | --------: | --------: |
|          4  |  42.10 ns |  21.45 ns |  30.64 ns |  34.90 ns |
|          8  |  52.19 ns |           |  30.66 ns |  35.05 ns |
|         16  |  78.00 us |           |           |  34.95 ns |

###### PartialEq

| Char Limit  |    String  |  TinyStr4 |  TinyStr8 |  TinyStr16 |
| ----------: | ---------: | --------: | --------: | ---------: |
|          4  |  659.48 ns |  85.80 ns |  86.07 ns |  141.57 ns |
|          8  |  433.12 ns |           |  90.79 ns |  146.25 ns |
|         16  |  380.83 us |           |           |  147.61 ns |

Performance vs. other small string libraries
---------------------------------------------------------------

|      Crate  |   Version  |
| ----------: | ---------: |
|    istring  |     0.1.13 |
|   smol_str  |     0.1.12 |
|   smallstr  |      0.1.0 |
| arraystring |     0.4.11 |

###### FromStr

| Char Limit  |    SmolStr |  smallstr | ArrayString |   istring |   String |  TinyStr4 |  TinyStr8 | TinyStr16 |
| ----------: | ---------: | --------: | ----------: | --------: | -------: | --------: | --------: | --------: |
|          4  |  182.33 ns | 134.00 ns |    92.26 ns | 155.55 ns | 1.078 us |  31.51 ns |  98.67 ns | 115.47 ns |
|          8  |  184.60 ns | 134.95 ns |   123.95 ns | 156.42 ns | 1.009 us |           | 101.77 ns | 119.43 ns |
|         16  |          ? | 185.32 ns |           ? |         ? | 1.081 us |           |           | 122.64 ns |

###### PartialEq

| Char Limit  |    SmolStr |  smallstr | ArrayString |   istring |    String |  TinyStr4 |  TinyStr8 | TinyStr16 |
| ----------: | ---------: | --------: | ----------: | --------: | --------: | --------: | --------: | --------: |
|          4  |   1.066 us | 741.71 ns |   595.96 ns | 717.85 ns | 659.48 ns |  85.80 ns |  86.07 ns | 141.57 ns |
|          8  |  627.72 ns | 540.61 ns |   449.90 ns | 396.65 ns | 433.12 ns |           |  90.79 ns | 146.25 ns |
|         16  |          ? | 435.17 ns |           ? |         ? | 380.83 ns |           |           | 147.61 ns |

For other operations, `SmolStr`, `ArrayString`, `smallstr` and `istring` have performance comparable to `String`.
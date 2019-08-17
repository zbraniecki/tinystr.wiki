Performance
-----------

Performance has been tested on MacBook Pro 2017, using Rust 1.37 and tinystr 0.2.0.

###### FromStr

* 4 char max:
  * String: 1.0779 us
  * TinyStr4: 31.509 ns
  * TinyStr8: 98.667 ns
  * TinyStr16 115.47 ns
* 8 char max:
  * String: 1.0864 us
  * TinyStr8: 101.77 ns
  * TinyStr16 119.43 ns
* 16 char max:
  * String: 1.0810 us
  * TinyStr16 122.64 ns

###### to_ascii_lowercase

* 4 char max:
  * String: 1.0879 us
  * TinyStr4: 20.696 ns
  * TinyStr8: 26.929 ns
  * TinyStr16 32.065 ns
* 8 char max:
  * String: 1.1054 us
  * TinyStr8: 26.997 ns
  * TinyStr16: 31.607 ns
* 16 char max:
  * String: 1.1238 us
  * TinyStr16 31.722 ns

###### to_ascii_uppercase

* 4 char max:
  * String: 1.0871 us
  * TinyStr4: 20.794 ns
  * TinyStr8: 27.362 ns
  * TinyStr16: 33.854 ns
* 8 char max:
  * String: 1.0965 us
  * TinyStr8: 27.137 ns
  * TinyStr16: 33.218 ns
* 16 char max:
  * String: 1.1088 us
  * TinyStr16 33.187 ns

###### to_ascii_titlecase

* 4 char max:
  * String: 1.1386 us
  * TinyStr4: 23.801 ns
  * TinyStr8: 26.896 ns
  * TinyStr16: 42.271 ns
* 8 char max:
  * String: 1.1654 us
  * TinyStr8: 27.010 ns
  * TinyStr16: 42.385 ns
* 16 char max:
  * String: 1.1730 us
  * TinyStr16 42.154 ns

###### is_ascii_alphanumeric

* 4 char max:
  * String: 42.095 ns
  * TinyStr4: 21.447 ns
  * TinyStr8: 30.642 ns
  * TinyStr16: 34.904 ns
* 8 char max:
  * String: 52.186 ns
  * TinyStr8: 30.662 ns
  * TinyStr16: 35.054 ns
* 16 char max:
  * String: 77.998 ns
  * TinyStr8: 34.950 ns

###### PartialEq

* 4 char max:
  * String: 659.48 us
  * TinyStr4: 85.803 ns
  * TinyStr8: 86.072 ns
  * TinyStr16: 141.57 ns
* 8 char max:
  * String: 433.12 us
  * TinyStr8: 90.790 ns
  * TinyStr16: 146.25 ns
* 16 char max:
  * String: 380.83 us
  * TinyStr16: 147.61 ns


Performance vs. other small string libraries
---------------------------------------------------------------

* istring 0.1.13
* smol_str 0.1.12
* smallstr 0.1.0
* arraystring 0.4.11

###### FromStr

* 4 char max:
  * SmolStr: 182.33 ns
  * smallstr: 134.00 ns
  * ArrayString: 92.262 ns
  * istring: 155.55 ns
  * String: 1.0779 us
  * TinyStr4: 31.509 ns
  * TinyStr8: 98.667 ns
  * TinyStr16 115.47 ns
* 8 char max:
  * SmolStr: 184.60 ns
  * smallstr:  134.95 ns
  * ArrayString: 123.95 ns
  * istring: 156.42 ns
  * String: 1.0864 us
  * TinyStr8: 101.77 ns
  * TinyStr16 119.43 ns
* 16 char max:
  * smallstr:  185.32 ns
  * String: 1.0810 us
  * TinyStr16 122.64 ns

###### PartialEq

* 4 char max:
  * SmolStr: 1.0656 us
  * smallstr: 741.71 ns
  * ArrayString: 595.96 ns
  * istring: 717.85 ns
  * String: 659.48 us
  * TinyStr4: 85.803 ns
  * TinyStr8: 86.072 ns
  * TinyStr16: 141.57 ns
* 8 char max:
  * SmolStr: 627.72 ns
  * ArrayString: 449.90 ns
  * smallstr: 540.61 ns
  * istring: 396.65 ns
  * String: 433.12 ns
  * TinyStr8: 101.77 ns
  * TinyStr16 119.43 ns
* 16 char max:
  * smallstr:  435.17 ns
  * String: 380.83 ns
  * TinyStr16: 147.61 ns

For other operations, `SmolStr`, `ArrayString`, `smallstr` and `istring` have performance comparable to `String`.
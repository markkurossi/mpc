# 3rd Party Files

## SCALE-MAMBA Software

The following circuit files are from the [SCALE-MAMBA Software](https://github.com/KULeuven-COSIC/SCALE-MAMBA):

 - [crypto/aes/aes_128.circ](crypto/aes/aes_128.circ)
 - [crypto/aes/aes_192.circ](crypto/aes/aes_192.circ)
 - [crypto/aes/aes_256.circ](crypto/aes/aes_256.circ)
 - [crypto/sha256/sha256.circ](crypto/sha256/sha256.circ)
 - [crypto/sha512/sha512.circ](crypto/sha512/sha512.circ)
 - [math/add64.circ](math/add64.circ)
 - [math/div64.circ](math/div64.circ)
 - [math/mul64.circ](math/mul64.circ)
 - [math/sub64.circ](math/sub64.circ)

The SCALE-MAMBA license is as follows:

```
This software incorporates components from the original SPDZ system from the University
of Bristol, as well as various extensions. The scasm assembler and wasca system for
compiling Rust programs is a co-development between KU Leuven and Cosmian

 The copyright therefore rests with the following three institutions:

Copyright (c) 2017, The University of Bristol, Senate House, Tyndall Avenue, Bristol, BS8 1TH, United Kingdom.
Copyright (c) 2021, imec-COSIC, KU Leuven, Kasteelpark Arenberg 10, bus 2452, B-3001 Leuven-Heverlee, Belgium.
Copyright (c) 2021, Copyright (c) 2021, Cosmian Tech SAS, 53-55 rue La Boétie, Paris, France.

All rights reserved

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.


It would be helpful if any use of the software for commercial purposes is reported to the nigel.smart@kuleuven.be
This is for impact and usage monitoring purposes only.

Enquiries about further applications and development opportunities are welcome. Please contact nigel.smart@kuleuven.be
```

## VerifyHash SHA-512 Boolean Circuits

The following circuit file is converted from the
`sha512_iv512_input1024_min_gate` circuit of
[verifyhash/sha512-boolean-circuits](https://github.com/verifyhash/sha512-boolean-circuits)
v1.0.0 ([doi:10.5281/zenodo.25098552](https://doi.org/10.5281/zenodo.25098552)):

 - [crypto/sha512/sha512.mpclc](crypto/sha512/sha512.mpclc)

The license is as follows:

```
MIT License

Copyright (c) 2026 VerifyHash

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

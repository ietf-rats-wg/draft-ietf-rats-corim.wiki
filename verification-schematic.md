## Verification process schematic

<img width="587" alt="verifier schematic" src="https://user-images.githubusercontent.com/9195842/224128879-8bb1cf5c-e174-4b4d-b559-4d17fdf8144d.png">

## Legenda

### Edges

- `e`: evidence
- `a`: attestation results
- `P`: appraisal policy for evidence
- `E_i`: identity endorsement (e.g., verification keys)
- `E_v`: endorsed values (e.g., certification status, color, etc.)
- `R`: reference values
- `C_e`: evidence claims-set
- `C_d`: derived claims-set (e.g., from endorsed values)
- `sk_V`: verifier signing key
- `f`: verification failure signal

### Nodes

- `1`: crypto verification 
- `2`: reference values match
- `3`: endorsed values "decoration"
- `4`: attestation results framing and signing



---

ASCII art left as reference

```aasvg

                                  P
                                  |
                .-----------------+-----------------.
               |                  |                  |
               v                  v                  v
          .---------.        .---------.        .---------.
          |         |  C_e   |         |  C_e   |         | C_e, C_d
e ------->|    1    +------->|    2    +------->|    3    +---------.
          |         +--.     |         +--.     |         |          |
          '---------'   |    '---------'   |    '---------'          |
               ^        |         ^        |         ^               |
               |        |         |        |         |               |
               |        | f       |        | f, C_e  |               |
               |        |         |        |         |               |
              E_i       |         R        |        E_v              |
                        |                  v                         |
                        |             .---------.                    |
                         '----------->|         |                    |
                                      |    4    |<------------------'
                         sk_V ------->|         |
                                      '----+----'
                                           |
                                           |
                                           |
                                           v
                                           a
```





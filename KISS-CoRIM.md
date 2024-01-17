# KISS CoRIM 

## Appraisal stages

1. Initialize the "appraisal context"
2. Verify Evidence's crypto protection
3. Check Evidence against Reference Values
4. Append matching Endorsed Values to the "augmented claims set" (ACS)
5. (OOS) apply appraisal policy for Evidence
6. (OOS) assemble Attestation Result

### Initialize the "appraisal context"

Goal: Obtaining all the "pieces" needed for appraisal.

This phase is influenced by inputs that are not necessarily in the scope of CoRIM, such as ACLs associated with supply chain actors, trust anchors, the identity associated with the appraisal requestor, retrieval protocols and their correct configuration, etc.

Output:
* Evidence (E),
* reference values (RV),
* x-reference values (xRV),
* endorsed values (EV), and
* verification keys (VK),
* trust anchors (TA).

This phase may be amortized over several different appraisals.

### Verify Evidence's crypto protection

Goal: Validate E's integrity and authenticate its origin.

Input:
* E
* VK, TA

Algorithm:
```python
def verify(E, VK, TA):
    if some_crypto_verification_defined_by_E(E, VK, TA) == true:
        return E.Claims-Set
    return None
```

Output:
* the Evidence's Claims-Set, or
* an error

### Check Evidence against Reference Values

Goal: To check whether Evidence matches some "known good values" and does not match any "known bad values".

Input:
* Claims-Set
* RV
* xRV

Output:
* the "accepted" Claims-Set, or
* an error

> **Note** RV and xRV are a subset of Claims-Set, i.e., there may be claims in Claims-Set that have no equivalent in RV and xRV
  
```python
def process_reference_values(ClaimsSet, RV, xRV):
    # deny list first
    for bad in xRV:
        if subset_match(bad, ClaimsSet):
            # known bad values
            return false

    # accept list second
    for good in RV:
        if !subset_match(good, ClaimsSet):
            # no good values
            return false

    return true
```

with:

```python
def subset_match(A, B):
    '''precond: A is a subset of B'''
    for (k, v) in A:
        if B[k] != v:
            return false
    return true
```

### Append matching Endorsed Values to the "augmented claims set" (ACS)

Goal: To augment the Claims-Set with any matching endorsed value

Input:
* Claims-Set
* EV

Output:
* the "augmented" Claims-Set


```python
def process_endorsed_values(EV, ClaimsSet):
    ACS = []
    for ev in EV:
        if subset_match(ev.condition, ClaimsSet):
            ACS.append(ev.claims)
    return ACS
```

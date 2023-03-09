In the following, "measurement" is a shorthand for "measurement of a certain type".


## Single-measurement Environment

This is the case when:

* Measurements are layered and there can only be one measurement per layer (e.g., [DiceTcbInfo](https://trustedcomputinggroup.org/wp-content/uploads/TCG_DICE_Attestation_Architecture_r22_02dec2020.pdf#page=27)).

```cddl
; ENV --1:1--> MEAS

[ environment-map, measurement-map ]
```

## Multiple-measurement Environment

This is the case when either:

* Measurements are not layered (e.g., [PSA attester](https://www.ietf.org/archive/id/draft-tschofenig-rats-psa-token-11.html#figure-1)), or
* Measurements are layered, but there are multiple measurement per layer (*)

```cddl
; ENV --1:m--> MEAS

[ environment-map, [ + measurement-map ] ]
```

---
(*) Note that this is not the case of  [DiceMultiTcbInfo](https://trustedcomputinggroup.org/wp-content/uploads/TCG_DICE_Attestation_Architecture_r22_02dec2020.pdf#page=30) as the `DiceTcbInfo` contains both the "name fields" (i.e., `environment-map`) and the "values fields" (i.e., `measurement-values-map`).  So a more accurate representation is:

```cddl
[ + (environment-map, measurement-map) ]
```

---

## Pulling the two together

```cddl
[ environment-map, measurement-map / [ + measurement-map ] ]
```

where the alternative is semantically charged:

* the scalar form means: _"at any point in time the environment has only one measurement"_
* the array form means: _"at any point in time the environment has many associated measurements"_

This arrangement would hold for reference-values, endorsed-values and stateful-environments.

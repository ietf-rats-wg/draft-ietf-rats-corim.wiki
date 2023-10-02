# Multi-Environment Conditional Endorsements

## Introduction

There are cases where Endorsed Values can be associated to a Target Environment only when Evidence matches certain Reference Values associated with that Environment.  CoRIM currently covers this case using the ["conditional endorsement"](https://ietf-rats-wg.github.io/draft-ietf-rats-corim/draft-ietf-rats-corim.html#section-3.1.4.10) triple.

There are cases though where Reference Value matching needs to span multiple Environments in order for a given Endorsed Value to be associated with a certain Target Environment.

One example is that of a security certification only granted to an Attester (or sub-Attester) that runs a combination of certain software component(s) at a specific version.  The Verifier must make sure that the current "accepted state" matches *all* the "certified" Environments before allowing the certificate data into the accepted state for the Attester.

Another example is that of high-level controls (or benchmarks) that are satisfied by a complex, composite Attester only if a given combination of Target Environments are running a specific software revision and configuration.

To model these use cases we propose a new "multi-environment" conditional endorsements triple that reuses the CoRIM's ["Stateful Environment"](https://ietf-rats-wg.github.io/draft-ietf-rats-corim/draft-ietf-rats-corim.html#name-conditional-endorsement-ser) to model the conditional matching.

## Multi-Environment Conditional (MEC) Endorsements Triple 

The semantics of the new triple is as follows:

_"IF accepted state matches `$cond`, THEN `$env` has endorsed value `$val`"_

```cddl
multi-env-conditional-endorsement-triple-record = [
  env: environment-map                    ; the environment to which the endorsed value
                                          ; applies
  val: measurement-values-map             ; the endorsed value
  cond: [ + stateful-environment-record ] ; all target environments along with
                                          ; their expected state that need to match
]
```

*All* the entries in `$cond` MUST match.

The order in which MEC Endorsement triples are evaluated is important: different sorting may produce different end-results in the computed ACS.

Therefore, the set of applicable MEC Endorsement triple `MUST` be topologically sorted based on the criterion:

$T_{I}(env) \subseteq T_{j}(val) \implies T_{i} \lt T_{j}$

i.e., a MEC Endorsement triple is evaluated before another if its subject (the target environment to which the endorsement is to be conditionally assigned) is found in any of the stateful environments of the second triple. 

*Notes:*

* In order to give the expected result, the condition must describe the expected context _completely_.
* The MEC Endorsement triple generalises the Conditional Endorsement triple.
* The conditional triple could be seen as a generalised triple of the form `[ subj, obj, ? cond ]`

# Examples

The example reuses the composite device arrangement from [Composite device modelling using (extended) `domain-membership-triples`](https://github.com/ietf-rats-wg/draft-ietf-rats-corim/wiki/Composite-device-description-using-domain-membership-triples):

```mermaid
flowchart TD
    Domain1["PSA sub-attester"]
    subgraph Attester1[" "]
        TEx["BL"]
        TEy["TF-M"]
    end
    Domain2["GPU sub-attester"]
    subgraph Attester2[" "]
        TE2["GPU FW"]
    end
    Domain1 --> Attester1
    Domain2 --> Attester2
    Domain0["Lead Attester"]
    subgraph DomainComp[" "]
        Domain1
        Domain2
    end
    Domain0 --> DomainComp
```

We want to show how MEC endorsement triples can be used to define a device-level property (_"device is green"_) starting from properties that can be asserted at verification time for the two sub-attesters based on their current state.


## Modelling "PSA is green if..."


The following uses a MEC endorsement triple conditional on a specific state of the BL and TF-M software to associate the "_green_" property to the PSA sub-attester:

```
[
    [
        [
            / environment-map / {
                / comid.class / 0 : {
                    / comid.class-id / 0 : 37(h'57057d658db1403b9e387f9f0fa604cf'),
                    / comid.vendor /   1 : "FW Manufacturer X",
                    / comid.model /    2 : "BL"
                },
            },
            / measurement-map / {
                / comid.mval / 1: {
                    / comid.version / 0 : {
                        / version / 0: "1.0.0"
                    },
                    / comid.digests / 2 : [
                        [
                            / hash-alg-id / 1, / sha256 /
                            / hash-value /  h'44aa336af4cb14a879432e53dd6571c7fa9bccafb75f488259262d6ea3a4d91b'
                        ]
                    ]
                }
            }
        ],
        [
            / environment-map / {
                / comid.class / 0 : {
                    / comid.class-id / 0 : 37(h'993a383a41134c999c333a13414a546d'),
                    / comid.vendor /   1 : "FW Manufacturer X",
                    / comid.model /    2 : "TF-M"
                }
            },
            / measurement-map / {
                / comid.mval / 1: {
                    / comid.version / 0 : {
                        / version / 0: "1.0.0"
                    },
                    / comid.digests / 2 : [
                        [
                            / hash-alg-id / 1, / sha256 /
                            / hash-value /  h'9c49c3f7b15f62db77deb9a5fa5a21e516edb15bb7b2214654695a59ac492d9e'
                        ]
                    ]
                }
            }
        ]
    ],

    / environment-map / {
        / comid.class / 0 : {
            / comid.class-id / 0 : / tagged-impl-id-type / 600(
                h'61636d652d696d706c656d656e746174696f6e2d69642d303030303030303031'
            ),
            / comid.vendor / 1 : "ACME Ltd.",
            / comid.model /  2 : "PSA RoT X"
        }
    },

    / measurement-values-map / {
        / color / -10000: "green"
    }
]
```

## Modelling "GPU is green if..."

The following uses a MEC endorsement triple conditional on a specific state of the GPU FW to associate the "_green_" property to the GPU sub-attester:

```
[
    [
        [
            / environment-map / {
                / comid.class / 0 : {
                    / comid.class-id / 0 : / 37(h'0b27f2c351a04b338368d25f9021c1c2'),
                    / comid.vendor /   1 : "GPU Manufacturer X",
                    / comid.model /    2 : "GPU-FW"
                }
            },
            / measurement-map / {
                / comid.mval / 1 : {
                    / comid.version / 0 : {
                        / version / 0: "1.0.0"
                    },
                    / comid.digests / 2 : [
                        [
                            / hash-alg-id / 1, / sha256 /
                            / hash-value /  h'34b03909f183581749721835ea2473e9377647da3cf7c7169b9b78e77ec260a2'
                        ]
                    ]
                }
            }
        ]
    ]

    / environment-map / {
        / comid.class / 0 : {
            / comid.class-id / 0 : 37(h'c77b8c870b4a44058b024e5388ffd8e6'),
            / comid.vendor / 1 : "GPUs Inc.",
            / comid.model /  2 : "Fancy 2.0"
        }
    },

    / measurement-values-map / {
        / color / -10000: "green"
    }
]
```

## Modelling "Composite device feels good if..."

This builds on the previous MEC endorsements to scale up a level and associate the "_good_" property to the whole device conditional on the sub-attester both being "_green_":

```
[
    [
        [
            / environment-map / {
                / comid.class / 0 : {
                    / comid.class-id / 0 : / tagged-impl-id-type / 600(
                        h'61636d652d696d706c656d656e746174696f6e2d69642d303030303030303031'
                    ),
                    / comid.vendor / 1 : "ACME Ltd.",
                    / comid.model /  2 : "PSA RoT X"
                }
            },
            / measurement-map / {
                / comid.mval / 1 : {
                    / color / -10000: "green"
                }
            }
        ],
        [
            / environment-map / {
                / comid.class / 0 : {
                    / comid.class-id / 0 : 37(h'c77b8c870b4a44058b024e5388ffd8e6'),
                    / comid.vendor / 1 : "GPUs Inc.",
                    / comid.model /  2 : "Fancy 2.0"
                }
            },
TODO mval
            / measurement-map / {
                / comid.mval / 1 : {
                    / color / -10000: "green"
                }
            }
        ]
    ],

    / environment-map / {
        / comid.class / 0 : {
            / comid.class-id / 0 : 37(h'4304ada1ea71408dbafb27b4310f1181'),
            / comid.vendor / 1 : "Capi Attestatori SpA",
            / comid.model /  2 : "Lead Attester 1.0"
        }
    },

    / measurement-values-map / {
        / feeling / -10001: "good"
    }
]
```

Here you go!


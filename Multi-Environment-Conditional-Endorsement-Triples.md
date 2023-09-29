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
  cond: [ + stateful-environment-record ] ; all target environments along with
                                          ; their expected state that need to match
  env: environment-map                    ; the environment to which the endorsed value
                                          ; applies
  val: measurement-values-map             ; the endorsed value
]
```

*All* the entries in `$cond` MUST match.

(Note that in order to give the expected result, the condition must describe the expected context _completely_.)


# Examples

The arrangement in terms of composition and target environments is as follows:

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


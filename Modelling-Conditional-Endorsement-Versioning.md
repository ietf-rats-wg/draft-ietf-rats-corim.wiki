# Conditional Endorsements

## Assumptions
It is a requirement that the reader is familiar with the Device Composition and Versioning, based on CoRIM schema.
Otherwise, please read the document locate [here](https://github.com/ietf-rats-wg/draft-ietf-rats-corim/wiki/Composite-device-description-using-domain-membership-triples)

## Introduction

There are use cases where Endorsements are applicable based on a matching Reference Values, belonging to a set of Environments.

Few examples are listed here:

* A given Security Certificate is applicable to a device which is running a set of specific Reference Values. The Verifier only uses the Certification Data upon receiving Evidence from Attester that has the matching Reference Values.

* A given Test Data pertains only to a set of specific Target Environments (with a specific version of Reference Values)

For modelling such requirement, we use the concept of `Stateful Environment` as documented in CoRIM Draft.

### Example 1: Endorsement addition to PSA sub-attester

Endorser want to provision a Security Certificate that belongs to PSA sub-attester

1. To define a `Triple` for this statement, first we introduce the concept of a `Stateful Domain` as under





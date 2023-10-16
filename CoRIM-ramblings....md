## Goal

The purpose of CoRIM is to provide verifiers with complete information about attesters, enabling verifiers to conduct secure evaluations of evidence produced by attesters.

## Device modelling

CoRIM breaks down a device under appraisal into a set of hierarchically arranged components called _environments_. Each environment represents either an attesting or a target environment.

## Triples

Each environment is described by one or more _triples_, i.e., stereotyped statements of the form:

_"subject verb object"_

where:

* _subject_ is an environment,
* _verb_ is one from a very limited set, and
* _object_ is an attribute associated with the subject whose type depends on the specific _verb_.

There are two kinds of triples:

* _structure_ triple, describing the relationships between environments (e.g., the verb is "_has children environment_"),
* _attribute_ triple, describing attributes associated with environments (e.g., the verb is "_has endorsed value_", or "_has reference value_", or "_signs with key_").

Furthermore, triples can be wrapped in conditional statements of the form _"IF condition THEN triple"_.

## Example

An example system:

```mermaid
flowchart TD
    A --"has child"--- B
    A --"has child"--- C
    B --"has child"--- D
    subgraph " "
       A --"signs with key"--- a((a))
    end
    subgraph " "
       B --"signs with key"--- x((x))
    end
    subgraph " "
       C --"has endorsed value"--- b((b))
       C --"has reference value"--- c((c))
    end
    subgraph " "
       D --"has reference value"--- d((d))
       D --"has endorsed value"--- e((e))
    end
```

## Tags

Triples about one or more related environments are bundled into a CoMID.

The scope of a CoMID is not fixed. Related triples can be distributed across multiple CoMIDs, while unrelated triples can be present in the same CoMID. The actual mapping is dependent on the supply chain arrangement of the device, which CoMID does not restrict in any way.

CoMID tags, in turn, are bundled into a CoRIM tag.

CoRIM tags are signed containers which bundle some CoMID (and other kinds of) tags along with metadata about the signer (i.e., a given supply chain entity), the validity of the contained tags, etc.

CoRIM assumes that the verifier's appraisal policy for evidence describes which signers are authorised to talk about which environment.

## Kinds of triples

### Attribute triples

#### Desired reference values

"Desired reference values" are claims describing the desired state of a target environment.

In appraisal, they are compared to the corresponding evidence claims.

A desired reference value triple is as follows:

* _subject_ is a target environment
* _verb_ is "has desired reference value"
* _object_ is the desired value of measurement of the target environment

For example, the subject could be a firmware component, and the object is the desired value for a measurement of that firmware component.

#### Undesired reference values

"Undesired reference values" are claims describing the undesired/unacceptable state of a target environment.

In appraisal, they are compared to the corresponding evidence claims.

An undesired reference value triple is as follows:

* _subject_ is a target environment
* _verb_ is "has undesired value"
* _object_ is the undesired value of measurement of the target environment, plus the reason why it's undesirable

For example, the subject could be a firmware component, and the object is the value for a measurement of that firmware component that is unacceptable due to a security vulnerability.

#### Endorsed values

"Endorsed values" are claims describing some actual feature of an environment.

During an appraisal, they are added to evidence claims.  They can be conditional to the successful matching of certain reference values.

An endorsed value triple is as follows:

* _subject_ is an attesting or a target environment
* _verb_ is "has endorsed value"
* _object_ is some non-measured attribute of the environment

For example, the subject could be an attester, and the object is a product name for that attester.

#### Signing keys

Raw public or secret keys with which an attesting environment uses to sign evidence.

They are used for cryptographic verification of evidence.

A signing keys triple is as follows:

* _subject_ is an attesting environment
* _verb_ is "signs with"
* _object_ is the key material used by the attesting environment to seal evidence

For example, the subject could be an attester, and the object is the raw public key paired with the secret signing key.


### Structure Triples

#### Grouping

Description of the hierarchical arrangement of environments.

A grouping triple is as follows:

* _subject_ is an environment
* _verb_ is "has children environments"
* _object_ a list of environments

For example, the subject could be the lead attester in a composite device, and the objects would be the sub-attesters.

Subjects and objects being of the same type allow recursive application of the triple.

So, one of the sub-attesters above could become the subject of another grouping triple having the FW components of that sub-attester for objects.

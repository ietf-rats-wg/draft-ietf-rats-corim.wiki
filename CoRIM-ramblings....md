## Goal

The goal of CoRIM is to describe attesters to verifiers so that verifiers have all the information needed to conduct secure appraisal of evidence produced by those attesters.

## Device modelling

CoRIM breaks down a device under appraisal into a set of hierarchically arranged components called _environments_, each representing either an attesting or a target environment in RFC9334 parlance.

## Triples

Each environment is described by one or more _triples_, i.e., stereotyped statements of the form:

_"subject verb object"_

where:

* _subject_ is an environment,
* _verb_ is one from a very limited set, and
* _object_ is an attribute associated with the subject whose type depends on the specific _verb_.

There are two kinds of triples:

* _structure_ triple, describing the relationships between environments (e.g., verb is "_has children environment_"),
* _attribute_ triple, describing attributes associated with environments (e.g., verb is "_has endorsed value_", or "_has reference value_", or "_signs with key_").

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

However, the scope of a CoMID is not rigidly defined: related triples can be spread across multiple CoMIDs, while unrelated triples can appear in the same CoMID.  The actual mapping depends on the system's supply chain arrangement, which CoMID does not constrain in any way.

CoMID tags in turn are bundled into a CoRIM tag.

CoRIM tags are signed containers which bundle a number of CoMID (and other kinds of) tags along with metadata about the signer (i.e., a given supply chain entity), the validity of the contained tags, etc.

CoRIM assumes that the Verifier's Appraisal Policy for Evidence describes which signers are authorised to talk about which environment.






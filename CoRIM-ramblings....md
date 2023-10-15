CoRIM breaks down a system under appraisal into a set of hierarchically arranged components called _environments_, each representing either an attesting or a target environment in RFC9334 parlance.

Each environment is described by one or more _triples_, i.e., stereotyped statements of the form:

_"subject verb object"_

where:

* _subject_ is an environment,
* _verb_ is one from a very limited set, and
* _object_ is an attribute associated with the subject whose type depends on the specific _verb_.

There are two kinds of triples:

* _structure_ triple, describing the relationships between environments ("_has children environment_"),
* _attribute_ triple, describing attributes associated with environments ("_has endorsed value_", "_has reference value_", "_signs with key_").

Triples can be wrapped in conditional statements of the form _"IF condition THEN triple"_.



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
       B --"has endorsed value"--- b((b))
       B --"signs with key"--- x((x))
    end
    subgraph " "
       C --"has reference value"--- c((c))
    end
    subgraph " "
       D --"has reference value"--- d((d))
    end
```

Triples about one or more related environments are bundled into a CoMID.

CoMID tags are stashed into CoRIM which is a signed container with metadata about the signer, the validity of the contained statements, etc.






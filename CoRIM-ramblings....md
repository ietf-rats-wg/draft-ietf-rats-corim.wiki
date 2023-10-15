CoRIM breaks down a system under appraisal into a set of components called _environments_, each representing either an attesting or target environment in RFC9334 parlance.

Each environment is described by one or more _triples_, i.e., stereotyped statements about environments.

The basic form of a triple $t$ is:

_"subject verb object"_

where:

* _subject_ is an environment,
* _verb_ is one from a very limited set, and
* _object_ is an attribute associated with the subject whose type depends on the specific _verb_.

There are two kinds of triples:

* _structure_ triple, describing the relationships between environments ("_has children environment_"),
* _attribute_ triple, describing attributes associated with environments ("_has endorsed value_", "_has reference value_", "_signs with key_").

Triples can be wrapped in conditional statements of the form _"IF condition THEN triple"_.

CoRIM envisages the system under appraisal as a collection of environments arranged in a hierarchy.
Structure triples describe the hierarchy while attribute triples describe each of the component environments.

An example system, visually:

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

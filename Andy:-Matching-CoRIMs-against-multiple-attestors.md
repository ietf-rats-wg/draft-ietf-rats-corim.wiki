## Measurement structure

I assume that in most cases a measurement is identified by its `environment-map` and a `measurement-values-map` key. The value of the measurement is the corresponding `measurement-values-map` value.

There are some special cases, for example when both `digest` and `svn` appear in the same `measurement-values-map` then it is likely that they both refer to the same entity.

Attesters are free to pack multiple measurements into the same `measurement-values-map`, to put each measurement into a separate `measurement-values-map` with a unique `environment-map`, or something in between.

Because of this there is no requirement that a CoMID Endorsement triple has to use the same `environment-map` as any of the Reference Value triples. In some cases it might be natural to do this, for example when mapping a hash to a version number the version number might naturally go into the same `environment-map`. It gets complicated if there are multiple hashes in the same `measurment-values-map` - how can each of them be versioned?

## Dealing with multiple attestors

Some Verifiers may be presented with evidence from multiple attestors. For example, a Platform Root of Trust may be attesting PCIe cards plugged into multiple slots when considering whether to allow the system to boot into a secure state.

If a Verifier has received Evidence from multiple attestors then it MUST keep evidence from different attestors separate. This leads to some interesting issues when this verifier is processing CoMID tags.

## Matching a CoMID tag against a single attestor

The simple case is where a CoMID tag matches against one or more measurements for a single attestor.

IMHO we should make the simple case easy to encode. I suggest that if there are no `mval` fields in a Reference Value Triple, the Verifier must match them against evidence or endorsements from the same attestor. 

## Matching a CoMID tag against multiple attestors

Higher level Verifiers, or rather the CoRIMs controlling higher level Verifiers, will want to match against more complicated sets of evidence. For example, a CoRIM might want to encode the semantics _Match against a type A Ethernet card in slot 0, with firmware hash B, and against a second identical Ethernet card in slot 1_.

While the first Verifiers will likely not need to match against multiple attestors, I think it is likely that this will soon be needed.

## An example encoding of reference-values when matching against multiple attestors

I suggest that we use the mkey to identify the attestor to be chosen.

For example, the following encoding encodes the two ethernet cards case above:

- Reference Value Triples
  - (first card)
    - Environment Map A
    - Measurement Map
      - mkey = K1
      - mvalue = B
  - (second card)
    - Environment Map A
    - Measurement Map
      - mkey = K2
      - mvalue = B

This would be associated with an Endorsement triple or similar providing more information about the combined system

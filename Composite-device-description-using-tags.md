# Composite Attester Description

The example system being modelled has two levels, at the lower level there are three components, which have been composed into the overall system.

Each component contains multiple DICE levels, each level generates one or more measurements.

_TODO: Insert diagram here_

In DICE there is an attestation environment for each level, which creates one or more measurements for the target environment below it. The level 0 AE measures the level 1 TE.

The measurements for each TE are encoded as DICE TcbInfo objects, each of which can be converted into an environment-map plus a measurement-map. Where a TE has multiple measurements, these are normally not in the same environment-map.

...

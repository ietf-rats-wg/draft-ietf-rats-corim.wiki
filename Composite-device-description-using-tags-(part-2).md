# Composite Attester Description

This page extends [Composite Device Description using tags](https://github.com/ietf-rats-wg/draft-ietf-rats-corim/wiki/Composite-device-description-using-tags).

## Example System

The example system being modelled has two levels, at the lower level there are four components, which have been composed into the overall system.

There are two instances of a sub-component which is implemented using DICE. This component contains three levels, two Target Environments are measured by DICE and one by SPDM.

There is one instance of a simple component which provides all its measurements using an unspecified protocol. CoRIM supports any protocol which can report accurate measurements in the correct format.

Finally, there is a Board Management Controller component which has measured the state of the board. Among its measurements are measurements indicating how Attestation Environments map to slots on the motherboard.

```mermaid
graph TD
    Verifier["Verifier"]

    subgraph Compound["Compound system"]

    subgraph DICE1["DICE Attester #1"]
        TE1x["DICE L0 TE"]
        TE1y["DICE L1 TE"]
        TE1z["SPDM TEs"]
    end
    TE1x ==> TE1y
    TE1y ==> TE1z

    subgraph DICE2["DICE Attester #2"]
        TE2x["DICE L0 TE"]
        TE2y["DICE L1 TE"]
        TE2z["SPDM TEs"]
    end
    TE2x ==> TE2y
    TE2y ==> TE2z

    subgraph Generic["Generic Attester #3"]
        TE2["TE"]
    end

    subgraph BMC["Board Attester #4"]
        BMCx["L0 TE"]
        BMCy["L1 TE"]
    end
    BMCx ==> BMCy

    end

    style Compound fill:#CCC,stroke:#CCC

    Verifier -...-> TE1z
    Verifier -...-> TE2z
    Verifier -...-> TE2
    Verifier -...-> BMCy
```

The Verifier communicates directly with each attestation environment. For the DICE/SPDM environments measurements taken by each DICE AE are inserted into a certificate and passed to the SPDM AE. The SPDM AE signs its own measurements as it passes them to the verifier, it also provides a command which lets the Verifier collect the certificates containing the DICE measurements. These certificates are verified, and provide evidence, as part of cryptographically verifying the SPDM measurements. The protocols used within DICE/SPDM thus provide cryptographic verification that the measurements reported by each AE correctly reflect the state of the TEs being measured.

Because the verifier can cryptographically verify the accuracy of each measurement, there is no need for a lead attester to re-sign measurements.

For the purposes of this description, I assume that all evidence has been cryptographically verified as accurate, and that the trust anchors used to do this are accepted by the verifier. The next steps are for the verifier to confirm that the measurements provided describe an acceptable state for the system.
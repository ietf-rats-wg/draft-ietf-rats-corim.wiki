# Composite System being attested

## Example System

The example system being modelled consists of four components, some of which contain multiple levels. The levels are composed into components, then the components are composed together to create the overall system.

Two of the components in the example system use DICE as part of attestation. Each DICE component in the example system contains three levels, two Target Environments are measured by DICE and one by SPDM.

The third component provides Evidence using an unspecified protocol. CoRIM supports any protocol whose Evidence can be converted to Evidence Claims within the Accepted Claims Set (ACS).

Finally, there is a Board Management Controller component which has measured the state of the board. Among its measurements are measurements indicating how Attestation Environments map to slots on the motherboard.

```mermaid
graph TD
    Verifier["Verifier"]

    subgraph Compound["Compound system"]

    subgraph DICE1["DICE Component #1"]
        TE1x["DICE L0 TE (L1 AE)"]
        TE1y["DICE L1 TE (SPDM AE)"]
        TE1z["SPDM TEs"]
    end
    TE1x ==> TE1y
    TE1y ==> TE1z

    subgraph DICE2["DICE Component #2"]
        TE2x["DICE L0 TE (L1 AE)"]
        TE2y["DICE L1 TE (SPDM AE)"]
        TE2z["SPDM TEs"]
    end
    TE2x ==> TE2y
    TE2y ==> TE2z

    subgraph Generic["Generic Component #3"]
        TE2["TE"]
    end

    subgraph BMC["Board Component #4"]
        BMCx["L0 TE (SPDM AE)"]
        BMCy["SPDM TE"]
    end
    BMCx ==> BMCy

    end

    style Compound fill:#CCC,stroke:#CCC

    Verifier -...-> TE1y
    Verifier -...-> TE2y
    Verifier -...-> TE2
    Verifier -...-> BMCx
```
### Communication between Verifier and AEs

The Verifier communicates directly with an attestation environment within each component.

For the DICE/SPDM environments measurements taken by each DICE AE are inserted into a certificate and passed to the SPDM AE. The SPDM AE signs its own measurements as it passes them to the Verifier, it also provides a command which lets the Verifier collect the certificates containing the DICE measurements. These certificates are verified, and provide evidence, as part of cryptographically verifying the SPDM measurements. The protocols used within DICE/SPDM thus provide cryptographic verification that the measurements reported by each AE correctly reflect the state of the TEs being measured.

Because the verifier can cryptographically verify the accuracy of each measurement, there is no need for a lead attester to re-sign measurements.

If a lead attester is present in the connection between AEs and the Verifier then this does not affect what is written below. The lead attester will re-publish its results under its own authority. The Verifier must ensure that: it trusts the code and configuration of the lead attester; it trusts that the lead attester has verified the results it is re-publishing; and that the lead attester has correctly re-signed the results.

For the purposes of this description, I assume that all evidence has been cryptographically verified as accurate, and that the trust anchors used to do this are accepted by the verifier. The next steps are for the verifier to confirm that the measurements provided describe an acceptable state for the system.

## Format of DICE/SPDM results

In a DICE/SPDM system, each DICE layer will report one or more measurements. These measurements are converted from their native format to a format similar to the examples below, each of which is suitable for matching against CoMID reference values.

```cbor-diag
  [
    / environment-map / {
      / comid.class / 0 : {
        / comid.class-id / 0 : / 2.16.1.2.3.4 / 111(h'6001020304'),
        / comid.vendor / 1 : "example.com",
        / comid.layer / 3 : 0
      }
    },
    / measurement-map / {
      / comid.mval / 1 : {
        / comid.digests / 2 : [
          [
            / sha-384 / 7,
            h'15E77D6F133252F1DB7044901313884F2977D2109B33C79F33E079BFC78865255C0FB733C240FDDA544B8215D7B8F815'
          ]
        ]
      }
    }
  ],
```

```cbor-diag
  [
    / environment-map / {
      / comid.class / 0 : {
        / comid.class-id / 0 : / 2.16.1.2.3.5 / 111(h'6001020305'),
        / comid.vendor / 1 : "example.com"
      }
    },
    / measurement-map / {
      / comid.mval / 1 : {
        / comid.raw-value / 4 : h'0000000000000000',
      }
    }
  ],
```

When a DICE layer produces multiple measurements they will normally have different contain a different encoding in their `environment-map`. A DICE measurement can have multiple values in its `measurement-map` but this will normally only happen when the values are related, for example a version string, svn and hash each referring to the same part of the TE.

A SPDM attester using the indirect mode of _DICE Evidence Binding_ reports measurements in a similar format to DICE measurements.

Note that in these cases, the value of the `environment-map`/`class` field is chosen by the AE, which also fills in the `measurement-map` with measurements of the TE.

## Generic evidence formats

A generic attestor has more flexibility in how it delivers measurements. CoMID is compatible with any evidence collection protocol, providing that the evidence can be transformed into a format which can be loaded into the Accepted Claims Map.

A SPDM attester which does not use indirect mode can also make use of this more generic format.

The more generic format uses additional codepoints in the `measurement-values-map` to distinguish different measurements from each other, even when they have the same syntax. In the example below, the collected evidence contains three raw values and two hashes.

```cbor-diag
  [
    / environment-map / {
      / comid.class / 0 : {
        / comid.class-id / 0 : / 2.16.1.2.3.10 / 111(h'600102030A'),
        / comid.vendor / 1 : "example.com"
      }
    },
    / measurement-map / {
      / comid.mval / 1 : {
        / comid.digests / 2 : [
          [
            / sha-384 / 7,
            h'15E77D6F133252F1DB7044901313884F2977D2109B33C79F33E079BFC78865255C0FB733C240FDDA544B8215D7B8F815'
          ],
        ],
        / comid.raw-value / 4 : h'0000000000000000',
        / vendor specific #1 / -1 : [
          [
            / sha-384 / 7,
            h'F33E079BFC78865255C0FB733C240FDDA544B8215D7B8F81215E77D6F133252F1DB7044901313884F2977D2109B33C79'
          ]
        ],
        / vendor specific #7 / -7 : h'030405060708090A',
        / vendor specific #42 / -42 : h'030405060708090A'
      }
    }
  ],
```
The negative codepoints within `measurement-values-map` must be interpreted within the namespace defined by `environment-map`. Unlike positive codepoints, the syntax of the `measurement-values-map` entry cannot be inferred from its codepoint. Negative codepoint -A may have completely different syntax and meaning depending on the `environment-map` it is associated with. The tag on the negative codepoint in the reference value indicates which algorithm to use when matching this value.

# Matching the example system against CoRIMs

Relying Parties will each have their own policy regarding what they expect the Verifier to do on their behalf.

One approach is for the Relying Party to measure the state of the system, save this as a CoRIM file and then compare the state measured at a later time against this saved state. This policy represents the state of the whole system in a single file, which is signed once, by a single Endorser.

A more general approach uses multiple CoRIM files to represent the system state. Each CoRIM file is signed by an Endorser which understands part of the system. This page describes how the example system can be described using this approach. For example, the system might be set up so that each acceptable state of AE #1 is described by two RIM files. The acceptable states of AEs #2 to #4 are each described by one or two CoRIM files per AE. One file describes how AEs #1 to #4 are combined together into the overall system.

Each CoRIM file provided to the verifier is signed by the relevant Endorser and comes with an authorizing signature chain. In the general case of a multi-Endorser system, it is expected that each CoRIM file will be signed by a different Endorser (though some Endorsers will sign two or more CoRIMs). These Endorsers each have their own areas of competence, and the protocol must ensure that a compromise of one Endorser (for example exposure of its signing key) cannot be used to compromise CoRIMs signed by different Endorsers.

Most components have multiple acceptable states. For example, it might be acceptable for the firmware running within component #1 layer 1 to be version 2.0 or 2.1, as both are considered secure. A vulnerability was found in the version 1.0 firmware so this is not acceptable.

The Endorser of the component #1 layer 1 firmware will typically issue a CoRIM file for a piece of firmware at the same time as, or just after, it releases the firmware. If the firmware is later found to be vulnerable then the Endorser will revoke the signature over that firmware (or let it time out). For most components, at any time, there will be multiple versions of the firmware available. Endorsers must be able to approve and revoke endorsements in any sequence.

To simplify the relying party, a Verifier will often load multiple CoRIMs describing acceptable system states into its Appraisal Context before it receives Evidence Claims from attesters. The Verifier should be able to process CoRIMs which are appropriate for the evidence and ignore the contents of irrelevant CoRIMs.

We need to design the CoRIM structure so that:
- A Verifier can load multiple CoRIMs describing multiple acceptable states, authored by mutually untrusting Endorsers
- A Verifier can check the links between different components
- A Verifier can understand trust relationships between Endorsers
 - And can detect when an attacker attempts to impersonate an Endorser
- A Verifier can process multiple instances of the same TE
 - When the AEs for these TEs are reporting the same Claims
 - When the AEs for these TEs are reporting different Claims
- An Endorser can issue and revoke CoRIM files in any order

# CoRIM lifecycle

The CoRIM lifecycle is similar to that for certificates which authorize public keys.

Endorsers create CoRIMs containing conditional endorsements which describe acceptable system states (or states of part of the system). A signature over the CoRIM indicates which Endorser is claiming that this is an acceptable system state.

Each Relying Party configures its Verifier with authority keys used by Endorsers which it trusts. The path for distributing CoRIMs from Endorser to Verifier is not secure, but the signature over the CoRIM provides integrity protection if an attacker tries to add an invalid CoRIM into the Verifier.

If, after issuing a CoRIM, the Endorser discovers that the state described by part of the CoRIM is no longer acceptable then it must revoke the CoRIM.

If the CoRIM has an not-after field in the signature then it will automatically expire at that time. The Endorser can choose not to issue a replacement CoRIM with a later not-after time. Including a not-after field in the signature lets the Endorser drop expired CoRIM identifiers from the revocation list.

## Revoking a CoRIM tag

One way to let an Endorser react quickly to discovery of a vulnerability is to use short expiry times on each CoRIM. This means that each Verifier must fetch CoRIMs frequently to check that they have not expired.

CoRIM Revocation Lists (CRLs) can be used to reduce the amount of data which is frequently downloaded. If a CoRIM includes a pointer to a CRL then the CRL must be fetched and checked before tags in the CoRIM are accepted. The Verifier must only accept a CRL if it is signed and the signature chain for the CRL has the same authority key as the signature chain for the CoRIM which points to it. If the URL to a CRL does not resolve then the entire CoRIM file must be ignored.

CoRIMs are not expected to be revoked frequently, if this is the case then the size of a CRL will be much less than that of the CoRIMs it (potentially) revoked. This limits the download bandwidth used for checking for liveness. 

Each CRL revokes a single tag within a CoRIM, if the `tag-identity-map`/`tag-id` field in a CoMID tag is also present in the CRL for that CoRIM and the signer of the two files is the same then the tag is not valid and must be ignored by the Verifier.

## Update Flow

After a firmware update a new CoRIM must be signed and published describing the new acceptable state. The new CoRIM will contain reference measurements matching the new firmware, for example it will contain hashes of the firmware.

If the old firmware is no longer acceptable, for example because it contains a security vulnerability, then its CoRIM is revoked to prevent verifiers from accepting it.

If it is acceptable for a device to be running the old firmware or the new firmware then both CoRIMs remain valid. If both are loaded into a Verifier then they are entirely separate. The Verifier process them individually, and will accept Conditional Endorsements provided in either.

If it is not acceptable for a device to be running a version of firmware then the ID of the CoMID describing the measurements of that firmware is added to a CRL, or is dropped from the latest version of the relevant CoRIM file.

# CoRIMs describing acceptable system states

This section provides example CoRIMs for the system at the top of the page. A verifier may be loaded with multiple CoRIMs with the same format.

## Composition of a DICE/SPDM TE

A DICE/SPDM attester reports two or more different sets of attestation results:
* Each DICE layer reports one or more DICE TcbInfo extensions. Each measurement within these is converted into an environment-map and measurement-map
 * The DICE measurements can also be in DICE MultiTcbInfo extensions
* The SPDM layer reports a measurement manifest to provide the environment-map for one or more SPDM measurements
* In most cases each DICE or SPDM measurement will appear in a different environment-map
 * When there are different measurements of the same object, for example a hash and a SVN, they can be combined into one environment-map

The DICE conversion rules do not provide a way to set the codepoint which DICE claims are associated with. This means that if there are multiple DICE measurements (for example because there are multiple TcbInfo extensions in the certificate chain) containing a measurement of the same type, then each must have a different environment-map.

A common composition is that different layers of a DICE/SPDM desired state are in multiple CoRIM files. In the example above, there might be one file holding DICE L0 and L1 reference values and another holding the SPDM reference values. These CoRIM files could be signed by different endorsers, each authorized by a different root key.

In the *Tags* model, the lower level CoMID tag matches against measurements of DICE L0/L1. If these measurements match then the CoMID adds a Conditional Endorsement (the linking endorsement). The higher level CoMID matches against SPDM measurements (in L2). It also matches against the linking endorsement added by the lower level tag.

In the *Tags* model, the Verifier considers all Reference Value Triples and Endorsed Value Triples within a CoMID tag as a *group*. If all Reference Values in the group match the Accepted Claims Set then all Endorsed Value Triples in the group are added to the Accepted Claims Set.

## Example contents of the DICE L0/L1 CoMID

A device may have multiple acceptable system states, for example the Endorser policy may be that the 1.0 firmware and the 1.1 firmware both provide acceptable security. CoRIM must provide a way for the Endorser to represent this policy.

The Endorser should publish one CoMID tag for each acceptable state (or partial state). The Verifier behavior is the same whether these tags are in the same CoRIM file, each is in its own CoRIM file, or some combination of these. Because the Verifier processes each tag separately it will not mix up measurements for different states.

For example, the following triples (part of a CoMID tag) indicate that if the L0 firmware and L1 firmware measurements have specific hashes then the version number for that firmware is the value in the endorsement.

```comid
  / comid.triples / 4 : {
    / comid.reference-triples / 0 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** DICE L0 Firmware ** /
            / comid.class-id / 0 : / 2.16.1.2.3.4 / 111(h'6001020304'),
            / comid.vendor / 1 : "example.com",
            / comid.layer / 3 : 0
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.digests / 2 : [
              [
                / sha-384 / 7,
                h'15E77D6F133252F1DB7044901313884F2977D2109B33C79F33E079BFC78865255C0FB733C240FDDA544B8215D7B8F815'
              ]
            ]
          }
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** DICE L1 Firmware ** /
            / comid.class-id / 0 : / 2.16.1.2.3.5 / 111(h'6001020305'),
            / comid.vendor / 1 : "example.com",
            / comid.layer / 3 : 1
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.digests / 2 : [
              [
                / sha-384 / 7,
                h'2977D2109B33C79F33E079BFC78865255C0FB733C240FDDA544B8215D7B8F81515E77D6F133252F1DB7044901313884F'
              ]
            ]
          }
        }
      ],
    ],
    / comid.endorsed-triples / 1 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** DICE L1 Firmware ** /
            / comid.class-id / 0 : / 2.16.1.2.3.5 / 111(h'6001020305'),
            / comid.vendor / 1 : "example.com",
            / comid.layer / 3 : 1
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.ver / 0 : {
              / version / 0 : "1.0",
              / version-scheme / 1 : / alphanumeric / 3
            }
          }
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** L1 Firmware acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.3.6 / 111(h'6001020306'),
            / comid.vendor / 1 : "example.com",
            / comid.layer / 3 : 1
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          }
        }
      ]
    ],
  }
```
This CoMID tag adds an Endorsement containing a string representation of the L1 firmware version number to the environment associated with the L1 firmware. If the manufacturer of the L1 firmware always issues the same L0 firmware with each L1 version then the version number of L0 firmware is implied and does not need to be provided.

This CoMID tag adds a second Endorsement indicating that the Endorser considers the L1 firmware to be acceptable. Each version of the CoMID uses the same value in the tag so that a relying party, or a chained Conditional Endorsement, can match against the Endorsed value.

A `domain-membership-triple` can be added to describe the relationship between different `environment-map`s described in the tag.

## Multiple Authorities

The Verifier is configured with a list of CoRIM files to process by the Verifier Owner (who may coordinate with a Relying Party). These files may be supplemented by files named in URL hints. URL hints are provided in DICE certificate extensions, SPDM manifests and in CoRIM `corim-locator-map`s.

The Verifier will this often be configured with many CoRIM files, each issued by a different authority.

This is the desired behavior in a general purpose Verifier which is part of an operating system, as that verifier must be able to process and recognize devices from many different manufacturers (and the TEs within those devices). The Verifier will be configured with multiple acceptable states for each TE - for example the states which correspond with different versions of the device firmware.

Unless the Endorser is confident that all CoRIM files come from the same authority, a higher level CoMID file which is matching against an Endorsement should use the authorized-by field in the linking Reference Value to ensure that it only matches against an Endorsement issued by the correct lower layer authority.

If the authorized-by field is missing then the Verifier will not be able to detect an authority which adds an Endorsement outside its area of expertise.

For example, this is a higher level CoMID tag which matches the lower level tag shown above.

```comid
  / comid.triples / 4 : {
    / comid.reference-triples / 0 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** SPDM Firmware ** /
            / comid.class-id / 0 : / 2.16.1.2.4.1 / 111(h'6001020401'),
            / comid.vendor / 1 : "example2.com",
            / comid.layer / 3 : 2
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.digests / 2 : [
              [
                / sha-384 / 7,
                h'4901313884F2977D2109B33C79F33E079BFC78865255C0B704FB733C240FDDA544B8215D7B8F81515E77D6F133252F1D'
              ]
            ]
          }
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** L1 Firmware acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.3.6 / 111(h'6001020306'),
            / comid.vendor / 1 : "example.com",
            / comid.layer / 3 : 1
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-example-com-key-here / ]
        }
      ]
    ],
    / comid.endorsed-triples / 1 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** SPDM Firmware acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.4.2 / 111(h'6001020402'),
            / comid.vendor / 1 : "example2.com",
            / comid.layer / 3 : 2
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          }
        }
      ]
    ],
  }
```
This tag tells the Verifier that if the measurement of the SPDM firmware (OID ending 4.1) has a particular value, and the correct authority has endorsed the L0/L1 firmware running on the device, then the state of the TE is acceptable.

The discussion continues on [Composite Device Description using tags (page 2)](https://github.com/ietf-rats-wg/draft-ietf-rats-corim/wiki/Composite-device-description-using-tags-(page-2)).

Part 2 contains the example CoRIM which describes how the top level system is constructed from the four individual TEs.
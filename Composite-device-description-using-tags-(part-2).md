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

# Copied from page 1 unedited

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

When a DICE layer produces multiple measurements they will normally have different contain a different encoding in their `environment-map`. A DICE measurement can have multiple values in its `measurement-map` but this will normally only happen when the values are related, for example a version string, svn and hash each referring to the same object.

A SPDM attester using the indirect mode of _DICE Evidence Binding_ reports measurements in a similar format to DICE measurements.

Note that in these cases, the value of the `environment-map` is chosen by the AE, which also fills in the `measurement-map` with measurements of the TE.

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
The negative codepoints within `measurement-values-map` must be interpreted within the namespace defined by `environment-map`. Unlike positive codepoints, the syntax of the `measurement-values-map` entry cannot be inferred from its codepoint. Negative codepoint -A may have completely different syntax and meaning depending on the `environment-map` it is associated with.

# CoRIM lifecycle

Endorsers create CoRIMs containing conditional endorsements which describe acceptable system states (or states of part of the system). A signature over the CoRIM indicates which Endorser is claiming that this is an acceptable system state.

Each Relying Party configures its Verifier with authority keys used by Endorsers which it trusts. The path for distributing keys from Endorser to Verifier is not secure, but the signature over the CoRIM provides integrity protection if an attacker tries to add an invalid CoRIM into the Verifier.

If, after issuing a CoRIM, the Endorser discovers that the state described by part of the CoRIM is no longer acceptable then it must revoke the CoRIM.

If the CoRIM has an not-after field in the signature then it will automatically expire at that time. The Endorser can choose not to issue a replacement CoRIM with a later not-after time. If CoRIMs are large then this is a lot of data to re-download on every signature check.

If the CoRIM signature has a long expiration time then an attacker may be able to replay old versions of the CoRIM until the not-after time.

## Update Flow

After a firmware update a new CoRIM must be signed and published describing the new acceptable state. The new CoRIM will contain reference measurements matching the new firmware, for example it will contain hashes of the firmware.

If the old firmware is no longer acceptable, for example because it contains a security vulnerability, then its CoRIM is revoked to prevent verifiers from accepting it.

If it is acceptable for a device to be running the old firmware or the new firmware then both CoRIMs remain valid. If both are loaded into a Verifier then they are entirely separate. The Verifier process them individually, and will accept Conditional Endorsements provided in either. If .

## Revoking a CoRIM tag

CoRIM Revocation Lists (CRLs) can be used to mitigate this. If a CoRIM includes a pointer to a CRL then the CRL must be fetched and checked before tags in the CoRIM are accepted. The Verifier must only accept a CRL if it is correctly signed, and the signature chain for the CRL has the same authority key as the signature chain for the CoRIM which points to it. If no valid CRL is found then the entire CoRIM file must be ignored.

If the tag-id field for a tag is present in the CRL then the tag is not valid and must be ignored by the Verifier. The Endorser adds entries to the CRL to revoke tags within CoRIMs it has previously signed.

TODO: Do we want a way to revoke entire CoRIMs

# Describing the acceptable system states

The CoRIM format gives endorsers flexibility in writing CoRIM files which describe acceptable, or expected, system states.

An endorser could create a single CoRIM describing the entire expected system state. This CoRIM would contain the expected states of all measurements within the system. This would be a reasonable thing to do if the desired behavior is to check that the new system state is unchanged from a previously recorded state. This file could be created automatically when the system is created, and verified when necessary going forward.

Using a single file to describe the expected state is difficult to manage when the expected state is more flexible.

For example, the relying parties idea of the expected system state may include semantics similar to these:
* TE #1 and #2 must be running the manufacturer's firmware, version 1.0 or 1.1, but there is no requirement that they are running the same firmware
 * During an upgrade, the two TEs may briefly run different firmware
* TE #4 may run any firmware approved by the manufacturer, providing that it has not been revoked
* TE #3 must run an approved bootloader supplied by entity A, plus approved main firmware from entity B, providing that neither has been revoked

The discussions below allow a CoRIM author to express all the policies described above, plus more.

## Multiple acceptable states for the same device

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

If there are multiple acceptable versions of L0/L1 firmware then instead of, or in addition to the version tag above, each should add an identical Endorsement, that is one with the same value `environment-map` and `measurement-map. This endorsement can be matched by higher level CoMID tags. In the example above the measurement with class-id 2.16.1.2.3.6 can be used for this function.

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
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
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



# CoRIM Encoding for use cases related to this example

## Composition of many independent TEs

In the example shown at the top of the page, if the TEs measured by each of the four attesters are different then each will present an endorsement within a separate environment. The same mechanism can be used to match against the top level Endorsement corresponding to each environment.

For example, this is a board level CoMID tag which matches four TEs similar to those described below. This tag would be issued by an integrator

```comid
  / comid.triples / 4 : {
    / comid.reference-triples / 0 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #1 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.4.2 / 111(h'6001020402'),
            / comid.vendor / 1 : "example2.com",
            / comid.layer / 3 : 2
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #2 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.5.1 / 111(h'6001020501'),
            / comid.vendor / 1 : "te2.com"
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #3 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.6.1 / 111(h'6001020601'),
            / comid.vendor / 1 : "generic.com"
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #4 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.7.1 / 111(h'6001020701'),
            / comid.vendor / 1 : "board.com"
          }
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ]
    ],
    / comid.endorsed-triples / 1 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** SPDM Firmware acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.9.1 / 111(h'6001020901'),
            / comid.vendor / 1 : "integrator.com"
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

## Multiple instances of the same device

If there are two or more instances of the same TE present in the system they will return measurements with the same environment-map. These TEs may have the same state, or may have different states, for example during the firmware upgrade process where one TE has been upgraded before the other.

The Verifier needs a way to appraise the state of each TE separately, and to build compound devices containing both TEs.

I propose adding the `source` field to `environment-map` to allow the Verifier to do this. The updated `environment-map` will have this format:

~~~ cddl
environment-map = non-empty<{
  ? &(class: 0) => class-map
  ? &(instance: 1) => $instance-id-type-choice
  ? &(group: 2) => $group-id-type-choice
  ? &(source: 3) => int .default 0
}>
~~~

An `environment-map` without a source field encodes the source value 0. If a CoMID tag does not contain any `source` fields then the rules in this section do not alter the way it is processed.

The source field is used to distinguish between Claims relating to different environments. All Evidence Claims from the same AE, or group of related AEs, must have the same source value. The evidence collection protocol determines when AEs are related. One example of related AEs is the Evidence returned in a SPDM response and in the DICE certificates which authorize the key which signed that response.

The `source` field in the ACS also identifies which group of related AEs created the Evidence claim. The Verifier adds Evidence to the ACS from one or more evidence collectors, each of which provides one or more `source` values. The Verifier must allocate a different AVS `source` value for each evidence-collector-source pairing. This lets the Verifier distinguish between measurements from different sources.

When extending the ACS, the `source` field in triples within a group are used to indicate when multiple entities are being combined. The source values in the group identify variables which each match against one of the values in the ACS. The same variables are used when adding Endorsements from the group to the ACS.

The verifier starts by matching the `source` values in the Reference Values against source values in the ACS - for example it might note that an ACS with `source`=2 matches against a Reference Value with source=1. Based on this the Verifier notes that V2=1. Any Endorsements with source=2 will be added to source 1 in the ACS. If a source value in an Endorsement is not present in any Reference Value then the Verifier allocates a new source value for that variable.

The CoMID tag below matches against the four TEs in the diagram at the start of this section, when TE #1 and TE #2 are the same. This tag would be issued by an integrator.

```comid
  / comid.triples / 4 : {
    / comid.reference-triples / 0 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #1 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.4.2 / 111(h'6001020402'),
            / comid.vendor / 1 : "example2.com",
            / comid.layer / 3 : 2
          }
          / comid.source omitted because it has the value 0 for this reference value /
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #2 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.4.2 / 111(h'6001020402'),
            / comid.vendor / 1 : "example2.com",
            / comid.layer / 3 : 2
          },
          / comid.source / 3 : 1
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #3 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.6.1 / 111(h'6001020601'),
            / comid.vendor / 1 : "generic.com"
          },
          / comid.source / 3 : 2
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ],
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** TE #4 acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.7.1 / 111(h'6001020701'),
            / comid.vendor / 1 : "board.com"
          },
          / comid.source / 3 : 3
        },
        / measurement-map / {
          / comid.mval / 1 : {
            / comid.raw-value / 4 : / "OK" / h'4F4B'
          },
          / authorized-by / 2 : #6.558 / COSE_Key / [ / TODO-insert-key-here / ]
        }
      ]
    ],
    / comid.endorsed-triples / 1 : [
      [
        / environment-map / {
          / comid.class / 0 : {
            / ** SPDM Firmware acceptable ** /
            / comid.class-id / 0 : / 2.16.1.2.9.1 / 111(h'6001020901'),
            / comid.vendor / 1 : "integrator.com"
          },
          / comid.source / 3 : 9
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

In the above CoMID tag, each of the Reference Values has a different value for `source`, indicating that the ACS entries it matches against must come from different AEs. The success Endorsement is added to source=9, which means that the Verifier will allocate a new source value when adding that value to the ACS.

## Identifying the connection between TEs and slots

_TODO: Add keys triples. Device Identity Triple is intended to match against a key provided by device (eg DeviceID key). Attestation Keys triple is a key to be used for something else, eg identifying which SSH key to use_

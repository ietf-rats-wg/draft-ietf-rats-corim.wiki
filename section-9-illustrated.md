High-level depiction of the logical flow of the Reference Verifier described in Section 9.

```mermaid
graph TD
    %% Input Layer
    subgraph Inputs [External Inputs]
        E[Evidence]
        C[CoRIM/CoMID]
        P[Appraisal Policy]
    end

    %% Phase 1 & 2
    subgraph Phase1_2 [Phases 1 & 2: Initialization]
        V[Validate & Transform] --> InitACS[Initialize ACS]
        E --> V
        InitACS -- "Claims tagged with <br/>'Attester' Authority" --> ACS((ACS))
    end

    %% Phase 3
    subgraph Phase3 [Phase 3: Corroboration]
        C --> FilterRef[Extract Reference Values]
        FilterRef --> MatchRef{Match Env & <br/>Measurement?}
        ACS <--> MatchRef
        MatchRef -- Yes --> UpdateAuth[Add 'Reference Provider' <br/>Authority to Claim]
        UpdateAuth --> ACS
    end

    %% Phase 4
    subgraph Phase4 [Phase 4: Endorsement]
        C --> FilterEndo[Extract Endorsed Values]
        FilterEndo --> CheckCond{Condition <br/>Met in ACS?}
        ACS <--> CheckCond
        CheckCond -- Yes --> AddEndo[Add Endorsed Claim <br/>to ACS]
        AddEndo --> ACS
    end

    %% Phase 5
    subgraph Phase5 [Phase 5: Result Generation]
        ACS --> PolicyEval{Apply Policy <br/>to ACS}
        P --> PolicyEval
        PolicyEval --> ARS[Attestation Result Set]
    end

    %% Styling
    style ACS fill:#f9f,stroke:#333,stroke-width:2px
    style ARS fill:#00ff00,color:#000
    style E fill:#fff4dd
    style C fill:#fff4dd
```
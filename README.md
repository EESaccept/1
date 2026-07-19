```mermaid
graph TD
    classDef exp fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px;
    classDef sim fill:#e8f5e9,stroke:#43a047,stroke-width:2px;
    classDef ml fill:#fff3e0,stroke:#fb8c00,stroke-width:2px;
    classDef des fill:#fce4ec,stroke:#d81b60,stroke-width:2px;
    classDef out fill:#ffffff,stroke:#757575,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph Module_I [Module I: Multiscale Experimental Characterization]
        SRO[SRO: ssNMR, XAFS]:::exp
        MRO[MRO: PDF, Total Scattering]:::exp
    end

    subgraph Module_II [Module II: Theoretical Simulations]
        AIMD[Ab initio / AIMD]:::sim
        RMC[Reverse Monte Carlo Refinement]:::sim
    end

    subgraph Module_III [Module III: Machine Learning & Data-Driven Tools]
        MLP[ML Interatomic Potentials]:::ml
        AI_Screen[ML-based Property Screening]:::ml
    end

    subgraph Module_IV [Module IV: Rational Design & Outcomes]
        Mech[Transport Mechanism Elucidation]:::des
        Target[High-throughput Material Discovery]:::des
    end

    O1{{CNs, Bond lengths, Connectivity}}:::out
    O2{{Experimentally Validated 3D Models}}:::out
    O3{{Large-scale Dynamics & GFA}}:::out
    O4{{Targeted Properties: High Conductivity}}:::out

    SRO & MRO -->|Provides specific structural info| O1
    MRO -.->|Experimental Data Input Raman/PDF| RMC
    AIMD -.->|Training Data Generation| MLP
    RMC -->|Validates Model Structure| O2
    O2 -->|Refined Structure Input| MLP
    
    MLP -->|Simulates| O3
    AI_Screen -->|Predicts| O3
    
    O3 --> Mech
    O3 --> Target
    Mech & Target -->|Guides design| O4
    
    O4 == Closed-loop feedback for new ASE synthesis ==> Module_I

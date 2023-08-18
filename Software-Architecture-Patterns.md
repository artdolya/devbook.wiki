# Layered
A Layered architecture divides an application into logical layers
```mermaid
flowchart TB
direction TB
    subgraph l1 [ ]
        direction LR
        p00["Presentation"]~~~r1[ ]~~~p01[Component]~~~p02[Component]~~~p03[Component]~~~p04{{Closed}}
    end
    subgraph l2 [ ]
        direction LR
        b0["Business"]~~~o0[ ]~~~r2[ ]~~~b1[Component]~~~b2[Component]~~~b3[Component]~~~b4{{Closed}}
    end
    subgraph l3 [ ]
        direction LR
        p10["Services"]~~~r3[ ]~~~s1[Component]~~~s2[Component]~~~s3[Component]~~~s4{{Open}}
    end
    subgraph l4 [ ]
        direction LR
        s0["Persistence"]~~~o1[ ]~~~r4[ ]~~~p11[Component]~~~p12[Component]~~~p13[Component]~~~p14{{Closed}}
    end
    subgraph l5 [ ]
        direction LR
        d0["Database #nbsp; #nbsp; #nbsp;"]~~~r5[ ]~~~d1[("#nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp;")]~~~d2[("#nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp;")]~~~d3[("#nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp; #nbsp;")]~~~d4{{Closed}}
    end

r0[Request] --> l1 --> l2 --> l3 --> l4 --> l5
l2 --> l4
style r0 fill:#FFFFFF00, stroke:#FFFFFF00;
style r1 fill:#FFFFFF00, stroke:#FFFFFF00;
style r2 fill:#FFFFFF00, stroke:#FFFFFF00;
style r3 fill:#FFFFFF00, stroke:#FFFFFF00;
style r4 fill:#FFFFFF00, stroke:#FFFFFF00;
style r5 fill:#FFFFFF00, stroke:#FFFFFF00;
style o0 fill:#FFFFFF00, stroke:#FFFFFF00;
style o1 fill:#FFFFFF00, stroke:#FFFFFF00;
style p00 fill:#FFFFFF00, stroke:#FFFFFF00;
style b0 fill:#FFFFFF00, stroke:#FFFFFF00;
style p10 fill:#FFFFFF00, stroke:#FFFFFF00;
style d0 fill:#FFFFFF00, stroke:#FFFFFF00;
style s0 fill:#FFFFFF00, stroke:#FFFFFF00;

```
# N-Tier

# Client-Server

# Broker

# Master-slave

# Monolitic

# SOA

# Microsevices

# MVC

# MVVM



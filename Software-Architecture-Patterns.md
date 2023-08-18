# Layered
A Layered architecture divides an application into logical layers
```mermaid
flowchart TB
direction TB
    subgraph l1 [ ]
        direction LR
        p00[Presentation]~~~p01[Component]~~~p02[Component]~~~p03[Component]
    end
    subgraph l2 [ ]
        b0[Business]~~~b1[Component]~~~b2[Component]~~~b3[Component]
    end
    subgraph l3 [ ]
        p10[Persistance]~~~p11[Component]~~~p12[Component]~~~p13[Component]
    end
    subgraph l4 [ ]
        d0[Database]~~~d1[(Component)]~~~d2[(Component)]~~~d3[(Component)]
    end
l1~~~l2~~~l3~~~l4
style p00 fill:#FFFFFF00, stroke:#FFFFFF00;
style b0 fill:#FFFFFF00, stroke:#FFFFFF00;
style p10 fill:#FFFFFF00, stroke:#FFFFFF00;
style d0 fill:#FFFFFF00, stroke:#FFFFFF00;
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



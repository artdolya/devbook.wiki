# Layered
```mermaid
flowchart TB
direction TB
    subgraph l1 [Presentation]
        direction LR
        p1[Component]~~~p2[Component]~~~p3[Component]
    end
    subgraph l2 [Business]
        b1{{Component}}~~~b2{{Component}}~~~b3{{Component}}
    end
    subgraph l3 [Persistance]
        p4[\Component\]~~~p5[\Component\]~~~p6[\Component\]
    end
    subgraph l4 [Data]
        d1[(Component)]~~~d2[(Component)]~~~d3[(Component)]
    end
l1~~~l2~~~l3~~~l4
```


# Client-Server

# Broker

# Master-slave

# Monolitic

# SOA

# Microsevices

# MVC

# MVVM



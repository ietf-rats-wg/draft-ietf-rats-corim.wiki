```mermaid
flowchart TD
    A --> B
    A --> C
    B --> D
    B --> E
    subgraph " "
       A --- a((a))
    end
    subgraph " "
       B --- b((b))
       B --- x((x))
    end
    subgraph " "
       C --- c((c))
    end
    subgraph " "
       D --- d((d))
       D --- y((y))
    end
    subgraph " "

       E --- e((e))
    end
```

---
title: Diagrama de Classes
---

```mermaid
classDiagram
    class SistemaControle {
        +gerenciarBombas()
        +gerenciarValvulas()
    }

    class Bomba {
        -id: String
        -potencia: int
        -status: boolean
        +ajustarPotencia()
    }

    class Valvula {
        <<abstract>>
        -id: String
    }

    class ValvulaOnOff {
        -status: boolean
        +abrir()
        +fechar()
    }

    class ValvulaVazao {
        -posicao: int
        +ajustarPosicao()
    }

    class Tanque {
        -id: String
        -capacidade: int
        -nivel: int
        +esvaziar()
    }

    class Sensor {
        <<abstract>>
        -id: String
    }

    class SensorNivel {
        +lerNivel()
    }

    class SensorPressao {
        +lerPressao()
    }

    class Corante {
        -id: String
        -quantidade: int
    }

    class CentralMonitoramento {
        +monitorarStatus()
        +iniciarProducao()
        +emitirRelatorio()
    }

    class PCP {
        +enviarComando()
    }

    SistemaControle --> Bomba
    SistemaControle --> Valvula
    SistemaControle --> Tanque
    Valvula <|-- ValvulaOnOff
    Valvula <|-- ValvulaVazao
    Sensor <|-- SensorNivel
    Sensor <|-- SensorPressao
    CentralMonitoramento --> SistemaControle
    CentralMonitoramento --> PCP
    Tanque --> SensorNivel
```

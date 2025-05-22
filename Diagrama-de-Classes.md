# Diagrama de Classes

```mermaid
classDiagram
    class SistemaControle {
        +monitorarStatusEquipamentos()
        +controlarValvula(idValvula, estado/posicao)
        +controlarBomba(idBomba, potencia)
        +liberarEsvaziamentoTanque(idTanque)
        +iniciarProducao(cor, quantidade)
        +gerarRelatorioProducao(periodo)
        +reverterStatusValvula(idValvula)
        +receberDadosSensor(idSensor, valor)
    }

    class Equipamento {
        -id: String
        -status: String
        +obterStatus(): String
    }

    class Bomba {
        -potencia: Integer
        +ajustarPotencia(potencia: Integer)
    }

    class Valvula {
        -estado: String
        -posicaoVazao: Integer
        +abrir()
        +fechar()
        +ajustarPosicaoVazao(posicao: Integer)
    }

    class ValvulaBase {
    }

    class ValvulaCorante {
    }

    class ValvulaTanque {
    }

    class Sensor {
        -tipo: String
        -valor: Float
        +lerValor(): Float
    }

    class SensorPressao {
    }

    class SensorNivel {
    }

    class Tanque {
        -nivel: Float
        -capacidade: Float
        +esvaziar()
        +obterNivel(): Float
    }

    class Misturador {
        +misturar()
    }

    class Corante {
        -tipo: String
        -quantidade: Float
    }

    class Base {
        -tipo: String
    }

    class RelatorioProducao {
        -data: Date
        -produtosProduzidos: Map<String, Float>
        +gerar()
    }

    SistemaControle "1" -- "N" Equipamento : controla >
    Equipamento <|-- Bomba
    Equipamento <|-- Valvula
    Equipamento <|-- Tanque
    Equipamento <|-- Misturador
    Equipamento <|-- Sensor

    Valvula <|-- ValvulaBase
    Valvula <|-- ValvulaCorante
    Valvula <|-- ValvulaTanque

    Sensor <|-- SensorPressao
    Sensor <|-- SensorNivel

    Bomba "1" -- "1" Base : fornece >
    ValvulaCorante "1" -- "1" Corante : controla fluxo >
    Misturador "1" -- "N" Base : recebe >
    Misturador "1" -- "N" Corante : recebe >
    Misturador "1" -- "N" Tanque : despeja em >
    Tanque "1" -- "1" Caminhao : esvazia para >
    SistemaControle "1" -- "1" RelatorioProducao : gera >
```
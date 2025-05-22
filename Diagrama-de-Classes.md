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

Descrição das Classes:

- **SistemaControle:** Representa o software de controle central. Contém métodos para interagir com todos os componentes da linha e gerenciar a produção.
- **Equipamento:** Classe abstrata base para todos os componentes físicos da linha de produção (bombas, válvulas, tanques, misturadores, sensores).
- **Bomba:** Representa as bombas B1 e B2. Possui a funcionalidade de ajustar a potência para controlar a vazão.
- **Válvula:** Classe abstrata para os diferentes tipos de válvulas. Contém métodos para abrir, fechar e ajustar a posição de vazão, conforme aplicável.
- **ValvulaBase:** Herda de Valvula. Representa V1 e V2, que são abertas/fechadas.
- **ValvulaCorante:** Herda de Valvula. Representa V3 a V8, com 8 posições de controle de vazão.
- **ValvulaTanque:** Herda de Valvula. Representa V9 a V16, que são abertas/fechadas.
- **Sensor:** Classe abstrata para os sensores.
- **SensorPressao:** Herda de Sensor. Representa os sensores de pressão.
- **SensorNivel:** Herda de Sensor. Representa os sensores de nível dos tanques.
- **Tanque:** Representa os tanques de armazenamento E-7 a E-13. Possui atributos de nível e capacidade, e a capacidade de ser esvaziado.
- **Misturador:** Representa os misturadores M1 e M2. Responsável por misturar as tintas.
- **Corante:** Representa os corantes (azul, vermelho, verde).
- **Base:** Representa as bases fornecidas pelas bombas B1 e B2.
- **RelatorioProducao:** Classe para gerenciar e gerar os relatórios diários de produção.
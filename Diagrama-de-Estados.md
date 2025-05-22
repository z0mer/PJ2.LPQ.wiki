##  Diagrama de Estado - Tanque

```mermaid
stateDiagram
    [*] --> Vazio
    Vazio --> Enchendo: Iniciar Enchimento
    Enchendo --> Cheio: Nível Atingido
    Cheio --> ProntopEsvaziar: Solicitar Esvaziamento (Operador)
    ProntopEsvaziar --> EsvaziandoCaminhao: Caminhão Aprovado
    EsvaziandoCaminhao --> Vazio: Esvaziamento Concluído
    Enchendo --> Erro: Falha no Enchimento
    EsvaziandoCaminhao --> Erro: Falha no Esvaziamento
    Erro --> Vazio: Reset
```

### Descrição:
O Diagrama de Estado do Tanque descreve os diferentes estados pelos quais um tanque de tinta passa ao longo do tempo e as transições entre esses estados. Os estados incluem "Vazio", "Enchendo", "Cheio", "Pronto para Esvaziar", "Esvaziando Caminhão" e "Erro". As transições são causadas por eventos como o início do enchimento, o nível atingido, a solicitação de esvaziamento e a aprovação do caminhão. Também são representados estados de erro e a transição de "Reset" para recuperação.

---

## Diagrama de Estado: Válvula

```mermaid
stateDiagram
    [*] --> Fechada
    Fechada --> Abrindo: abrir()
    Abrindo --> Aberta: Abertura Completa
    Aberta --> Fechando: fechar()
    Fechando --> Fechada: Fechamento Completo
    Abrindo --> Erro: Falha ao Abrir
    Fechando --> Erro: Falha ao Fechar
    Erro --> Fechada: reset()
```

### Descrição:
O Diagrama de Estado da Válvula descreve os diferentes estados pelos quais uma válvula passa ao longo do tempo. Os estados incluem "Fechada", "Abrindo", "Aberta", "Fechando" e "Erro". As transições são causadas por comandos para abrir ou fechar a válvula, eventos que indicam a conclusão da abertura ou fechamento, e eventos de falha.

---

## Diagrama de Estado - Bomba

```mermaid
stateDiagram
    [*] --> Desligada
    Desligada --> Ligando: ligar()
    Ligando --> Ligada: Velocidade Nominal
    Ligada --> Acelerando: aumentarPotencia()
    Acelerando --> Ligada: PotenciaAtingida
    Ligada --> Desacelerando: diminuirPotencia()
    Desacelerando --> Ligada: PotenciaAtingida
    Ligada --> Desligando: desligar()
    Desligando --> Desligada: Desligada
    Ligada --> Falha: OcorreuFalha
    Falha --> Desligada: reset()
```

### Descrição:
O Diagrama de Estado da Bomba descreve os diferentes estados pelos quais uma bomba passa ao longo do tempo. Os estados incluem "Desligada", "Ligando", "Ligada", "Acelerando", "Desacelerando" e "Falha". As transições são causadas por comandos para ligar ou desligar a bomba, aumentar ou diminuir a potência, eventos que indicam que a potência desejada foi atingida e eventos de falha.

---

## Diagrama de Estado - Misturador 

```mermaid
stateDiagram
    [*] --> Desligado
    Desligado --> Ligando: ligar()
    Ligando --> Ligado: Velocidade Nominal
    Ligado --> Misturando: iniciarMistura()
    Misturando --> Parando: pararMistura()
    Parando --> Ligado: Parada Completa
    Ligado --> Desligado: desligar()
    Ligado --> Falha: OcorreuFalha
    Falha --> Desligado: reset()
```

### Descrição:
O Diagrama de Estado do Misturador descreve os diferentes estados pelos quais um misturador passa ao longo do tempo. Os estados incluem "Desligado", "Ligando", "Ligado", "Misturando", "Parando" e "Falha". As transições são causadas por comandos para ligar ou desligar o misturador, iniciar ou parar a mistura, eventos que indicam que a velocidade nominal foi atingida e eventos de falha.

---

## Diagrama de Estado - Sensor

```mermaid
stateDiagram
    [*] --> Ativo
    Ativo --> Inativo: desligar()
    Inativo --> Ativo: ligar()
    Ativo --> Erro: LeituraInvalida
    Erro --> Ativo: reset()
```

### Descrição:
O Diagrama de Estado do Sensor descreve os diferentes estados pelos quais um sensor passa ao longo do tempo. Os estados incluem "Ativo", "Inativo" e "Erro". As transições são causadas por comandos para ligar ou desligar o sensor e eventos que indicam uma leitura inválida.
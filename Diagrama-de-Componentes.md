```mermaid
%% Diagrama de Componentes
componentDiagram
    [Sistema de Controle] as SC
    [Módulo de Gerenciamento de Equipamentos] as MGE
    [Módulo de Gerenciamento de Produção] as MGP
    [Módulo de Relatórios] as MR
    [Módulo de Segurança] as MS
    [Módulo de Comunicação com Hardware] as MCH
    [API de Bombas] as APB
    [API de Válvulas] as APV
    [API de Sensores] as APS
    [API de Tanques] as APT
    [API de Misturadores] as APM
    [Interface com PCP] as IPCP
    [Banco de Dados de Produção] as BDP
    [Drivers de Comunicação] as DC
    [Hardware de E/S] as HIO

    SC --> MGE
    SC --> MGP
    SC --> MR
    SC --> MS
    SC --> MCH

    MGE ..> APB
    MGE ..> APV
    MGE ..> APS
    MGE ..> APT
    MGE ..> APM

    MGP ..> MGE
    MGP --> IPCP

    MR ..> BDP
    MS ..> MGE
    MCH --> DC
    DC <--> HIO
```

### Descrição: 
O Diagrama de Componentes descreve a arquitetura do software do sistema de controle, mostrando os componentes de software e suas dependências. Os componentes representam módulos de software com responsabilidades específicas, como "Módulo de Gerenciamento de Equipamentos", "Módulo de Gerenciamento de Produção", "Módulo de Relatórios", "Módulo de Segurança" e "Módulo de Comunicação com Hardware". As dependências mostram como esses módulos interagem e usam uns aos outros. As "APIs" representam interfaces para controlar os diferentes tipos de equipamentos.
![Diagrama de Componentes](https://github.com/z0mer/PJ2.LPQ/blob/main/DiagDeComponentes.png)

## Descrição ⬇️

**Propósito:** mostrar a **arquitetura modular**, sistemas externos e protocolos de comunicação.

- **Sistemas Corporativos**  
  - **Sistema Comercial** (REST → fórmulas)  
  - **PCP** (SOAP → ordens)  
  - **ERP** (integração opcional)

- **Central de Controle**  
  - **ControleProdução** (componente orquestrador)  
  - **GerenciadorBombas**, **GerenciadorValvulas**, **MisturadorController**  
  - **Monitoramento**, **SensoresInterface**, **InterfaceOperador**  
  - **BancoDados** (database)  
  - **EquipamentosInterface**

- **Interfaces Externas**  
  - **TerminalCaminhão**, **PainelEmergência**

- **Dispositivos Físicos**  
  - Tanques E7–E13, Misturadores, Bomba B1/B2, Válvulas V1–V16, Sensores

- **Protocolos de Comunicação**  
  - OPC_UA, RS-485, IO-Link, Profinet, Modbus TCP, JDBC/SQL, SOAP, REST
![Diagrama de Implantação](https://github.com/z0mer/PJ2.LPQ/blob/main/DiagramaDeImplantacao.png)

## Descrição ⬇️

**Propósito:** representar o **ambiente físico** e onde cada componente é executado.

- **Nó “Servidor Central”**  
  - Hospeda ControleProdução, GerenciadorBombas, GerenciadorVálvulas, MisturadorController, Monitoramento, BancoDados

- **Nó “PLC Equipamentos”**  
  - Executa EquipamentosInterface para comunicação industrial

- **Nó “Estação HMI Central”**  
  - Roda InterfaceOperador

- **Nó “Sensores e Atuadores”**  
  - Contém fisicamente Sensores, Válvulas & Bombas, Misturadores, Tanques

- **Redes e Conexões**  
  - **Rede Industrial:** I/O-Link, Modbus TCP, Profinet  
  - **LAN/TCP:** comunicação entre Estação HMI, Servidor Central e Sistemas Corporativos
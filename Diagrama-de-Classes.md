![Diagrama de Classes](https://github.com/z0mer/PJ2.LPQ/blob/main/DiagramaDeClasses.png)

## Descrição ⬇️

**Propósito:** representar as **entidades** do domínio, seus **atributos**, **métodos** e **relações**.

### Pacote Domínio
- **OrdemProducao**  
  - *Atributos:* id, produto, quantidade  
  - *Métodos:* iniciar(), gerarRelatorio()  
- **Formula**  
  - *Atributos:* produto, proporcoes (Map<String,double>)  
- **Corante**  
  - *Atributos:* nome, posicaoValve  

**Relações:**  
- OrdemProducao “usa” 1 Formula  
- Formula “contém” * Corante  

### Pacote Infraestrutura
- **Bomba**, **Valvula**, **Misturador**, **Tanque**, **Sensor**  
  - representam hardware e expõem operações (abrir, fechar, ajustarPotencia, iniciarCiclo etc.)
- **ControladorProducao**  
  - orquestra bombas, válvulas, misturadores  
  - notifica anomalia()
- **CentralMonitoramento**  
  - monitora sensores e libera caminhão  
- **InterfaceOperador**  
  - exibe status ao humano  
- **BancoDados**  
  - salva e consulta dados  

**Agregações/Composições:**  
- ControladorProducao *-- Bomba, Valvula, Misturador  
- ControladorProducao o-- BancoDados  
- CentralMonitoramento o-- ControladorProducao, Sensor  
- InterfaceOperador ..> ControladorProducao  
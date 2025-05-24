![Diagrama de Estados](https://github.com/z0mer/PJ2.LPQ/blob/main/DiagramaDeEstados.png)

## Descrição ⬇️

**Propósito:** mapear os **estados internos** do sistema de produção e seus **eventos de transição**.

- **Estados Principais**  
  - **Inativo**: aguardando comando de inicialização  
  - **Configuração**: ajustes de bombas, válvulas e misturadores  
  - **Pronto**: sistema preparado, aguardando ordem  
  - **Ciclo**: execução das etapas (base, corantes, mistura, armazenamento)  
  - **Carregamento**: transferência ao caminhão e fechamento de válvulas  
  - **Emergência**: ativa ao detectar falha crítica

- **Transições e Eventos**  
  1. [*] → Inativo  
  2. Inativo → Configuração (inicializarSistema)  
  3. Configuração → Pronto (configuracaoCompleta)  
  4. Pronto → Ciclo (recebeOrdemProducao)  
  5. Ciclo → Pronto (tanqueCheio)  
  6. Pronto → Carregamento (requisitaCaminhao)  
  7. Carregamento → Pronto (cargaConcluida)  
  8. Pronto → Inativo (finalizarProducao)  
  9. [*] → Emergência (falhaDetectada) – transição global  
 10. Emergência → Configuração (manutencaoConcluida)  
 11. Configuração → Emergência (anomaliaNaTransferencia)
# Diagrama de Sequência

```mermaid
sequenceDiagram
    participant O as Operador da Central
    participant SC as Sistema de Controle
    participant PCP as Sistema de Planejamento de Produção
    participant B1 as Bomba B1
    participant V1 as Válvula V1
    participant V3 as Válvula V3 (Corante Azul)
    participant M1 as Misturador M1
    participant S_Nivel as Sensor de Nível
    participant E7 as Tanque E-7

    O->>SC: 1. Comandar Início de Produção(cor, quantidade)
    activate SC
    SC->>PCP: 2. Solicitar Plano de Produção(cor, quantidade)
    activate PCP
    PCP-->>SC: 3. Enviar Plano de Produção(base, corantes_quantidades)
    deactivate PCP

    SC->>B1: 4. AjustarPotencia(potenciaB1)
    SC->>V1: 5. Abrir()
    SC->>V3: 6. AjustarPosicaoVazao(posicaoV3_Azul)
    SC->>M1: 7. IniciarMistura()

    %% Loop de Monitoramento do Nível (Sem Numeração Automática)
    SC->>S_Nivel: 8. LerValor(Tanque E-7)
    activate S_Nivel
    S_Nivel-->>SC: 9. Nível(valor)
    deactivate S_Nivel
    alt Nível Atingido
        SC->>V1: 10. Fechar()
        SC->>V3: 11. Fechar()
        SC->>M1: 12. PararMistura()
        SC->>E7: 13. AbrirValvulaEntrada()
        E7-->>SC: 14. ConfirmaEntrada()
        SC->>E7: 15. FecharValvulaEntrada()
        SC->>SC: 16. RegistrarProducao(cor, quantidade)
        SC-->>O: 17. Produção Concluída
    end
    deactivate SC
```

Descrição da Sequência:

1. O **Operador da Central** comanda o `Iniciar Produção de Tinta` para o **Sistema de Controle** (SC), especificando a cor e quantidade.
2. O **SC** solicita o plano de produção ao **Sistema de Planejamento de Produção** (PCP).
3. O **PCP** retorna o plano, indicando a base e as quantidades de corantes.
4. O **SC** comanda a **Bomba B1** para ajustar sua potência e a **Válvula V1** para abrir, permitindo o fluxo da base.
5. O **SC** comanda a **Válvula V3** (ex: corante azul) para ajustar sua posição de vazão, controlando a quantidade de corante.
6. O **SC** instrui o **Misturador M1** a iniciar a mistura.
7. O **SC** entra em um loop de monitoramento, lendo o nível do **Tanque E-7** através do **Sensor de Nível**.
8. Quando o nível desejado é atingido, o **SC** fecha a **Válvula V1** e a **Válvula V3**, e para a mistura no **Misturador M1**.
9. O **SC** abre a válvula de entrada do **Tanque E-7** para receber a tinta do misturador.
10. Após a transferência, o **SC** fecha a válvula de entrada do **Tanque E-7**.
11. O **SC** registra a produção e notifica o **Operador da Central** sobre a conclusão.
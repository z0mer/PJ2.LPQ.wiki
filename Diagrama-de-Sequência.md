## Diagrama de Sequência - Iniciar Produção

```mermaid
sequenceDiagram
    participant O as Operador da Central
    participant SC as Sistema de Controle
    participant PCP as Sistema de Planejamento de Produção
    participant B1 as Bomba B1
    participant V1 as Válvula V1
    participant V3 as Válvula V3 (Corante Azul)
    participant M1 as Misturador M1
    participant M2 as Misturador M2
    participant S_Nivel as Sensor de Nível
    participant S_Pressao as Sensor de Pressão
    participant E7 as Tanque E-7
    participant E8 as Tanque E-8
    participant V9 as Válvula V9 (M1 para E-7)
    participant V10 as Válvula V10 (M2 para E-8)

    O->>SC: 1. Comandar Início de Produção(cor, quantidade, misturador, tanque)
    SC->>PCP: 2. Solicitar Plano de Produção(cor, quantidade)
    PCP-->>SC: 3. Enviar Plano de Produção(base, corantes_quantidades)
    SC->>B1: 4. AjustarPotencia(potenciaB1)
    SC->>V1: 5. Abrir()
    SC->>V3: 6. AjustarPosicaoVazao(posicaoV3_Azul)
    SC->>M1: 7. IniciarMistura(tempo, velocidade)
    SC->>S_Pressao: 8. LerPressao()
    S_Pressao-->>SC: 9. Pressao(valor)
    SC->>S_Nivel: 10. LerNivel(Tanque E-7)
    S_Nivel-->>SC: 11. Nivel(valor)
    alt Nível Atingido
        SC->>V1: 12. Fechar()
        SC->>V3: 13. Fechar()
        SC->>M1: 14. PararMistura()
        SC->>V9: 15. Abrir()
        SC->>E7: 16. AbrirValvulaEntrada()
        E7-->>SC: 17. ConfirmaEntrada()
        SC->>E7: 18. FecharValvulaEntrada()
        SC->>V9: 19. Fechar()
        SC->>SC: 20. RegistrarProducao(cor, quantidade)
        SC-->>O: 21. Produção Concluída
    end
```

### Descrição:

O Diagrama de Sequência "Iniciar Produção" descreve a sequência de interações entre o Operador da Central, o Sistema de Controle, o Sistema de Planejamento de Produção (PCP) e os componentes da linha de produção para iniciar o processo de produção de tinta. Ele mostra como o operador comanda o início da produção, como o sistema de controle obtém o plano de produção do PCP, como o sistema de controle ajusta os equipamentos (bomba e válvulas), como o sistema monitora o nível do tanque e como a produção é registrada e concluída.

---

## Diagrama de Sequência - Esvaziar Tanque

```mermaid
sequenceDiagram
    participant O as Operador da Central
    participant SC as Sistema de Controle
    participant E7 as Tanque E-7
    participant CAM as Caminhão

    O->>SC: 1. Solicitar Esvaziamento(Tanque E-7)
    SC->>O: 2. Aprovar Entrada Caminhão(Tanque E-7)
    O->>SC: 3. Confirmar Aprovação(Tanque E-7)
    SC->>E7: 4. IniciarEsvaziamento(CAM)
    E7->>CAM: 5. TransferirTinta()
    CAM->>E7: 6. ConfirmarTransferencia()
    E7->>SC: 7. EsvaziamentoConcluído(Tanque E-7)
    SC->>O: 8. Notificar Esvaziamento Concluído(Tanque E-7)
```

### Descrição:

O Diagrama de Sequência "Esvaziar Tanque" descreve a sequência de interações para esvaziar um tanque de tinta. Ele mostra como o operador solicita o esvaziamento, como o sistema de controle aprova a entrada do caminhão, como a tinta é transferida do tanque para o caminhão e como o sistema e o operador são notificados da conclusão do esvaziamento.

---

## Diagrama de Sequência - Tratar Falha na Bomba

```mermaid
sequenceDiagram
    participant O as Operador da Central
    participant SC as Sistema de Controle
    participant B1 as Bomba B1
    participant V1 as Válvula V1
    participant V3 as Válvula V3 (Corante Azul)

    SC->>B1: 1. Verificar Status()
    B1-->>SC: 2. Status(Falha)
    SC->>O: 3. Notificar Falha(Bomba B1)
    O->>SC: 4. Reverter Válvulas()
    SC->>V1: 5. Fechar()
    SC->>V3: 6. Fechar()
    SC->>B1: 7. Desligar()
    O->>SC: 8. Resetar Bomba(B1)
    SC->>B1: 9. Reset()
    B1-->>SC: 10. Status(OK)
    SC->>O: 11. Notificar Bomba OK(B1)
```

### Descrição:

O Diagrama de Sequência "Tratar Falha na Bomba" descreve a sequência de interações para lidar com uma falha na bomba. Ele mostra como o sistema de controle verifica o status da bomba, como a falha é notificada ao operador, como o sistema de controle reverte as válvulas por segurança, como a bomba é desligada e resetada, e como o operador é notificado quando a bomba volta a funcionar corretamente.

---

## 
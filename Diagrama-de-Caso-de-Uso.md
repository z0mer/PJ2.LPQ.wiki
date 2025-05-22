# Diagrama de Caso de Uso

```mermaid
graph LR

    %% Nós
    actor(Operador da Central de Monitoramento)

    UC1[Monitorar Status Equipamentos]
    UC2[Controlar Válvula]
    UC3[Controlar Bomba]
    UC4[Liberar Esvaziamento Tanque]
    UC5[Iniciar Produção Tinta]
    UC6[Gerar Relatório Produção]
    UC7[Receber Dados Sensores]
    UC8[Reverter Status Válvula Segurança]

    PCP[Sistema de Planejamento Produção]

    Sensores[Sensores Pressão Nível]

    %% Subgrafos (Apenas para agrupar visualmente)
    subgraph "Sistema de Controle"
        UC1
        UC2
        UC3
        UC4
        UC5
        UC6
        UC7
        UC8
    end

    subgraph "Sistema de Planejamento"
        actor -- Gerencia --> UC1
        actor -- Aciona --> UC2
        actor -- Controla --> UC3
        actor -- Libera --> UC4
        actor -- Comanda --> UC5
        actor -- Solicita --> UC6
        Sensores -- Informa --> UC7
        actor -- Intervém --> UC8
        PCP -- Envia Comando Produção --> UC5
    end
```

### Descrição dos Casos de Uso:

- **Monitorar Status dos Equipamentos:** O operador acompanha em tempo real o status de todas as válvulas, bombas e tanques na linha de produção.
- **Controlar Válvula:** O operador pode abrir/fechar válvulas de base (V1, V2, V9-V16) ou ajustar a vazão de válvulas de corante (V3-V8).
- **Controlar Bomba:** O operador ajusta a potência das bombas B1 e B2 para controlar a vazão das bases.
- **Liberar Esvaziamento de Tanque:** O operador autoriza a entrada de caminhões para esvaziar os tanques.
- **Iniciar Produção de Tinta:** A central de monitoramento comanda o início da produção de uma cor, com base nas informações do sistema de PCP.
- **Gerar Relatório de Produção:** O operador solicita e a central de monitoramento emite relatórios diários sobre as quantidades produzidas de cada produto.
- **Receber Dados de Sensores:** O sistema recebe informações dos sensores de pressão nas linhas e nível dos tanques.
- **Reverter Status de Válvula de Segurança:** Em caso de problema, o operador pode reverter o status de qualquer válvula por questões de segurança.
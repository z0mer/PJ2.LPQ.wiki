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
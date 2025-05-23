```mermaid
%% Diagrama de Objetos
objectDiagram
    SistemaControle1: SistemaControle
    Operador1: OperadorCentral {nome="João", turno="Manhã"}
    Bomba1: Bomba {id="B1", potencia=75}
    Valvula1: ValvulaCorante {id="V3", estado="Aberta", posicaoVazao=5}
    Tanque1: Tanque {id="E7", nivel=250, capacidade=1000}
    Corante1: Corante {tipo="Azul", quantidade=15}

    SistemaControle1 .. Operador1 : opera
    SistemaControle1 .. Bomba1 : controla
    SistemaControle1 .. Valvula1 : controla
    SistemaControle1 .. Tanque1 : controla
    Valvula1 .. Corante1 : regula
```

### Descrição:
O Diagrama de Objetos (opcional) mostra instâncias específicas das classes e seus relacionamentos em um determinado momento. Neste exemplo, ele ilustra o estado do sistema durante a produção de um lote de tinta, mostrando um operador específico, uma bomba, uma válvula, um tanque e um corante específicos, e seus valores de atributos.
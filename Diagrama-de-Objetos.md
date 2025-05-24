![Diagrama de Objetos](https://github.com/z0mer/PJ2.LPQ/blob/main/DiagramaDeObjetos.png)

## Descrição ⬇️

**Propósito:** capturar um **snapshot** das instâncias em execução num determinado momento.

- **Instâncias e Atributos**  
  - **OrdemProducao: PCP** (id=OP-9876, produto=Tinta Acrílica BR-203, quantidade=5000L, prioridade=Alta)  
  - **CentralMonitoramento: Central** (id=CM-2025-001, status=Ativo, ultimaAtualizacao=2025-06-15T14:30)  
  - **Caminhao: Transporte** (placa=XYZ-9F83, capacidade=8000L, status=Aguardando)  
  - **TanqueE9: Tanque** (capacidade=10000L, nivelAtual=7500L, produto=Tinta Acrílica BR-203, status=Disponível)  
  - **Misturador2: Misturador** (velocidade=1200rpm, tempoCiclo=15min, status=Misturando)  
  - **BombaB1: Bomba** (vazao=85%, pressao=2.3Bar, status=Operando)  
  - **ValvulaV3: ValvulaCorante** (posicao=5/8, corante=Azul-205, vazao=120mL/s)

- **Ligações de Instância**  
  - CentralMonitoramento controla e monitora TanqueE9  
  - CentralMonitoramento libera carga no Caminhao  
  - Caminhao carrega TanqueE9  
  - TanqueE9 e BombaB1 alimentam Misturador2  
  - Misturador2 mistura corante via ValvulaV3

- **Legenda de Status**  
  | Componente    | Status            |
  |---------------|-------------------|
  | Bomba B1      | Operando (85 %)   |
  | Válvula V3    | Posição 5/8       |
  | Tanque E9     | 75 % cheio        |
  | Misturador 2  | Ativo             |
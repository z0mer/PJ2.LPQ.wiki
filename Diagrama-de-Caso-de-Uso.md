![Diagrama de Casos de Uso](https://github.com/z0mer/PJ2.LPQ/blob/main/DiagramaDeCasosDeUso.png)

## Descrição ⬇️

**Propósito:** ilustrar **o que** o sistema faz e **quem** interage com ele.

### Atores e Responsabilidades
- **PCP**  
  - Gera ordens de produção.  
- **Sistema Comercial**  
  - Fornece fórmulas de tinta e quantidades de corantes.  
- **Central de Monitoramento**  
  - Inicia a produção, controla bombas e válvulas, monitora sensores, libera caminhão e emite relatórios.  
- **Operador**  
  - Confirma início, reverte válvulas em anomalias, monitora status de equipamentos.  
- **Caminhão**  
  - Solicita e executa o carregamento de tinta.

### Casos de Uso Principais
1. **Gerar Ordem de Produção** (PCP → sistema)  
2. **Definir Quantidade de Corantes** (Sistema Comercial → sistema)  
3. **Iniciar Produção de Tinta** (Central)  
   - «include» Controlar Bombas  
   - «include» Controlar Válvulas  
4. **Controlar Bombas (Vazão)**  
5. **Controlar Válvulas de Corante**  
6. **Monitorar Status de Equipamentos** (Operador, Central)  
   - «extend» Monitorar Sensores  
7. **Reverter Status de Válvulas** (Operador)  
8. **Liberar Caminhão para Esvaziamento** (Central)  
9. **Emitir Relatórios de Produção** (Central)  
10. **Carregar Tanque** (Caminhão)
![Diagrama de Sequência](https://github.com/z0mer/PJ2.LPQ/blob/main/DiagramaDeSequencia.png)

## Descrição ⬇️

**Propósito:** detalhar a **sequência de mensagens** trocadas para realizar a produção de tinta.

1. **Ordem de Produção**  
   - PCP → SistemaComercial: enviaOrdem(id,produto,qtde)  
   - SC → Central: solicitaFormula(produto) → Central → SC: retornaProporcoes(map)  
   - Central → Operador: notificaOrdemNova() → Operador → Central: confirmaInicio()

2. **Preparação do Sistema**  
   - Central → Bombas: ajustaPotencia(B1/B2)  
   - Central → Válvulas: configura(V1,V2) / ajusta(V3..V8)  
   - Central → Misturadores: preparaCiclo()

3. **Ciclo de Produção** (loop por lote)  
   - Operador → Bombas/Válvulas/Misturadores: acionaBase(), abreCorantes(), iniciaCiclo()  
   - Misturadores → Central: enviaDadosTempoReal()  
   - **alt (anomalia)**  
     - Central → Operador: alertaAnomalia()  
     - Operador → Central: confirmaCorretiva()  
     - Central → Válvulas: reverteConfiguracao()  
   - Central → Misturadores: finalizaMistura()  
   - Central → Válvulas: abreSaida(V9..V16)  
   - Central → Tanques: armazenaTinta()

4. **Carregamento**  
   - Central → Tanques: notificaTanqueCheio() → Tanques → Central: liberaAcesso()  
   - Caminhão → Central: conectaParaCarregamento() → Central → Válvulas: abreSaida()  
   - **loop** Tanques → Central: monitoraNivel()  
   - Central → Válvulas: fechaSaida() → Válvulas → Central: registraQuantidadeEnviada()

5. **Finalização**  
   - Central → Operador: geraRelatorio()  
   - Operador → SistemaComercial: atualizaEstoques()  
   - Operador ← Central: confirmaConclusao()
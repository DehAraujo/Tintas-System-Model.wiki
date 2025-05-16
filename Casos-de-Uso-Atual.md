# Casos de Uso - Sistema de Produção de Tintas

---
## CU01 - Planejar Produção

| **ID**             | CU01                                                                                      |
|--------------------|------------------------------------------------------------------------------------------|
| **Função**         | Planejar Produção de Tintas                                                              |
| **Atores**         | Sistema Comercial, PCP                                                                        |
| **Prioridade**     | Alta                                                                                     |
| **Pré-condição**   | Acesso autorizado do Sistema Comercial                                                  |
| **Fluxo Principal**| 1. Sistema Comercial define os tipos de tinta, especificando a cor (combinação dos corantes). <br> 2. Define a quantidade total de tinta para cada tipo. <br> 3. Gera o plano de produção com especificações detalhadas. <br> 4. Envia o plano para o PCP. <br> 5. Aguarda feedback do PCP para validação do plano. <br> 6. Se plano validado, processo finaliza. <br> 7. Se plano rejeitado, Sistema Comercial revisa o plano e retorna ao passo 1 (loop). |
| **Fluxos Secundários** | **FS01 - Revisão do Plano**: <br> 1. PCP rejeita o plano por incompatibilidade com o cronograma/fábrica. <br> 2. Sistema Comercial recebe feedback e revisa o plano. <br> 3. Reenvia o plano para PCP (volta para passo 4 do fluxo principal). |

---

## CU02 - Autorizar Produção

| **ID**             | CU02                                                                                      |
|--------------------|------------------------------------------------------------------------------------------|
| **Função**         | Autorizar o Início da Produção                                                           |
| **Atores**         | PCP, Sistema Comercial, Central de Monitoramento(Operador)     ??                                                                                  |
| **Prioridade**     | Alta                                                                                     |
| **Pré-condição**   | Plano de produção recebido do Sistema Comercial                                         |
| **Fluxo Principal**| 1. PCP analisa o plano recebido. <br> 2. Verifica se o plano está compatível com o cronograma, recursos e prioridades da fábrica. <br> 3. Autoriza a Central de Monitoramento a iniciar a produção. <br> 4. Se autorizado, notifica Sistema Comercial e Central de Monitoramento para iniciar a produção. <br> 5. Se não autorizado, rejeita o plano e envia feedback para Sistema Comercial (loop para revisão - FS01 do CU01). |
| **Fluxos Secundários** | **FS01 - Rejeição do Plano**: <br> 1. PCP detecta problemas no plano. <br> 2. Rejeita o plano e envia feedback. |


## CU01 - Planejar Produção

| **ID**             | CU01                                                                |
|--------------------|--------------------------------------------------------------------|
| **Função**         | Planejar Produção de Tintas                                        |
| **Atores**         | Sistema Comercial, PCP                                                  |
| **Prioridade**     | Alta                                                               |
| **Pré-condição**   | Acesso autorizado do Sistema Comercial                             |
| **Fluxo Principal**| 1. Sistema Comercial define tipos de tinta e quantidades a produzir. <br> 2. PCP ? Controle? Especifica a proporção de corantes para cada tipo, controladas pelas válvulas V3 a V8. <br> 3. Gera plano de produção com dados completos de dosagem. <br> 4. Envia plano para Central de Monitoramento e PCP. |
| **Fluxo Secundário** | N/A                                                              |

---

## CU02 - Autorizar Produção

| **ID**             | CU02                                                                |
|--------------------|--------------------------------------------------------------------|
| **Função**         | Autorizar o Início da Produção                                     |
| **Atores**         | PCP                                                                |
| **Prioridade**     | Alta                                                               |
| **Pré-condição**   | Plano de produção já definido pelo Sistema Comercial               |
| **Fluxo Principal**| 1. PCP analisa plano de produção recebido. <br> 2. Valida compatibilidade com o cronograma da fábrica. <br> 3. Autoriza formalmente a Central de Monitoramento a iniciar a produção. <br> 4. A Central só pode dar início após essa autorização. |
| **Fluxo Secundário** | N/A                                                              |

---

## CU03 - Controlar Produção de Tinta

| **ID**             | CU03                                                                |
|--------------------|--------------------------------------------------------------------|
| **Função**         | Executar e Controlar Produção de Tinta                             |
| **Atores**         | Central de Monitoramento (Operador), Sistema Comercial             |
| **Prioridade**     | Alta                                                               |
| **Pré-condição**   | Produção autorizada pelo PCP e plano recebido                      |
| **Fluxo Principal**| 1. Operador da Central ajusta potência das bombas B1 e B2 para controlar a vazão das bases (válvulas V1 e V2 são binárias). <br> 2. Controla válvulas V3 a V8 (8 níveis de vazão) para dosagem dos corantes vindos dos barris. <br> 3. Aciona os misturadores para homogeneização. <br> 4. Direciona a tinta aos tanques E-7 a E-13 através das válvulas V9 a V16 (também binárias). <br> 5. Lê dados dos sensores de pressão e nível dos tanques. <br> 6. Aplica dosagens conforme parâmetros definidos pelo Sistema Comercial. |
| **Fluxo Secundário** | N/A                                                              |

---

## CU04 - Esvaziar Tanque para Transporte

| **ID**             | CU04                                                                |
|--------------------|--------------------------------------------------------------------|
| **Função**         | Transferir Tinta Produzida ao Caminhão de Transporte               |
| **Atores**         | Caminhão de Transporte, Central de Monitoramento (Operador)        |
| **Prioridade**     | Média                                                              |
| **Pré-condição**   | Tanques com tinta pronta e caminhão autorizado para entrada        |
| **Fluxo Principal**| 1. Caminhão solicita entrada na planta. <br> 2. Operador da Central autoriza acesso. <br> 3. Operador identifica o tanque com carga disponível. <br> 4. Aciona válvula de saída (V9 a V16) para liberar tinta do tanque. <br> 5. Caminhão executa processo `receberCarga()`. |
| **Fluxo Secundário** | N/A                                                              |

---

## CU05 - Monitorar Sistema e Gerar Relatórios

| **ID**             | CU05                                                                |
|--------------------|--------------------------------------------------------------------|
| **Função**         | Supervisionar e Emitir Relatórios de Produção                      |
| **Atores**         | Central de Monitoramento (Operador)                                |
| **Prioridade**     | Alta                                                               |
| **Pré-condição**   | Sistema em operação                                                |
| **Fluxo Principal**| 1. Operador visualiza status de todas válvulas, bombas e tanques via tela da Central. <br> 2. Lê sensores de pressão nas linhas e nível dos tanques (em litros). <br> 3. Em caso de falha detectada, reverte estado de válvulas por segurança. <br> 4. Gera relatórios diários com volumes produzidos por tipo de tinta. <br> 5. Arquiva ou envia relatórios para setores responsáveis. |
| **Fluxo Secundário** | N/A                                                              |

---

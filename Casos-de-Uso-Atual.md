# Casos de Uso - Sistema de Produção de Tintas

---
## CU01 - Planejar Produção

| **ID**             | CU01                                                                                      |
|--------------------|------------------------------------------------------------------------------------------|
| **Função**         | Planejar Produção de Tintas                                                              |
| **Atores**         | Sistema Comercial, PCP                                                                        |
| **Prioridade**     | Alta                                                                                     |
| **Pré-condição**   | Acesso autorizado do Sistema Comercial                                                  |
| **Fluxo Principal**| 1. Sistema Comercial define os tipos de tinta, especificando a cor (combinação dos corantes). <br> 2. Define a quantidade total de tinta para cada tipo. <br> 3. Gera o plano de produção com especificações detalhadas. <br> 4. Envia o plano para o PCP. <br> 5. Aguarda feedback do PCP para validação do plano. <br> 6. Se plano validado, processo finaliza. <br> 7. Se plano rejeitado, Sistema Comercial revisa o plano**(FS01)**. |
| **Fluxos Secundários** | **FS01 - Revisão do Plano**: <br> 1. PCP rejeita o plano por incompatibilidade com o cronograma/fábrica. <br> 2. Sistema Comercial recebe feedback e revisa o plano. <br> 3. Reenvia o plano para PCP (volta para passo 4 do fluxo principal). |

---

## CU02 - Autorizar Produção

| **ID**             | CU02                                                                                      |
|--------------------|-------------------------------------------------------------------------------------------|
| **Função**         | Autorizar o Início da Produção                                                            |
| **Atores**         | PCP, Sistema Comercial, Central de Monitoramento (Operador)                               |
| **Prioridade**     | Alta                                                                                      |
| **Pré-condição**   | Plano de produção recebido do Sistema Comercial                                           |
| **Fluxo Principal**| 1. PCP analisa o plano recebido. <br> 2. Verifica se o plano está compatível com o cronograma, recursos e prioridades da fábrica. <br> 3. Se o plano for aprovado: <br> 4. PCP autoriza a Central de Monitoramento a iniciar a produção. <br> 5. PCP notifica o Sistema Comercial e a Central de Monitoramento sobre a autorização. <br> 6. Se o plano for rejeitado: **(FS01)** <br> 7. PCP envia feedback ao Sistema Comercial para revisão. <br> |
| **Fluxos Secundários** | **FS01 - Rejeição do Plano**: <br> 1. PCP detecta problemas no plano. <br> 2. Rejeita o plano e envia feedback ao Sistema Comercial. |

---

## CU03 - Executar e Controlar Produção de Tinta

| **ID**             | CU03                                                                                      |
|--------------------|------------------------------------------------------------------------------------------|
| **Função**         | Executar e Controlar Produção de Tinta                                                  |
| **Atores**         | Central de Monitoramento, Operador, PCP                                   |
| **Prioridade**     | Alta                                                                                     |
| **Pré-condição**   | Produção autorizada pelo PCP <br> Plano de produção recebido                               |
| **Fluxo Principal**| 1. Central de Monitoramento recebe plano de produção do PCP. <br> 2. Operador ajusta potência das bombas B1 e B2 para controlar vazão das bases (válvulas V1 e V2 são binárias). **(FS01)**<br> 3. Controla válvulas V3 a V8 para dosagem dos corantes com até 8 níveis de vazão. **(FS01)**<br>  4. Aciona os misturadores para homogeneização. **(FS01)**<br> 5. Direciona tinta aos tanques E-7 a E-13 via válvulas V9 a V16 (binárias). **(FS01)**<br> 6. Monitora sensores de pressão e nível dos tanques. **(FS02)** **(FS03)** **(FS04)**<br> 7. Libera entrada de caminhão para esvaziamento dos tanques. <br> 8. Emite relatórios automáticos de produção. |
| **Fluxos Secundários** | **FS01 - Intervenção Manual:**<br> 1. Operador detecta problema em válvulas, bombas ou misturadores.<br> 2. Opera manualmente para reverter o estado do equipamento.<br><br> **FS02 - Pressão Anormal:**<br> 1. Sensor detecta pressão fora do limite.<br> 2. Operador reduz a potência das bombas ou interrompe a produção.<br><br> **FS03 - Nível Crítico no Tanque:**<br> 1. Sensor indica nível crítico no tanque.<br> 2. Operador redireciona a produção para outro tanque ou pausa o processo.<br><br> **FS04 - Falha na Comunicação:**<br> 1. Perda de comunicação com sensores.<br> 2. Produção é pausada até restabelecimento. |

---

---
## CU04 - Esvaziar Tanque para Transporte

| **ID**                 | CU04                                                                                       |
|------------------------|--------------------------------------------------------------------------------------------|
| **Função**             | Transferir Tinta Produzida ao Caminhão de Transporte                                       |
| **Atores**             | Caminhão de Transporte, Central de Monitoramento, Operador                                |
| **Prioridade**         | Média                                                                                      |
| **Pré-condição**       | Tanques com tinta pronta e caminhão autorizado para entrada                                |
| **Fluxo Principal**    | 1. Caminhão solicita entrada na planta. <br> 2. Operador da Central verifica autorização e libera entrada. <br> 3. Operador identifica qual tanque está com carga pronta para esvaziamento. <br> 4. Se o tanque estiver indisponível. **FS01**. <br> 5. Operador aciona a válvula correspondente (V9 a V16) para liberar a tinta ao caminhão. <br> 6. Caminhão executa o processo `receberCarga()` e conclui a coleta. <br> 7. Se houver falha de comunicação com o caminhão. **FS02**. |
| **Fluxos Secundários** | **FS01 - Tanque Ocupado ou Inacessível**: <br> 1. Operador detecta que o tanque selecionado está ocupado, em uso ou com falha. <br> 2. Sistema lista outros tanques disponíveis. <br> 3. Operador seleciona novo tanque. <br> 4. Retorna ao passo 3 do fluxo principal. <br><br> **FS02 - Falha de Comunicação com Caminhão**: <br> 1. Durante o processo `receberCarga()`, há falha de comunicação entre o sistema e o caminhão. <br> 2. Operador é notificado sobre a falha. <br> 3. Aguardam-se tentativas de reconexão automática ou intervenção manual. <br> 4. Quando a falha é resolvida, retorna-se ao passo 6 do fluxo principal. |

---

---
## CU05 - Monitorar Sistema e Gerar Relatórios

| **ID**               | CU05                                                                                       |
|----------------------|--------------------------------------------------------------------------------------------|
| **Função**           | Supervisionar e Emitir Relatórios de Produção                                              |
| **Atores**           | Central de Monitoramento, Operador                                                        |
| **Prioridade**       | Alta                                                                                       |
| **Pré-condição**     | Sistema em operação                                                                        |
| **Fluxo Principal**  | 1. Operador visualiza o status de todas as válvulas, bombas e tanques na tela da Central. <br> 2. Lê os dados dos sensores de pressão nas linhas e os níveis de tinta nos tanques (em litros). <br> 3. Se ocorrer falha na leitura dos sensores, aciona fluxo **FS01**. <br> 4. Caso alguma falha seja detectada, o estado das válvulas é revertido automaticamente por segurança. <br> 5. Operador gera relatórios diários com os volumes produzidos por tipo de tinta. <br> 6. Se ocorrer erro na geração do relatório, aciona fluxo **FS02**. <br> 7. Relatórios são arquivados ou enviados para os setores responsáveis. |
| **Fluxos Secundários**| **FS01 - Falha na Leitura dos Sensores**: <br> 1. O sistema falha ao obter dados dos sensores de pressão ou de nível. <br> 2. Um alerta é exibido ao operador com a identificação do sensor com problema. <br> 3. Operador solicita verificação técnica ou ativa sensores reserva (se disponíveis). <br> 4. Após normalização, retorna ao passo 2 do fluxo principal. <br><br> **FS02 - Erro na Geração de Relatório**: <br> 1. Durante a geração do relatório ocorre falha (ex: erro no acesso ao banco de dados). <br> 2. Operador é notificado sobre o erro. <br> 3. Nova tentativa automática ou repetição manual pelo operador. <br> 4. Após sucesso, retorna ao passo 7 do fluxo principal. |

---

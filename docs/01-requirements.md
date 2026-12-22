# Requisitos — Castro's Test (`US-TEST` / `RF-TEST`)

> Âmbito: a app Android **Castro's Test** (APK), a app web **`/check`** (código em `castros-hub/src/check`, servida em `castros-check.web.app/check`) e o **módulo Test do Castro's Hub** (editor do catálogo). Os RNF globais (`RNF-01…32`) e o pipeline de publicação do catálogo (`RF-HUB-23…25`) estão no [castros-hub](https://github.com/castros-labs/castros-hub/tree/main/docs/01-requirements). A importação do relatório na WO está na [Castro's Tech](https://github.com/castros-labs/castros-tech/blob/main/docs/04-domain/diagnostics.md).
>
> **Prioridade:** `M` Must · `S` Should · `C` Could. As regras detalhadas estão em [04-domain](04-domain/). **IDs estáveis:** um requisito nunca muda de número.
>
> **Princípio:** a Castro's Test corre em **equipamentos de clientes**. Não tem conta, não tem Firebase, não tem telemetria e o relatório só sai do equipamento como **QR**, lido pelo dono ([ADR-0005](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0005-offline-qr-diagnostics-transport.md)).

## Resumo por épico

| Épico | US | RF | Release |
|---|---|---|---|
| E1 — Instalação, atualização e remoção | US-TEST-01…03 | RF-TEST-01…07 | R3 |
| E2 — Catálogo e perfis | US-TEST-04…05 | RF-TEST-08…14 | R3 |
| E3 — Sessão de testes | US-TEST-06…09 | RF-TEST-15…25 | R3 |
| E4 — Testes Android | US-TEST-10…15 | RF-TEST-26…37 | R3 |
| E5 — Resumo, QR, emparelhamento e cancelamento | US-TEST-16…18, 26 | RF-TEST-38…46, 69, 70 | R3 |
| E6 — Privacidade | US-TEST-19 | RF-TEST-47…50 | R3 |
| E7 — `/check` web (iPhone, iPad, portáteis) | US-TEST-20…22 | RF-TEST-51…58 | R5 |
| E8 — Hub: módulo Test | US-TEST-23…24 | RF-TEST-59…64 | R3 |
| E9 — Usabilidade na bancada | US-TEST-25 | RF-TEST-65…68 | R3 |
| E10 — Painel diário (Hub) | US-TEST-27 | RF-TEST-71…72 | R3 |

---

## E1 — Instalação, atualização e remoção

### US-TEST-01 — Instalar a app no equipamento do cliente em segundos · `M` · R3

**Como** dono, **quero** instalar a Castro's Test no telemóvel ou tablet do cliente sem contas nem lojas **para** começar o diagnóstico logo na receção.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-01** | **Download direto**: `castros-check.web.app/apk` redireciona para o APK assinado da última release. A app Tech e o Hub mostram um **QR com esse link** ("Instalar Castro's Test"). | • Ler o QR com a câmara do equipamento abre o download.<br>• O APK descarregado tem o SHA-256 publicado em `version.json` e na GitHub Release. |
| **RF-TEST-02** | **Instalação por cabo** (`adb install`) a partir do portátil do dono, para equipamentos sem rede. Documentado em [distribution-and-updates.md](04-domain/distribution-and-updates.md). | • Um equipamento sem Wi-Fi nem SIM consegue instalar e correr uma sessão completa. |
| **RF-TEST-03** | Primeira abertura **sem ecrãs de registo**: vai direto ao ecrã inicial, que pede primeiro o **emparelhamento com a WO** (RF-TEST-44) e depois o perfil e o modo. | • ≤ 3 toques desde a abertura até ao primeiro teste, já emparelhado. |

### US-TEST-02 — Saber se há uma versão nova · `S` · R3

**Como** dono, **quero** que a app me avise quando há uma versão mais recente **para** não testar com runners desatualizados.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-04** | Com rede, a app lê `version.json` (`apkVersion`, `apkUrl`, `apkSha256`, `latestCatalog`) no arranque, com timeout de 3 s. Se `apkVersion` > versão instalada, mostra um aviso **não bloqueante** "Há uma versão nova" com o botão "Descarregar". Sem rede, não mostra nada. | • O arranque nunca espera mais de 3 s pela rede.<br>• A app não instala nada sozinha (abre o link no browser). |
| **RF-TEST-05** | Um teste do catálogo **sem runner nesta versão da app** fica `Não aplicável` com o aviso "Atualize a app para correr este teste". | • Um catálogo novo com um código desconhecido não bloqueia a sessão. |

### US-TEST-03 — Deixar o equipamento limpo · `M` · R3

**Como** dono, **quero** remover a app e os ficheiros temporários no fim **para** devolver o equipamento como o recebi.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-06** | No fim (ecrã do QR → "Terminar"), a app **apaga os ficheiros temporários** (gravações de áudio, estado da sessão) e propõe **"Desinstalar"** (intent `ACTION_DELETE` com confirmação do Android). Se a biometria foi configurada para o teste (RF-TEST-37), lembra de a remover, com um atalho para as definições de segurança. | • Depois de "Terminar", a pasta temporária da app está vazia (teste instrumentado).<br>• O lembrete só aparece quando se usou "Configurar" no teste de biometria. |
| **RF-TEST-07** | "Terminar" também limpa o estado em memória (token de emparelhamento, resultados) e volta ao ecrã inicial, para o caso de o dono querer manter a app instalada. | • Uma nova sessão começa sem resultados anteriores. |

## E2 — Catálogo e perfis

### US-TEST-04 — Ter sempre um catálogo, mesmo offline · `M` · R3

**Como** dono, **quero** que a app funcione na primeira abertura sem rede e use o catálogo mais recente quando há rede **para** nunca ficar sem testes.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-08** | **Catálogo base embutido** no APK (o catálogo publicado mais recente no momento do build; seed v1 = [`test-catalog.example.json`](https://github.com/castros-labs/castros-hub/blob/main/contracts/examples/test-catalog.example.json)). | • Primeira abertura em modo de avião: perfis e testes disponíveis (RNF-08). |
| **RF-TEST-09** | Com rede, descarrega `catalog-latest.json` (timeout 3 s) e guarda-o em cache se `catalogVersion` for maior do que o atual e o **checksum** e o **schema** forem válidos. Uma versão inválida é ignorada (fica a anterior). | • Um ficheiro corrompido nunca substitui o catálogo em uso.<br>• A versão em uso aparece em "Sobre" ("Catálogo v3"). |
| **RF-TEST-10** | A sessão usa sempre **uma única versão** do catálogo, do início ao fim, e o relatório leva essa versão (`cv`). Uma atualização a meio da sessão só se aplica à seguinte. | • `cv` do QR = versão mostrada no início da sessão. |

### US-TEST-05 — Escolher o perfil e o modo certos · `M` · R3

**Como** dono, **quero** escolher entre telemóvel e tablet e entre um teste rápido ou completo **para** adaptar o tempo do diagnóstico ao caso.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-11** | **Perfil sugerido** pela diagonal do ecrã (≥ 7" → `Tablet`, caso contrário `Telemóvel`), com troca num toque. Só aparecem perfis com `platform = android`. | • Um tablet de 10" abre com "Tablet" selecionado. |
| **RF-TEST-12** | **Modos**: `Rápido` (só os itens obrigatórios do perfil), `Completo` (todos os itens), `Livre` (o dono escolhe os testes; correm pela ordem do perfil). Regras e vetores em `test-session.json`. | • `Telemóvel` + `Rápido` = 14 testes; `Completo` = 25; `Tablet` + `Rápido` = 11. |
| **RF-TEST-13** | O ecrã inicial mostra, para a combinação escolhida, o **número de testes** e a **duração estimada** (soma de `params.typicalSec` quando o catálogo o define, senão a duração por defeito de cada runner). | • A estimativa atualiza ao trocar de modo. |
| **RF-TEST-14** | No modo `Livre`, a lista de testes do perfil tem caixas de seleção, "Selecionar obrigatórios" e "Limpar". Sem nenhum teste selecionado, "Começar" fica desativado. | • Escolher Bateria, Câmara traseira e Toque corre Toque → Câmara traseira → Bateria. |

## E3 — Sessão de testes

### US-TEST-06 — Ser guiado teste a teste · `M` · R3

**Como** dono, **quero** uma sequência guiada com instruções claras **para** fazer o diagnóstico depressa e sem esquecer nada.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-15** | **Motor de sessão** (máquina de estados, [session-engine.md](04-domain/session-engine.md)): para cada teste mostra o nome, a instrução, o progresso ("7/25") e corre o runner. Estados de resultado: `Passou`, `Falhou`, `Ignorado`, `Não aplicável`. | • Passa 100% de `test-session.json` (planos e sessões). |
| **RF-TEST-16** | **Avanço automático**: testes `A` (automáticos) avançam sozinhos quando passam; testes `S` (semiautomáticos) mostram a medição e pedem confirmação; testes `M` (manuais) pedem o veredicto ao dono. | • Acelerómetro a mexer passa e avança sem toque. |
| **RF-TEST-17** | **Valores medidos** guardados com o resultado quando existem (ex.: zonas mortas, lux, ponteiros de multitoque), segundo [test-runners.md](04-domain/test-runners.md). | • A grelha de toque com 3 células por tocar guarda `value = 3`. |
| **RF-TEST-18** | **Timeout** dos testes com `params.timeoutSec` (NFC, Wi-Fi, Bluetooth, toque): ao expirar, pergunta "Repetir · Falhou · Ignorar". Nunca dá `Falhou` sozinho. | • Sem tag NFC na bancada, ao fim de 20 s aparece a pergunta. |

### US-TEST-07 — Lidar com permissões e funcionalidades que não existem · `M` · R3

**Como** dono, **quero** que a app só peça permissões quando precisa e marque sozinha o que o equipamento não tem **para** não perder tempo nem gerar falsos negativos.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-19** | **Permissões just-in-time**: cada runner pede a sua permissão imediatamente antes do teste, com uma frase a explicar porquê. Recusada → o teste fica `Ignorado` com a etiqueta "Sem permissão" (não `Falhou`). | • Nenhuma permissão é pedida no arranque.<br>• Recusar a câmara deixa as câmaras `Ignorado`. |
| **RF-TEST-20** | **Disponibilidade**: antes da sessão, cada runner declara `available`, `unavailable` ou `needsPermission`. Os `unavailable` (sem NFC, sem jack, sem flash, sem sensor de proximidade…) ficam logo `Não aplicável` e não aparecem na sequência. | • Num equipamento sem NFC, o NFC aparece no resumo como "Não aplicável" sem ter sido corrido. |
| **RF-TEST-21** | Serviços desligados (Bluetooth, localização exigida pelo scan de Wi-Fi em Android ≤ 12) → o runner mostra "Ligar" (abre a definição do sistema) e "Ignorar". | • Ao voltar da definição com o serviço ligado, o teste corre sem reiniciar a sessão. |

### US-TEST-08 — Repetir, ignorar e terminar quando quiser · `M` · R3

**Como** dono, **quero** repetir um teste, saltá-lo ou terminar a sessão a meio **para** responder a imprevistos da bancada.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-22** | Em qualquer teste: **"Repetir"**, **"Ignorar"** e **"Anterior"**. No resumo, tocar num teste permite repeti-lo. O **último resultado substitui** o anterior. | • Toque falhado e depois repetido com sucesso fica `Passou` (vetor `phone-quick-rerun-last-wins-finish-early`). |
| **RF-TEST-23** | **"Terminar agora"** (com confirmação): os testes planeados sem resultado ficam `Ignorado` e a app vai para o resumo. | • No vetor, 9 dos 14 testes ficam `Ignorado`. |
| **RF-TEST-24** | **Retomar**: se a app for fechada a meio (ex.: falha de uma câmara), o estado da sessão (sem gravações nem token) fica num ficheiro temporário durante 2 horas e a app oferece **"Retomar"** (pede o emparelhamento outra vez, com a mesma sessão aberta na Tech) ou **"Cancelar sessão"** (motivo pré-preenchido "A app fechou"; para gerar o QR de cancelamento pede o emparelhamento, ou indica que a sessão deve ser cancelada na Tech). | • Matar a app no teste 10 e reabrir retoma no teste 10 com os 9 resultados anteriores, depois de emparelhar.<br>• Nenhuma sessão desaparece sem ficar registada na WO (QR de cancelamento ou cancelamento na Tech). |

### US-TEST-09 — Testar só o que interessa · `S` · R3

**Como** dono, **quero** correr apenas alguns testes depois de uma reparação **para** confirmar a peça trocada sem repetir tudo.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-25** | O modo `Livre` (RF-TEST-12, 14) gera um relatório **só com os testes escolhidos**. Na Tech, a comparação pré/pós trata os restantes como "só no pré". | • Livre com Porta de carga + Bateria → `r` com 2 entradas (vetor `phone-free-selection-two-tests`). |

## E4 — Testes Android

> 25 testes Android do catálogo seed v1. Método, critério, valor medido, permissão e condição de "Não aplicável" de cada um em [test-runners.md](04-domain/test-runners.md).

### US-TEST-10 — Ecrã · `M` · R3

**Como** dono, **quero** testar cores, toque, multitoque, burn-in e brilho **para** detetar ecrãs danificados ou de má qualidade.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-26** | `DSP_COLOR` (cores sólidas em ecrã inteiro, toque para avançar, veredicto do dono), `DSP_BURNIN` (cinzentos 20%/50%), `DSP_BRIGHT` (rampa de brilho 0 → 100%). Ecrã inteiro imersivo, sem barras do sistema. | • As barras de estado e de navegação ficam escondidas durante os testes de cor. |
| **RF-TEST-27** | `DSP_TOUCH`: grelha `gridCols × gridRows` (12 × 20) que o dono pinta com o dedo; passa quando todas as células ficam pintadas; no timeout guarda o número de células por pintar (`value`) e pergunta o veredicto. `DSP_MTOUCH`: passa quando deteta `minPointers` (5) toques em simultâneo; `value` = máximo detetado. | • Grelha completa → `Passou` e avança.<br>• 3 células por pintar → `value = 3`. |

### US-TEST-11 — Áudio · `M` · R3

**Como** dono, **quero** testar altifalante, auricular, microfone e jack **para** confirmar o som em chamadas e multimédia.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-28** | `AUD_SPK` (tom pelo altifalante) e `AUD_EAR` (tom pelo auricular, com o modo de chamada do sistema): o dono confirma. `AUD_MIC`: grava `recordSec` (4 s), mostra o nível em tempo real e reproduz; passa se o pico ultrapassar o limiar **e** o dono confirmar a reprodução. A gravação fica só na pasta temporária. | • A gravação é apagada no fim do teste (não só no fim da sessão). |
| **RF-TEST-29** | `AUD_JACK`: pede para ligar uns auriculares com fio e deteta o dispositivo de áudio ligado. Sem jack (deteção pela lista de saídas de áudio e pelo modelo de hardware) → `Não aplicável`. | • Equipamento sem jack → não aparece na sequência. |

### US-TEST-12 — Câmaras · `M` · R3

**Como** dono, **quero** testar câmaras, flash e autofoco **para** detetar módulos danificados.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-30** | `CAM_REAR` e `CAM_FRONT`: pré-visualização ao vivo de cada câmara (troca entre lentes traseiras quando o sistema as expõe); o dono confirma. **Nenhuma foto é guardada.** `CAM_FLASH`: liga/desliga a lanterna 3 vezes. `CAM_FOCUS`: toque para focar perto/longe; o dono confirma. | • Não há ficheiros de imagem criados durante a sessão.<br>• Sem flash → `CAM_FLASH` `Não aplicável`. |

### US-TEST-13 — Sensores · `M` · R3

**Como** dono, **quero** testar acelerómetro, giroscópio, proximidade e luz **para** detetar sensores avariados (ex.: ecrã que não apaga em chamada).

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-31** | `SNS_ACCEL` e `SNS_GYRO`: passam quando os 3 eixos variam acima do limiar ao rodar o equipamento. `SNS_PROX`: passa ao detetar perto → longe → perto. `SNS_LIGHT`: passa ao detetar uma variação ≥ 50% entre tapar e destapar; `value` = lux máximo. Sensor inexistente → `Não aplicável`. | • Tapar e destapar o sensor de proximidade passa e avança.<br>• O valor de lux aparece no resumo. |

### US-TEST-14 — Hardware e conectividade · `M` · R3

**Como** dono, **quero** testar vibração, botões, carregamento, NFC, Wi-Fi e Bluetooth **para** cobrir as avarias mais comuns sem ferramentas.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-32** | `HW_VIBRA` (3 impulsos, o dono confirma), `HW_VOLKEYS` (passa ao detetar volume + e volume −; a app interceta as teclas durante o teste sem mudar o volume). | • Premir os dois botões passa sem alterar o volume do sistema. |
| **RF-TEST-33** | `HW_CHARGE`: pede para ligar o carregador; passa ao detetar o estado "a carregar" (USB/AC/sem fios) e mostra a corrente quando o sistema a expõe. | • Ligar o cabo passa em ≤ 3 s. |
| **RF-TEST-34** | `HW_NFC`: passa ao ler qualquer tag (a "tag de bancada" do dono) em `timeoutSec` (20 s); NFC desligado → "Ligar". Sem NFC → `Não aplicável`. | • Não guarda o ID da tag. |
| **RF-TEST-35** | `HW_WIFI` e `HW_BT`: passam quando um scan encontra **pelo menos uma rede / um dispositivo** em `timeoutSec` (15 s). **Não guardam** nomes nem endereços (só o número encontrado como `value`). | • O relatório mostra "Wi-Fi: 6 redes" e nunca os SSID. |

### US-TEST-15 — Bateria e biometria · `M` · R3

**Como** dono, **quero** ver o estado da bateria e testar a biometria **para** aconselhar o cliente sobre a troca de bateria e confirmar sensores de impressão digital ou face.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-36** | `BAT_INFO`: lê nível, tensão, temperatura, saúde (código do `BatteryManager`), estado de carga e **ciclos** quando o Android os expõe (Android 14+, alguns fabricantes). Passa se a saúde for "boa" e a temperatura < 45 °C; senão `Falhou` com nota sugerida. Os valores vão para o bloco `b` do QR. | • Saúde "sobreaquecimento" → `Falhou` e nota "Sobreaquecimento" pré-preenchida (editável). |
| **RF-TEST-37** | `HW_BIO`: pede uma autenticação biométrica do sistema (impressão digital ou face); passa com sucesso. **Sem biometria configurada**, pergunta **"Ignorar" ou "Configurar"**: "Configurar" abre o registo de biometria do sistema (o cliente pode dar o código de desbloqueio para o teste) e, ao voltar, o teste corre. A app nunca recebe dados biométricos nem o código, só sucesso/falha. | • Sem biometria e "Ignorar" → `Ignorado` com a etiqueta "Não configurada".<br>• "Configurar" → ao voltar das definições com uma impressão registada, o teste corre sem reiniciar a sessão. |

## E5 — Resumo, QR e emparelhamento

### US-TEST-16 — Ver o resultado de relance · `M` · R3

**Como** dono, **quero** um resumo claro no fim **para** explicar ao cliente o que está bem e o que falhou.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-38** | **Resumo**: totais por estado, lista de falhas (obrigatórias primeiro), "Não aplicável" e "Ignorado" recolhidos, cartão da bateria, equipamento (fabricante, modelo, Android), duração. **Veredicto**: "Sem falhas" · "Falhas em testes opcionais" · "Falhas em testes obrigatórios". | • O vetor `laptop-web-optional-failure-only` mostra "Falhas em testes opcionais". |
| **RF-TEST-39** | **Notas** só nos testes `Falhou`, até **40 caracteres** com contador; limpeza (espaços, quebras de linha, caracteres de controlo) igual em Dart e TypeScript (`noteCleaning` em `test-session.json`). | • "Linha⏎nova" fica "Linha nova". |

### US-TEST-17 — Passar o relatório para a Tech com um QR · `M` · R3

**Como** dono, **quero** que o relatório saia do equipamento só como QR **para** o anexar à WO sem rede e sem expor dados.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-40** | **Relatório** = JSON canónico do contrato [`qr-payload.schema.json`](https://github.com/castros-labs/castros-hub/blob/main/contracts/qr-payload.schema.json): `r` ordenado pelo índice do catálogo, `value` só quando existe, `n` só para `Falhou`. | • O vetor `phone-complete-reproduces-qr-codec-example` gera exatamente o `canonicalJson` de `qr-codec.json`. |
| **RF-TEST-41** | **Codificação CT1**: raw deflate (nível 9) → CRC-32 → Base45 → partes de ≤ 1200 caracteres (máx. 4) com o cabeçalho `CT1:p/n:SID:CRC:` ([contrato](https://github.com/castros-labs/castros-hub/blob/main/contracts/README.md#the-ct1-qr-envelope)). | • Os decoders de referência (Python, Dart, TS) aceitam o resultado.<br>• 25 resultados cabem num só QR (483 caracteres). |
| **RF-TEST-42** | **Ecrã do QR**: brilho no máximo, ecrã sempre ligado, QR alfanumérico com correção **M** a ocupar a largura útil. Multi-parte: carrossel "Parte 1/2" com avanço automático a cada 3 s e deslize manual. | • A Tech lê um QR de 2 partes em ≤ 3 s com o carrossel (RNF-06). |
| **RF-TEST-43** | **Limites**: o JSON canónico tem de ficar ≤ **4096 bytes** (limite de leitura da Tech) e o QR ≤ 4 partes. Se não couber, as notas mais longas são encurtadas (até 20 caracteres) e, em último caso, removidas, com aviso no resumo. | • Teste unitário com 128 resultados e 64 notas de 40 caracteres acentuados gera ≤ 4096 bytes e ≤ 4 partes. |

### US-TEST-18 — Garantir que cada teste fica numa WO · `M` · R3

**Como** dono, **quero** que todas as sessões de teste, incluindo as que falham ou são canceladas, fiquem associadas a uma WO **para** ter o histórico completo de diagnóstico de cada reparação (uma WO pode ter várias sessões).

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-44** | **Emparelhamento obrigatório**: "Começar" só fica ativo depois de emparelhar. "Emparelhar" abre o leitor de QR e aceita só `CTP1:{token}` com token `^[A-Za-z0-9_-]{12}$`; em alternativa, **"Introduzir código"** aceita o mesmo token escrito à mão (a Tech mostra-o por baixo do QR como `k3J9-xQ2m-Lp_A`), para equipamentos com a câmara avariada. O token fica **só em memória** e vai no campo `pt`. | • Um QR qualquer (URL, texto) é recusado com "Não é um QR de emparelhamento".<br>• Sem emparelhamento, "Começar" está desativado (vetor `error-not-paired`). |
| **RF-TEST-45** | O ecrã mostra "Emparelhado ✓" com opção "Remover". Emparelhar no resumo regenera o QR. | • O QR gerado depois de emparelhar contém `pt`. |
| **RF-TEST-46** | Cada token corresponde a **uma sessão de teste aberta na WO** (na Tech: "Sessões de teste"). Uma WO pode ter várias sessões (pré, pós, re-testes). O relatório volta sempre com o token, por isso a Tech sabe sempre a que WO e a que sessão pertence. | • Todos os vetores de sessão têm `pt`. |

### US-TEST-26 — Cancelar uma sessão sem perder o registo · `M` · R3

**Como** dono, **quero** poder cancelar uma sessão a meio indicando o motivo **para** que o cancelamento fique registado na WO e eu saiba depois porque é que aquele teste não chegou ao fim.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-69** | **"Cancelar sessão"** (menu, em qualquer teste ou no resumo) pede o **motivo**: Cliente desistiu / levou o equipamento · Equipamento desligou ou ficou sem bateria · A app fechou ou bloqueou · Perfil, modo ou WO errado · Outro (texto obrigatório). Texto opcional até **60 caracteres** (limpeza igual às notas). Gera um **QR de cancelamento**: o mesmo relatório com os resultados registados até ali (os restantes como `Ignorado`) e o bloco `x = {rc, rt}`. | • Vetor `phone-complete-cancelled-device-off`: 4 resultados registados, 21 `Ignorado`, `x = {rc: 2, rt: "Bateria a 1%, desligou-se"}`.<br>• "Outro" sem texto é recusado (vetor `error-cancel-other-without-text`). |
| **RF-TEST-70** | O resumo de uma sessão cancelada mostra **"Sessão cancelada · motivo"** em vez do veredicto, e o ecrã do QR diz "Mostre este código à Castro's Tech para registar o cancelamento". A Tech regista-o no histórico da WO e nunca o usa como diagnóstico ativo. | • O QR de cancelamento é importado na Tech como sessão "Cancelada (no teste)" com o motivo. |

### US-TEST-27 — Acompanhar os testes no dia a dia · `S` · R3

**Como** dono, **quero** um painel com o essencial dos testes **para** saber que sessões estão por fechar, que avarias aparecem mais e se o catálogo e a app estão atualizados.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-71** | **Painel "Hoje" do módulo Test no Hub**: sessões de teste abertas (com a idade), importadas e canceladas no mês (com os motivos), **5 testes que mais falham** nos últimos 90 dias por categoria, versão publicada do catálogo e se o rascunho tem alterações por publicar, versão e SHA-256 do APK. Segue as regras comuns RF-HUB-42/43 ([castros-hub 08-daily-dashboards](https://github.com/castros-labs/castros-hub/blob/main/docs/08-daily-dashboards.md)). | • Os contadores vêm de `testCatalog/stats/months/{mês}`, atualizados em cada importação.<br>• Uma sessão aberta há mais de 24 h aparece em "Atenção". |
| **RF-TEST-72** | **Sem dashboard na app Castro's Test**, por desenho: a app corre em equipamentos de clientes e não guarda nada entre sessões; o ecrã inicial é o emparelhamento + perfil. | • Nenhuma estatística é guardada no equipamento (teste instrumentado). |

## E6 — Privacidade

### US-TEST-19 — Não levar nada do equipamento do cliente · `M` · R3

**Como** dono, **quero** garantir que a app não recolhe dados do cliente **para** poder instalá-la em qualquer equipamento com a consciência tranquila.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-47** | **Zero telemetria**: sem Firebase, analytics, crash reporting, publicidade nem contas (RNF-18, RNF-29). A rede só serve para `version.json` e `catalog-*.json` em `castros-check.web.app`. | • O CI falha se o `pubspec.lock` tiver pacotes da lista proibida ([privacy-and-cleanup.md](04-domain/privacy-and-cleanup.md)).<br>• O manifest final não declara outros hosts nem serviços. |
| **RF-TEST-48** | **Sem identificadores**: nunca lê IMEI, número de série, Android ID, contas, contactos, fotos, SSID ou endereços MAC. Do equipamento só sai fabricante, modelo e versão do Android. | • O manifest não pede `READ_PHONE_STATE`, `GET_ACCOUNTS` nem acesso a ficheiros. |
| **RF-TEST-49** | **Gravações** só na pasta temporária privada da app, apagadas no fim de cada teste e de novo em "Terminar". Câmaras só em pré-visualização. | • Teste instrumentado confirma 0 ficheiros após a sessão. |
| **RF-TEST-50** | Ecrã **"Privacidade"** (acessível do ecrã inicial) explica em 5 linhas o que a app faz e não faz, para mostrar ao cliente. | • Texto em PT-PT revisto (ver [07-seed-data.md](07-seed-data.md)). |

## E7 — `/check` web (iPhone, iPad, portáteis)

### US-TEST-20 — Testar iPhones e iPads sem instalar nada · `M` · R5

**Como** dono, **quero** testar equipamentos iOS no browser **para** cobrir clientes com iPhone sem pagar à Apple ([ADR-0007](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0007-ios-via-pwa.md)).

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-51** | `castros-check.web.app/check` deteta a plataforma (`webMobile` ou `webLaptop`) e sugere o perfil (`Telemóvel (web)`, `Tablet (web)`, `Portátil`), com troca manual. | • Um iPad abre com "Tablet (web)". |
| **RF-TEST-52** | **Runners web** equivalentes (Canvas, Pointer Events, Web Audio, `getUserMedia`, `DeviceMotionEvent`, Geolocation) segundo [check-web.md](04-domain/check-web.md). No iOS, o pedido de permissão de movimento é feito num toque explícito do dono. | • Acelerómetro e giroscópio passam num iPhone com Safari 16.4+. |
| **RF-TEST-53** | **Mesmo motor e mesmo QR**: porta TypeScript do motor de sessão que passa `test-session.json`; QR CT1 com `p = wm` ou `wl`. O emparelhamento também é obrigatório (leitor de QR com a câmara ou "Introduzir código") e o cancelamento com motivo funciona da mesma forma. | • Os vetores de sessão passam no CI do Hub. |
| **RF-TEST-54** | `LOC_GEO`: passa ao obter uma posição; `value` = precisão em metros (arredondada). **As coordenadas nunca são guardadas nem enviadas.** | • O relatório não contém latitude nem longitude. |

### US-TEST-21 — Testar portáteis · `S` · R5

**Como** dono, **quero** testar teclado, touchpad, colunas, webcam e portas de um portátil **para** diagnosticar sem instalar software no sistema do cliente.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-55** | `LAP_KEYS`: teclado PT-PT desenhado no ecrã; cada tecla premida acende; passa com todas as teclas do layout; `value` = teclas por premir. `LAP_TOUCHPAD`: clique, clique direito, scroll de dois dedos e arrastar. `AUD_STEREO`: tom só à esquerda e só à direita (Web Audio). | • Um teclado sem a tecla "Ç" funcional fica com `value = 1`. |
| **RF-TEST-56** | `LAP_BATTERY`: Battery Status API (só Chromium); noutros browsers → `Não aplicável`. `LAP_PORTS`: checklist manual dos `steps` do catálogo (USB-A, USB-C, HDMI, jack, leitor de cartões). | • Em Firefox, `LAP_BATTERY` fica `Não aplicável` (vetor `laptop-web-optional-failure-only`). |

### US-TEST-22 — Usar o `/check` sem rede depois da primeira visita · `S` · R5

**Como** dono, **quero** que o `/check` funcione offline depois de aberto uma vez **para** testar equipamentos sem Wi-Fi.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-57** | **Service worker** guarda a app e o `catalog-latest.json` na primeira visita; as visitas seguintes funcionam offline. Instalável como PWA ("Adicionar ao ecrã principal"), opcional. | • Abrir em modo de avião depois de uma visita online corre uma sessão completa. |
| **RF-TEST-58** | Sem telemetria, sem cookies e sem armazenamento persistente além da cache do service worker e de uma preferência de tema. CSP restrita ao próprio domínio. | • O separador "Rede" só mostra pedidos a `castros-check.web.app`. |

## E8 — Hub: módulo Test

### US-TEST-23 — Editar o catálogo de testes · `M` · R3

**Como** dono, **quero** editar testes, perfis e checklists no Hub **para** melhorar o diagnóstico sem publicar uma app nova.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-59** | **Testes** (`testCatalog/draft/tests`): código (imutável depois de publicado), nome, descrição, tipo (`A`/`S`/`M`), plataformas, parâmetros, passos (checklists) e estado (ativo / retirado). | • Mudar o código de um teste publicado está bloqueado. |
| **RF-TEST-60** | **Perfis**: nome, categoria, plataforma, itens com ordem (arrastar) e "obrigatório". Só aceita testes ativos e disponíveis na plataforma do perfil. | • Adicionar `LAP_KEYS` a um perfil `android` é recusado. |
| **RF-TEST-61** | **Índices permanentes**: um teste recebe o índice na **primeira publicação** (próxima posição livre) e mantém-no para sempre; retirar um teste mantém-no no snapshot sem perfis. Máximo de 128 testes. | • Retirar `HW_BT` na v2 mantém `BAT_INFO` no índice 24. |

### US-TEST-24 — Publicar e acompanhar versões · `M` · R3

**Como** dono, **quero** pré-visualizar as alterações e publicar uma versão nova **para** saber exatamente o que os equipamentos vão receber.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-62** | **Pré-visualização** antes de publicar: diferenças face à última versão (testes novos, alterados, retirados; perfis alterados), validação contra o schema e as invariantes, número de testes por perfil e modo. Publicar segue RF-HUB-23…25. | • Um erro de validação bloqueia "Publicar" e mostra a causa. |
| **RF-TEST-63** | **Histórico de versões**: lista com data, número de testes, checksum e "Ver JSON" / "Descarregar". As versões são imutáveis. | • A v1 continua disponível depois de publicar a v5. |
| **RF-TEST-64** | **Testar o rascunho** no `/check`: o Hub abre `/check?draft=1` e envia o rascunho por `postMessage` (origem verificada dos dois lados), para experimentar testes web antes de publicar. O APK usa só versões publicadas. | • Abrir `?draft=1` diretamente, sem o Hub, é ignorado. |

## E9 — Usabilidade na bancada

### US-TEST-25 — Usar com uma mão, com pressa e com o cliente a ver · `S` · R3

**Como** dono, **quero** uma interface simples e legível **para** fazer o diagnóstico ao balcão sem enganos.

| RF | Descrição | Critérios de aceitação |
|---|---|---|
| **RF-TEST-65** | Botões de veredicto grandes (≥ 64 dp), cores fixas (verde Passou, vermelho Falhou, cinzento Ignorado/N.A.) **e** ícone + texto (não só cor). | • Contraste AA em tema claro e escuro (RNF-20). |
| **RF-TEST-66** | Ecrã sempre ligado durante a sessão; orientação livre exceto nos testes que a fixam (toque, cores). | • O ecrã não apaga durante um scan de 15 s. |
| **RF-TEST-67** | Interface em **PT-PT**, tema claro/escuro do sistema, tamanho de letra do sistema respeitado (até 130% sem cortes). | • Golden tests a 100% e 130%. |
| **RF-TEST-68** | Funciona em equipamentos antigos e lentos: APK universal ≤ 40 MB, arranque a frio ≤ 3 s num equipamento de gama baixa de referência, sem animações pesadas. | • Medido no CI com um emulador de gama baixa e num equipamento real por release. |

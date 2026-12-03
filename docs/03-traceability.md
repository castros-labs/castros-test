# Matriz de rastreabilidade — Castro's Test

> Tipos: **U** unitário (domínio) · **V** vetor partilhado · **W** widget/golden · **I** integração instrumentada (emulador ou equipamento) · **E** smoke E2E (Playwright, Hub e `/check`) · **CI** verificação estática no CI · **G** Gherkin · **M** manual num equipamento real (matriz de bancada). Cada RF tem pelo menos o caso `TC-TEST-NN`.

| US | RF | Resumo | Caso de teste | Tipo | Gherkin / vetor |
|---|---|---|---|---|---|
| US-TEST-01 | RF-TEST-01 | Download direto do APK por link/QR | TC-TEST-01 | M | — |
| US-TEST-01 | RF-TEST-02 | Instalação por cabo (adb) sem rede | TC-TEST-02 | M | — |
| US-TEST-01 | RF-TEST-03 | Primeira abertura sem registo; emparelhar e começar em ≤ 3 toques | TC-TEST-03 | W | — |
| US-TEST-02 | RF-TEST-04 | Aviso não bloqueante de versão nova (version.json, timeout 3 s) | TC-TEST-04 | U+I | — |
| US-TEST-02 | RF-TEST-05 | Teste sem runner nesta versão → Não aplicável + "Atualize a app" | TC-TEST-05 | U+G | PER-06 |
| US-TEST-03 | RF-TEST-06 | "Terminar" apaga temporários, lembra remover biometria configurada, propõe desinstalar | TC-TEST-06 | I+G | SES-12 |
| US-TEST-03 | RF-TEST-07 | "Terminar" limpa o estado em memória | TC-TEST-07 | U | — |
| US-TEST-04 | RF-TEST-08 | Catálogo base embutido no APK | TC-TEST-08 | I | — |
| US-TEST-04 | RF-TEST-09 | Atualização do catálogo em cache com checksum e schema válidos | TC-TEST-09 | U+I | `test-catalog.schema.json` |
| US-TEST-04 | RF-TEST-10 | Uma só versão do catálogo por sessão (cv) | TC-TEST-10 | U | — |
| US-TEST-05 | RF-TEST-11 | Perfil sugerido pela diagonal do ecrã | TC-TEST-11 | W | — |
| US-TEST-05 | RF-TEST-12 | Modos Rápido / Completo / Livre | TC-TEST-12 | U+V+G | SES-01…04, `test-session.json` |
| US-TEST-05 | RF-TEST-13 | Número de testes e duração estimada | TC-TEST-13 | U | — |
| US-TEST-05 | RF-TEST-14 | Seleção de testes no modo Livre | TC-TEST-14 | W+V+G | SES-08, `test-session.json` |
| US-TEST-06 | RF-TEST-15 | Motor de sessão e estados de resultado | TC-TEST-15 | U+V | `test-session.json` |
| US-TEST-06 | RF-TEST-16 | Avanço automático (A), confirmação (S), veredicto (M) | TC-TEST-16 | U+W | — |
| US-TEST-06 | RF-TEST-17 | Valores medidos guardados com o resultado | TC-TEST-17 | U+V | `test-session.json` |
| US-TEST-06 | RF-TEST-18 | Timeout pergunta "Repetir · Falhou · Ignorar" | TC-TEST-18 | U+W+G | SES-09 |
| US-TEST-07 | RF-TEST-19 | Permissões just-in-time; recusa → Ignorado | TC-TEST-19 | I+G | PER-01…03 |
| US-TEST-07 | RF-TEST-20 | Funcionalidade inexistente → Não aplicável | TC-TEST-20 | U+G | PER-04 |
| US-TEST-07 | RF-TEST-21 | Serviço desligado → "Ligar" / "Ignorar" | TC-TEST-21 | I+G | PER-05 |
| US-TEST-08 | RF-TEST-22 | Repetir, ignorar, anterior; o último resultado ganha | TC-TEST-22 | U+V+G | SES-06, `test-session.json` |
| US-TEST-08 | RF-TEST-23 | "Terminar agora": sem resultado → Ignorado | TC-TEST-23 | U+V+G | SES-07, `test-session.json` |
| US-TEST-08 | RF-TEST-24 | Retomar (re-emparelhar) ou cancelar com motivo depois de a app fechar | TC-TEST-24 | I+G | SES-10, SES-15, PAR-05 |
| US-TEST-09 | RF-TEST-25 | Relatório do modo Livre só com os testes escolhidos | TC-TEST-25 | U+V+G | SES-08, `test-session.json` |
| US-TEST-10 | RF-TEST-26 | Cores sólidas, cinzentos (burn-in) e brilho | TC-TEST-26 | W+M | — |
| US-TEST-10 | RF-TEST-27 | Grelha de toque e multitoque | TC-TEST-27 | W+M | SES-05 |
| US-TEST-11 | RF-TEST-28 | Altifalante, auricular e microfone | TC-TEST-28 | I+M | — |
| US-TEST-11 | RF-TEST-29 | Deteção de jack | TC-TEST-29 | I+M | — |
| US-TEST-12 | RF-TEST-30 | Câmaras, flash e autofoco (sem guardar imagens) | TC-TEST-30 | I+M | — |
| US-TEST-13 | RF-TEST-31 | Acelerómetro, giroscópio, proximidade e luz | TC-TEST-31 | I+M | SES-05 |
| US-TEST-14 | RF-TEST-32 | Vibração e botões de volume | TC-TEST-32 | I+M | — |
| US-TEST-14 | RF-TEST-33 | Porta de carga | TC-TEST-33 | I+M | — |
| US-TEST-14 | RF-TEST-34 | NFC com tag de bancada | TC-TEST-34 | I+M | SES-09 |
| US-TEST-14 | RF-TEST-35 | Scan de Wi-Fi e Bluetooth (só contagem) | TC-TEST-35 | I+M | — |
| US-TEST-15 | RF-TEST-36 | Estado da bateria (bloco b do QR) | TC-TEST-36 | U+I+M | — |
| US-TEST-15 | RF-TEST-37 | Biometria do sistema; sem biometria pergunta Ignorar ou Configurar | TC-TEST-37 | I+M | PER-07, PER-08 |
| US-TEST-16 | RF-TEST-38 | Resumo com totais e veredicto | TC-TEST-38 | U+W+V | SES-05, WEB-05, `test-session.json` |
| US-TEST-16 | RF-TEST-39 | Notas ≤ 40 caracteres com limpeza partilhada | TC-TEST-39 | U+V+G | SES-11, `test-session.json` |
| US-TEST-17 | RF-TEST-40 | Relatório = JSON canónico do contrato | TC-TEST-40 | U+V+G | SES-05, `qr-codec.json` |
| US-TEST-17 | RF-TEST-41 | Codificação CT1 em ≤ 4 partes | TC-TEST-41 | U+V | `qr-codec.json` |
| US-TEST-17 | RF-TEST-42 | Ecrã do QR: brilho máximo, carrossel multi-parte | TC-TEST-42 | W+M | — |
| US-TEST-17 | RF-TEST-43 | Limites: ≤ 4096 bytes e ≤ 4 partes | TC-TEST-43 | U | — |
| US-TEST-18 | RF-TEST-44 | Emparelhamento obrigatório (QR CTP1 ou código escrito) | TC-TEST-44 | U+W+G | PAR-01…04, `test-session.json` |
| US-TEST-18 | RF-TEST-45 | Estado "Emparelhado ✓", remover, regenerar QR | TC-TEST-45 | W+G | PAR-02 |
| US-TEST-18 | RF-TEST-46 | Cada token = uma sessão de teste aberta na WO; várias por WO | TC-TEST-46 | U+V | `test-session.json` |
| US-TEST-26 | RF-TEST-69 | Cancelar sessão com motivo → QR de cancelamento (x = {rc, rt}) | TC-TEST-69 | U+V+W+G | SES-13, SES-14, `test-session.json` |
| US-TEST-26 | RF-TEST-70 | Resumo e QR de sessão cancelada; registo na WO sem diagnóstico ativo | TC-TEST-70 | W+E | SES-13 |
| US-TEST-27 | RF-TEST-71 | Painel "Hoje" do módulo Test no Hub | TC-TEST-71 | E | — |
| US-TEST-27 | RF-TEST-72 | Sem dashboard na app (nada guardado no equipamento) | TC-TEST-72 | I | — |
| US-TEST-19 | RF-TEST-47 | Zero telemetria e rede só para o catálogo | TC-TEST-47 | CI+M | — |
| US-TEST-19 | RF-TEST-48 | Sem identificadores do equipamento | TC-TEST-48 | CI | — |
| US-TEST-19 | RF-TEST-49 | Gravações temporárias apagadas; câmaras só em pré-visualização | TC-TEST-49 | I | SES-12 |
| US-TEST-19 | RF-TEST-50 | Ecrã "Privacidade" para mostrar ao cliente | TC-TEST-50 | W | — |
| US-TEST-20 | RF-TEST-51 | Deteção de plataforma e perfil no /check | TC-TEST-51 | E+G | WEB-01 |
| US-TEST-20 | RF-TEST-52 | Runners web equivalentes | TC-TEST-52 | M+G | WEB-02 |
| US-TEST-20 | RF-TEST-53 | Mesmo motor, mesmo QR, emparelhamento e cancelamento no /check | TC-TEST-53 | U+V | `test-session.json` |
| US-TEST-20 | RF-TEST-54 | Localização sem guardar coordenadas | TC-TEST-54 | U+G | WEB-03 |
| US-TEST-21 | RF-TEST-55 | Teclado PT-PT, touchpad e colunas estéreo | TC-TEST-55 | E+M | — |
| US-TEST-21 | RF-TEST-56 | Bateria (Chromium) e checklist de portas | TC-TEST-56 | U+G | WEB-05 |
| US-TEST-22 | RF-TEST-57 | /check offline depois da 1.ª visita (service worker) | TC-TEST-57 | E+G | WEB-04 |
| US-TEST-22 | RF-TEST-58 | /check sem telemetria nem cookies, CSP restrita | TC-TEST-58 | E | — |
| US-TEST-23 | RF-TEST-59 | Editor de testes do catálogo | TC-TEST-59 | E | — |
| US-TEST-23 | RF-TEST-60 | Editor de perfis | TC-TEST-60 | U+E | — |
| US-TEST-23 | RF-TEST-61 | Índices permanentes dos testes | TC-TEST-61 | U | `test-catalog.schema.json` |
| US-TEST-24 | RF-TEST-62 | Pré-visualização e validação antes de publicar | TC-TEST-62 | U+E | — |
| US-TEST-24 | RF-TEST-63 | Histórico de versões imutáveis | TC-TEST-63 | E | — |
| US-TEST-24 | RF-TEST-64 | Testar o rascunho no /check (só dono) | TC-TEST-64 | E | — |
| US-TEST-25 | RF-TEST-65 | Botões grandes, cor + ícone + texto | TC-TEST-65 | W | — |
| US-TEST-25 | RF-TEST-66 | Ecrã sempre ligado na sessão | TC-TEST-66 | I | — |
| US-TEST-25 | RF-TEST-67 | PT-PT, tema do sistema, letra até 130% | TC-TEST-67 | W | — |
| US-TEST-25 | RF-TEST-68 | Equipamentos antigos: APK ≤ 40 MB, arranque ≤ 3 s | TC-TEST-68 | CI+M | — |

## Matriz de bancada (testes manuais por release)

Os runners de hardware só se validam a sério em equipamentos reais. Antes de cada release do APK, a sessão `Completo` corre em pelo menos:

| Equipamento de referência | Porquê |
|---|---|
| Telemóvel Android recente (Android 14+) | Ciclos de bateria, permissões novas de Wi-Fi/Bluetooth, biometria |
| Telemóvel Android antigo e de gama baixa (versão mínima suportada) | Desempenho (RF-TEST-68), APIs antigas (localização para scan de Wi-Fi) |
| Tablet Android sem auricular nem proximidade | Perfil Tablet, disponibilidade → Não aplicável |
| iPhone com Safari 16.4+ (R5) | `/check`, permissão de movimento |
| Portátil com Chrome e com Firefox (R5) | Bateria (Chromium) vs. Não aplicável |

## Cobertura dos RNF globais relevantes

| RNF | Verificação |
|---|---|
| RNF-06 (leitura do QR < 3 s) | TC-TEST-42 com o leitor da Tech num relatório de 2 partes |
| RNF-08 (sessão 100% offline) | TC-TEST-08, 10 em modo de avião numa primeira instalação |
| RNF-16 (QR como entrada não confiável) | Fuzz tests do encoder/decoder no CI (`qr-codec.json` + entradas aleatórias) |
| RNF-18 / RNF-29 (zero telemetria) | TC-TEST-47, 48 (lista proibida de pacotes, manifest) |
| RNF-20 (WCAG 2.1 AA no `/check`) | `@axe-core/playwright` nos smoke tests do `/check` |
| RNF-27 (Android mínimo) | Matriz de emuladores no CI com a versão mínima fixada no ADR do R3 |
| RNF-28 (Safari iOS 16.4+) | Matriz de bancada (iPhone) |

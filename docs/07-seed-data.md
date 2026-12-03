# Seed data, labels and texts

> The seed catalog itself is [`test-catalog.example.json`](https://github.com/castros-labs/castros-hub/blob/main/contracts/examples/test-catalog.example.json) in the Hub contracts (catalog v1). This page lists the UI labels and fixed texts of the APK and `/check`. No real brands or devices appear in fixtures or screenshots: use "Fabricante A", "Modelo X1".

## Labels (PT-PT)

| Enum | Values → labels |
|---|---|
| Result status | `0` Passou · `1` Falhou · `2` Ignorado · `3` Não aplicável |
| Mode | `q` Rápido · `c` Completo · `f` Livre |
| Platform (`p`) | `a` Android · `wm` Web (telemóvel/tablet) · `wl` Web (portátil) |
| Kind | `A` Automático · `S` Semiautomático · `M` Manual |
| Verdict | `noFailures` Sem falhas · `optionalFailed` Falhas em testes opcionais · `requiredFailed` Falhas em testes obrigatórios · `cancelled` Sessão cancelada |
| Cancellation reason (`x.rc`) | 1 Cliente desistiu / levou o equipamento · 2 Equipamento desligou ou ficou sem bateria · 3 A app fechou ou bloqueou · 4 Perfil, modo ou WO errado · 5 Outro (texto obrigatório) · 6 Relatório não lido (só na Tech) |
| Ignorado reasons (UI only) | Ignorado pelo técnico · Sem permissão · Não configurada (biometria) · Sessão terminada antes |
| Não aplicável reasons (UI only) | O equipamento não tem esta funcionalidade · Atualize a app para correr este teste · Não suportado neste browser |
| Battery health (`h`) | 1 Desconhecida · 2 Boa · 3 Sobreaquecimento · 4 Avariada · 5 Sobretensão · 6 Falha · 7 Fria |
| Charging status (`cs`) | 1 Desconhecido · 2 A carregar · 3 A descarregar · 4 Ligado sem carregar · 5 Carga completa |

## Default parameters and thresholds

| Setting | Default | Where |
|---|---|---|
| Touch grid | 12 × 20, timeout 60 s | Catalog `params` |
| Multitouch | 5 pointers | Catalog `params` |
| Microphone recording | 4 s; pass threshold −30 dBFS peak | Catalog `params` / runner constant |
| NFC / Wi-Fi / Bluetooth timeout | 20 s / 15 s / 15 s | Catalog `params` |
| Light sensor | ≥ 50% change | Runner constant |
| Accelerometer / gyroscope | Each axis range ≥ 2 m/s² / ≥ 0,5 rad/s | Runner constant |
| Battery | Fail when health ≠ 2 or temperature ≥ 45,0 °C | Runner constant |
| Tablet threshold | Diagonal ≥ 7" | App constant |
| Network timeouts | 3 s (`version.json`, `catalog-latest.json`) | App constant |
| Resume window | 2 h | App constant |
| QR | ≤ 1200 chars per part, ≤ 4 parts, ECC M, carousel 3 s | Contract / app constant |
| Notes | ≤ 40 code points; shortened to 20 if the JSON exceeds 4096 bytes | Contract / app constant |
| Cancellation text | ≤ 60 code points; required for reason 5 | Contract |
| Pairing code (typed) | 12 characters, shown and accepted in groups of 4 (`k3J9-xQ2m-Lp_A`) | App constant |

## Fixed texts

### Home

- Título: "Castro's Test"
- Subtítulo: "Diagnóstico offline. Nada sai deste equipamento sem ser pelo QR."
- Botões: "Emparelhar com a WO" · "Introduzir código" · "Começar" · "Privacidade" · "Sobre"
- Sem emparelhamento: "Emparelhe com a WO para começar"
- Banner de versão: "Há uma versão nova ({versão}). Descarregar"

### Permission explanations

| Permission | Text |
|---|---|
| Câmara | "Precisamos da câmara para ver a imagem ao vivo. Nenhuma foto é guardada." |
| Microfone | "Vamos gravar 4 segundos e reproduzir logo a seguir. A gravação é apagada no fim do teste." |
| Dispositivos próximos / Localização | "Só para procurar redes Wi-Fi e dispositivos Bluetooth. Guardamos apenas quantos foram encontrados." |

### Privacy text

"Esta app serve para testar o hardware do seu equipamento na bancada.
Não pede conta, não envia dados pela internet e não lê fotos, contactos, mensagens, IMEI ou número de série.
As gravações de som são apagadas logo a seguir ao teste e as câmaras só mostram a imagem ao vivo.
O resultado é mostrado num código QR que o técnico lê com o telemóvel dele.
No fim, os ficheiros temporários são apagados e pode desinstalar a app."

### Summary and QR

- Veredicto: "Sem falhas" · "Falhas em testes opcionais" · "Falhas em testes obrigatórios"
- Aviso de notas: "Algumas notas foram encurtadas para caber no QR."
- QR: "Mostre este código à Castro's Tech" · "Parte {k}/{n}"
- Limpeza: "Ficheiros temporários apagados." · "Desinstalar" · "Nova sessão"
- Lembrete de biometria: "Registou uma biometria para o teste. Remova-a nas definições de segurança antes de devolver o equipamento."

### Cancellation

- Título: "Cancelar sessão" · "Porque está a cancelar?"
- Erro: "Descreva o motivo" (reason 5 without text)
- QR: "Mostre este código à Castro's Tech para registar o cancelamento"
- Sem emparelhamento possível: "Cancele esta sessão na Castro's Tech"

### Biometrics

- "Este equipamento não tem biometria registada." · "Ignorar" · "Configurar"
- "Se o cliente lhe deu o código de desbloqueio, pode registar uma impressão digital ou a face só para este teste."

## Fixtures

| Fixture | Content |
|---|---|
| Devices | "Fabricante A" "Modelo X1 4G" Android 14 · "Fabricante B" "Modelo Y2" Android 13 · "Fabricante C" "Portátil" Windows 11 |
| Pairing tokens | `k3J9xQ2mLp_A`, `Zq8_wP3nR1tY`, `Vb2_Lr8sQe4N`, `Hn5-Tq1wXz7K`, `Pm4_Rt9uYb2C`, `Cw7_Ka3pLm0D` (random, meaningless) |
| Sessions | The eight cases of `test-session.json` (five valid reports, including one cancellation, and three error cases) |

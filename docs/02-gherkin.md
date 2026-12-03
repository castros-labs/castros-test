# Critérios de aceitação em Gherkin

Cinco fluxos críticos: **sessão e relatório**, **cancelamento**, **permissões e disponibilidade**, **emparelhamento obrigatório** e **`/check` no iPhone**. Os valores coincidem com `test-session.json` e `qr-codec.json` em `castros-hub/contracts/test-vectors/` e com o catálogo seed v1.

## Funcionalidade: Sessão guiada e relatório em QR

```gherkin
# language: pt
Funcionalidade: Diagnosticar um telemóvel offline e entregar o relatório em QR
  Como dono
  Quero correr os testes do perfil e obter um QR com o resultado
  Para anexar o diagnóstico à WO sem rede e sem dados do cliente

  Contexto:
    Dado que a Castro's Test está instalada num telemóvel "Fabricante A" "Modelo X1 4G" com Android 14
    E o equipamento está em modo de avião
    E o catálogo em uso é a versão 1 embutida na app
    E a sessão está emparelhada com uma sessão de teste aberta na WO

  Esquema do Cenário: SES-01 a SES-04 — o plano depende do perfil e do modo
    Quando escolho o perfil "<perfil>" e o modo "<modo>"
    Então a sessão tem <n> testes

    Exemplos:
      | perfil    | modo     | n  |
      | Telemóvel | Rápido   | 14 |
      | Telemóvel | Completo | 25 |
      | Tablet    | Rápido   | 11 |
      | Portátil  | Completo | 8  |

  Cenário: SES-05 — sessão completa com falhas reproduz o relatório de referência
    Dado que o equipamento não tem entrada de jack
    E o token de emparelhamento é "k3J9xQ2mLp_A"
    Quando corro o perfil "Telemóvel" no modo "Completo"
    E a grelha de toque fica com 3 células por pintar e marco "Falhou" com a nota "3 zonas mortas no canto superior direito"
    E o sensor de proximidade falha com a nota "Ecrã não apaga em chamada"
    E o sensor de luz mede 212 lux
    E ignoro a biometria
    E todos os outros testes passam
    Então o resumo mostra "21 passaram · 2 falharam · 1 ignorado · 1 não aplicável"
    E o veredicto é "Falhas em testes obrigatórios"
    E o relatório é igual ao "canonicalJson" de "qr-codec.json"
    E o QR tem uma só parte com 483 caracteres

  Cenário: SES-06 — repetir um teste substitui o resultado
    Quando a grelha de toque falha
    E repito o teste e a grelha fica completa
    Então o resultado da grelha de toque é "Passou" com valor 0
    E a nota do primeiro resultado é descartada

  Cenário: SES-07 — terminar a meio
    Dado uma sessão "Telemóvel" "Rápido" com 5 resultados
    Quando carrego em "Terminar agora" e confirmo
    Então os 9 testes sem resultado ficam "Ignorado"
    E vou para o resumo

  Cenário: SES-08 — modo Livre corre pela ordem do perfil
    Quando escolho o modo "Livre" e seleciono "Bateria", "Câmara traseira" e "Grelha de toque"
    Então a ordem da sessão é "Grelha de toque", "Câmara traseira", "Bateria"
    E o relatório tem só 3 resultados

  Cenário: SES-09 — o timeout nunca falha sozinho
    Dado que não tenho uma tag NFC por perto
    Quando o teste de NFC chega aos 20 segundos
    Então a app pergunta "Repetir · Falhou · Ignorar"

  Cenário: SES-10 — retomar depois de a app fechar
    Dado que a app fechou no teste 10 de 25
    Quando a abro outra vez dentro de 2 horas
    Então a app oferece "Retomar" e "Cancelar sessão"
    E ao retomar a app pede o emparelhamento outra vez
    E depois de emparelhar continuo no teste 10 com os 9 resultados anteriores

  Cenário: SES-11 — notas limpas e limitadas
    Dado que o altifalante falhou
    Quando escrevo uma nota com uma quebra de linha e 60 caracteres
    Então a nota guardada não tem quebras de linha
    E tem no máximo 40 caracteres

  Cenário: SES-12 — terminar deixa o equipamento limpo
    Dado que mostrei o QR ao dono
    Quando carrego em "Terminar"
    Então a pasta temporária da app fica vazia
    E a app propõe "Desinstalar"

  Cenário: SES-13 — cancelar a sessão com motivo
    Dado uma sessão "Telemóvel" "Completo" com 4 resultados, um deles "Falhou"
    Quando carrego em "Cancelar sessão"
    E escolho o motivo "Equipamento desligou ou ficou sem bateria" com o texto "Bateria a 1%, desligou-se"
    Então o resumo mostra "Sessão cancelada · Equipamento desligou ou ficou sem bateria"
    E os 21 testes sem resultado ficam "Ignorado"
    E o QR de cancelamento contém "x":{"rc":2,"rt":"Bateria a 1%, desligou-se"}
    E o ecrã do QR diz "Mostre este código à Castro's Tech para registar o cancelamento"

  Cenário: SES-14 — "Outro" exige texto
    Quando cancelo a sessão com o motivo "Outro" sem escrever nada
    Então a app mostra "Descreva o motivo"
    E o QR não é gerado

  Cenário: SES-15 — cancelar depois de a app fechar
    Dado que a app fechou a meio de uma sessão
    Quando a abro outra vez e escolho "Cancelar sessão"
    Então o motivo vem pré-preenchido com "A app fechou ou bloqueou"
    E a app pede o emparelhamento para gerar o QR de cancelamento
    Mas se não for possível emparelhar, a app indica "Cancele esta sessão na Castro's Tech" e limpa o estado
```

## Funcionalidade: Permissões e funcionalidades inexistentes

```gherkin
# language: pt
Funcionalidade: Não gerar falsos negativos
  Como dono
  Quero que permissões recusadas e funcionalidades inexistentes não contem como avarias
  Para que o relatório seja justo para o equipamento do cliente

  Cenário: PER-01 — nenhuma permissão no arranque
    Quando abro a app pela primeira vez
    Então não aparece nenhum pedido de permissão

  Cenário: PER-02 — permissão pedida no momento certo
    Quando chego ao teste "Câmara traseira"
    Então a app explica "Precisamos da câmara para ver a imagem ao vivo. Nenhuma foto é guardada."
    E só depois aparece o pedido do Android

  Cenário: PER-03 — permissão recusada
    Quando recuso a permissão do microfone
    Então o teste "Microfone" fica "Ignorado" com a etiqueta "Sem permissão"
    E a sessão continua no teste seguinte

  Cenário: PER-04 — funcionalidade inexistente
    Dado que o equipamento não tem NFC
    Quando começo uma sessão "Completo"
    Então o NFC não aparece na sequência
    E o resumo mostra "NFC · Não aplicável"

  Cenário: PER-05 — serviço desligado
    Dado que o Bluetooth está desligado
    Quando chego ao teste "Bluetooth"
    Então a app mostra "Ligar" e "Ignorar"
    E depois de ligar o Bluetooth nas definições o teste corre sem reiniciar a sessão

  Cenário: PER-07 — biometria por configurar
    Dado que o equipamento não tem nenhuma impressão digital nem face registada
    Quando chego ao teste "Biometria"
    Então a app pergunta "Ignorar" ou "Configurar"
    E se escolher "Configurar", abre o registo de biometria do sistema
    E ao voltar com uma impressão registada o teste corre sem reiniciar a sessão
    E no fim, ao carregar em "Terminar", a app lembra "Remova a biometria registada para o teste"

  Cenário: PER-08 — biometria ignorada
    Dado que o equipamento não tem biometria registada
    Quando escolho "Ignorar"
    Então o teste "Biometria" fica "Ignorado" com a etiqueta "Não configurada"

  Cenário: PER-06 — teste sem runner nesta versão
    Dado que o catálogo em cache tem um teste "HW_GPS" que esta versão da app não conhece
    Quando começo uma sessão que o inclui
    Então "HW_GPS" fica "Não aplicável" com o aviso "Atualize a app para correr este teste"
```

## Funcionalidade: Emparelhamento obrigatório com a WO

```gherkin
# language: pt
Funcionalidade: Associar cada sessão de teste a uma WO
  Como dono
  Quero que nenhuma sessão comece sem estar ligada a uma sessão de teste aberta na Castro's Tech
  Para que todos os testes, mesmo os que falham ou são cancelados, fiquem no histórico da WO

  Cenário: PAR-01 — sem emparelhamento não há sessão
    Quando abro a app
    Então o botão "Começar" está desativado
    E a app mostra "Emparelhe com a WO para começar"

  Cenário: PAR-02 — QR válido
    Quando leio o QR "CTP1:k3J9xQ2mLp_A"
    Então a app mostra "Emparelhado ✓"
    E o botão "Começar" fica ativo
    E o relatório final contém "pt":"k3J9xQ2mLp_A"

  Cenário: PAR-03 — QR que não é de emparelhamento
    Quando leio um QR com "https://exemplo.pt"
    Então a app mostra "Não é um QR de emparelhamento"
    E nada fica guardado

  Cenário: PAR-04 — câmara avariada
    Dado que a câmara do equipamento não funciona
    Quando escolho "Introduzir código" e escrevo "k3J9-xQ2m-Lp_A"
    Então a app aceita o token "k3J9xQ2mLp_A"
    E mostra "Emparelhado ✓"

  Cenário: PAR-05 — o token nunca é guardado em disco
    Dado que emparelhei a sessão
    Quando a app é fechada e reaberta para retomar
    Então a app pede o emparelhamento outra vez antes de continuar
```

## Funcionalidade: `/check` num iPhone

```gherkin
# language: pt
Funcionalidade: Testar um iPhone no browser
  Como dono
  Quero usar o /check no Safari
  Para diagnosticar equipamentos iOS com o mesmo relatório em QR

  Cenário: WEB-01 — perfil sugerido e emparelhamento
    Quando abro "castros-check.web.app/check" num iPhone
    Então a página pede o emparelhamento com a WO
    E o perfil sugerido é "Telemóvel (web)"
    E o modo "Rápido" tem 6 testes

  Cenário: WEB-02 — permissão de movimento no iOS
    Quando chego ao teste "Acelerómetro"
    Então aparece o botão "Permitir sensores de movimento"
    E só depois de tocar nele o Safari pede a permissão

  Cenário: WEB-03 — localização sem coordenadas
    Quando o teste "Localização" obtém uma posição com 18 metros de precisão
    Então o resultado é "Passou" com valor 18
    E o relatório não contém coordenadas

  Cenário: WEB-04 — offline depois da primeira visita
    Dado que abri o /check uma vez com rede
    Quando o abro em modo de avião
    Então consigo correr uma sessão completa e gerar o QR

  Cenário: WEB-05 — portátil em Firefox
    Dado um portátil com Firefox
    Quando corro o perfil "Portátil" no modo "Completo"
    E a coluna direita não toca e marco "Falhou" com a nota "Coluna direita muda"
    E ignoro as portas
    Então "Bateria (Chromium)" fica "Não aplicável"
    E o veredicto é "Falhas em testes opcionais"
```

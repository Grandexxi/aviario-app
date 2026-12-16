# Aviário do Ricardo — app web instalável (PWA), fase 1

App pessoal de gestão do aviário, em português de Portugal, cor azul Porto.
Funciona 100% offline depois de instalada; os dados vivem no telemóvel
(localStorage) e há backup exportável/importável em JSON desde o primeiro dia.

## Ficheiros

- `index.html` — a app completa (HTML + CSS + JS, sem bibliotecas externas)
- `manifest.webmanifest` — manifesto da PWA
- `sw.js` — service worker (cache-first, offline)
- `icon-192.png`, `icon-512.png` — ícones azul Porto

## Instalar no iPhone

1. A app tem de estar alojada num endereço **HTTPS** (ver nota abaixo).
2. Abrir o endereço no **Safari** do iPhone.
3. Tocar em **Partilhar** → **Adicionar ao ecrã principal**.
4. Fica com ícone azul Porto, como qualquer app, e abre sem internet.

## Nota sobre alojamento

Uma PWA só instala e funciona offline se for servida por **HTTPS**
(ou `localhost`, para testes). Abrir o `index.html` diretamente como ficheiro
mostra a app, mas sem instalação nem service worker. É preciso alojar esta
pasta num serviço HTTPS qualquer (alojamento estático chega) e abrir esse
endereço no Safari uma primeira vez com internet.

## O que faz (fase 1)

- 4 separadores: Início/Hoje (alertas), Aves, Casais, Posturas.
- 24 locais: gaiolas 1–23 + viveiro (1 casal de tentilhões).
- Macho pode cobrir várias fêmeas; fêmea num só casal (avisa e pergunta
  se termina o anterior).
- Método do reservatório: ovo de pintassilgo vai para o reservatório
  (plástico no ninho); lote pronto aos 4 ovos ou 2 dias sem postura.
- Troca para ama: lista de canárias disponíveis ordenada por sincronia;
  ovos da canária ficam descartados; incubação conta do dia da troca.
- Postura de canária com finalidade: criação própria ou disponível para ama.
- Eclosão, anilhamento (cria ligada a pai, mãe e ama), separar/desmamar.
- Alertas no ecrã Hoje: lote pronto, eclosão (véspera/dia/atraso),
  anilhamento, desmame, postura parada.
- Tempos por espécie editáveis; backup JSON exportar/importar.
- Botão opcional para carregar/apagar dados de exemplo.

## Limitações honestas

- Alertas são dentro da app (ecrã Hoje); não há notificações push nesta fase.
- Sem sincronização entre telemóveis nem conta: um telemóvel, dados locais.
  O backup JSON é a rede de segurança — exporta com regularidade.
- Sem fotos das aves nesta versão.
- Na postura própria de canário/tentilhão, a incubação conta do primeiro ovo.

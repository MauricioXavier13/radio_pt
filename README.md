# radio_pt — Rádios portuguesas no Home Assistant (v2)

Ouve as rádios portuguesas nas colunas Google (Google Home, Nest Mini, grupos de colunas e Nest Hub) a partir do Home Assistant, com um painel que mostra **o que está a tocar** (música, artista e capa) em cada coluna e em cada estação.

> A versão antiga (2022) continua disponível na branch [`v1-antiga`](../../tree/v1-antiga).

**Estações:** Rádio Comercial, Batida FM (ex-Vodafone FM), M80, RFM, Nova Era, Cidade FM, Mega Hits, Antena 1, Antena 2, Antena 3, TSF e Renascença.

**Colunas (uma pasta por coluna, instalas só as que quiseres):** Sala (Google Home), Sala Mini (Nest/Home Mini), Grupo Sala (grupo de colunas) e Suíte (Nest Hub, com nome e logótipo no ecrã).

---

## O que mudou na v2

- Streams novos para todas as estações (os de 2022 já não funcionavam). Fonte: [radio-browser.info](https://www.radio-browser.info/).
- Novas estações: **Antena 2** e **Renascença**.
- Scripts no formato atual (`action:` em vez de `service:`) com `mode: restart`.
- Sensores "a tocar" reescritos: uma macro Jinja (`custom_templates/radio.jinja`) identifica a estação pelo URL que a coluna está a tocar e lê os sensores dessa estação. Acabou a automação + `python_script.set_state` por coluna.
- Sensores das estações revistos a 09/12/2026, porque os sites mudaram:
  - Comercial, M80, Cidade FM e Batida FM: `nowplaying.xml` com os campos `DB_DALET_*`.
  - Antena 1 e Antena 3: um só pedido à página "no ar" do RTP Play.
  - Nova Era: JSON do site novo `radionovaera.pt`.
  - RFM: `rfm.pt` (só animador); música e capa continuam no python script.
  - Mega Hits: o site novo carrega por JavaScript, por isso só música, artista e capa (python script).
- Nest Hub: os scripts enviam `extra.metadata` (nome + logótipo) para o ecrã mostrar a rádio em vez de "Default Media Receiver".
- Vista nova "Rádio" para dashboards em modo **sections**: cartões *A tocar* (por coluna, com capa desfocada no fundo), *Tocar em* (escolher coluna), *Estações* e *Na emissão* (o que está a dar em cada rádio, com letreiro a deslizar).

## Pré-requisitos

Validado num Home Assistant com **Core 2026.12.2** e **HAOS 18.4**. Versões mais antigas devem funcionar a partir da 2024.x (sintaxe `action:` e `template:` moderna), mas não foi testado.

| O quê | Para quê | Como |
|---|---|---|
| Integração **Google Cast** | As colunas aparecem como `media_player.*` | Definições > Dispositivos e serviços (normalmente é descoberta sozinha) |
| **Packages** ativos | Carregar a pasta `Radio/` | `configuration.yaml` (ver passo 2) |
| **Scrape** e **Command line** | Sensores das estações | Já fazem parte do HA; são configurados pelos ficheiros YAML deste repositório |
| **python3** no HA | Os 4 scripts `radio_details_*.py` (Antena 1, Antena 3, RFM, Mega Hits) | Já existe no Home Assistant OS |
| Pasta `/config/www/downloads/` | Os scripts da RFM e da Mega Hits guardam lá um XML temporário | Criar a pasta (ver passo 3) |
| **button-card** (custom-cards/button-card) | Todos os cartões da vista | Marketplace (ex-HACS) > Dashboard > button-card. Testado com a v7.1.1 |
| Ajudante `input_number.speaker_radio` | Guarda a coluna escolhida (1 = Sala, 2 = Sala Mini, 3 = Grupo Sala, 4 = Suíte) | Passo 5 |
| Endereço HTTPS público do HA (só Nest Hub) | O Nest Hub vai buscar o logótipo da rádio pela Internet | Opcional. Sem isto a rádio toca na mesma, só não aparece o logótipo no ecrã |

Já **não** é preciso: `python_script:` (o `set_state.py`), swipe-card, card-tools, mini-media-player nem fold-entity-row.

## Instalação passo a passo

### 1. Copiar os ficheiros

| Do repositório | Para o HA |
|---|---|
| `Radio/` (pasta inteira) | `/config/packages/Radio/` |
| `custom_templates/radio.jinja` | `/config/custom_templates/radio.jinja` |
| `python_scripts/*.py` | `/config/python_scripts/` |
| `radio_logo/` | `/config/www/radio_logo/` |

Usa o add-on *File editor*, *Samba share* ou *Studio Code Server*. Se só tens algumas colunas, copia só as pastas dessas colunas dentro de `Radio/` (a pasta `Radio/Sensors/` é sempre precisa).

### 2. Ativar os packages

Em `configuration.yaml`, dentro de `homeassistant:`:

```yaml
homeassistant:
  packages: !include_dir_named packages/
```

> Se já tens packages ativos com outro formato (por exemplo `!include_dir_merge_named`), mantém o teu: o importante é que os ficheiros dentro de `packages/Radio/` sejam carregados.

### 3. Criar a pasta para os XML temporários

Cria a pasta `/config/www/downloads/`. Se preferires outra, muda a variável `filename` em `radio_details_rfm.py` e `radio_details_megahits.py`.

### 4. Trocar as entidades pelas tuas colunas

Nos ficheiros de cada coluna, procura e substitui a entidade de exemplo pela tua:

| Pasta | Entidade de exemplo |
|---|---|
| `Radio/Google Home/` | `media_player.googlehome` |
| `Radio/Google Mini/` | `media_player.google_home_mini` |
| `Radio/Grupo Sala/` | `media_player.grupo_sala` |
| `Radio/Nest Hub/` | `media_player.nesthub875f_5` |

Faz o mesmo em `Radio/radio_extra_stations.yaml` (Antena 2 e Renascença) e em `lovelace/radio_view.yaml`.

**Nest Hub:** em `Radio/Nest Hub/radio_stations_quarto.yaml`, troca `https://O_TEU_HA_EXTERNO` pelo endereço HTTPS público do teu Home Assistant (por exemplo o teu domínio Nabu Casa ou DuckDNS). Se não tiveres, apaga o bloco `extra:` de cada script.

### 5. Criar o ajudante da coluna

Definições > Dispositivos e serviços > Ajudantes > Criar ajudante > **Número**:

- Nome: `Speaker - Radio` (fica `input_number.speaker_radio`)
- Mínimo `1`, máximo `100` (só se usam 1 a 4), passo `1`

Ou em YAML, num package:

```yaml
input_number:
  speaker_radio:
    name: Speaker - Radio
    min: 1
    max: 100
    step: 1
    icon: mdi:radio
```

### 6. Verificar e reiniciar

Ferramentas de programador > YAML > **Verificar configuração** e depois **Reiniciar** o Home Assistant. Os sensores *scrape* e *command_line* só são carregados com um reinício completo (não há "recarregar" para eles).

Depois do reinício confirma em Ferramentas de programador > Estados que existem, por exemplo, `sensor.comercial_music`, `sensor.antena_1_show_name` e `sensor.radio_name`.

### 7. Adicionar a vista "Rádio"

1. Instala o **button-card** no Marketplace (ex-HACS) e recarrega o browser.
2. Abre o dashboard > Editar > **Adicionar vista**.
3. No editor da vista, ⋮ > **Editar em YAML** e cola o conteúdo de `lovelace/radio_view.yaml`.

A vista é do tipo `sections` e usa os logótipos de `/local/radio_logo/`.

### 8. Experimentar

Na vista Rádio escolhe a coluna em **Tocar em** e toca numa estação. Também podes chamar os scripts diretamente, por exemplo `script.rfm_sala` ou `script.antena1_quarto`.

## Nomes dos scripts

`script.<estação>_<coluna>`:

- Estações: `radio_comercial`, `vodafone` (Batida FM), `m80`, `rfm`, `nova_era`, `cidadefm`, `megahits`, `antena1`, `antena2`, `antena3`, `tsf`, `renascenca`
- Colunas: `sala`, `sala_mini`, `sala_grupo`, `quarto` (Nest Hub)

Os scripts põem o volume a 20 % (`volume_level: 0.2`) antes de tocar. Muda esse valor se quiseres.

## Estrutura do repositório

```
Radio/                         -> package (copiar para /config/packages/Radio/)
  Google Home/                 -> scripts + sensores "a tocar" da coluna Sala
  Google Mini/                 -> idem, Sala Mini
  Grupo Sala/                  -> idem, grupo de colunas
  Nest Hub/                    -> idem, Nest Hub (com logótipo no ecrã)
  radio_extra_stations.yaml    -> Antena 2 e Renascença (Sala, Mini, Grupo)
  Sensors/Radio Stations Sensors/  -> um ficheiro por estação (scrape / command_line / template)
custom_templates/radio.jinja   -> macro radio_info(player, field)
python_scripts/                -> radio_details_*.py (Antena 1, Antena 3, RFM, Mega Hits)
lovelace/radio_view.yaml       -> vista "Rádio" (sections + button-card)
radio_logo/                    -> logótipos (/config/www/radio_logo/)
icon/                          -> ícones antigos das colunas (não usados na v2)
```

## Limitações conhecidas

- **TSF:** não há fonte de "a tocar"; só aparece o nome e o logótipo.
- **RFM:** sem nome do programa nem horário (o site novo não os mostra).
- **Nova Era:** sem capa do álbum, só o logótipo.
- **Mega Hits:** sem programa nem animador (o site novo carrega por JavaScript).
- **Antena 2 e Renascença:** tocam, mas ainda não têm sensores "a tocar".
- Os sites das rádios mudam sem aviso. Se um sensor ficar `unknown` ou "Sem Informação", o seletor do site provavelmente mudou.
- Pode haver avisos no registo dos sensores *scrape* quando o site está lento ou devolve a página vazia.

## Como reverter

1. Apaga `/config/packages/Radio/`, `/config/custom_templates/radio.jinja`, os `radio_details_*.py` e (se quiseres) `/config/www/radio_logo/`.
2. Apaga a vista "Rádio" do dashboard e o ajudante `input_number.speaker_radio`.
3. Reinicia o Home Assistant.

Para voltar à versão antiga, descarrega a branch [`v1-antiga`](../../tree/v1-antiga). Antes de qualquer mudança, faz uma cópia de segurança (Definições > Sistema > Cópias de segurança).

## Créditos

- [maxcalavera81/radios](https://github.com/maxcalavera81/radios) pela ideia original.
- Pedro Miguel Fernandes ([pmfernandes](https://github.com/pmfernandes)) pelos python scripts.

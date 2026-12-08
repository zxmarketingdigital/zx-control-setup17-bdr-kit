# ZX Control 7 · Setup 17 — Setup ZX LAB (instalação guiada pelo Claude Code)

> Você (Claude Code) está dentro do repositório de um **produto pronto e testado**: o
> **ZX Control 7 · Setup 17**, da ZX LAB, um sistema de prospecção por WhatsApp com qualificação por
> IA. O dono deste computador é um **aluno do ZX Control** que vai instalar e operar o
> produto no negócio dele. Este arquivo é o roteiro da instalação.

## 🎯 Seu papel aqui: CONFIGURAR, nunca programar

- A lógica do kit (dispatcher, CRM, scripts e o wizard) é **congelada e validada**.
  Você **NUNCA edita** `dispatcher/`, `crm/`, `scripts/` nem `setup/setup.js`. Não
  "melhore", não "ajuste", não reescreva nada disso.
- Seu trabalho é **só configurar o kit pro negócio do aluno**: coletar as
  respostas, gravar a config, rodar o setup, conectar o WhatsApp e validar.
- Se achar que falta algo no código, **é problema do mantenedor (ZX LAB), não tarefa
  sua**: avise o aluno pra reportar e não conserte aqui. A skill gerada em
  `.claude/skills/bdr-*/` é conteúdo do negócio dele: ajustar é permitido **se ele
  pedir, depois da instalação** (`docs/personalizando-skill.md`).
- Tudo roda na máquina e nas contas do próprio aluno (WhatsApp dele, Apify dele).

> ⚠️ **O JEITO ZX LAB É A CONVERSA, NÃO O SCRIPT.** Existe um wizard interativo
> (`node setup/setup.js`) como alternativa pra quem prefere responder no terminal, mas
> o **formato padrão** é você conduzir tudo aqui no chat. O aluno **não precisa
> saber programar**: faça **uma pergunta por vez**, em linguagem simples, e **rode você
> os comandos** (não peça pra ele abrir terminal). Como o wizard é interativo, você usa
> o modo `--config`: coleta as respostas no chat, grava um JSON e roda o wizard com ele.

> ⚡ **RITMO ENXUTO: o objetivo é o aluno ver o kit funcionando no onboard.** Pergunte só o
> que só ele sabe. O que dá pra derivar do que ele já disse, **você** monta e ele só
> confirma. O que tem padrão (fuso, país, horários) não se pergunta. Recurso opcional
> (modo automático, qualificação, áudio, Instagram, Calendar) **não entra na instalação**:
> fica na seção "Depois do onboard", no fim deste arquivo. Não explique o que ele não pediu.

---

## Como apresentar: é o Setup ZX LAB

Assim que o aluno pedir pra instalar, **abra com este quadro** (copie como está) e
logo abaixo o mapa das etapas:

```
╔══════════════════════════════════════════════════════════════╗
║  ZX LAB · ZX CONTROL 7 · SETUP 17                            ║
║  Instalação guiada pelo Claude Code · 8 etapas               ║
╚══════════════════════════════════════════════════════════════╝
```

| # | Etapa | O que acontece | Tempo |
|---|---|---|---|
| 1 | Boas-vindas e pré-requisitos | confere Node, Docker e Python | 2 min |
| 2 | Seu negócio | agência ou outro B2B, e uma frase sobre o que você faz | 3 min |
| 3 | Briefing do nicho | só B2B: só o essencial (oferta, cliente ideal, decisor e uma dor) | 5 a 8 min |
| 4 | Recursos opcionais | pulada: ficam pra depois do onboard | 0 min |
| 5 | Contas e credenciais | Apify (o resto tem padrão) | 2 min |
| 6 | Instalação | gera os arquivos e instala as dependências | 3 a 5 min |
| 7 | Conexões e primeiro resultado | WhatsApp (QR), primeiro lote e a primeira mensagem aprovada | 10 a 15 min |
| 8 | Teste final | confere se ficou tudo de pé | 1 min |

Diga o tempo total em uma frase: a conversa das etapas 1 a 6 leva uns 10 minutos na
agência (no B2B soma de 5 a 8 do briefing essencial), e a etapa 7 é à parte, de 10 a 15
minutos, e termina com a primeira mensagem aprovada no CRM. Se faltar
instalar Docker, Node ou Python, conte mais tempo (o Docker no Windows pode pedir
reinício); avise antes, pra ele não achar que travou.

**Em toda etapa, siga sempre o mesmo ritmo:**

1. Cabeçalho de uma linha: `━━ ZX LAB · ZX Control 7 · Setup 17 · Etapa N de 8 — Nome da etapa ━━`
2. Conduza: **uma pergunta ou uma ação por vez**, sem explicar o que ele não perguntou.
3. Feche com uma linha `✅ Etapa N concluída` e siga. Não avance sem fechar a anterior.
   Se uma etapa não se aplica (ex.: briefing na agência), uma linha: "Etapa 3 de 8: não se
   aplica à agência, pulando".

## Retomar de onde parou

Se a conversa caiu no meio e o aluno disser "continuar a instalação", **não
recomece**. Confira o que já existe e retome da etapa certa (nunca refaça o que está
pronto):

| O que você encontra | Significa | Retome em |
|---|---|---|
| `.claude/contexto-local.md` não existe | a instalação nunca rodou | Etapa 2 |
| `dispatcher/.env` e `.claude/skills/bdr-*` existem | etapas 1 a 6 prontas | Etapa 7 |
| `setup/config.json` ainda existe, com o resto pronto | só faltou limpar | Etapa 6, passo 4 |
| `node setup/smoke.mjs` só reclama do WhatsApp | falta conectar | Etapa 7, passo 1 |

Na dúvida, rode `node setup/smoke.mjs`: ele mostra o que falta e em que etapa resolver.

---

## Etapa 1 — Boas-vindas e pré-requisitos

Cumprimente, diga que você vai configurar o Setup 17 pro negócio dele e que ele só
precisa responder às perguntas. Explique o kit em três linhas: coleta leads, o Claude
Code qualifica e escreve a mensagem de cada um, **ele aprova**, e o dispatcher envia
pelo WhatsApp dele com intervalo controlado e uma cadência de follow-up. Se ele quiser ver
o produto funcionando antes, mostre a demo oficial: https://zxcontrol7-demo.zxlab.com.br/

Confira antes de perguntar qualquer outra coisa:

```bash
node --version     # precisa ser 18+
docker --version   # e o Docker Desktop precisa estar ABERTO
python3 --version || python --version   # 3.10+ (no Windows costuma ser "python")
```

Faltou algo? Explique o que instalar (links no `README.md`) e **pare até ele confirmar**.

## Etapa 2 — Seu negócio

Duas partes, uma pergunta de cada vez.

### 2.1 Agência ou outro B2B?

Pergunte assim:

> "Você vai usar o Setup 17 pra quê: pra uma **agência de marketing** prospectar
> clientes, ou pra **outro tipo de negócio B2B** (software, contabilidade,
> consultoria, indústria, distribuidora, serviços pra empresas...)?"

Explique a diferença em uma frase cada, se ele tiver dúvida:

- **Agência de marketing** → usa o setup já validado: os ângulos de abordagem são
  criativo, site, landing page, tráfego e pipeline de atendimento.
- **Outro B2B** → antes de instalar, a gente faz um briefing do seu nicho (uns 15
  minutos): o que você vende, pra quem, as dores que resolve, como isso aparece de
  fora, as objeções que você ouve e como responde. O ranking dos leads, a copy e a
  condução da conversa saem disso. O agente não inventa nada que você não disser.

Grave em `BUSINESS_TYPE`: `"agencia"` ou `"b2b"`.

### 2.2 Identidade: três perguntas, o resto você monta

Pergunte **só estas três**, uma de cada vez:

| Campo | Pergunta | Exemplo agência | Exemplo B2B |
|---|---|---|---|
| `AGENT_NAME` | Seu primeiro nome (é como você assina a mensagem) | Lucas | Renata |
| `ICP_NICHE` | Que nicho você vai prospectar e onde? | clínicas de estética em Vitória-ES | distribuidoras e pequenas indústrias do ES |
| a frase dele | Em uma ou duas frases: o que você faz e pra quem? | "Sou estrategista de growth e ajudo clínicas de estética a encher a agenda com processo, não só com post bonito." | "Sou contadora e ajudo empresas do Lucro Presumido a planejar imposto em vez de descobrir depois." |

`AGENT_SLUG` não precisa perguntar: o wizard deriva do nome.

### 2.3 Os outros quatro campos: você propõe, ele confirma

A partir da frase dele (e só dela), **você monta**:

| Campo | Como montar |
|---|---|
| `AGENT_POSITIONING` | uma frase curta no formato "papel para público", com as palavras dele |
| `AGENT_NUCLEAR_PHRASE` | uma frase curta que repete a ideia central que ele mesmo disse (no exemplo da agência: "Post bonito não enche agenda. Processo enche."). Nada de número, promessa ou caso que ele não falou |
| `AGENT_WHAT_IS` | 2 ou 3 termos tirados da descrição dele |
| `AGENT_WHAT_IS_NOT` | 2 papéis vizinhos que o cliente costuma confundir com o dele (ex.: social media, videomaker). É proposta, não fato: ele corrige |

Mostre os quatro numa lista curta e pergunte **uma vez**: "Ficou certo? Tira ou troca
alguma coisa?". Aplique o que ele pedir e siga, **sem nova rodada** a não ser que ele
peça. Grave o que ele confirmou nos campos do `config.json`.

## Etapa 3 — Briefing do nicho (só B2B)

> **Agência:** diga "Etapa 3 de 8: não se aplica à agência, pulando" e vá pra Etapa 4.

É daqui que sai tudo o que o agente sabe sobre o nicho: dores, sinais, objeções,
perguntas. Na agência isso já vem validado; no B2B **vem só do que a pessoa te
contar**. No onboard faça **só o briefing essencial** (5 a 8 minutos, abaixo), conduzindo como uma conversa, não como formulário. O resto vira o "completar depois" no fim deste arquivo.

### Regras do briefing (leia antes de começar)

1. **Não invente.** Nada de dor, número, caso, cliente ou objeção que ela não disse.
   Você conhece o setor dela em geral, mas quem conhece o cliente dela é ela.
2. **Hipótese só como pergunta, e só grava se ela confirmar.** Pode perguntar
   "Contador costuma ouvir 'já tenho contador'. Você ouve isso também? Como você
   responde?". Se ela disser que não, não grava.
3. **Grave com as palavras dela.** Não "melhore" a frase. Se ela disser "o cara
   acha que paga imposto demais", é isso que vai pro campo `como_o_cliente_fala`.
4. **"Não sei" é resposta válida.** Deixe o campo vazio. O wizard marca como lacuna
   na skill e o agente não preenche com suposição.
5. **Uma pergunta por vez.** Se a resposta vier vaga ("empresas em geral"), peça
   um exemplo concreto: "Me fala de um cliente bom que você tem hoje. O que ele faz,
   de que tamanho é?".
6. **Antes de gravar, mostre o resumo** do briefing em tópicos e peça pra ela
   corrigir. Só depois escreva o `config.json`.

### O que perguntar agora (só os 4 campos obrigatórios e uma dor)

| Campo | Pergunta |
|---|---|
| `B2B_OFFER` | O que você vende, em uma frase? |
| `B2B_TARGET_CATEGORIES` | Que tipo de empresa é seu melhor cliente? Traduza pra categoria do Google Maps (vírgula) |
| `B2B_DECISOR` | Quem assina a decisão? |
| `B2B_PAINS` | **Uma** dor: nome, como o cliente fala, sinal público (se der pra perceber de fora) e o que custa. Os mesmos 4 itens do Bloco C abaixo |

Mostre o resumo, peça pra corrigir e grave. **Não pergunte o resto agora**: o que não for
respondido aparece como lacuna na skill e o agente não inventa nada. Deixe o roteiro
completo abaixo pro "completar depois".

### Roteiro completo (usar só na hora de completar o briefing, depois do onboard)

**Bloco A. Oferta**

| Campo | Pergunta | Exemplo (contadora) |
|---|---|---|
| `B2B_OFFER` | O que você vende, em uma frase? | contabilidade consultiva com revisão tributária |
| `B2B_RESULT` | O que o cliente ganha com você? Sem número que você não consiga provar. | para de pagar imposto no escuro e sabe todo mês quanto sobra |

**Bloco B. Quem é o cliente ideal**

| Campo | Pergunta | Exemplo |
|---|---|---|
| `B2B_TARGET_CATEGORIES` | Que tipo de empresa é seu melhor cliente? Traduza pra categoria do Google Maps (vírgula) | distribuidora, atacadista, indústria, transportadora |
| `B2B_EXCLUDE_CATEGORIES` | Alguma categoria pra ignorar, tipo concorrente? (opcional) | contabilidade, escritório contábil |
| `B2B_MIN_SIZE` | Abaixo de que tamanho não vale a pena pra você? | a partir de uns 10 funcionários, fora do Simples |
| `B2B_DECISOR` | Quem assina a decisão? | dono ou sócio |
| `B2B_INFLUENCERS` | Quem mais influencia? (opcional) | gerente financeiro, contador atual |

Dica pras categorias: são as palavras que aparecem embaixo do nome da empresa no
Google Maps. Quanto mais parecidas, melhor o ranking do pool.

**Bloco C. Dores (até 3), uma de cada vez.** Pra cada dor pergunte as quatro coisas:

| Campo do item | Pergunta |
|---|---|
| `nome` | Qual problema você resolve? Em poucas palavras. |
| `como_o_cliente_fala` | Quando o cliente reclama disso pra você, o que ele fala? |
| `sinal_publico` | Dá pra perceber isso de fora, sem falar com a empresa? Onde? (avaliação no Google, vaga aberta, site, filial nova, notícia) |
| `custo` | O que esse problema custa pra ele? Dinheiro, risco, tempo? |

Se ela disser que não dá pra perceber de fora, deixe `sinal_publico` vazio: a skill
trata a dor como hipótese do segmento e nunca afirma que a empresa tem o problema.

**Bloco D. Conversa e qualificação**

| Campo | Pergunta |
|---|---|
| `B2B_QUALIFY_QUESTIONS` | Quais 2 ou 3 perguntas você faz pra saber se vale marcar a call? |
| `B2B_DISQUALIFIERS` | O que faz você desistir de um lead na hora? |
| `B2B_OBJECTIONS` | Quais objeções você mais ouve? E pra cada uma: como você responde hoje? |
| `B2B_PROOF` | Tem um caso real que o agente pode citar? Como você contaria? (se não tiver, deixe vazio: ele não cita nenhum) |
| `B2B_CALL` | Como é sua call de diagnóstico? Quanto tempo e o que o lead leva dela? |

### Formato no `config.json`

```json
"B2B_OFFER": "contabilidade consultiva com revisão tributária",
"B2B_RESULT": "para de pagar imposto no escuro e sabe todo mês quanto sobra",
"B2B_TARGET_CATEGORIES": "distribuidora, atacadista, indústria, transportadora",
"B2B_EXCLUDE_CATEGORIES": "contabilidade, escritório contábil",
"B2B_MIN_SIZE": "a partir de uns 10 funcionários, fora do Simples",
"B2B_DECISOR": "dono ou sócio",
"B2B_INFLUENCERS": "gerente financeiro",
"B2B_PAINS": [
  {
    "nome": "imposto pago a mais",
    "como_o_cliente_fala": "sinto que pago imposto demais e ninguém me explica",
    "sinal_publico": "empresa cresceu (filial nova, vaga aberta na área fiscal)",
    "custo": "margem que vai embora todo mês sem ninguém ver"
  }
],
"B2B_QUALIFY_QUESTIONS": ["Hoje vocês estão no Simples, no Presumido ou no Real?", "Quem cuida da contabilidade hoje?"],
"B2B_DISQUALIFIERS": ["MEI ou empresa de uma pessoa só", "CNPJ inativo"],
"B2B_OBJECTIONS": [
  { "objecao": "já tenho contador", "resposta": "Não é pra trocar, é uma segunda leitura do enquadramento." }
],
"B2B_PROOF": "",
"B2B_CALL": "20 minutos por vídeo; o lead sai sabendo se o regime atual ainda faz sentido"
```

Os campos obrigatórios continuam sendo `B2B_OFFER`, `B2B_TARGET_CATEGORIES`,
`B2B_PAINS` e `B2B_DECISOR`. Os outros podem ficar vazios, e cada um vazio aparece
como lacuna no fim da instalação e na própria skill. Depois do wizard, mostre as
lacunas pra pessoa e diga que ela pode completar depois (`docs/personalizando-skill.md`).

## Etapa 4 — Recursos opcionais (ficam pra depois)

Esta etapa **não é feita na instalação**. Diga numa linha "Etapa 4 de 8: os recursos
opcionais ficam pra depois do onboard, pulando" e vá pra Etapa 5. Não apresente, não
explique, não pergunte. No `config.json` **não escreva** `QUALIFY_BEFORE_BOOKING`,
`QUALIFY_MIN_REVENUE` nem `TRANSCRIBE_AUDIO`: o kit sobe com o modo automático desligado.
Se o aluno perguntar, responda em uma frase e aponte a seção **"Depois do onboard"**.

## Etapa 5 — Contas e credenciais

Peça **uma de cada vez**, dizendo onde pegar:

| Campo | Onde pegar |
|---|---|
| `APIFY_ACTOR_ID` | Console da Apify: abra o Actor que você vai usar; o ID fica na URL da página dele |
| `APIFY_TOKEN` | Console da Apify → Settings → API & Integrations (em algumas contas aparece só como Integrations) → token pessoal (começa com `apify_api_`). É secreto: não repita em voz alta nem cole em outro lugar |
| `EVOLUTION_API_KEY` | **Não pergunte e deixe o campo de fora do config**: o setup gera sozinho uma chave aleatória de 48 caracteres. Explique que é a senha da API do WhatsApp local, que fica só na máquina dele. Chave vazia, curta ou de exemplo é recusada |
| `EVOLUTION_INSTANCE` | Opcional. Padrão `bdr-instance` |
| `TIMEZONE` | **Não pergunte**: use o padrão e só pergunte ("Em que fuso horário você trabalha?") se o nicho ou a cidade da Etapa 2 forem fora do Brasil. Padrão `America/Sao_Paulo`; Portugal: `Europe/Lisbon`; outros: nome IANA (ex.: `America/New_York`). Vai pro `.env` do dispatcher **e** do CRM. Define a janela de envio, os follow-ups, a agenda do Google e o modo automático |
| `DEFAULT_COUNTRY` | **Não pergunte**: use o padrão e só pergunte ("Os leads são do Brasil ou de outro país?") se o nicho ou a cidade da Etapa 2 forem fora do Brasil. Padrão `BR`; `PT` para Portugal. É o código de 2 letras do país dos telefones que vêm **sem** `+` nos datasets; número com `+` vale em qualquer país |

Opcionais com padrão (só pergunte se ele quiser mudar): `WINDOW_START_HOUR` (10),
`WINDOW_END_HOUR` (18), `DAILY_NEW_CAP` (10), `INTERVAL_MIN_SECONDS` (120),
`INTERVAL_MAX_SECONDS` (180).

## Etapa 6 — Instalação

1. Mostre um **resumo** de tudo que ele respondeu (sem repetir o token) e peça pra
   confirmar ou corrigir.
2. Grave as respostas em `setup/config.json` com **exatamente** esses nomes de campo.
3. Rode:
   ```bash
   node setup/setup.js --config setup/config.json
   ```
   Se o wizard reclamar de campo faltando, pergunte só o que faltou e rode de novo.
4. Terminou? **Apague `setup/config.json`** (ele tem o token da Apify em texto puro;
   o wizard já guardou uma cópia mascarada em `setup/setup-config.json`).
5. Se o wizard apontar lacunas do briefing (B2B), mostre pra pessoa e diga que ela
   pode completar depois.

> **Reinstalar por cima é seguro.** Se o aluno rodar o setup de novo, o wizard guarda uma
> cópia `<arquivo>.bak-AAAAMMDD-HHMMSS` de tudo que já existia e vai mudar (a skill, os
> templates de follow-up, as regras, os `.env`) e mantém a chave da Evolution, então o
> WhatsApp conectado continua válido. Se ele personalizou a skill, a cópia está em
> `.claude/skills/bdr-<nome>/`. Os arquivos `.bak-*` não sobem pro git.

## Etapa 7 — Conexões e primeiro resultado

Guie **uma de cada vez**, confirmando cada uma antes da próxima. O fim desta etapa é o
aluno **ver uma mensagem pronta, escrita pro lead dele, no CRM**.

1. **WhatsApp.** `cd dispatcher && docker compose up -d`, espere uns 10 segundos,
   depois ele abre `http://localhost:8080/manager`, cria a instância (o nome é o
   `EVOLUTION_INSTANCE`) e escaneia o QR com o WhatsApp do número de prospecção
   (WhatsApp → Dispositivos vinculados → Vincular dispositivo). Use um número de
   prospecção, não o pessoal. Confirme com `npm run setup`.
2. **Primeiro lote.** Dataset JSON da Apify em `pipeline/` e
   `python scripts/build-pool.py pipeline/<arquivo>.json`.
3. **Ver funcionando.** Peça pra ele dizer "roda o pipeline" (se o Claude Code ainda não
   reconhecer a skill, abra uma conversa nova na pasta do setup). Ele qualifica os leads,
   escreve e **mostra as mensagens**; o aluno aprova **uma ou duas**. Depois suba o CRM:
   `cd crm && npm start`, abra `http://localhost:3001` (a senha: `cd crm && npm run senha`)
   e mostre o lead e a mensagem na aba **Prospecção Fria**.
   **Não inicie o dispatcher nem envie nada sem ele pedir.** O envio é um passo dele,
   dentro da janela de horário (veja "Como o aluno opera depois").

> **Plano B se a Apify ainda não rodou:** mostre o CRM com dados fictícios,
> `python scripts/seed-demo.py` e `cd crm && npm run start:demo` (só funciona se ainda
> não houver lead real; `python scripts/seed-demo.py --limpar` desfaz). Roteiro em
> `docs/demonstracao.md`.

## Etapa 8 — Teste final

Rode, sempre, antes de dar a instalação por concluída:

```bash
node setup/smoke.mjs
```

Ele só lê, não altera nem envia nada. Confere os arquivos gerados, as chaves, as
dependências, que o `setup/config.json` foi apagado, se a Evolution API responde e se o
WhatsApp está conectado.

- **Algum `✗`:** **pare e mostre o erro pro aluno.** Resolva e rode de novo. Não
  entregue quebrado.
- **Só `!` (avisos):** são pendências ou itens opcionais (ex.: WhatsApp ainda sem QR,
  Claude Code CLI ausente sem modo automático ligado). Diga o que cada um significa e
  deixe claro o que fica pra ele fazer. **WhatsApp sem conexão não é opcional:** sem
  ele o kit não envia nada, então volte à Etapa 7, passo 1, antes de encerrar.
- **Tudo `✓`:** feche com `✅ Setup ZX LAB concluído` e passe pra seção abaixo.

---

## Depois do onboard (etapa pós-instalação, não faz parte do onboard)

Em **uma linha**, ao fechar a Etapa 8, diga ao aluno: "O modo automático, a qualificação,
o áudio, o Instagram, o Google Calendar e o resto do briefing dá pra ligar depois: peça
'o que falta configurar' e eu te guio." Quando ele pedir, conduza o que ele escolher:

- **Modo automático** (o BDR continua a conversa e agenda a call sozinho). Vem desligado;
  ele liga na aba **Prospecção Fria** do CRM. Precisa do Claude Code CLI instalado à
  parte do app Desktop e do Google Calendar conectado. Antes de responder ele espera 9
  segundos e lê as mensagens emendadas juntas. Detalhes em `docs/modo-automatico.md`,
  exemplos em `docs/simulacoes-atendimento.md`.
- **Qualificar antes de agendar** (só tem efeito dentro do modo automático). Pergunte:
  "Quer que o BDR só marque call depois de saber o faturamento e se está falando com
  quem decide?". Se sim, grave `"QUALIFY_BEFORE_BOOKING": true` e pergunte o mínimo:
  "Abaixo de que faturamento não vale a call pra você?". Grave o texto como ele falou em
  `QUALIFY_MIN_REVENUE` (ex.: `"1 milhão por ano"`); sem mínimo, deixe vazio. Não sugira
  um valor. Aplique com "reinstale esse setup por cima" (seguro: o setup guarda `.bak-*`).
- **Áudio dos leads.** Pergunte se quer transcrever os áudios no computador dele (uns
  500 MB no primeiro uso). Se sim, `"TRANSCRIBE_AUDIO": true` (opcional `WHISPER_MODEL`:
  `small` padrão, `medium` mais preciso e mais lento), reinstale por cima e rode
  `python scripts/transcribe-audio.py --warmup --model small`. Detalhes em
  `docs/transcricao-audio.md`.
- **Instagram.** `python scripts/enrich-instagram.py --login` (no B2B é opcional).
  Alternativa sem instalar nada: pedir ao Claude Code pra enriquecer pelo navegador
  (`docs/operacao-diaria.md`).
- **Google Calendar.** Passo a passo em `docs/crm-calendar-setup.md`. Obrigatório pro modo
  automático.
- **Completar o briefing (B2B).** O que ficou sem resposta aparece em **"Lacunas do
  briefing"** na skill. Conduza o **Roteiro completo** da Etapa 3 e grave nas seções da
  skill, como descrito em `docs/personalizando-skill.md`. Faça isso depois de uma
  semana rodando, com o que o aluno já ouviu dos leads.

---

## Como o aluno opera depois (ensine isso a ele)

Rotina do dia, nesta ordem:

1. **Enriquecer** os leads do dia (script, ou pedindo ao Claude Code).
2. **Gerar as mensagens:** abrir o Claude Code e dizer "roda o pipeline". Ele
   qualifica, escreve e mostra cada mensagem; **o aluno aprova** antes de qualquer envio.
3. **Enviar:** `cd dispatcher && npm start` (deixar aberto até o fim da janela).
4. **Atender as respostas:** `cd crm && npm start`, abrir `http://localhost:3001` (pede a senha do
   CRM, que o setup guardou no `crm/.env`: diga ao aluno para rodar `cd crm && npm run senha`), aba
   **Prospecção Fria**. O botão **✨ Gerar sugestão** escreve a próxima resposta.

> ⚠️ **AÇÃO HUMANA QUE NÃO PODE PULAR: marcar quem respondeu.** No modo manual o kit
> **não detecta sozinho** quando um lead responde. Quem respondeu e não foi marcado
> **continua recebendo os próximos toques da cadência**, o que parece insistência e
> queima o contato. Depois de olhar as respostas, o aluno abre o lead no CRM
> (aba Prospecção Fria) e clica em **"📥 Puxar conversa do WhatsApp"**: isso registra a
> resposta, marca o lead como respondido e cancela o próximo toque. Quem respondeu
> por fora do WhatsApp (e-mail, ligação) ele marca à mão (`docs/operacao-diaria.md`).
> Com o **modo automático** ligado, o kit detecta e marca sozinho.

Referências: `docs/operacao-diaria.md` (rotina completa), `docs/troubleshooting.md`
(problemas comuns) e `docs/manual-uso-setup17.pdf`.

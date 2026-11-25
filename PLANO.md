# 7PA ê¢â¬â Os 7 PrincêÂ­pios na prêÂ¡tica: plano de produto

Fonte: os 3 textos + infogrêÂ¡fico "GestêÂ£o de Agentes de IA" (IntenêÂ§êÂ£o ê¢â â Contexto ê¢â â Dados ê¢â â CritêÂ©rio de sucesso ê¢â â Autonomia com limites ê¢â â ObservaêÂ§êÂ£o ê¢â â SupervisêÂ£o/evoluêÂ§êÂ£o).
Problema: a teoria êÂ© boa e abstrata. O leigo 40+ nêÂ£o vai "estudar gestêÂ£o de agentes". Ele quer delegar uma tarefa pra IA e dormir tranquilo.

## 1. A ideia mêÂ¡gica em 1 frase

**"Ficha do Agente": a pessoa responde 7 perguntas em linguagem de dono de negêÂ³cio (5 minutos) e sai com o agente pronto ê¢â¬â instruêÂ§êÂ£o pra colar no ChatGPT/Claude, nêÂ­vel de autonomia recomendado, teste de aceitaêÂ§êÂ£o e checklist de supervisêÂ£o. Sem ler nenhum princêÂ­pio.**

Por que essa forma e nêÂ£o outras:
- **NêÂ£o êÂ© curso primeiro.** Curso ensina a teoria; a Ficha *aplica* a teoria escondida nas perguntas. O curso vira derivado (cada mêÂ³dulo = 1 pergunta).
- **NêÂ£o êÂ© sêÂ³ prompt copiêÂ¡vel.** Prompt solto depende de a pessoa saber conduzir a conversa. A Ficha tem formulêÂ¡rio guiado, exemplos e presets clicêÂ¡veis ("clêÂ­nica", "loja", "escritêÂ³rio contêÂ¡bil", "professor") ê¢â¬â o leigo preenche escolhendo, nêÂ£o redigindo.
- **A palavra "agente" fica no fundo.** Pra pessoa êÂ© "delegar uma tarefa pra IA". Funciona tanto pra quem vai criar automaêÂ§êÂ£o quanto pra quem sêÂ³ vai usar o ChatGPT toda manhêÂ£ ê¢â¬â os 7 princêÂ­pios valem igual.
- **O truque dos 7PA que ninguêÂ©m faz:** o nêÂ­vel de autonomia (N0ê¢â¬âN4) **êÂ© calculado**, nêÂ£o escolhido. Sai das respostas sobre risco e dados. êâ° o momento "mêÂ¡gico": a pessoa descobre que o agente dela deve ser N2 e entende por quêÂª.

## 2. Os 7 princêÂ­pios em 7 perguntas de leigo

| # | PrincêÂ­pio | Pergunta (como aparece) | Exemplo no campo | O que o sistema gera |
|---|---|---|---|---|
| 1 | IntenêÂ§êÂ£o | **O que vocêÂª quer tirar da sua mêÂ£o? E por que isso importa?** | "Confirmar as consultas de amanhêÂ£ pelo WhatsApp, porque 30% faltam sem avisar." | MissêÂ£o do agente (1 frase) + "por que importa" (vira prioridade na instruêÂ§êÂ£o) |
| 2 | Contexto | **Se vocêÂª contratasse alguêÂ©m hoje pra isso, o que precisaria explicar no 1êÂº dia?** | "Tratar por senhor/senhora, nêÂ£o mandar mensagem depois das 18h, sêÂ¡bado nêÂ£o tem atendimento." | Bloco "Regras da casa" + tom de voz. SêÂ³ o mêÂ­nimo (princêÂ­pio: menor contexto que produz a melhor decisêÂ£o) |
| 3 | Dados confiêÂ¡veis | **De onde vem a informaêÂ§êÂ£o certa? Quando duas fontes discordam, quem manda?** | "A agenda do sistema êÂ© a verdade. A planilha antiga nêÂ£o vale. Telefone errado ê¢â â me avisa, nêÂ£o chuta." | "Fonte de verdade" + regra de conflito + regra "nêÂ£o inventa" |
| 4 | CritêÂ©rio de sucesso | **Como êÂ© um dia em que isso ficou perfeito? Como vocêÂª saberia?** | "Todo paciente de amanhêÂ£ recebeu mensagem atêÂ© 17h; quem nêÂ£o respondeu estêÂ¡ numa lista pra mim." | DefiniêÂ§êÂ£o de concluêÂ­do + mêÂ©trica simples + 3 testes de aceitaêÂ§êÂ£o |
| 5 | Autonomia com limites | **O que ele NUNCA pode fazer sozinho? O que acontece de pior se errar?** (3 caixinhas: envolve dinheiro? êÂ© irreversêÂ­vel? mexe com pessoas de fora?) | "Nunca remarcar sem minha aprovaêÂ§êÂ£o. Nunca falar de preêÂ§o." | **NêÂ­vel N0ê¢â¬âN4 calculado** + lista de proibiêÂ§êÂµes + "o que precisa acontecer pra subir de nêÂ­vel" |
| 6 | ObservaêÂ§êÂ£o | **O que vocêÂª quer ver no fim do dia ou da semana pra saber se estêÂ¡ indo bem?** | "Quantos confirmaram, quantos nêÂ£o responderam, quais deram erro." | RelatêÂ³rio-padrêÂ£o que o agente entrega + o que registrar (erros, custo, tempo) |
| 7 | SupervisêÂ£o/evoluêÂ§êÂ£o | **Quando ele deve te chamar? De quanto em quanto tempo vocêÂª revisa?** | "Paciente reclamando ê¢â â me chama na hora. RevisêÂ£o toda sexta, 10 minutos." | Gatilhos de escalada + ritual de revisêÂ£o (checklist semanal) + regra de evoluêÂ§êÂ£o |

Regra do nêÂ­vel (no MVP, 4 linhas de lêÂ³gica): dinheiro ou irreversêÂ­vel ou pessoa de fora ê¢â â teto N2 (prepara, humano aprova). SêÂ³ reversêÂ­vel e interno ê¢â â N3. SêÂ³ informaêÂ§êÂ£o/rascunho ê¢â â N1. Tem fonte de verdade definida (Q3 respondida) êÂ© prêÂ©-requisito pra passar de N1.

## 3. O pacote pronto (exemplo: Dra. Ana, dona de clêÂ­nica)

**FICHA DO AGENTE ê¢â¬â "Confirmador de Consultas"**
- **MissêÂ£o:** confirmar por WhatsApp as consultas do dia seguinte, pra reduzir faltas.
- **Regras da casa:** tratar por senhor/senhora; mensagens sêÂ³ entre 9h e 17h; sem atendimento aos sêÂ¡bados.
- **Fonte de verdade:** agenda do sistema da clêÂ­nica. Planilhas e anotaêÂ§êÂµes nêÂ£o valem. Dado faltando ou estranho ê¢â â avisa a Ana, nunca chuta.
- **Sucesso:** atêÂ© 17h, 100% dos pacientes de amanhêÂ£ receberam mensagem; lista de "nêÂ£o respondeu" entregue êÂ  Ana.
- **NêÂ­vel de autonomia: N2 ê¢â¬â prepara, humano aprova.** Motivo: mexe com pessoa de fora (paciente) e remarcaêÂ§êÂ£o êÂ© irreversêÂ­vel. Pra subir pra N3: 4 semanas sem erro na lista de envio.
- **Proibido:** remarcar, cancelar, falar de valores, responder reclamaêÂ§êÂ£o.
- **RelatêÂ³rio diêÂ¡rio (17h):** enviados / confirmados / nêÂ£o responderam / erros.
- **Me chama quando:** paciente reclama, pede remarcaêÂ§êÂ£o, ou hêÂ¡ 2 pacientes no mesmo horêÂ¡rio.
- **RevisêÂ£o:** sexta, 10 min ê¢â¬â ler os erros da semana e ajustar 1 regra.

**+ Prompt do Agente** (colar no ChatGPT/Claude, ~20 linhas, gerado da ficha)
**+ 3 testes antes de ligar:** paciente sem telefone; dois no mesmo horêÂ¡rio; paciente responde "quero remarcar".
**+ Checklist de supervisêÂ£o** (imprimêÂ­vel: diêÂ¡rio 2 min, semanal 10 min).

## 4. Formatos e canais

**Carro-chefe: UMA pêÂ¡gina web (GitHub Pages, `linnoff88-dev/7pa`, dark êÂ¢mbar ARCKHê).** 7 perguntas ê¢â â ficha gerada na hora, no navegador, sem login, sem custo, sem IA obrigatêÂ³ria (template + presets). BotêÂµes: *Copiar Prompt do Agente*, *Copiar Ficha*, *Imprimir checklist*. BotêÂ£o extra "Refinar com IA" copia um prompt-entrevistador pra quem prefere conversar com o ChatGPT.
Por quêÂª: o pêÂºblico usa ChatGPT/Claude no navegador, nêÂ£o terminal; pêÂ¡gina funciona pra todo mundo, pra qualquer IA, êÂ© linkêÂ¡vel do portal, vira card, êÂ© medêÂ­vel. Artifact claude.ai êÂ© êÂ³timo pra protêÂ³tipo mas o pêÂºblico êÂ© majoritariamente ChatGPT ê¢â¬â nêÂ£o pode ser a porta.

Derivados (nesta ordem de valor):
1. **Prompt-entrevistador "7 Perguntas"** ê¢â¬â texto êÂºnico pra colar no ChatGPT/Claude/Custom GPT. Custa 1 hora, atinge quem sêÂ³ quer conversar.
2. **Reel 30s** (avatar HeyGen ou reel-edita-ARCKHê): "VocêÂª criou um agente. Quem manda nele? Responde 7 perguntas ê¢â â link na bio."
3. **VêÂ­deo explicativo 3ê¢â¬â4 min** (video-explicativo) mostrando a Dra. Ana preenchendo.
4. **Curso v5 "GestêÂ£o de Agentes em 7 Perguntas"** (leigo 40+): 7 mêÂ³dulos = 7 perguntas, cada um termina preenchendo a pêÂ¡gina. Entra no portal e no catêÂ¡logo PRO.
5. **Skill Claude Code `/ficha-agente`** ê¢â¬â mesma lêÂ³gica, pra quem jêÂ¡ opera no terminal (ARCKHê.PRO, Nei, alunos avanêÂ§ados). Gera a ficha como `AGENTE.md` no projeto.
6. **Galeria de fichas prontas** (10 casos: clêÂ­nica, loja, contabilidade, imobiliêÂ¡ria, escola, advocacia, restaurante, igreja/ONG, consultêÂ³rio, marketing) ê¢â¬â funciona como preset e como SEO/prova social.

## 5. Roadmap em 3 fases

**Fase 1 ê¢â¬â MVP em 1 dia (hoje).** Repo `7pa` + `index.html` self-contained: 7 perguntas com exemplo em cada campo, 4 presets clicêÂ¡veis, regra de nêÂ­vel N0ê¢â¬âN4, geraêÂ§êÂ£o da Ficha + Prompt + testes + checklist por template JS, botêÂµes copiar/imprimir, `prompts/entrevistador.md`. GitHub Pages ligado. Card no portal (atualiza-portal). Testar com 3 pessoas reais (Nei manda o link).

**Fase 2 ê¢â¬â versêÂ£o completa (1ê¢â¬â2 semanas).** Galeria de 10 fichas prontas; "Refinar com IA" (prompt que pega a ficha crua e devolve melhorada); export PDF; reel + vêÂ­deo explicativo; curso v5 completo; skill `/ficha-agente`; versêÂ£o EN/ES (usar relatêÂ³rios do WiFi); guia `guia/index.html` (projetos-landing-guia).

**Fase 3 ê¢â¬â escala/comunidade (1ê¢â¬â2 meses).** "Auditoria do seu agente": a pessoa cola o prompt que jêÂ¡ usa e recebe nota nos 7 princêÂ­pios + o que falta (mesma pêÂ¡gina, modo reverso). Galeria comunitêÂ¡ria (Artifact com db ou Supabase) onde alunos publicam fichas. Trilha PRO "Gestor de Agentes" com mentoria e certificado. VersêÂ£o empresa: Ficha por setor + mapa de agentes (pessoas + processos + agentes).

## 6. Riscos e mêÂ©trica

- **Pessoa nêÂ£o tem "agente" nenhum** ê¢â â o produto tem que servir pra delegar ao ChatGPT comum. Linguagem: "delegar pra IA", nêÂ£o "gerenciar agentes". JêÂ¡ contemplado.
- **Ficha sai genêÂ©rica** ê¢â â presets e exemplos concretos em cada campo; teste com 3 pessoas antes de divulgar.
- **7 perguntas parecem muito** ê¢â â uma por tela, barra de progresso, presets preenchem 70%. Meta: < 5 min.
- **NinguêÂ©m volta pra supervisionar** (o princêÂ­pio 7 morre) ê¢â â checklist imprimêÂ­vel + ritual de sexta explêÂ­cito na ficha; na Fase 3, lembrete.
- **Prompt gerado nêÂ£o roda bem** ê¢â â validar os 3 testes de aceitaêÂ§êÂ£o em ChatGPT e Claude antes de publicar.

**MêÂ©trica de sucesso:** taxa de conclusêÂ£o (chegou na Ficha êÂ· abriu a pêÂ¡gina) ê¢â°Â¥ 50%; clique em "Copiar Prompt" ê¢â°Â¥ 30% dos que concluêÂ­ram; 100 fichas geradas no 1êÂº mêÂªs; 5 pessoas dizendo que a ficha estêÂ¡ em uso real (o que importa de verdade).

## 7. PrêÂ³ximo passo imediato

Construir hoje o `index.html` da Ficha do Agente (Fase 1) com o preset "clêÂ­nica" jêÂ¡ preenchido como demonstraêÂ§êÂ£o, publicar em `linnoff88-dev/7pa` no GitHub Pages e mandar o link pra 3 pessoas. Antes: escrever `prompts/entrevistador.md` (1 hora) ê¢â¬â serve de rascunho da lêÂ³gica e jêÂ¡ êÂ© um entregêÂ¡vel.

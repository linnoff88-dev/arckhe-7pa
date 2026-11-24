# 7PA â€” Os 7 PrincÃ­pios na prÃ¡tica: plano de produto

Fonte: os 3 textos + infogrÃ¡fico "GestÃ£o de Agentes de IA" (IntenÃ§Ã£o â†’ Contexto â†’ Dados â†’ CritÃ©rio de sucesso â†’ Autonomia com limites â†’ ObservaÃ§Ã£o â†’ SupervisÃ£o/evoluÃ§Ã£o).
Problema: a teoria Ã© boa e abstrata. O leigo 40+ nÃ£o vai "estudar gestÃ£o de agentes". Ele quer delegar uma tarefa pra IA e dormir tranquilo.

## 1. A ideia mÃ¡gica em 1 frase

**"Ficha do Agente": a pessoa responde 7 perguntas em linguagem de dono de negÃ³cio (5 minutos) e sai com o agente pronto â€” instruÃ§Ã£o pra colar no ChatGPT/Claude, nÃ­vel de autonomia recomendado, teste de aceitaÃ§Ã£o e checklist de supervisÃ£o. Sem ler nenhum princÃ­pio.**

Por que essa forma e nÃ£o outras:
- **NÃ£o Ã© curso primeiro.** Curso ensina a teoria; a Ficha *aplica* a teoria escondida nas perguntas. O curso vira derivado (cada mÃ³dulo = 1 pergunta).
- **NÃ£o Ã© sÃ³ prompt copiÃ¡vel.** Prompt solto depende de a pessoa saber conduzir a conversa. A Ficha tem formulÃ¡rio guiado, exemplos e presets clicÃ¡veis ("clÃ­nica", "loja", "escritÃ³rio contÃ¡bil", "professor") â€” o leigo preenche escolhendo, nÃ£o redigindo.
- **A palavra "agente" fica no fundo.** Pra pessoa Ã© "delegar uma tarefa pra IA". Funciona tanto pra quem vai criar automaÃ§Ã£o quanto pra quem sÃ³ vai usar o ChatGPT toda manhÃ£ â€” os 7 princÃ­pios valem igual.
- **O truque dos 7PA que ninguÃ©m faz:** o nÃ­vel de autonomia (N0â€“N4) **Ã© calculado**, nÃ£o escolhido. Sai das respostas sobre risco e dados. Ã‰ o momento "mÃ¡gico": a pessoa descobre que o agente dela deve ser N2 e entende por quÃª.

## 2. Os 7 princÃ­pios em 7 perguntas de leigo

| # | PrincÃ­pio | Pergunta (como aparece) | Exemplo no campo | O que o sistema gera |
|---|---|---|---|---|
| 1 | IntenÃ§Ã£o | **O que vocÃª quer tirar da sua mÃ£o? E por que isso importa?** | "Confirmar as consultas de amanhÃ£ pelo WhatsApp, porque 30% faltam sem avisar." | MissÃ£o do agente (1 frase) + "por que importa" (vira prioridade na instruÃ§Ã£o) |
| 2 | Contexto | **Se vocÃª contratasse alguÃ©m hoje pra isso, o que precisaria explicar no 1Âº dia?** | "Tratar por senhor/senhora, nÃ£o mandar mensagem depois das 18h, sÃ¡bado nÃ£o tem atendimento." | Bloco "Regras da casa" + tom de voz. SÃ³ o mÃ­nimo (princÃ­pio: menor contexto que produz a melhor decisÃ£o) |
| 3 | Dados confiÃ¡veis | **De onde vem a informaÃ§Ã£o certa? Quando duas fontes discordam, quem manda?** | "A agenda do sistema Ã© a verdade. A planilha antiga nÃ£o vale. Telefone errado â†’ me avisa, nÃ£o chuta." | "Fonte de verdade" + regra de conflito + regra "nÃ£o inventa" |
| 4 | CritÃ©rio de sucesso | **Como Ã© um dia em que isso ficou perfeito? Como vocÃª saberia?** | "Todo paciente de amanhÃ£ recebeu mensagem atÃ© 17h; quem nÃ£o respondeu estÃ¡ numa lista pra mim." | DefiniÃ§Ã£o de concluÃ­do + mÃ©trica simples + 3 testes de aceitaÃ§Ã£o |
| 5 | Autonomia com limites | **O que ele NUNCA pode fazer sozinho? O que acontece de pior se errar?** (3 caixinhas: envolve dinheiro? Ã© irreversÃ­vel? mexe com pessoas de fora?) | "Nunca remarcar sem minha aprovaÃ§Ã£o. Nunca falar de preÃ§o." | **NÃ­vel N0â€“N4 calculado** + lista de proibiÃ§Ãµes + "o que precisa acontecer pra subir de nÃ­vel" |
| 6 | ObservaÃ§Ã£o | **O que vocÃª quer ver no fim do dia ou da semana pra saber se estÃ¡ indo bem?** | "Quantos confirmaram, quantos nÃ£o responderam, quais deram erro." | RelatÃ³rio-padrÃ£o que o agente entrega + o que registrar (erros, custo, tempo) |
| 7 | SupervisÃ£o/evoluÃ§Ã£o | **Quando ele deve te chamar? De quanto em quanto tempo vocÃª revisa?** | "Paciente reclamando â†’ me chama na hora. RevisÃ£o toda sexta, 10 minutos." | Gatilhos de escalada + ritual de revisÃ£o (checklist semanal) + regra de evoluÃ§Ã£o |

Regra do nÃ­vel (no MVP, 4 linhas de lÃ³gica): dinheiro ou irreversÃ­vel ou pessoa de fora â†’ teto N2 (prepara, humano aprova). SÃ³ reversÃ­vel e interno â†’ N3. SÃ³ informaÃ§Ã£o/rascunho â†’ N1. Tem fonte de verdade definida (Q3 respondida) Ã© prÃ©-requisito pra passar de N1.

## 3. O pacote pronto (exemplo: Dra. Ana, dona de clÃ­nica)

**FICHA DO AGENTE â€” "Confirmador de Consultas"**
- **MissÃ£o:** confirmar por WhatsApp as consultas do dia seguinte, pra reduzir faltas.
- **Regras da casa:** tratar por senhor/senhora; mensagens sÃ³ entre 9h e 17h; sem atendimento aos sÃ¡bados.
- **Fonte de verdade:** agenda do sistema da clÃ­nica. Planilhas e anotaÃ§Ãµes nÃ£o valem. Dado faltando ou estranho â†’ avisa a Ana, nunca chuta.
- **Sucesso:** atÃ© 17h, 100% dos pacientes de amanhÃ£ receberam mensagem; lista de "nÃ£o respondeu" entregue Ã  Ana.
- **NÃ­vel de autonomia: N2 â€” prepara, humano aprova.** Motivo: mexe com pessoa de fora (paciente) e remarcaÃ§Ã£o Ã© irreversÃ­vel. Pra subir pra N3: 4 semanas sem erro na lista de envio.
- **Proibido:** remarcar, cancelar, falar de valores, responder reclamaÃ§Ã£o.
- **RelatÃ³rio diÃ¡rio (17h):** enviados / confirmados / nÃ£o responderam / erros.
- **Me chama quando:** paciente reclama, pede remarcaÃ§Ã£o, ou hÃ¡ 2 pacientes no mesmo horÃ¡rio.
- **RevisÃ£o:** sexta, 10 min â€” ler os erros da semana e ajustar 1 regra.

**+ Prompt do Agente** (colar no ChatGPT/Claude, ~20 linhas, gerado da ficha)
**+ 3 testes antes de ligar:** paciente sem telefone; dois no mesmo horÃ¡rio; paciente responde "quero remarcar".
**+ Checklist de supervisÃ£o** (imprimÃ­vel: diÃ¡rio 2 min, semanal 10 min).

## 4. Formatos e canais

**Carro-chefe: UMA pÃ¡gina web (GitHub Pages, `linnoff88-dev/7pa`, dark Ã¢mbar ARCKHÉ).** 7 perguntas â†’ ficha gerada na hora, no navegador, sem login, sem custo, sem IA obrigatÃ³ria (template + presets). BotÃµes: *Copiar Prompt do Agente*, *Copiar Ficha*, *Imprimir checklist*. BotÃ£o extra "Refinar com IA" copia um prompt-entrevistador pra quem prefere conversar com o ChatGPT.
Por quÃª: o pÃºblico usa ChatGPT/Claude no navegador, nÃ£o terminal; pÃ¡gina funciona pra todo mundo, pra qualquer IA, Ã© linkÃ¡vel do portal, vira card, Ã© medÃ­vel. Artifact claude.ai Ã© Ã³timo pra protÃ³tipo mas o pÃºblico Ã© majoritariamente ChatGPT â€” nÃ£o pode ser a porta.

Derivados (nesta ordem de valor):
1. **Prompt-entrevistador "7 Perguntas"** â€” texto Ãºnico pra colar no ChatGPT/Claude/Custom GPT. Custa 1 hora, atinge quem sÃ³ quer conversar.
2. **Reel 30s** (avatar HeyGen ou reel-edita-ARCKHÉ): "VocÃª criou um agente. Quem manda nele? Responde 7 perguntas â†’ link na bio."
3. **VÃ­deo explicativo 3â€“4 min** (video-explicativo) mostrando a Dra. Ana preenchendo.
4. **Curso v5 "GestÃ£o de Agentes em 7 Perguntas"** (leigo 40+): 7 mÃ³dulos = 7 perguntas, cada um termina preenchendo a pÃ¡gina. Entra no portal e no catÃ¡logo PRO.
5. **Skill Claude Code `/ficha-agente`** â€” mesma lÃ³gica, pra quem jÃ¡ opera no terminal (ARCKHÉ.PRO, Nei, alunos avanÃ§ados). Gera a ficha como `AGENTE.md` no projeto.
6. **Galeria de fichas prontas** (10 casos: clÃ­nica, loja, contabilidade, imobiliÃ¡ria, escola, advocacia, restaurante, igreja/ONG, consultÃ³rio, marketing) â€” funciona como preset e como SEO/prova social.

## 5. Roadmap em 3 fases

**Fase 1 â€” MVP em 1 dia (hoje).** Repo `7pa` + `index.html` self-contained: 7 perguntas com exemplo em cada campo, 4 presets clicÃ¡veis, regra de nÃ­vel N0â€“N4, geraÃ§Ã£o da Ficha + Prompt + testes + checklist por template JS, botÃµes copiar/imprimir, `prompts/entrevistador.md`. GitHub Pages ligado. Card no portal (atualiza-portal). Testar com 3 pessoas reais (Nei manda o link).

**Fase 2 â€” versÃ£o completa (1â€“2 semanas).** Galeria de 10 fichas prontas; "Refinar com IA" (prompt que pega a ficha crua e devolve melhorada); export PDF; reel + vÃ­deo explicativo; curso v5 completo; skill `/ficha-agente`; versÃ£o EN/ES (usar relatÃ³rios do WiFi); guia `guia/index.html` (projetos-landing-guia).

**Fase 3 â€” escala/comunidade (1â€“2 meses).** "Auditoria do seu agente": a pessoa cola o prompt que jÃ¡ usa e recebe nota nos 7 princÃ­pios + o que falta (mesma pÃ¡gina, modo reverso). Galeria comunitÃ¡ria (Artifact com db ou Supabase) onde alunos publicam fichas. Trilha PRO "Gestor de Agentes" com mentoria e certificado. VersÃ£o empresa: Ficha por setor + mapa de agentes (pessoas + processos + agentes).

## 6. Riscos e mÃ©trica

- **Pessoa nÃ£o tem "agente" nenhum** â†’ o produto tem que servir pra delegar ao ChatGPT comum. Linguagem: "delegar pra IA", nÃ£o "gerenciar agentes". JÃ¡ contemplado.
- **Ficha sai genÃ©rica** â†’ presets e exemplos concretos em cada campo; teste com 3 pessoas antes de divulgar.
- **7 perguntas parecem muito** â†’ uma por tela, barra de progresso, presets preenchem 70%. Meta: < 5 min.
- **NinguÃ©m volta pra supervisionar** (o princÃ­pio 7 morre) â†’ checklist imprimÃ­vel + ritual de sexta explÃ­cito na ficha; na Fase 3, lembrete.
- **Prompt gerado nÃ£o roda bem** â†’ validar os 3 testes de aceitaÃ§Ã£o em ChatGPT e Claude antes de publicar.

**MÃ©trica de sucesso:** taxa de conclusÃ£o (chegou na Ficha Ã· abriu a pÃ¡gina) â‰¥ 50%; clique em "Copiar Prompt" â‰¥ 30% dos que concluÃ­ram; 100 fichas geradas no 1Âº mÃªs; 5 pessoas dizendo que a ficha estÃ¡ em uso real (o que importa de verdade).

## 7. PrÃ³ximo passo imediato

Construir hoje o `index.html` da Ficha do Agente (Fase 1) com o preset "clÃ­nica" jÃ¡ preenchido como demonstraÃ§Ã£o, publicar em `linnoff88-dev/7pa` no GitHub Pages e mandar o link pra 3 pessoas. Antes: escrever `prompts/entrevistador.md` (1 hora) â€” serve de rascunho da lÃ³gica e jÃ¡ Ã© um entregÃ¡vel.

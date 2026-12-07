# IA no administrativo — como usar para ganhar performance

## 1. Princípios

1. **IA rascunha, pessoa revisa e assina.** Sempre.
2. **Não colar** dados sensíveis (CPF, saúde, salários individuais, dados bancários) em
   ferramentas não aprovadas pelo Instituto. Use apenas ferramentas com contrato/termos aprovados.
3. **Conferir números, datas e nomes** em todo texto gerado.
4. **Registrar o ganho**: anotar o tempo economizado (vira indicador).

## 2. Onde a IA ajuda mais

| Tarefa | Como a IA ajuda | Ferramenta sugerida |
|---|---|---|
| E-mails e ofícios | Rascunho no tom institucional | Claude + Gmail |
| Atas e resumos de reunião | Organizar notas/transcrição (usar `secretaria-governanca`) | Claude |
| Agenda | Sugerir horários, montar briefings | Claude + Google Calendar |
| Triagem de e-mails | Classificar por urgência e frente | Claude + Gmail |
| Documentos e modelos | Padronizar, revisar, comparar versões | Claude + Google Drive |
| Contratos | Resumir cláusulas, listar prazos e obrigações (revisão jurídica obrigatória) | Claude |
| Processos | Mapear SIPOC, escrever POP | Claude |
| Planilhas e indicadores | Fórmulas, consolidação, gráficos | Claude + Planilhas |
| Base de conhecimento | FAQ interno, onboarding do squad | Notion / Claude Projects |

## 3. Prompts prontos

**Triagem da caixa de entrada**
```
Você é a secretária executiva do Aliança Instituto. Classifique os e-mails abaixo em:
Urgente-Presidência | Delegar (indique o papel do squad) | Responder eu | Arquivar.
Para cada um: 1 linha de resumo + ação sugerida + prazo. Não invente informações.
[colar e-mails]
```

**Briefing de reunião**
```
Monte um briefing de 1 página para a Presidência sobre a reunião [tema], com [participantes].
Estrutura: contexto, objetivo, o que esperam de nós, pontos de atenção, proposta de posição,
perguntas a fazer. Marque como [CONFIRMAR] tudo o que não estiver nos dados abaixo.
[colar materiais]
```

**Distribuição de demandas**
```
Distribua as demandas abaixo entre os papéis do squad administrativo
(Governança, Financeiro, Controladoria, Compras, Contratos, Pessoas/DP, Facilities,
TI e Automação, Agenda/Eventos, Documentação). Tabela: Demanda | Papel | Prioridade
(Eisenhower) | Prazo sugerido | Observação.
[colar demandas]
```

**POP a partir de uma explicação**
```
Transforme a explicação abaixo em um POP no modelo: objetivo, quando se aplica, RACI,
entradas, passo a passo numerado, saídas, prazos/indicadores, exceções.
Aponte gargalos e sugira 3 melhorias (eliminar, simplificar, automatizar).
[colar explicação ou áudio transcrito]
```

**Relatório mensal**
```
Com os dados abaixo, escreva o relatório mensal do administrativo em 1 página:
3 destaques, painel de indicadores com 🟢🟡🔴, riscos, decisões para a Presidência,
prioridades do próximo mês. Linguagem direta.
[colar dados]
```

**Follow-up pós-reunião**
```
A partir das anotações abaixo, escreva um e-mail curto de follow-up: decisões,
encaminhamentos em tabela (ação | responsável | prazo) e próxima reunião.
[colar anotações]
```

## 4. Automações sugeridas (começar simples)

1. Formulário único de demandas → quadro Kanban do squad.
2. Alerta automático de vencimento de contratos (D-60 e D-30).
3. Alerta de pagamentos (D-3).
4. Lembrete de prazos de governança (D-30, D-15, D-8, D-1).
5. Resumo semanal automático do quadro para a revisão de sexta.

## 5. Trilha de letramento em IA do squad

| Etapa | Conteúdo | Prazo |
|---|---|---|
| 1 | Uso seguro (LGPD, o que não colar, revisão humana) | Mês 1 |
| 2 | Prompts do dia a dia (e-mail, resumo, tabela) | Mês 1 |
| 3 | Prompts da própria frente (cada papel cria 3) | Mês 2 |
| 4 | Automação de 1 tarefa repetitiva por frente | Mês 3 |
| 5 | Compartilhar ganhos na retrospectiva trimestral | Trimestral |

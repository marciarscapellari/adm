# Processos, documentos e indicadores

## 1. Mapear um processo (roteiro)

1. **SIPOC** — Fornecedores · Entradas · Processo (5–7 macro passos) · Saídas · Clientes.
2. **Fluxo** — passos numerados: quem faz, o que faz, ferramenta, prazo.
3. **Gargalos** — onde espera, retrabalho, aprovação desnecessária, dado redigitado.
4. **Melhoria** — eliminar → simplificar → padronizar → automatizar (nessa ordem).
5. **POP** — documentar a versão nova (modelo abaixo).
6. **Indicador** — 1 medida de prazo e 1 de qualidade.

## 2. Processos-chave do administrativo

| Processo | Dono | Gatilho | Prazo-alvo |
|---|---|---|---|
| Solicitação de compra → pedido | Compras | Formulário de solicitação | `[definir]` dias |
| Contas a pagar | Financeiro | Nota fiscal recebida | Até o vencimento |
| Ciclo de contrato | Contratos | Demanda aprovada | `[definir]` |
| Prestação de contas | Controladoria | Calendário do convênio | Conforme instrumento |
| Admissão | Pessoas/DP | Aprovação da vaga | `[definir]` |
| Reserva de espaço / evento | Facilities / Eventos | Pedido no formulário | 48h para resposta |
| Reunião de órgão estatutário | Governança | Calendário anual | Ver `rituais.md` |
| Protocolo e arquivamento | Documentação | Documento recebido/emitido | Mesmo dia |

## 3. Modelo de POP (Procedimento Operacional Padrão)

```
POP-[FRENTE]-[NÚMERO] — [Nome do processo]
Versão: vX.Y | Data: AAAA-MM-DD | Dono: [papel] | Aprovado por: [papel]

1. Objetivo:
2. Quando se aplica:
3. Responsáveis (RACI resumido):
4. Entradas necessárias:
5. Passo a passo:
   5.1 ...
6. Saídas / registros gerados:
7. Prazos e indicadores:
8. Exceções e o que fazer:
9. Documentos e modelos relacionados:
10. Histórico de revisões:
```

## 4. Padrão documental

### Estrutura de pastas (Drive compartilhado)
```
00_Governanca/      (Assembleia, Conselho de Governança, Diretoria, Conselho Fiscal)
01_Financeiro/
02_Controladoria_PrestacaoContas/
03_Compras_Fornecedores/
04_Contratos_Convenios/
05_Pessoas_DP/           (acesso restrito — dados pessoais)
06_Facilities_Patrimonio/
07_TI_Ferramentas/
08_Agenda_Eventos/
09_POPs_Modelos/
99_Arquivo_Morto/
```

### Nome de arquivo
`AAAA-MM-DD_TIPO_Assunto-curto_vX.ext`
Exemplos: `2026-12-07_ATA_Conselho-Governanca_v1.docx` · `2026-12-01_CONTRATO_Fornecedor-Limpeza_v2.pdf`

Tipos: ATA, CONV (convocação), OFICIO, CONTRATO, ADITIVO, PROPOSTA, RELATORIO, POP, MEMO, NF.

### Regras
- **Uma versão vigente** por documento; versões antigas vão para subpasta `_versoes`.
- Documento assinado é **PDF** e não se edita.
- **Temporalidade**: definir por tipo quanto tempo guardar `[CONFIRMAR com contabilidade/jurídico]`.
- **LGPD**: dados pessoais só na pasta restrita, com acesso por papel; revisar acessos a cada trimestre.

### Modelos que o squad deve ter
Ofício · Memorando interno · E-mail institucional · Solicitação de compra · Checklist de contrato ·
Briefing de reunião · Relatório mensal (1 página) · Termo de entrega de equipamento · POP.

## 5. Indicadores do administrativo

| Indicador | Fórmula | Meta | Frente |
|---|---|---|---|
| Pagamentos no prazo | pagos no prazo ÷ total | 100% | Financeiro |
| Tempo médio de compra | média (data pedido − data solicitação) | `[definir]` | Compras |
| Contratos vigentes regularizados | vigentes sem pendência ÷ total | 100% | Contratos |
| Prestações de contas no prazo | entregues no prazo ÷ total | 100% | Controladoria |
| Deliberações com dono e prazo em até 5 dias | ÷ total de deliberações | 100% | Governança |
| Deliberações concluídas no prazo | ÷ total vencidas | ≥ 90% | Governança |
| Demandas do squad no prazo (SLA) | no prazo ÷ total | ≥ 90% | Todas |
| Ocupação média do squad | alocado ÷ disponível | 70–85% | Secretária |
| Horas economizadas com IA/automação | soma estimada no mês | crescente | TI e Automação |

### Relatório mensal (1 página)
1. Destaques do mês (3 linhas).
2. Painel de indicadores (🟢🟡🔴).
3. Riscos e o que precisa da Presidência.
4. Prioridades do próximo mês.

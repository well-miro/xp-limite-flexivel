# PRD — Limite Flexível do Cartão XP (Pessoa Física)

> **Conceito fictício de discovery.** Este documento não é um produto, comunicação ou compromisso oficial da XP Investimentos. Números, metas e prazos são hipóteses de trabalho, marcadas como **(hipótese)** ou **(a validar)**.

| Campo | Valor |
|---|---|
| Status | Rascunho v0.1 para revisão |
| Data | 15/12/2026 |
| Área | Pessoa Física, Cartões e Investimentos |
| Protótipo de referência | Board Miro "PRD vivo, XP Investimentos (PF)", container "Protótipo" (6 telas) |
| Design no Figma | [XPI Demo prototype](https://www.figma.com/design/vYuhfVmmDisqpAbMSut80m/XPI-Demo-prototype) |
| Fonte da verdade das decisões | Board Miro (PRD vivo). Este arquivo é a versão versionada em Git |
| Rastreabilidade | Épicos e histórias no Azure DevOps, com IDs `AB#nnnn` (a criar) |

---

## 1. Resumo executivo

O **Limite Flexível** permite que o cliente PF use parte dos seus **investimentos elegíveis na XP como garantia** do limite do Cartão XP, e ajuste esse percentual pelo app, sem fila e sem análise manual. O cliente escolhe o percentual de garantia, vê na hora o novo limite e o valor que ficará bloqueado, confirma com a senha de 6 dígitos (ou biometria) e recebe o novo limite ativo.

A proposta de valor: **mais limite sem vender investimentos**. O cliente mantém o patrimônio rendendo e usa parte dele como lastro.

## 2. Contexto e problema

- O limite de cartão tradicional depende de análise de crédito e de renda, e é pouco conectado ao patrimônio que o cliente já tem na XP.
- Clientes com patrimônio investido, mas limite insuficiente, tendem a resgatar investimentos ou a usar outro cartão (hipótese a validar em pesquisa).
- Hoje não existe, neste protótipo, um fluxo autônomo para o cliente enxergar a relação entre investimentos e limite, nem para ajustá-la.

**Evidências:** Depoimentos de clientes relatando espera longa, impossibilidade de encontrar opção no app e perda de compras; pesquisa de mercado mostra autoajuste como padrão entre grandes emissores; PRD v3 e exercícios internos (Crazy Eight) apontam voto em fluxo 3-toques e necessidade de clareza.

**Oportunidade:** conectar Investimentos e Cartão em uma jornada única, com transparência sobre o que fica bloqueado.

## 3. Objetivos e métricas de sucesso

| Objetivo | Métrica | Baseline | Meta (hipótese) |
|---|---|---|---|
| Autonomia no ajuste | % de ajustes concluídos sem contato com atendimento | a medir | ≥ 90% |
| Conclusão do fluxo | Conversão da tela "Ajustar" até "Sucesso" | a medir | ≥ 70% |
| Clareza | % de clientes que entendem que o valor fica bloqueado (teste de usabilidade) | a medir | ≥ 85% |
| Adoção | % da base elegível que ativa o Limite Flexível em 90 dias | a medir | a definir com o negócio |
| Confiança | Contestações ou reclamações sobre bloqueio de investimentos | a medir | tendência de queda |
| Segurança | Falhas de autenticação por tentativa na confirmação de identidade | a medir | monitorar |

**Métricas de guarda:** tempo de resposta do ajuste, taxa de erro na atualização do limite no sistema de cartões, divergência entre valor bloqueado e limite concedido (meta: zero).

## 4. Personas

- **Investidor com patrimônio e cartão XP (principal).** Quer mais limite sem resgatar investimentos. Exemplo do protótipo (fictício): titular com R$ 15.500,00 em investimentos elegíveis e limite de R$ 12.400,00.
- **Cliente que ainda não conhece a garantia por investimentos.** Precisa de explicação simples antes de qualquer bloqueio.
- **Atendimento e Operações (usuário interno).** Precisa consultar o status do ajuste e do bloqueio em caso de dúvida.

## 5. Escopo

### Dentro do escopo (MVP)
1. Visão de limite do Cartão XP, com total, utilizado, disponível, investimentos elegíveis e percentual aplicado.
2. Ajuste do percentual de garantia (faixa de 10% a 100%) com simulação do novo limite e dos investimentos bloqueados.
3. Tela de confirmação com resumo e aceite explícito do bloqueio.
4. Confirmação de identidade (senha de 6 dígitos e biometria).
5. Tela de sucesso e notificação.
6. Atalho no Home/Dashboard para "Ajustar limite".

> **Protótipo MVP (wireframe de alto nível):** o fluxo completo das 6 telas está disponível como protótipo interativo no board Miro: [Wireframe MVP — Limite Flexível](https://miro.com/app/board/uXjVECiSoUI=/?moveToWidget=3458764693496623844&cot=14).

### Fora do escopo (MVP)
- Limite temporário por prazo (7, 15 ou 30 dias), explorado na página de conceito deste repositório. Fica como possível evolução (ver seção 13).
- Análise de crédito tradicional e aumento de limite sem garantia.
- Garantia com ativos de outras instituições.
- Canal web (o protótipo é mobile).

## 6. Jornada do cliente e fluxo do protótipo

> **Jornada do cliente (mapa completo):** a jornada detalhada com fases, touchpoints, dores e oportunidades está disponível no board Miro: [Customer Journey — Limite Flexível](https://miro.com/app/board/uXjVECiSoUI=/?moveToWidget=3458764693452363964&cot=14).

```
Home / Dashboard
   └─ "Ajustar limite"
        ▼
Cartão XP / Visão de Limite ──► "Ajustar meu limite"
        ▼
Ajustar Limite Flexível (seleciona o percentual)
        ▼
Confirmar Ajuste (resumo + aceite do bloqueio)
        ▼
Confirmar Identidade (senha de 6 dígitos ou biometria)
        ▼
Limite Ajustado com Sucesso ──► "Ir para o cartão" / "Voltar para o início"
```

| # | Tela do protótipo | Conteúdo principal | Ação principal |
|---|---|---|---|
| 1 | Home / Dashboard | Patrimônio total (ocultável), card do Cartão XP com limite flexível e % base, lista de investimentos | Ajustar limite |
| 2 | Cartão XP / Visão de Limite | Cartão mascarado (final 4521), limite total, utilizado, disponível, investimentos elegíveis, percentual aplicado | Ajustar meu limite; Ver extrato |
| 3 | Ajustar Limite Flexível | Investimentos elegíveis, limite atual, seletor de percentual (10% a 100%), novo limite, investimentos bloqueados, aviso de não resgate | Confirmar ajuste; Voltar |
| 4 | Confirmar Ajuste | Limite atual e novo, percentual, valor bloqueado, valor disponível para resgate, checkbox de ciência | Confirmar; Cancelar |
| 5 | Confirmar Identidade | Teclado numérico, "Esqueci minha senha", "Usar biometria" | Validar identidade |
| 6 | Limite Ajustado com Sucesso | Limite anterior e novo, investimentos bloqueados, vigência, aviso de notificação | Ir para o cartão; Voltar para o início |

## 7. Requisitos funcionais

Prioridade: **P0** = MVP obrigatório, **P1** = desejável no MVP, **P2** = pós-MVP.

| ID | Requisito | Prioridade |
|---|---|---|
| RF-01 | Exibir na Home o limite flexível atual e o percentual de investimentos elegíveis que o sustenta | P0 |
| RF-02 | Exibir na Visão de Limite: limite total, utilizado, disponível, investimentos elegíveis e percentual aplicado | P0 |
| RF-03 | Permitir selecionar o percentual de garantia entre 10% e 100% | P0 |
| RF-04 | Recalcular em tempo real o novo limite e o valor de investimentos bloqueados a cada mudança do percentual | P0 |
| RF-05 | Mostrar aviso de que investimentos bloqueados não podem ser resgatados enquanto forem garantia | P0 |
| RF-06 | Tela de confirmação com resumo (limite atual, novo limite, percentual, bloqueado, disponível para resgate) | P0 |
| RF-07 | Exigir aceite explícito (checkbox) antes de habilitar "Confirmar" | P0 |
| RF-08 | Exigir confirmação de identidade com senha de 6 dígitos ou biometria antes de efetivar o ajuste | P0 |
| RF-09 | Efetivar o bloqueio dos investimentos e a atualização do limite de forma atômica (ou tudo, ou nada) | P0 |
| RF-10 | Exibir tela de sucesso com limite anterior, novo limite, valor bloqueado e vigência | P0 |
| RF-11 | Enviar notificação (push e/ou in-app) quando o novo limite estiver ativo | P1 |
| RF-12 | Impedir reduzir o limite abaixo do valor já utilizado no cartão, orientando o cliente | P0 |
| RF-13 | Permitir reduzir o percentual (liberar garantia) respeitando RF-12 | P0 |
| RF-14 | Registrar trilha de auditoria de cada ajuste (quem, quando, valores antes e depois, canal) | P0 |
| RF-15 | Disponibilizar consulta do ajuste e do bloqueio ao Atendimento | P1 |
| RF-16 | Exibir quais ativos compõem a garantia e a ordem de bloqueio | P1 |
| RF-17 | Limite temporário por prazo com retorno automático | P2 |

## 8. Regras de negócio (a validar com Risco, Jurídico e Cartões)

| ID | Regra | Status |
|---|---|---|
| RN-01 | Limite = investimentos elegíveis × percentual de garantia aplicado | Premissa do protótipo |
| RN-02 | Apenas classes de ativos elegíveis entram na base. Lista de classes e haircuts por ativo | **A definir** |
| RN-03 | O valor bloqueado é igual ao limite concedido (no protótipo, 100% → R$ 15.500,00 bloqueados para R$ 15.500,00 de limite) | **A validar**: política de LTV/haircut |
| RN-04 | Investimentos bloqueados não podem ser resgatados, transferidos ou usados como garantia em outra operação | Premissa |
| RN-05 | Marcação a mercado: se o valor da garantia cair, definir regra de recomposição, redução automática de limite ou aviso | **A definir (crítica)** |
| RN-06 | O limite não pode ficar abaixo do utilizado. Se o cliente reduzir a garantia com fatura em aberto, aplicar RF-12 | Premissa |
| RN-07 | Vigência: o limite vale "a partir de agora"; a sincronização com o sistema de cartões deve ocorrer em tempo definido | **A definir** (SLA) |
| RN-08 | Inadimplência: execução da garantia, ordem de bloqueio e comunicação ao cliente | **A definir com Jurídico** |
| RN-09 | Elegibilidade do cliente (perfil, suitability, restrições cadastrais) | **A definir** |

## 9. Requisitos não funcionais

- **Segurança:** autenticação forte na confirmação (senha de 6 dígitos ou biometria), limite de tentativas, bloqueio temporário e trilha de auditoria. Dados sensíveis mascarados (cartão final 4521, patrimônio ocultável).
- **Desempenho:** simulação do slider em menos de 300 ms percebidos. Efetivação do ajuste em até alguns segundos, com estado de carregamento e tratamento de falha (metas a validar).
- **Consistência:** bloqueio de investimentos e atualização do limite como uma transação, com compensação em caso de falha parcial e idempotência na confirmação.
- **Disponibilidade e resiliência:** degradação elegante se Investimentos ou Cartões estiverem indisponíveis (exibir mensagem clara, sem efetivar).
- **Acessibilidade e UX:** contraste, tamanho de toque e leitores de tela. Valores monetários em pt-BR (R$ 1.234,56).
- **Observabilidade:** eventos de funil por tela, erros por etapa e alertas sobre divergência de bloqueio e limite.
- **LGPD:** minimização de dados e finalidade explícita no registro de auditoria.
- **Conformidade:** requisitos regulatórios aplicáveis a crédito com garantia e a cartões, a levantar com Jurídico e Compliance.

## 10. Integrações e arquitetura (a validar)

| Sistema | Papel | Status |
|---|---|---|
| Plataforma de Investimentos / Custódia | Posição elegível, bloqueio e desbloqueio de ativos | A validar |
| Sistema de Cartões (emissor / processadora) | Consulta e atualização de limite, limite utilizado | A validar |
| Autenticação (senha de 6 dígitos, biometria) | Confirmação de identidade | A validar |
| Notificações (push e in-app) | Aviso de limite ativo | A validar |
| Azure DevOps | Épicos, histórias e rastreabilidade dos requisitos | Em uso na XP |
| Miro (board PRD vivo) | Decisões, mudanças de regra e alinhamento upstream | Em uso neste discovery |

Fluxo lógico de efetivação: app → serviço de Limite Flexível → (1) valida elegibilidade e utilizado → (2) bloqueia investimentos → (3) atualiza limite no emissor → (4) grava auditoria → (5) notifica. Falha em (3) exige compensação do passo (2).

## 11. Histórias de usuário (rascunho para o Azure DevOps)

IDs reais serão gerados no Azure DevOps. Os rótulos abaixo são provisórios.

| Provisório | História | Critérios de aceite (resumo) |
|---|---|---|
| LF-01 | Como cliente, quero ver meu limite e o que o sustenta, para entender de onde ele vem | Mostra total, utilizado, disponível, elegíveis e % aplicado (RF-02) |
| LF-02 | Como cliente, quero simular o percentual de garantia, para decidir o quanto bloquear | Slider de 10% a 100%, recálculo imediato, aviso de não resgate (RF-03 a RF-05) |
| LF-03 | Como cliente, quero revisar e aceitar o bloqueio antes de confirmar, para não ter surpresa | Resumo completo, checkbox obrigatório, botão desabilitado sem aceite (RF-06, RF-07) |
| LF-04 | Como cliente, quero confirmar com senha ou biometria, para proteger minha conta | Senha de 6 dígitos ou biometria, limite de tentativas, "Esqueci minha senha" (RF-08) |
| LF-05 | Como cliente, quero ver confirmação clara e ser notificado, para ter certeza de que funcionou | Tela de sucesso com valores e vigência, notificação (RF-10, RF-11) |
| LF-06 | Como cliente, quero reduzir a garantia, para liberar investimentos | Respeita limite utilizado (RF-12, RF-13) |
| LF-07 | Como atendente, quero consultar ajustes e bloqueios do cliente, para resolver dúvidas | Consulta com histórico (RF-14, RF-15) |

## 12. Pontos de atenção no protótipo atual

Achados da leitura das 6 telas, para tratar antes do refinamento:

1. **Seletor de percentual e valores inconsistentes.** Na tela "Ajustar", o seletor exibe 80% com novo limite de R$ 12.400,00 (o mesmo valor atual), enquanto o texto do protótipo sugere aumentar o limite. Em "Confirmar Ajuste" o percentual é 100% e o novo limite R$ 15.500,00. É preciso definir o comportamento do slider e garantir que a simulação e o resumo mostrem os mesmos números.
2. **Bloqueio de 100% do elegível.** O fluxo leva a bloquear todos os investimentos elegíveis (R$ 0,00 disponível para resgate). Avaliar proteção de produto: confirmação reforçada, alerta específico ou teto padrão abaixo de 100%.
3. **Linguagem "Ajuste definitivo".** O título da confirmação sugere irreversibilidade, mas RF-13 prevê reduzir a garantia. Alinhar o texto à regra real.
4. **Vigência.** A tela de sucesso diz "Válido a partir de Agora" e, ao mesmo tempo, que o cliente será notificado quando o limite for atualizado. Definir se a ativação é imediata ou assíncrona e refletir isso no texto.
5. **Estados faltantes.** O protótipo cobre apenas o caminho feliz. Faltam: erro de senha, bloqueio por tentativas, falha na efetivação, ajuste abaixo do utilizado, cliente sem investimentos elegíveis, mercado em queda e carregamento.
6. **Cabeçalho "Bem-vindo de volta".** Aparece também na tela de confirmação, onde o foco deveria ser o resumo do ajuste.
7. **Consistência com a página de conceito do repositório.** O `index.html` descreve um **limite temporário por prazo**, enquanto o protótipo Miro descreve **limite garantido por investimentos**. São produtos diferentes. Este PRD cobre o protótipo e trata o temporário como evolução (RF-17).

## 13. Roadmap proposto (hipótese)

| Release | Conteúdo | Critério de entrada |
|---|---|---|
| R1 (piloto) | RF P0 para um grupo restrito de clientes | Regras RN-02, RN-03, RN-05 e RN-08 decididas |
| R2 | Notificações, consulta pelo Atendimento, detalhe dos ativos bloqueados | Piloto sem incidentes de consistência |
| R3 | Limite temporário por prazo e novas classes de ativos | Evidência de demanda no piloto |

## 14. Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Queda de mercado reduz o valor da garantia | Alto | Definir RN-05 e simular cenários antes do piloto |
| Cliente não entende que o investimento fica bloqueado | Alto | Aviso proeminente, aceite explícito, teste de usabilidade |
| Falha parcial entre bloqueio e limite | Alto | Transação com compensação, idempotência, reconciliação diária |
| Requisitos regulatórios não mapeados | Alto | Envolver Jurídico e Compliance desde o refinamento |
| Fraude na confirmação | Médio | Autenticação forte, limite de tentativas, monitoramento |
| Dependência de integrações não validadas | Médio | Spike técnico no início do piloto |

## 15. Decisões em aberto

1. Política de garantia: percentual máximo, haircut por ativo e ordem de bloqueio (Risco, Produto).
2. Regra de marcação a mercado e recomposição (Risco, Jurídico).
3. Efetivação síncrona ou assíncrona e SLA (Engenharia, Cartões).
4. Elegibilidade de clientes e classes de ativos (Produto, Compliance).
5. Teto padrão abaixo de 100% e tratamento do caso de bloqueio total (Produto, Design).
6. Escopo do limite temporário (RF-17) no roadmap (Produto).

## 16. Como manter este PRD vivo

- **Decisões e mudanças de regra** acontecem no board Miro. Cada mudança é registrada com data e responsável.
- **Este arquivo** é atualizado a cada decisão relevante, via pull request, com link para o card ou comentário do Miro que originou a mudança.
- **Histórias** são geradas e acompanhadas no Azure DevOps com o ID `AB#` referenciado aqui.
- Revisão do PRD a cada sprint durante o piloto.

## 17. Histórico de versões

| Versão | Data | Autor | Mudança |
|---|---|---|---|
| 0.1 | 15/12/2026 | Wellington Freitas (rascunho com apoio de IA) | Primeira versão, derivada do protótipo Miro de 6 telas |
| 0.2 | 15/12/2026 | Wellington Freitas | Adiciona link do protótipo MVP (wireframe) na seção 5. Escopo |
| 0.3 | 16/12/2026 | Wellington Freitas | Adiciona parágrafo de Evidências na seção 2. Contexto e problema |
| 0.4 | 16/12/2026 | Wellington Freitas | Adiciona link da jornada do cliente (Miro) na seção 6 |

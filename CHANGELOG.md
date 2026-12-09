# Changelog

## 4.2.0 | 2026-12-08 | pacote 2026.12.08

- Detalhada a conferência entre afirmação e fonte: existência, identificação,
  trecho pertinente, escopo, atribuição e limites do que foi efetivamente verificado.
- Diferenciadas revisão de estilo, fidelidade à entrada e checagem factual; pesquisa
  externa acompanha a tarefa e não se torna obrigatória em toda revisão.
- Acrescentada revisão de resíduos de edição, com preservação de referências,
  créditos, templates solicitados, código e citações literais.
- Explicitado que uma consulta sem resultado ou uma fonte inacessível não permitem
  inventar fatos, motivos de ausência nem concluir que uma referência é falsa.
- Refinados os critérios de verbos diretos e adequação ao gênero, preservando
  regionalismos, linguagem técnica, voz e opinião autoral.
- Incluídos cenários de aceitação e referências editoriais da Wikipédia e do GOV.UK,
  com seus limites de aplicação. O ensaio não é tratado como detector de autoria.
- Regenerado o prompt portátil com os critérios novos; mantidos os módulos da 4.1,
  os gatilhos, as ferramentas opcionais e a política de atualização com consentimento.

## 4.1.0 | 2026-12-01 | pacote 2026.12.01

- Incluídos 22 princípios de storytelling de uso opcional na skill e no prompt portátil.
- Acrescentadas orientações para manter a voz de cada pessoa, adaptar o uso ao canal e preservar a fidelidade de relatos reais.
- README atualizado com exemplo de uso e diferenças em relação à 4.0.

## 4.0.0 | 2026-11-12 | pacote 2026.11.12

### Ampliação de escopo

- Adicionado roteamento para peças visuais, apresentações, carrosséis, interfaces,
  conversas, gráficos, dashboards, roteiros, áudio, vídeo, legendas e transcrições.
- Mantidos perfis textuais, modos e formatos anteriores; adicionados material,
  ação e plano-de-edicao.
- Incorporadas orientações com fontes primárias sobre hierarquia, densidade,
  acessibilidade, interação, dados, mídia e proveniência.
- Estabelecida a distinção entre observado, medido, informado, não verificado
  e proposta, com limites específicos para screenshots e mídia ausente.

### Correções de comportamento

- Exemplos agora preservam fatos, opinião, causalidade e experiência fornecidos.
- Padrões estéticos e de linguagem tratados como heurísticas editoriais, sem
  afirmações de detecção de autoria por IA.
- Repetição funcional preservada em rótulos, erros, unidades, marca e navegação.
- Oferta explícita de atualização quando a origem está mais nova; autorização
  já presente é suficiente, sem confirmação repetida.
- Proteção contra downgrade de uma cópia local mais nova que a origem.

### Unicode e ferramentas

- Removida a regra ampla de apagar classes Unicode automaticamente.
- Adicionado auditor somente leitura com contagem exata dos code points cobertos.
- Preservados usos legítimos em idiomas, emojis, tags, variantes, código e citações.
- Resolvido o conflito de diagnóstico com somente-versao.
- Adicionado gerador determinístico de HUMANIZADOR.md com os módulos incorporados.
- Ampliada validação de versões, arquivos e bundle; incluídos testes dos helpers.

### Compatibilidade

Mudança major: gatilhos mais amplos, estrutura modular e novo tratamento de Unicode.
O núcleo permanece portátil e sem runtime obrigatório. Python 3.10+ é necessário
somente para os helpers opcionais. Execução de mídia depende do ambiente e não é
prometida pelo prompt. Não há dependência externa obrigatória.

## Histórico anterior

All notable changes to this skill are documented here. This file is the preferred human-readable source for update checks.

| Date | Time | Version | Changes |
|---|---|---|---|
| 2026-08-21 | 12:00 GMT-3 | 2026.08.21 | Content 3.2.0. Added a dedicated section on the colon used as an explanatory crutch (":" introducing an explanation, conclusion or consequence, giving prose a formal-definition feel), with a diagnostic test and a note on when the colon remains correct. Added a deterministic invisible-character sanitization rule (zero-width characters, soft hyphen, bidi marks, Unicode tag block, variation selectors, homoglyphs), applied in every profile and mode, reporting the counts to the user instead of removing them without notice. Added a README section distinguishing invisible characters (removed, verifiable) from statistical watermarks such as SynthID-Text (not promised, not verifiable, degraded only as a side effect of substantive rewriting). Added the corresponding pattern-library rows. Corrected `last_standardized_at`, which had been misdated 2026-08-05. |
| 2026-08-05 | 12:00 GMT-3 | 2026.08.05 | Content 3.1.0: added a dedicated section on negative parallelism ("não é X, é Y") as the top structural AI tell, with frequency-based detection and rewrite guidance; added pattern-library entries for bait transitions and mechanical rule-of-three; HUMANIZADOR.md is now generated from SKILL.md (frontmatter and version-check stripped) to end manual duplication. |
| 2026-06-11 | 12:00 GMT-3 | 2026.06.11 | Removed dead Manus-era files (SKILL.yaml, manifest.txt), consolidated metadata, removed platform-specific mention, declared zero surface capabilities. |
| 2026-06-10 | 19:15 GMT-3 | 2026.06.10 | Synced shared version check protocol to v2: version source priority, HTTP and API check methods that work without Git, session cooldown rule, generalized regression-free update rule. |
| 2026-06-02 | 09:02 GMT-3 | 2026.06.02 | Standardized the repository as an update-aware skill: added origin version check protocol, metadata, governance, contribution guidelines and local validation requirements. |

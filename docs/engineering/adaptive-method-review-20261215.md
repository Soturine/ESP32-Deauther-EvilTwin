# Adaptive engineering and evaluation review — ESP32-Deauther-EvilTwin

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: README and open PR metadata, not full source/runtime audit.

## Observed baseline
README indica projeto de segurança Wi-Fi com capacidades de desautenticação e captura de credenciais. Escopo desta proposta limitado a governança defensiva e preservação histórica.

## Method selection and rationale
Revisar autorização, atribuição e riscos de distribuição. Priorizar documentação defensiva e descontinuação de capacidades que coletam credenciais ou perturbam redes; não avaliar eficácia ofensiva nem adaptar funcionalidades de ataque.

## Candidate qualification scenarios
Somente revisão estática de documentação e fixtures benignas não transmissoras para verificar limites de escopo e ausência de dados pessoais nos artefatos. Nenhuma coleta de credenciais, rádio, execução ou teste de ataque.

## Boundaries and next evidence
Não modificar código ofensivo, instalar firmware, testar contra terceiros ou otimizar desautenticação/captura. Se não houver finalidade defensiva segura e autorizada, preservar historicamente sem promover uso.

## Adaptive lifecycle decision
For permitted material changes inspect actual requirements, code, decisions and risk. Compare current approach, alternatives, hybrid and simplification/no change. Research current primary sources when material and authorized; record date/version, evidence, fit, cost and limits. No fixed registry, mandatory TDD or indiscriminate removal of deterministic checks. Preserve approved criteria and distinguish actual evidence from mock; qualify the evaluator. Reassess when evidence changes. Use smallest sufficient process; no new dependencies or universal gate. All scenarios NOT_RUN and subject to the boundaries above.

## Research leads (recheck at adoption)
- https://csrc.nist.gov/Projects/ssdf
- https://www.nist.gov/cyberframework

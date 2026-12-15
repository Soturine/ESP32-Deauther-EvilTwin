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

## Defensive documentary closure (NOT_RUN)

Audit only repository purpose, upstream attribution, license, permitted-use notices and exposure of sensitive data or dangerous operational examples. Preserve historical context or narrow public documentation when necessary; do not add instructions, improve disruption, credential collection, impersonation, range, reliability or evasion. For any future legitimate defensive review, use non-transmitting synthetic fixtures solely to inspect documentation/data handling; real radio use is outside this PR. Record source revision, provenance uncertainty and decision to preserve/remove/defer. No hardware flash, target network, credential or offensive experiment. [NIST SSDF](https://csrc.nist.gov/Projects/ssdf).

### Revisão documental restrita — licença e uso responsável (2026-12-15)

Baseline `e0d2d30cecf688400a88453b0ac3a4b80b630d32`, 17 blobs. [LICENSE](https://github.com/Soturine/ESP32-Deauther-EvilTwin/blob/e0d2d30cecf688400a88453b0ac3a4b80b630d32/LICENSE) contém GNU GPL v3; inventário aponta documentos e firmware. Esta auditoria limita-se a licença, preservação histórica, segurança e autorização; não inspeciona ou qualifica implementação de capacidades ofensivas.

Recomendações: confirmar origem/licenças de componentes antes de redistribuir; revisar documentação para distinguir demonstração histórica, projeto planejado e validação; priorizar educação defensiva e prevenção, sem executar rádio, capturar dados, perturbar redes, reproduzir ataques ou melhorar ferramentas para tais fins. Fixtures inertes somente para verificar classificação de evidência, ausência de credenciais reais e consistência editorial. Não atribuir segurança ou conformidade legal por licença ou disclaimer. Avaliações futuras devem permanecer dentro de escopo defensivo, autorizado e isolado; sem roteiro de ataque. Nenhuma modificação de firmware, teste ou release. NOT_RUN.

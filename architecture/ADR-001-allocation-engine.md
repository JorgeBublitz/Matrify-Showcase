# ADR-001: Motor Determinístico de Alocação de Recursos & Prevenção de Conflitos

- **Status:** Aceito (implementado no Matrify)
- **Contexto:** Alocação simultânea de recursos/horários sujeita a condições de corrida, sobreposição de capacidade e necessidade de reprodutibilidade determinística.
- **Decisão:**
  1. Isolar o motor de alocação em camada de domínio pura e determinística, sem efeitos colaterais de I/O, permitindo testes de propriedade e conservação de invariantes.
  2. Garantir consistência transacional na persistência relacional com travas otimistas/constraints de unicidade e validação de contratos na borda da API.
  3. Validar fluxos críticos de ponta a ponta com testes E2E automatizados (Playwright) além da suíte unitária e de integração.
- **Consequências:** Alta confiabilidade de regressão (935 testes automatizados + 8 fluxos E2E = 943 verificações no repositório privado) e separação clara entre regras de negócio e infraestrutura.

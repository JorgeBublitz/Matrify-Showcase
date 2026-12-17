# ADR-002: Pipeline CI/CD DevSecOps (11 Gates Automatizados)

- **Status:** Aceito (implementado no Matrify)
- **Contexto:** Garantir qualidade contínua, segurança de dependências e ausência de regressões visuais/funcionais em arquitetura full-stack.
- **Decisão:** Estruturar pipeline de integração contínua com verificações independentes de:
  - Tipagem estática (`tsc --noEmit`) e lint
  - Testes unitários e de integração (backend + motor de alocação)
  - Testes E2E em navegador real
  - Auditoria de dependências e análise estática de segurança (SAST / secret scanning)
  - Build de produção verificável
- **Transparência:** Como o repositório principal do TCC permanece privado, demonstração ao vivo do código-fonte e do histórico de execuções do CI está disponível em entrevistas técnicas.

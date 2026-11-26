# PENDÊNCIAS — Estudo-SOLID-Principio-Responsabilidade-Unica-Java

Este documento rastreia o status de validação, o backlog técnico e os requisitos de compilação do projeto comparativo sobre o Princípio da Responsabilidade Única (SRP).

---

## 1. ✅ Escopo Validado e Concluído
- **Comparativo Arquitetural Completo:**
  - Módulo `before`: Demonstração da violação do SRP com uma classe `Pedido` acumulando múltiplas responsabilidades (cálculo comercial, persistência em banco, envio de e-mails e geração de relatórios HTML).
  - Módulo `after`: Refatoração limpa isolando responsabilidades em `domain/`, `infra/` (repositório), `notification/` (e-mail), `report/` (HTML) e `application/` (orquestrador de caso de uso).
- **Testes de Aceitação & Equivalência:**
  - Suíte `acceptance-test` com **10 testes parametrizados** que exercitam as implementações *before* e *after* contra as mesmas entradas, garantindo equivalência de saída e de regras de negócio.
- **Suíte Total de Testes:** **17/17 testes aprovados** (JUnit 5 + AssertJ + Mockito) em todos os 4 módulos Maven.
- **Compatibilidade Multi-JDK:** Corrigido o `pom.xml` para utilizar a flag `<release>17</release>`, garantindo compilação estrita em JDK 17 e JDK 21 com `-Werror`.
- **Esteira de CI/CD Completa:** Workflow do GitHub Actions configurado (`.github/workflows/ci.yml`) validando o build e todos os testes a cada push.

---

## 2. 📋 Backlog de Engenharia (Próximas Melhorias Opcionais)
- [ ] Integrar plugin SpotBugs e Checkstyle na esteira de CI do GitHub Actions para auditoria estática de código.

---

## 3. ⚙️ Infraestrutura e Dependências Externas (Requer Ação do Desenvolvedor)
- **Compilador e Ferramental:** JDK 17 ou superior e Apache Maven 3.9+ configurados no ambiente.

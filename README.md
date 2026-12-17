# 🛡️ aPRova — Camada de Confiabilidade para Agentes de IA

Projeto desenvolvido durante o **Projeto Integrador IV**, do curso de Sistemas de Informação (UNIPAM), com foco em segurança, validação e confiabilidade de alterações de código realizadas por agentes de Inteligência Artificial.

## Sobre o Projeto 📌

O **aPRova** é uma aplicação desenvolvida em Go e integrada ao GitHub, com o objetivo de atuar como uma camada de confiabilidade entre agentes de Inteligência Artificial que escrevem código e os repositórios de software.

O sistema recebe alterações submetidas por meio de Pull Requests, executa testes em ambientes isolados, analisa os resultados e classifica os riscos envolvidos nas modificações.

A proposta é proporcionar mais segurança ao desenvolvimento de software com IA, permitindo que alterações de maior risco sejam submetidas à aprovação humana antes de serem integradas ao projeto.

## Funcionalidades do Sistema ⚙️

- Integração com GitHub por meio de GitHub App e webhooks.
- Execução de código e testes em ambientes isolados (Sandbox).
- Suporte à execução de projetos em diferentes linguagens de programação.
- Identificação de falhas de compilação e execução de testes.
- Classificação de riscos das alterações submetidas.
- Registro de resultados e evidências das análises.
- Geração de recibos digitais assinados para verificação das decisões.
- Fluxo de aprovação humana para alterações de maior risco.
- Integração com automações e notificações via n8n e Slack.
- Execução e validação automatizada por meio de pipelines de CI/CD.

## Equipe e Contribuições 👥

- **Sara Rodrigues** – Desenvolvimento Backend: implementação dos módulos de Sandbox para execução de projetos Python e Java; participação no levantamento de requisitos junto à CLI Consultoria.
- **Pedro Mello** – Desenvolvimento Backend e Testes: estruturação da arquitetura backend, motor de execução e funcionalidades relacionadas à análise e validação das alterações.
- **Júlia Eduarda** – Análise de Requisitos e Automação: levantamento de requisitos e desenvolvimento de integrações e fluxos automatizados utilizando n8n.
- **Geizilane Melo** – DevOps: configuração e gerenciamento da infraestrutura e dos ambientes de execução.
- **Luís Miguel Rodrigues** – DevOps: configuração de infraestrutura, ambientes e suporte aos processos de implantação.
- **Laís Santana** – DBA: modelagem, estruturação e gerenciamento do banco de dados.

## Tecnologias e Ferramentas 💻

- **Linguagem principal:** Go
- **Banco de Dados:** PostgreSQL e Redis
- **Containerização:** Docker
- **Infraestrutura:** Microsoft Azure e Azure Container Apps
- **Integrações:** GitHub API, GitHub App, n8n e Slack
- **Automação:** GitHub Actions (CI/CD)
- **Segurança:** Assinaturas digitais Ed25519 e autenticação HMAC-SHA256
- **Ferramentas de desenvolvimento:** VS Code e Claude Code

## Aprendizados e Experiência 🎯

O desenvolvimento do aPRova proporcionou experiência prática com desenvolvimento backend em Go, execução isolada de código, integração com APIs, arquitetura de sistemas, testes automatizados, infraestrutura e segurança de aplicações.

O projeto também possibilitou explorar aplicações de Inteligência Artificial no desenvolvimento de software, especialmente os desafios relacionados à validação, confiabilidade e segurança de códigos produzidos por agentes automatizados.

## 📌 Observação

Este repositório faz parte do meu portfólio acadêmico e profissional e apresenta o projeto desenvolvido em equipe durante o Projeto Integrador IV.

O projeto foi apresentado ao final do período acadêmico, com divisão de responsabilidades entre os integrantes.

---

🔗 **Repositório:** https://github.com/Azulpasta/aPRova

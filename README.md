# Laboratório de diagnóstico de infraestrutura

Estudos de caso de **incidentes simulados** em nuvem e contêineres. Cada um segue a mesma estrutura de post-mortem: cenário e evidência, causa raiz, solução e o que aprendi.

São exercícios de treino. Eles sustentam o meu trabalho como desenvolvedor: quem entende rede, contêiner e infraestrutura escreve software que roda de verdade, e consegue orientar uma IA a diagnosticar e corrigir sem chutar.

| Laboratório | Tema |
|---|---|
| [01 · AWS e Terraform: NAT Gateway](labs/01-aws-terraform-nat-gateway.md) | Instâncias em sub-rede privada sem acesso à internet: tabela de rotas, NAT Gateway e a ordem de dependência dos recursos no Terraform. |
| [02 · Docker: multiarquitetura e rede](labs/02-docker-multiarquitetura-e-rede.md) | `exec format error` entre AMD64 e ARM64, e `localhost` dentro de contêiner versus o DNS interno do Compose. |

## Como eu estudo cada caso

1. Reproduzo ou descrevo a **evidência** (log, saída de comando).
2. Separo **sintoma** de **causa raiz**, um problema por vez.
3. Proponho uma **contenção** rápida e uma **solução definitiva**.
4. Registro o que aprendi para não repetir o erro.

---

## English

Post-mortem style write-ups of **simulated incidents** in cloud and containers: scenario and evidence, root cause, fix, and lessons learned. They are practice exercises that support my work as a developer working with AI: understanding networking, containers and infrastructure helps me build software that actually runs and guide an AI to diagnose problems instead of guessing.

## Direitos

© 2026 Mateus Rios. Conteúdo educacional; todos os direitos reservados.

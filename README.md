<p align="center">
  <img src="assets/banner-v2.svg" alt="Carlos Eduardo Borges Cabral — Cloud Service Analyst na TOTVS, Linux pleno, estudando DevOps. Pipeline: Build, Ship, Run, Protect." width="100%">
</p>

<p align="center">
  <img src="assets/status-bar.svg" alt="Status: ambientes Protheus e Fluig estáveis e seguros; Linux pleno, troubleshooting e performance; Build, Ship, Run, Protect." width="900">
</p>

<p align="center">
  <strong>Analista de serviço cloud na TOTVS há 2 anos e 5 meses, Linux em nível pleno.</strong><br>
  Sustento ambientes Protheus e Fluig e estudo DevOps/AWS/Kubernetes construindo projetos públicos —<br>
  meta: atuar focado em DevOps até o fim de 2027. Sugestões e troca de conhecimento são bem-vindas.<br>
  <em>Cloud Service Analyst at TOTVS (Brazil, UTC-3), Linux-focused, studying DevOps/AWS/Kubernetes through public projects. Open to remote roles across Latin America.</em>
</p>

<p align="center">
  <a href="mailto:kaduccabrall@gmail.com"><img src="assets/btn-email.svg" alt="Enviar email para kaduccabrall@gmail.com" width="272"></a>
  <a href="https://www.linkedin.com/in/carlos-cabral1021/"><img src="assets/btn-linkedin.svg" alt="Perfil de Carlos Cabral no LinkedIn: carlos-cabral1021" width="272"></a>
  <a href="https://carlloscabrall.github.io/"><img src="assets/btn-portfolio.svg" alt="Portfólio de Carlos Cabral: carlloscabrall.github.io" width="272"></a>
  <br>
  <sub>Brasil (UTC-3) · aberto a trabalho remoto na América Latina</sub>
</p>

## Sobre

Trabalho com operação cloud na **TOTVS** — ambientes **Protheus** e **Fluig**, Linux em nível pleno, estabilidade, performance e incidentes complexos. Estou estudando **DevOps, AWS e Kubernetes** na prática, construindo projetos públicos e documentando o que aprendo, com a meta de atuar focado em DevOps até o **fim de 2027**.

Também construo o **Nexo**, meu sistema de controle financeiro. Se você trabalha com DevOps/SRE e tiver sugestões de estudo ou de melhoria nos projetos, vou gostar de ouvir — estou aprendendo e construindo em público.

<p align="center">
  <img src="assets/divider-v2.svg" alt="Divisor decorativo em forma de pipeline com nós conectados e pulso de dados" width="100%">
</p>

## Projetos em destaque

| | |
| :--- | :--- |
| [![AssetWatch — monitora vencimento de certificados TLS, domínios, URLs e licenças; demo pública com dados fictícios](assets/card-assetwatch.svg)](https://carlloscabrall.github.io/assetwatch/)<br>**AssetWatch** — demo pública com dados fictícios. Monitora vencimento de certificados TLS, domínios, URLs e licenças antes de virar incidente. React/TypeScript + FastAPI + PostgreSQL, Docker, Prometheus/Grafana e runbooks. Camadas de plataforma (Terraform, Helm, Argo CD, SLOs) validadas em código — sem alegar produção real.<br>**[Demo](https://carlloscabrall.github.io/assetwatch/)** · **[Código](https://github.com/CarllosCabrall/AssetWatch)** | [![Sentinela Ops — monitoramento de disponibilidade de muitas URLs com visão de incidentes; demo pública com dados fictícios](assets/card-sentinela.svg)](https://carlloscabrall.github.io/sentinela-ops/)<br>**Sentinela Ops** — demo pública com dados fictícios. Monitoramento de disponibilidade de muitas URLs com visão de incidentes; nenhum dado real de cliente.<br>**[Demo](https://carlloscabrall.github.io/sentinela-ops/)** |
| [![PFX Pronto — extrai fullchain e chave privada de um .pfx direto no navegador; 100% local e offline](assets/card-pfx.svg)](https://carlloscabrall.github.io/pfx-pronto/)<br>**PFX Pronto** — 100% local e offline. Extrai fullchain + chave privada de um `.pfx` direto no navegador para atualizar o servidor. 100% local: senha e chave nunca saem da máquina nem são armazenadas.<br>**[Demo](https://carlloscabrall.github.io/pfx-pronto/)** | [![Central Ops — painel único que reúne AssetWatch, Sentinela Ops e PFX Pronto numa console só](assets/card-central.svg)](https://carlloscabrall.github.io/plataforma-ops/)<br>**Central Ops** — painel único que reúne AssetWatch, Sentinela Ops e PFX Pronto numa console só.<br>**[Abrir a Central Ops](https://carlloscabrall.github.io/plataforma-ops/)** |

## Automações de trabalho

[![Automação PIMS Connector — importação de certificado no truststore com dry-run, backup, confirmação, validação e rollback; validada em ticket real](assets/auto-pims.svg)](https://github.com/CarllosCabrall/CarllosCabrall.github.io/tree/main/downloads/automacao-certificado-pims)

**Automação PIMS Connector** — importação de certificado no truststore com dry-run, backup, confirmação explícita, validação e rollback — **validada em ticket real** e compartilhada com o time. **[Código e download](https://github.com/CarllosCabrall/CarllosCabrall.github.io/tree/main/downloads/automacao-certificado-pims)**

[![Automação Multicultivo — automação em homologação, ainda não validada em produção](assets/auto-multicultivo.svg)](https://github.com/CarllosCabrall/CarllosCabrall.github.io/tree/main/downloads/automacao-multicultivo)

**Automação Multicultivo** — **em homologação**, ainda não validada em produção nem executada em servidor real (testada só com mocks). **[Código e download](https://github.com/CarllosCabrall/CarllosCabrall.github.io/tree/main/downloads/automacao-multicultivo)**

## Trilha Build → Ship → Run → Protect

<p align="center">
  <img src="assets/pipeline.svg" alt="Pipeline em quatro estações: Build (CI/CD e testes), Ship (Helm e deploy), Run (observabilidade) e Protect (backup e restore), ligadas por um pacote de dados" width="100%">
</p>

Quatro projetos práticos cobrindo o ciclo completo de entrega e operação — código e documentação públicos:

| Etapa | Projeto | Foco |
| :--- | :--- | :--- |
| **Build** | [pulse-api-cicd](https://github.com/CarllosCabrall/pulse-api-cicd-projeto-Build) | CI/CD de API |
| **Ship** | [pulse-api-helm-chart](https://github.com/CarllosCabrall/pulse-api-helm-chart-projeto) | Empacotamento e deploy com Helm |
| **Run** | [lgtm-observability-lab](https://github.com/CarllosCabrall/lgtm-observability-lab-projeto-Run) | Observabilidade |
| **Protect** | [backup-guardian](https://github.com/CarllosCabrall/backup-guardian-projeto-Protect) | Backup e proteção de dados |

## Stack

<sub>● uso no trabalho · ◐ prática em projeto público · ○ estudando</sub>

| Operação cloud | DevOps (prática/estudo) | Código & integração |
| :--- | :--- | :--- |
| ● Linux (nível pleno) | ◐ Docker / Compose | ● APIs REST |
| ● Cloud Protheus | ◐ CI/CD | ◐ Python |
| ● Fluig | ◐ Helm · ○ Kubernetes | ◐ TypeScript · JavaScript · React |
| ● Troubleshooting e logs | ◐ Observabilidade (Prometheus/Grafana) | ● ADVPL |
| ● Performance e migração | ◐ Backup/restore · ○ AWS | ● Integração SAP e admissão digital |

## Experiência

### Analista de Serviço Cloud — TOTVS
*2 anos e 5 meses · Linux nível pleno*

- Administração e sustentação de ambientes Cloud Protheus e Fluig
- Atualizações de versão, patches críticos, replicação e migração entre produção e homologação
- Análise de logs e troubleshooting de incidentes complexos
- Otimização de performance e estabilidade dos ambientes
- Integrações via APIs REST, incluindo SAP e admissão digital

## Contato

- **Email:** [kaduccabrall@gmail.com](mailto:kaduccabrall@gmail.com)
- **LinkedIn:** [linkedin.com/in/carlos-cabral1021](https://www.linkedin.com/in/carlos-cabral1021/)
- **Portfólio:** [carlloscabrall.github.io](https://carlloscabrall.github.io/)
- **Localização:** Brasil (UTC-3) · aberto a trabalho remoto na América Latina

<p align="center"><sub><code>carlos@cloud:~$</code> aprendendo, construindo em público e cuidando de ambientes estáveis — sugestões são bem-vindas.</sub></p>

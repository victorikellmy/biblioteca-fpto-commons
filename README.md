# fpto-commons: biblioteca compartilhada do ecossistema FPTO

> **Repositório vitrine.** O código-fonte é privado e pertence à Fundação Pró-Tocantins. Aqui ficam a visão geral e as decisões de arquitetura.

Biblioteca Java com os **contratos e o código transversal** usados pelos serviços da Fundação (Patrimônio, Financeiro, Pecúlio e Almoxarifado). Ela garante que todos tenham o mesmo padrão de erros, paginação, rastreio entre serviços e eventos de integração. Por regra, **não contém nenhuma lógica de negócio** de um serviço específico.

**Meu papel:** defini o padrão arquitetural do ecossistema e desenvolvi a biblioteca.

---

## 📦 O que a biblioteca oferece

| Pacote | Conteúdo |
|---|---|
| `error` | Respostas de erro no padrão **RFC 7807 (Problem Details)** e um handler global que cada serviço estende |
| `exception` | Exceções padronizadas: recurso não encontrado (404) e regra de negócio (409) |
| `web` | **Filtro de Correlation ID** para rastrear uma requisição entre serviços, e resposta paginada genérica |
| `event` | **Envelope de evento de integração** (tipo versionado, origem, versão e payload), pensado para Outbox → RabbitMQ |
| `ref` | Identidades canônicas compartilhadas (militar, centro de custo, plano de contas) |

---

## 🏗️ Como os serviços usam

```mermaid
flowchart TB
    C[fpto-commons] --> P[Patrimônio]
    C --> F[Financeiro]
    C --> PE[Pecúlio]
    C --> A[Almoxarifado]
    F -->|evento financeiro.solicitacao.aprovada.v1| MQ[(RabbitMQ)]
```

- Cada serviço só precisa estender o handler base pra ganhar erros padronizados
- O filtro de correlação fica com a maior precedência, pra que todo log carregue o mesmo ID
- Eventos seguem a convenção `dominio.entidade.acao.vN`

---

## 📐 Versionamento

- **SemVer:** uma mudança que quebra contrato exige nova versão major e um sufixo novo no tipo do evento (`.v2`)
- Convenções completas num documento de padrão arquitetural do ecossistema
- Publicação no repositório Maven local ou num registro de pacotes da Fundação

---

## 🛠️ Stack

`Java 25` `Spring Boot 4` `Gradle` `RFC 7807` `RabbitMQ (eventos)` `Maven publishing`

---

Contato no [meu perfil](https://github.com/victorikellmy).

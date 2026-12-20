# ARGUS

**Controle e rastreabilidade de NF-e e declarações de conteúdo.**

> Status: projeto pessoal, em desenvolvimento contínuo. O repositório é privado
> por conter regras e contexto de operação real; esta página apresenta o sistema,
> sua arquitetura e suas funcionalidades sem expor código nem dados.

## O problema

No recebimento de materiais, documentos fiscais e declarações de conteúdo
chegam, precisam ser conferidos, divergências precisam de tratamento e só
depois o material é liberado para armazenagem. Sem um sistema, esse fluxo
depende de planilha, memória e cobrança manual, e ninguém sabe onde cada
documento está parado nem há quanto tempo.

## A solução

O ARGUS acompanha cada documento do recebimento à liberação:

- Registro de NF-e e declarações de conteúdo
- Conferência com identificação de divergências
- Fila de tratamento das divergências, com responsáveis
- Liberação para armazenagem após a resolução
- SLA de 24h com alerta antecipado de vencimento
- Indicadores operacionais e relatórios em CSV
- Auditoria de ações e configurações
- Visões operacional, administrativa e de TV, somente leitura

## Perfis de acesso

| Perfil | Papel |
|---|---|
| ADMIN | Configurações, usuários e visão completa |
| OPERACIONAL | Recebimento e conferência |
| TRATATIVA | Resolução de divergências |
| TV | Painel somente leitura para acompanhamento |

## Arquitetura

```mermaid
flowchart LR
    A[Recebimento<br/>NF-e e declarações] --> B[Conferência]
    B -->|sem divergência| D[Liberação para<br/>armazenagem]
    B -->|com divergência| C[Tratativa]
    C --> D
    B --> E[Indicadores e SLA]
    C --> E
    E --> F[Painel TV]
    G[Auditoria] -.registra.-> B
    G -.registra.-> C
```

## Stack

React · Vite · Node.js · Express · REST APIs · armazenamento próprio da aplicação

## O que aprendi construindo

- Modelar um processo operacional real antes de modelar telas
- RBAC e auditoria desde o início, não como remendo
- Indicador bom é o que muda decisão no turno, não o que enfeita dashboard

---

[Voltar ao perfil](https://github.com/Tchalla96x)

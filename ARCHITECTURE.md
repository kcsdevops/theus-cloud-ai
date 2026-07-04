# Theus Cloud AI — Estrutura de Produto (Showcase)

Este arquivo mostra a arquitetura geral dos produtos sem expor código-fonte.

## Arquitetura LGPD Brasil AI

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENTE (Browser)                        │
│                   Next.js 13 + React 18                     │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTPS / TLS 1.3
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              CONTAINER APP (Frontend)                       │
│           Azure Container Apps — Dedicado                   │
└──────────────────────┬──────────────────────────────────────┘
                       │ REST API
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              CONTAINER APP (Backend API)                    │
│         Python 3.12 + Azure Functions V4                    │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Upload   │  │   OCR    │  │ Classify │  │ Persist  │   │
│  │ Function  │  │ Function │  │ Function │  │ Function │   │
│  └─────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  │
│        │ Queue        │ Queue       │ Queue       │        │
│        ▼              ▼             ▼             ▼        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Azure Queue Storage                     │   │
│  │     processing → classify → persist queues           │   │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
┌──────────────┐ ┌──────────┐ ┌──────────────┐
│  Cosmos DB   │ │  Azure   │ │  SharePoint  │
│  (por tenant)│ │  Blob    │ │   Online     │
│              │ │ Storage  │ │              │
│ processed_   │ │          │ │  Documentos  │
│ files        │ │ uploads  │ │  originais   │
│ batch_track  │ │ temp     │ │              │
│ users        │ │          │ │              │
│ audit_logs   │ │          │ │              │
└──────────────┘ └──────────┘ └──────────────┘

          ┌────────────────────────┐
          │    Azure OpenAI        │
          │                        │
          │  GPT-4o (OCR Vision)   │
          │  GPT-4o-mini (Classify)│
          │                        │
          │  Dados NÃO treinam     │
          │  modelos de IA         │
          └────────────────────────┘
```

## Pipeline de Processamento

```
1. Upload      → Arquivo recebido via SharePoint ou API
2. OCR         → GPT Vision extrai texto (300 DPI, detail=high)
3. Classify    → GPT-4o-mini classifica por categoria LGPD
4. Persist     → Resultado salvo no Cosmos DB + metadados no SharePoint
5. Monitor     → Dashboard atualizado em tempo real

Tempo médio: ~90 segundos por documento
```

## Fontes de Dados Monitoradas

- SharePoint Online (sites, bibliotecas, pastas)
- Azure Blob Storage
- APIs REST (ingestão via webhook)
- SQL Server / PostgreSQL (via connectors)
- Drives de rede (via agent local)
- Upload direto (drag-and-drop)

## Categorias LGPD Detectadas

- Dados Pessoais (CPF, RG, endereço, telefone)
- Dados Sensíveis (saúde, biometria, religião)
- Dados de Menores
- Dados Trabalhistas (CTPS, holerites, contratos)
- Dados Financeiros (extratos, declarações)
- Dados Jurídicos (contratos, procurações)

---

⚠️ Este é apenas um overview arquitetural.
Código-fonte, modelos de IA e configs não estão neste repositório.

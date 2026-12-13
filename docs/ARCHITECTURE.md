# Arquitetura Técnica — vite_react_shadcn_ts

> **Versão:** `1.0.0` | **Stack Principal:** `Node.js (TypeScript)`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["vite_react_shadcn_ts (Node.js (TypeScript))"]
        public["public (1 arq.)"]
        src["src (82 arq.)"]
    end
    USER --> public
    public --> src
```

## 2. Responsabilidade dos Módulos

### `public/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `public`

### `src/`
- **Arquivos mapeados:** 82
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `src`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 0
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 3

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*

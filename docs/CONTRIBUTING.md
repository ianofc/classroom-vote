# Guia de Contribuição — vite_react_shadcn_ts

## Fluxo Recomendado

1. Leia o contrato arquitetural (`PROJECT_SPEC.md` / `README.md`) antes de alterar código.
2. Faça alterações cirúrgicas e acompanhadas de testes determinísticos offline.
3. Nunca versione `.env`, bancos `.db` ou credenciais hardcoded.

## Validação Local Obrigatória

```bash
npm test
penta-spec doctor -p .
```

## Padrão de Commits

Utilize *Conventional Commits* (`feat(...)`, `fix(...)`, `docs(...)`, `test(...)`, `chore(...)`).

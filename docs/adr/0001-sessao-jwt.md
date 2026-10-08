# ADR-001 — sessão com JWT e refresh hasheado

Data: 2026-09-30
Status: proposta
Issue: MIND-17

## Contexto

A pessoa precisa criar uma conta e entrar no Mindcheck pelo aplicativo, que roda no navegador e no WebView do Capacitor. A tabela `sessao` já guarda `refresh_token_hash` em 64 caracteres. O exemplo de branch do time usa JWT. A senha não pode ficar em texto puro, e o log não pode levar senha nem token.

## Decisão

Usamos access token JWT (HS256, 15 minutos, claims `sub` e `papel`) e refresh token aleatório. No PostgreSQL fica só o SHA-256 do refresh. A senha é armazenada com `scrypt`. Cadastro público sempre grava papel `usuario`.

## Alternativas consideradas

- Sessão opaca, sem JWT — cada request autenticado consultaria o banco; o modelo de `sessao` continua necessário para o refresh, mas o access token curto deixa de existir.
- Cookie httpOnly — encaixa pior no WebView que só consome a API, e o contrato atual devolve o refresh no JSON do login.

## Consequências assumidas

O segredo do JWT vive só no ambiente (`JWT_SEGREDO`). Trocar o algoritmo ou o formato do refresh exige invalidar as sessões. Quem for `admin` não nasce pelo cadastro público; o papel já existente volta no login e no token. Renovação e logout ficam para a continuação de MIND-17: o logout apaga a linha de `sessao`.

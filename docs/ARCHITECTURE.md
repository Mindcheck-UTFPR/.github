# Arquitetura inicial do Mindcheck

## Visão geral

O Mindcheck terá uma interface React mobile-first que funciona no navegador e também será empacotada como aplicativo Android usando Capacitor/WebView.

```text
Aplicativo Android (Capacitor/WebView) ou navegador
                         |
                       HTTPS
                         |
                       Nginx
                   /             \
          frontend React       /api
                                  |
                         Node.js + Express
                                  |
                             PostgreSQL
```

Os serviços de produção serão executados com Docker Compose em uma VM gratuita da Oracle Cloud. Nginx será a entrada pública, responsável por HTTPS, arquivos do frontend e proxy para a API.

## Decisões principais

- React + TypeScript + Vite para a interface.
- Design atômico na UI (`atoms`, `molecules`, `organisms`, `templates`). Comportamento acessível com Radix UI; o visual é do Mindcheck. Detalhe em `frontend/docs/ARCHITECTURE.md`.
- Capacitor para reaproveitar a interface em um WebView Android.
- Node.js + TypeScript + Express para a API.
- PostgreSQL para dados relacionais e históricos.
- API única no MVP, organizada por camadas (`routes`, `controllers`, `validators`, `services`, `middlewares`, `utils`). Sem pasta `src/modules`.
- Docker Compose, Nginx e Oracle Cloud Free Tier para a demonstração.

## API

O agregador das rotas é `src/routes/rotas.ts`. Cada ação HTTP é uma classe de controller com o método `handle`. A validação Zod fica no validator; a regra e o Prisma ficam no service.

O nome do arquivo é o assunto em português, camelCase, com o papel da camada no final: `autenticacaoController.ts`. `src/config/env.ts` só lê o `.env`. Não define ali a lista de variáveis com valor padrão.

Erro de API: `{ "erro": { "codigo", "mensagem" } }`. Não registrar senha, token, humor ou resposta.

### Banco neste ciclo

Não usamos Prisma Migrate. `prisma/init.sql` cria o banco novo. Um banco que já existe recebe o delta em `prisma/patches/`. `prisma db pull` copia o banco para o `schema.prisma`. `prisma generate` só gera o client e não altera tabela.

O passo a passo para o time está em `backend/docs/GUIA.md`.

## Cuidados

- Não versionar IPs privados, chaves SSH, senhas, tokens ou arquivos `.env`.
- Conferir os limites da conta gratuita e criar alertas de orçamento antes do deploy.
- Usar HTTPS e restringir no firewall somente as portas necessárias.
- Fazer backup do PostgreSQL e testar restauração.
- Não registrar respostas psicológicas ou dados de humor nos logs.

As decisões detalhadas devem ser registradas em ADRs curtos pelo responsável de arquitetura.

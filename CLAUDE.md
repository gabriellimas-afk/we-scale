# Dashboard We Scale — Reccon Marketing

## Contexto
Dashboard de performance de marketing para o grupo We Scale (6 marcas).
Migrado do Lovable para Claude Code + Vercel.

## Stack
- React 18 + TypeScript + Vite
- Tailwind CSS v3.4 + shadcn/ui (components.json já configurado)
- Recharts para gráficos
- TanStack Query v5 para data fetching
- Supabase para auth + dados (Realtime habilitado)
- Deploy: GitHub → Vercel

## Supabase
URL: https://ieteivbnsmknpykicgfq.supabase.co
Anon Key: ver VITE_SUPABASE_ANON_KEY no .env
Arquivo de cliente: src/integrations/supabase/client.ts

## Marcas ativas (em ordem)
1. Oral Unic (#3b82f6)
2. Inpot (#10b981)
3. Lisô Laser (#8b5cf6)
4. Viva (#059669)
5. Eletrovias (#f59e0b)
6. B2Case (#6366f1)

Marcas desativadas (brands.ativo = false): Rotas Makeup, Get It

## Tabelas principais
- media_daily_raw: mídia paga diária (campos: dia, marca, campanha, conjunto,
  anuncio, spend_brl, impressoes, cliques_link, lpv, cpm, cpc, custo_lpv,
  leads, mqls, canal ['meta'|'google'])
- leads: leads de todas as marcas (substitui leads_raw)
  campos fixos: dia, marca, nome, email, telefone, uf, cidade, capital,
  tempo, objetivo, lead_type, source, medium, campaign, term, content,
  formulario, origem, is_test, row_hash
  campo variável: dados_extras JSONB

## Fontes de dados (real-time via n8n)
- Meta Ads API → n8n → media_daily_raw (canal='meta') — real-time
- Google Ads API → n8n → media_daily_raw (canal='google') — polling 15min
- RD Station webhook → n8n → gs_engage_raw — real-time
- LPs webhook → n8n → leads (por marca) — real-time

## Supabase Realtime
Usar supabase.channel() para escutar INSERT/UPDATE nas tabelas principais.
O Realtime invalida o cache do TanStack Query — não fazer polling no frontend.
Tabelas com Realtime habilitado: media_daily_raw, leads, gs_engage_raw

## Auth
- Roles: 'admin' | 'viewer' (tabela user_roles)
- Admin: acesso total incluindo /admin/*
- Viewer: todas as páginas exceto /admin/*
- Rotas públicas /publico/* não exigem auth

## Regras de código
- TypeScript strict sempre
- Componentes em src/components/
- Hooks customizados em src/hooks/
- Dados SEMPRE via Supabase — nunca API externa no frontend
- Variáveis de ambiente em .env — nunca hardcode
- Não usar lovable-tagger
- Preservar toda lógica de negócio dos componentes existentes
- Tabela de leads: usar `leads` (não `leads_raw`)

## Quando errar, adicionar regra aqui

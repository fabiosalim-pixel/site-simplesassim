# Estado Atual — Site Simples Assim

> Documento vivo, ESTRITAMENTE ADITIVO: nunca reescrever seções existentes, apenas acrescentar.
> Reconstruído em 15/07/2026 (o commit original f7f22ec criou este arquivo vazio por engano).

---

## SEÇÃO 1 — Contexto geral

Site institucional e de captação de leads da Simples Assim (simplesassim.com.br).
Stack: Next.js 16.2.9 + React 19 + TypeScript. Deploy: Vercel (auto-deploy no push para main).
Repo: `fabiosalim-pixel/site-simplesassim` (branch protegida: PRs obrigatórios para tudo, inclusive docs).
Backend: Supabase PostgreSQL — **mesma base de produção do CRM** (`mrxfgvotcmtdmuzcajin`).
Analytics: GA4 `G-ZH7GRD0KQS` via `@next/third-parties`.

**REGRA OBRIGATÓRIA (herdada do CRM):** sempre especificar explicitamente em qual base rodar cada SQL (produção `mrxfgvotcmtdmuzcajin` × teste `ijlwdshwmsgkvsdjxfad`).

---

## SEÇÃO 2 — Páginas e estrutura

- **Home (`app/page.tsx`)** — hero + seção "Sobre" + seguradoras parceiras (texto/pills; logos reais pendentes) + `SiteHeader` com menu (Início / Sobre / Seguros / dropdown "Compre Aqui" / WhatsApp)
- **`/seguro-auto`** — `FormularioAutoQualificado` em 3 passos: pergunta "já tem seguro?" → **Sim** (upload obrigatório de apólice PDF + toggles sinistro/alteração de dados) ou **Não** (dados completos de veículo/condutor)
- **`/seguro-residencial`** — `CalculeVoceMesmo` (links diretos Porto Seguro + Tokio Marine) + `ContatoEquipe` (formulário simples)
- **`/seguro-viagem`** — só `CalculeVoceMesmo` (Porto Seguro, Tokio Marine, SulAmérica, Allianz), hero compacto com botão laranja e rolagem suave
- **Empresarial/Vida** — sem landing própria; dropdown do menu direciona ao WhatsApp
- Páginas estáticas: `/contato`, `/faq`, `/privacidade`

`CalculeVoceMesmo` é parametrizado (lista de seguradoras + label do produto) via mapa `SEGURADORAS_POR_PRODUTO` centralizado — adicionar seguradora nova é editar só esse mapa.

---

## SEÇÃO 3 — Fluxo de captação de leads (estado real em 15/07/2026)

### Tabela `leads` (produção)
Colunas principais: id, nome, telefone, email, tipo_seguro, origem, consentimento_lgpd,
apolice_path, detalhes (jsonb), campos utm_*, criado_em.

### RLS da tabela `leads` — CRÍTICO
- **Única policy existente: `insert_publico`** — INSERT para role `anon`, `WITH CHECK (consentimento_lgpd = true)`
- **NÃO existem policies de SELECT nem UPDATE para `anon`** — decisão deliberada (LGPD: leads não podem ser lidos publicamente)
- **CONSEQUÊNCIA OBRIGATÓRIA PARA TODO FORMULÁRIO PÚBLICO:** o INSERT deve ser único e "cego" — **sem `.select()` (RETURNING) e sem `.update()` posterior**. `INSERT ... RETURNING` exige policy de SELECT; sem ela, o Postgres dispara 42501 e o PostgREST responde **HTTP 401** (não 403) para role `anon`.

### Ordem correta no submit (padrão upload-first)
1. Upload do PDF no Storage (bucket `apolices-leads`) PRIMEIRO, quando houver arquivo
2. Um único INSERT em `leads` já com `apolice_path` preenchido (ou flag `upload_apolice_falhou: true` dentro de `detalhes` se o upload falhar)
3. Falha de upload NÃO derruba o lead — só registra a flag

### Trigger no Supabase (produção)
`trg_processar_lead_site` / função `processar_lead_site()`: a cada INSERT em `leads`, cria automaticamente uma **prospecção** (tabela `prospeccoes`) com `status = 'lead_recebido'` e `renovacao_id = NULL` — o lead entra no **Funil de Vendas** do CRM para qualificação antes de virar card no Kanban. Blindado com EXCEPTION: erro de mapeamento nunca impede o lead de ser salvo.
(Nota histórica: até jun/2026 o trigger criava card direto em `renovacoes`; o Funil de Vendas de jul/2026 mudou o destino para `prospeccoes`.)

### Analytics
Evento `gerar_lead` (marcado como conversão no GA4) dispara SOMENTE após INSERT bem-sucedido.
Evento `file_upload` com `resultado: sucesso|falha` no upload da apólice.

---

## SEÇÃO 4 — Incidente e correção: formulário de auto mudo (21/06 → 15/07/2026)

**Sintoma:** todo envio do `FormularioAutoQualificado` falhava com "Erro ao enviar. Tente pelo WhatsApp." Console: HTTP 401 em `POST /rest/v1/leads?select=id`. Nenhum lead do formulário de auto entrou entre 21/06 e 15/07.

**Causa raiz:** o fix da auditoria de 21/06 ("upload de apolice nao derruba mais o lead — item 1.1") introduziu `.insert().select("id").single()` + `.update()` pós-upload. O `.select()` gera `INSERT ... RETURNING`, que exige policy de SELECT — inexistente por design. RLS 42501 → PostgREST 401.

**Armadilhas de diagnóstico registradas (para não repetir):**
- PostgREST devolve **401 para violação de RLS quando a role é `anon`** (403 só para roles autenticadas). O 401 mascarou o problema como "chave de API inválida" e consumiu tempo com troca de chaves.
- `SET ROLE anon` no SQL Editor **não** reproduz o caminho HTTP real: valida a policy, mas pula o RETURNING do PostgREST. Teste manual passou enquanto o site falhava.
- Durante o diagnóstico, a env var da Vercel foi trocada da `anon key` legada (JWT) para a nova **`sb_publishable_...`** — ambas funcionam; a troca não era necessária, mas a publishable ficou (alinhada ao caminho novo do Supabase).

**Correção (PR `fix-rls-insert-lead-auto`, merge 15/07/2026):** padrão upload-first descrito na Seção 3. Validação ponta a ponta: lead LUCAS SAMPAIO CUNHA (15/07 15:13) → `leads` com `apolice_path` → prospecção `lead_recebido` criada pelo trigger. **Primeiro lead real do Funil de Vendas validado.**

**Pendência derivada:** revisar se `ContatoEquipe` (residencial/viagem) usa o mesmo padrão quebrado (`.select()`/`.update()` em `leads`) — se sim, aplicar o mesmo fix.

---

## SEÇÃO 5 — Chaves de API Supabase (estado em 15/07/2026)

- O projeto de produção migrou para o novo sistema de chaves do Supabase: **`sb_publishable_...`** (frontend) e **`sb_secret_...`** (backend)
- As chaves legadas (JWT `anon`/`service_role`) seguem HABILITADAS — não desabilitar sem antes migrar CRM e quaisquer Edge Functions/API routes que usem as legadas
- JWT signing key atual: ECC (P-256); a HS256 legada consta como "previous key" (rotação ~jun/2026)
- Vercel do site: `NEXT_PUBLIC_SUPABASE_URL` + `NEXT_PUBLIC_SU..BASE_ANON_KEY` (esta hoje contém a `sb_publishable_...`; o nome da variável é legado e cosmético). Variáveis marcadas Sensitive (valor não visualizável — para conferir, olhar o header `apikey` no DevTools/Network)
- **Env vars NEXT_PUBLIC_* são embutidas no bundle em BUILD TIME** — mudança na Vercel exige redeploy; em caso de dúvida, redeploy SEM "Use existing Build Cache"

---

## SEÇÃO 6 — Pendências conhecidas (15/07/2026)

1. Logos reais das seguradoras parceiras na home (Salim vai enviar)
2. Landing pages de Empresarial e Vida
3. Formulário qualificado de residencial/viagem (hoje só links diretos + ContatoEquipe)
4. Revisar `ContatoEquipe` quanto ao padrão de INSERT (ver Seção 4)
5. Marcar estrela do evento `gerar_lead` no GA4 Admin → Events
6. Fase 7: apontar `www.simplesassim.com.br` para a Vercel (DNS no registrador)
7. Root do site retornava 404 (só rotas dinâmicas funcionavam) — verificar estado atual de `app/page.tsx`
8. Apagar lead de teste "Teste GA4" da tabela `leads` de produção (verificar se ainda existe)
9. `viaseguros.com.br` (WordPress antigo): tags de spam SEO suspeitas no rodapé — não tratado
10. Contaminação da tela Captação do CRM: prospecções de leads novos (`renovacao_id IS NULL`) aparecem na coluna FRIA — correção proposta (filtrar Captação por `renovacao_id IS NOT NULL`) ainda não confirmada como implementada

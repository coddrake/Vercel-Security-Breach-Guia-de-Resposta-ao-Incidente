# 🔐 Vercel Security Breach — Guia de Resposta ao Incidente
![Tag](https://img.shields.io/badge/coddrake-purple)

> **por coddrake** · Threat Intel & Security Research · Abril 2026

---

## WTF happened?

Em 19 de abril de 2026 (há poucas horas atrás), a Vercel confirmou um incidente de segurança envolvendo acesso não autorizado a sistemas internos. Decidi documentar um guia prático de resposta, do contexto técnico ao passo a passo de contenção.

## Recap de criticidade:
O impacto disso na cadeia de suprimentos de software pode ser gigantesco, considerando a onipresença da Vercel hoje. Se os tokens de GitHub/NPM forem confirmados, a prioridade máxima passa a ser a integridade dos builds. Alerta máximo para quem trabalha com CI/CD automatizado. 👇

• Acesso crítico: Os hackers afirmam ter em mãos tokens do NPM e do GitHub.

• Escala do problema: A Vercel é a empresa por trás do Next.js, que tem mais de 6 milhões de downloads semanais.

• Efeito dominó: Um único push malicioso com essas credenciais pode desencadear um ataque global à cadeia de suprimentos (supply chain attack).

---

## Índice

1. [O que aconteceu](#1-o-que-aconteceu)
2. [Por que isso é sério](#2-por-que-isso-é-sério)
3. [Como saber se você foi afetado](#3-como-saber-se-você-foi-afetado)
4. [Priorização — o que rotacionar primeiro](#4-priorização--o-que-rotacionar-primeiro)
5. [Passo a passo de rotação segura](#5-passo-a-passo-de-rotação-segura)
6. [Sensitive Environment Variables](#6-sensitive-environment-variables)
7. [Auditoria das integrações](#7-auditoria-das-integrações)
8. [Sinais de comprometimento](#8-sinais-de-comprometimento)
9. [Hardening — como reduzir o impacto do próximo](#9-hardening--como-reduzir-o-impacto-do-próximo)
10. [Cheatsheet rápido](#10-cheatsheet-rápido)

---

## 1. Vamos entender com mais detalhes o incidente

A Vercel publicou um boletim oficial confirmando acesso não autorizado a sistemas internos. A comunicação da empresa diz que um subconjunto limitado de clientes foi impactado e seria notificado diretamente.

Em paralelo, um ator alegando ser o grupo **ShinyHunters** postou no BreachForums oferecendo por **US$ 2 milhões** um pacote contendo:

- Access keys e API keys internas
- Source code
- Contas de funcionários
- Tokens NPM e tokens GitHub
- Dados dos sistemas internos Linear e de gerenciamento de usuários da Vercel
- Um arquivo com 580 registros de funcionários

A Vercel **não confirmou** a autenticidade do material, mas reconheceu o incidente, acionou resposta formal e notificou autoridades.

> **Postura recomendada: assume breach.**
> Trate como comprometido antes de ter confirmação. O custo de rotacionar à toa é baixo. O de não rotacionar pode ser alto.

---

## 2. Por que isso é sério

Não é um vazamento qualquer. A Vercel opera no **control-plane** de uma parcela enorme do ecossistema JavaScript moderno. Isso tem implicações que vão além de quem hospeda lá diretamente.

**Control-plane comprometido** significa exposição potencial de:
- Environment variables de projetos
- Deploy pipelines e configurações
- Logs de build e runtime

**Supply-chain risk**: tokens NPM e GitHub privilegiados, se vazados, podem ser usados para publicar pacotes maliciosos ou commitar em repositórios conectados — atingindo downstream quem nem usa a Vercel.

**Blast radius amplo**: Next.js, Turbo e boa parte do tooling JavaScript moderno orbita a Vercel. A superfície de ataque potencial não é só de quem hospeda projetos lá.

---

## 3. Como saber se você foi afetado

Não existe ferramenta self-service tipo "Have I Been Pwned" para esse incidente. A Vercel adotou modelo **push**: se você foi afetado, eles te contatam. Mas a ausência de aviso não é prova de que você está limpo — a investigação ainda está em andamento.

**Canais onde a Vercel te contataria:**

- E-mail cadastrado na conta (verifique spam e promoções)
- Banner ou alerta no dashboard ao logar
- Suporte via `support@vercel.com`
- Contato direto do CSM (Enterprise)

### Autoinvestigação (mais confiável do que esperar)

| Onde auditar | O que procurar |
|---|---|
| **Vercel → Audit Log** | Logins de IPs estranhos, tokens criados sem seu conhecimento, mudanças em env vars recentes |
| **Vercel → Deployments** | Deploys de commits que você não reconhece nos últimos 7 dias |
| **Vercel → Team Members** | Membros adicionados sem seu aval |
| **Vercel → Tokens** | Tokens de API que não são seus |
| **GitHub → Security Log** | Eventos de OAuth, logins de localidades estranhas, novos deploy keys |
| **GitHub → OAuth Apps** | Data da última autorização da integração Vercel |
| **NPM → Access Tokens** | Tokens criados que você não reconhece; publicações recentes não suas |
| **Serviços conectados** | Spikes anômalos de uso ou custo em Supabase, Redis, OpenAI, Anthropic, etc. |

> **Regra prática:** qualquer checagem que mostrar algo fora do padrão — token que você não criou, deploy estranho, spike de uso — trate como comprometido. Independente da Vercel ter avisado ou não.

---

## 4. Priorização — o que rotacionar primeiro

Rotacionar 40 variáveis de uma vez, no escuro, geralmente **gera mais incidentes do que resolve** (apps quebrados, webhooks mortos, pipelines caindo). A ordem importa.

Sigo o modelo **P0 → P1 → P2**:

| Prioridade | O que entra | Por quê |
|---|---|---|
| **P0 — Hoje** | Tokens GitHub, tokens NPM, service accounts cloud (GCP/AWS), chaves de LLM (Anthropic, OpenAI), chaves de banco (`service_role` Supabase, DB URLs), encryption keys | Maior blast radius. Permitem movimento lateral, custo financeiro direto ou acesso irrestrito a dados. |
| **P1 — Até amanhã** | Webhook secrets, JWT signing keys, tokens Redis/Upstash, provedores de e-mail (SendGrid, Resend), Stripe keys | Impacto significativo, mas exploração exige contexto ou target específico. |
| **P2 — Esta semana** | OAuth client secrets, analytics/observability (Sentry, Datadog), API keys de terceiros de baixo impacto | Higiene. Rotacione por completude. |
| **Não rotacionar** | Variáveis `NEXT_PUBLIC_*`, nomes de providers, flags booleanas, endpoints públicos | Não são segredos. Já são públicas por design. |

### ⚠️ Atenção especial: Encryption Keys

Se você usa uma chave (Fernet, AES, etc.) para cifrar dados em banco, **rotacionar sem migração torna os dados antigos ilegíveis**.

O fluxo correto é **dual-key**:
1. Aceita a chave antiga na leitura
2. Cifra com a nova na escrita
3. Re-cifra os dados legados em background
4. Só então revoga a chave antiga

Não pule essa etapa.

---

## 5. Passo a passo de rotação segura

A regra de ouro: **nunca revogue o antigo antes de confirmar que o novo está deployado e funcionando.**

### Fluxo (zero downtime)

```
1. No provider do segredo (GitHub, Anthropic, Supabase, etc.)
   → Crie uma nova credencial
   → NÃO revogue a antiga ainda

2. Na Vercel
   → Atualize a env var com o novo valor
   → Marque como Sensitive Environment Variable
   → Aplique nos três ambientes: Production, Preview, Development

3. Deploy
   → Faça um novo deploy (empty commit ou redeploy pela UI)
   → Sem redeploy, a env var antiga continua em memória

4. Validação
   → Teste o fluxo que usa aquela credencial
   → Logs, webhook, login, envio de e-mail — o que for

5. Só depois de validar
   → Revogue a credencial antiga no provider

6. Registre
   → O que foi rotacionado, data, serviço, quem fez
   → Em incident response, timeline tem valor forense
```

### Comandos úteis da Vercel CLI

```bash
# Inventariar env vars por ambiente
vercel env ls production
vercel env ls preview
vercel env ls development

# Remover uma env var antiga
vercel env rm NOME_DA_VAR production

# Adicionar nova (vai pedir o valor no prompt — não passa em plaintext)
vercel env add NOME_DA_VAR production

# Forçar redeploy após atualizar env vars
vercel --prod --force
```

### Gerando segredos seguros

```bash
# 32 bytes hex (bom para a maioria dos secrets)
openssl rand -hex 32

# 48 bytes base64 (JWT secrets, signing keys)
openssl rand -base64 48
```

---

## 6. Sensitive Environment Variables

A Vercel tem um recurso chamado **Sensitive Environment Variables** que deveria ser o padrão para qualquer segredo. Relatos do incidente indicam que env vars comuns tiveram proteção menor do que as marcadas como sensitive.

### O que muda quando você marca como Sensitive

- O valor fica **cifrado em repouso** com chave separada
- **Não pode ser lido de volta** via UI nem via API — só substituído
- **Não aparece em logs de build** por padrão
- Acesso restrito no runtime: só é injetada em edge/serverless functions, não em builds estáticos

### Como ativar

`Project Settings → Environment Variables → toggle Sensitive`

> **Atenção:** uma vez ativado, não dá pra desativar — você precisa apagar e recriar a variável. Variáveis existentes não são migradas automaticamente. **Aproveite a rotação para já criar todas marcadas como Sensitive.**

### O que NÃO deve ser Sensitive

Variáveis com prefixo `NEXT_PUBLIC_*` vão para o bundle do cliente — o valor já viaja pro navegador. Marcar como sensitive não resolve nada. Se algo é secreto de verdade, **não pode ter esse prefixo**.

Aproveite para revisar seu projeto procurando segredos mal classificados. É um erro comum e esse incidente expõe quem fez errado.

---

## 7. Auditoria das integrações

Rotacionar env var é metade do trabalho. A outra metade é auditar as integrações OAuth — porque **tokens OAuth sobrevivem à troca de senha**.

| Integração | Onde auditar | O que fazer |
|---|---|---|
| **GitHub** | `github.com/settings/applications` | Revogue a autorização da Vercel. Reconecte. Revise deploy keys dos repos em `Settings → Deploy keys`. |
| **GitLab / Bitbucket** | Authorized apps | Mesmo fluxo: revogar + reconectar. |
| **Domínios / DNS** | Registrador + DNS provider | Confirme que nameservers e registros A/CNAME não foram alterados. |
| **Integrations** | Vercel Dashboard → Integrations | Liste e revise cada uma. Remova as que não usa mais. |
| **Third-party secrets** | Cada provider (Supabase, Upstash, Stripe…) | Cheque audit logs dos últimos 14 dias. Procure acessos via IP desconhecido. |
| **Webhooks de entrada** | Seu backend | Rode diff dos últimos 7 dias entre webhooks recebidos e os esperados. |

> **Ponto cego comum:** deploy keys esquecidas em repos antigos e webhooks configurados uma vez e nunca mais revisitados. Essa é a hora de matar o que não é mais usado — reduz superfície de ataque para o próximo incidente.

### Verificando OAuth apps via CLI

```bash
# Status atual da autenticação GitHub
gh auth status

# Listar OAuth apps autorizadas
gh api /user/installations
```

---

## 8. Sinais de comprometimento

Depois de rotacionar e auditar, monitore por **30 dias**. Um atacante que conseguiu tokens pode ter estabelecido persistência de formas que só aparecem com o tempo.

### O que observar

- Spike de custo em qualquer serviço pago por uso (cloud, LLM, e-mail transacional, SMS)
- Deploys em horários fora do padrão — especialmente madrugada
- Pull requests ou commits de autores desconhecidos em repos privados
- Pacotes NPM publicados que você não publicou
- Novos colaboradores, deploy keys ou integrações adicionados sem seu aval
- Logs de acesso SSH ou DB vindos de ASNs que você não reconhece
- E-mails de "password reset" que você não solicitou

### Ferramentas de detecção

```bash
# Scan local por segredos vazados no histórico Git
gitleaks detect --source . --verbose

# Complementa o gitleaks com detecção de credenciais ativas
trufflehog git file://. --only-verified
```

**Ferramentas adicionais:**

- [GitHub Secret Scanning](https://docs.github.com/en/code-security/secret-scanning) — gratuito para repos públicos, detecta segredos em commits
- **Vercel Log Drains** — exporte logs para um SIEM (Datadog, Axiom, Better Stack) para auditoria contínua

---

## 9. Hardening — como reduzir o impacto do próximo

O incidente passou. A pergunta certa agora é: **como garantir que o próximo tenha blast radius menor?** Porque vai ter próximo — e vai ser em outro provider.

A defesa é arquitetural, não reativa.

### Princípios

**Secrets fora do host**
Use gerenciadores dedicados: Vault, GCP Secret Manager, AWS Secrets Manager, 1Password Secrets Automation. A Vercel lê o segredo em runtime via API e não o armazena. Se o host cair, os segredos continuam seguros.

**Short-lived tokens**
Prefira OIDC / Workload Identity a tokens estáticos de longa duração. Onde não for possível, reduza o TTL ao mínimo viável.

**Least privilege**
Service accounts devem ter apenas as permissões mínimas necessárias. Uma key de "publicar assets no bucket" não precisa de read em todo o projeto.

**Rotação agendada**
Não espere incidente para rotacionar. Defina cadência:
- Segredos críticos: 90 dias
- Demais: 180 dias

**Separação de ambientes**
Credenciais de produção não devem existir em dev/preview. Tokens de preview não devem ter acesso a dados reais.

**2FA obrigatório em tudo**
Vercel, GitHub, cloud, e-mail, domain registrar. Preferencialmente hardware key (YubiKey) para contas admin.

**Audit log em todo lugar**
Sem log, não tem forense. Exporte audit logs da Vercel, GitHub, cloud e provider de banco para um lugar centralizado.

---

## 10. Cheatsheet rápido

### Checklist (risque conforme executa)

```
[ ] Ler o boletim oficial da Vercel
[ ] Checar e-mail + dashboard por notificação direta
[ ] Listar todas as env vars de todos os projetos
[ ] Classificar em P0 / P1 / P2 / não-segredo
[ ] Rotacionar P0 hoje
[ ] Rotacionar P1 amanhã
[ ] Rotacionar P2 esta semana
[ ] Marcar todas as novas como Sensitive
[ ] Auditar Audit Log da Vercel (últimos 7 dias)
[ ] Auditar Security Log do GitHub
[ ] Revogar + reconectar integração GitHub
[ ] Revisar e rotacionar tokens NPM
[ ] Ativar 2FA onde faltar
[ ] Configurar Log Drain para SIEM (hardening)
[ ] Monitorar por 30 dias sinais de comprometimento
```

### Comandos essenciais

```bash
# Inventário de env vars por projeto
vercel env ls production
vercel env ls preview
vercel env ls development

# Gerar segredos seguros
openssl rand -hex 32
openssl rand -base64 48

# Forçar redeploy após atualizar env
vercel --prod --force

# Scan de segredos no histórico local
gitleaks detect --source . --verbose

# OAuth apps autorizadas no GitHub
gh auth status
gh api /user/installations
```

---

## Referências

- [Vercel Status Page](https://www.vercel-status.com/)
- [Vercel Docs — Environment Variables](https://vercel.com/docs/projects/environment-variables)
- [Vercel Docs — Sensitive Environment Variables](https://vercel.com/docs/projects/environment-variables/sensitive-environment-variables)
- [GitHub Docs — Reviewing authorized OAuth apps](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-authorized-oauth-apps)
- [gitleaks](https://github.com/gitleaks/gitleaks)
- [trufflehog](https://github.com/trufflesecurity/trufflehog)
- [GitHub Secret Scanning](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning)

---

<div align="center">

**coddrake** · Security Research & Threat Intel  

</div>

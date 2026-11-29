# Publicar o site na Vercel (repositório privado)

A partir da migração, o site é publicado pela **Vercel Pro**, conta da Academia, a partir do repositório **Academia-da-Magia/Site-Academia**, que passa a ser privado. O domínio continua registrado na GoDaddy. A cada mudança no ramo de produção, a Vercel gera e publica o site sozinha.

Siga a ordem abaixo. Ela evita que o site fique fora do ar durante a troca.

## 1. Conta e time na Vercel (uma vez)

1. Entre em vercel.com com **Continue with GitHub**, usando a conta **pauloacademia**.
2. Crie o time **Academia da Magia** no plano **Pro**, com o cartão da Academia.
3. Quem só precisa ver o painel entra como **Viewer**, que não é cobrado.

## 2. Ligar o repositório (uma vez)

1. Em **Add New → Project**, instale o app da Vercel na organização **Academia-da-Magia**, com acesso **só** ao repositório `Site-Academia`.
2. Importe o `Site-Academia`. Configurações:

   | Campo | Valor |
   |---|---|
   | Framework | Astro (detectado sozinho) |
   | Build command | `npm run build` |
   | Output directory | `dist` |
   | Node.js | 22.x |
   | Production branch | `claude/new-session-mul9z7` (trocar para `main` quando o ramo for renomeado) |

3. Em **Settings → Environment Variables**, copie as mesmas variáveis que estão no GitHub em **Settings → Secrets and variables → Actions → Variables**: `SITE_URL`, `PUBLIC_WHATSAPP_NUMERO`, `PUBLIC_ACADEMIA365_URL`, `PUBLIC_INSTAGRAM_URL`, `PUBLIC_YOUTUBE_URL`, `PUBLIC_PODCAST_URL`, `PUBLIC_PROTAGONISTAS_URL` e `PUBLIC_GTM_ID`. Só as que tiverem valor.
4. Faça o primeiro deploy e confira o site no endereço de teste `*.vercel.app` antes de mexer no domínio.

## 3. Apontar o domínio (uma vez)

1. Na Vercel, em **Settings → Domains**, adicione `academiadamagia.com.br` e `www.academiadamagia.com.br`. A Vercel mostra os registros de DNS exatos que precisa.
2. Na GoDaddy, em **Domínios → academiadamagia.com.br → DNS**, troque **só** os registros `@` e `www` pelos que a Vercel mostrou.
3. **Não mexa** nos registros MX (e-mail), TXT, nem nos de `agir`, `mentoria` e `magicmakersaovivo27`. O `agir` continua no GitHub Pages pelo repositório `agirwaitlist`.
4. Espere a Vercel marcar o domínio como válido, com o certificado HTTPS emitido, e abra o site para conferir.

## 4. Desligar o GitHub Pages e fechar o repositório

Só depois do passo 3 confirmado:

1. No GitHub, em **Settings → Pages**, remova o domínio personalizado e desative a publicação.
2. Apague o arquivo `.github/workflows/publicar-site.yml`, para o GitHub não tentar publicar de novo.
3. Em **Settings → General → Danger Zone → Change visibility**, deixe o repositório **privado**.

## 5. Formulários e blog

- Os formulários continuam iguais: o FormSubmit entrega por e-mail para `diretoria@academiadamagia.com.br`, até a integração com o CRM Enturos.
- O painel do blog (`/admin`) continua funcionando com repositório privado: quem publica precisa ter acesso ao repositório no GitHub (ver `COMO-PUBLICAR-NO-BLOG.md`).

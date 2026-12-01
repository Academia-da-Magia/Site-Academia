# Publicar o site no Cloudflare Pages (repositório privado)

A partir da migração, o site é publicado pelo **Cloudflare Pages** (plano gratuito, conta da Academia), a partir do repositório **Academia-da-Magia/Site-Academia**, que passa a ser privado. A cada mudança no ramo de produção, o Cloudflare gera e publica o site sozinho.

O domínio continua **registrado** na GoDaddy, mas o **DNS** passa a ser administrado pelo Cloudflare: para usar o domínio raiz (`academiadamagia.com.br`) no Pages, o Cloudflare exige isso. Esse é o passo que pede mais cuidado, porque o DNS também guarda os registros do e-mail do Google Workspace.

Siga a ordem abaixo. Ela evita que o site ou o e-mail fiquem fora do ar.

## 1. Conta no Cloudflare (uma vez)

1. Crie a conta em dash.cloudflare.com com o e-mail institucional da Academia.
2. Ative a verificação em duas etapas e guarde a senha no cofre de senhas.

## 2. Ligar o repositório e publicar em teste (uma vez)

1. Em **Workers & Pages → Create → Pages → Connect to Git**, autorize o GitHub e instale o app do Cloudflare na organização **Academia-da-Magia**, com acesso **só** ao repositório `Site-Academia`.
2. Configurações do projeto:

   | Campo | Valor |
   |---|---|
   | Framework preset | Astro |
   | Build command | `npm run build` |
   | Build output directory | `dist` |
   | Production branch | `claude/new-session-mul9z7` (trocar para `main` quando o ramo for renomeado) |

   A versão do Node.js (22) já vem do arquivo `.node-version` do repositório.
3. Em **Settings → Variables and Secrets**, copie as mesmas variáveis que estão no GitHub em **Settings → Secrets and variables → Actions → Variables**: `SITE_URL`, `PUBLIC_WHATSAPP_NUMERO`, `PUBLIC_ACADEMIA365_URL`, `PUBLIC_INSTAGRAM_URL`, `PUBLIC_YOUTUBE_URL`, `PUBLIC_PODCAST_URL`, `PUBLIC_PROTAGONISTAS_URL` e `PUBLIC_GTM_ID`. Só as que tiverem valor. Depois, rode um novo deploy.
4. Confira o site no endereço de teste `*.pages.dev` antes de mexer no domínio.

## 3. Levar o DNS para o Cloudflare (uma vez, com cuidado)

1. **Antes de tudo, na GoDaddy:** anote ou exporte todos os registros de DNS atuais (MX, TXT, CNAME, A) e **desative o DNSSEC**, se estiver ligado. Com DNSSEC ligado, o domínio para de responder depois da troca.
2. No Cloudflare, em **Domains → Onboard a domain**, adicione `academiadamagia.com.br` no plano **Free**. O Cloudflare importa os registros existentes.
3. **Compare registro por registro com a lista da GoDaddy.** A importação pode não trazer tudo. Confira principalmente:
   - os registros **MX** e **TXT** do Google Workspace (e-mail, SPF, DKIM, verificação do Google);
   - os subdomínios `agir`, `mentoria` e `magicmakersaovivo27`;
   - registros de e-mail e verificação com a nuvem cinza (**DNS only**), não laranja.
4. Na GoDaddy, troque os **nameservers** do domínio pelos dois que o Cloudflare indicar. A troca pode levar algumas horas.
5. Quando o Cloudflare marcar o domínio como **Active**, envie e receba um e-mail de teste do Workspace.

## 4. Apontar o domínio para o site

1. No projeto do Pages, em **Custom domains**, adicione `academiadamagia.com.br` e depois `www.academiadamagia.com.br`. O Cloudflare cria os registros sozinho.
2. Abra o site pelo domínio e confira o HTTPS.

## 5. Desligar o GitHub Pages e fechar o repositório

Só depois do passo 4 confirmado:

1. No GitHub, em **Settings → Pages**, remova o domínio personalizado e desative a publicação.
2. Apague o arquivo `.github/workflows/publicar-site.yml`, para o GitHub não tentar publicar de novo.
3. Em **Settings → General → Danger Zone → Change visibility**, deixe o repositório **privado**.

O `agir.academiadamagia.com.br` continua no GitHub Pages pelo repositório `agirwaitlist`, que fica público. O registro `agir` só muda de lugar (da GoDaddy para o Cloudflare), com o mesmo valor.

## 6. Formulários e blog

- Os formulários continuam iguais: o FormSubmit entrega por e-mail para `diretoria@academiadamagia.com.br`, até a integração com o CRM Enturos.
- O painel do blog (`/admin`) continua funcionando com o repositório privado: quem publica precisa ter acesso ao repositório no GitHub (ver `COMO-PUBLICAR-NO-BLOG.md`).

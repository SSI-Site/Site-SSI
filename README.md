# Site da Semana de Sistemas de Informação (SSI)

Aplicação web oficial da **Semana de Sistemas de Informação (SSI)**, evento anual acadêmico e tecnológico organizado por estudantes do curso de Sistemas de Informação da **Escola de Artes, Ciências e Humanidades da Universidade de São Paulo (EACH-USP)**

Voltado para estudantes, profissionais e entusiastas de tecnologia, o site reúne informações sobre **palestras**, **workshops**, **palestrantes**, **oportunidades de parceria** e **membros da Comissão Organizadora**, além de oferecer uma área autenticada para que participantes cadastrem seu Número USP, acessem seu **QR Code individual**, acompanhem **presenças registradas** e monitorem o **progresso e resgate de brindes**.

> **Nota:** Este repositório também inclui, no diretório [`app/`](./app), um subprojeto de aplicativo mobile em **Expo / React Native** (`br.com.semanadesi.app`) que encapsula o site oficial via `WebView`.

---

## Tecnologias usadas

### Aplicação Web (raiz)
- **[Next.js](https://nextjs.org/)** (`^15.4.6`) — Pages Router configurado para exportação estática (`output: "export"`)
- **[React](https://react.dev/)** e **React DOM** (`^19.1.1`)
- **[Styled Components](https://styled-components.com/)** (`^6.1.12`) — estilização CSS-in-JS com suporte via compilador SWC do Next.js
- **[Firebase](https://firebase.google.com/)** (`^10.13.0`) — autenticação social com Google (`firebase/auth`)
- **[Axios](https://axios-http.com/)** (`^1.7.4`) e **[js-cookie](https://github.com/js-cookie/js-cookie)** (`^3.0.1`) — comunicação com a API REST **Saphira**, interceptação de CSRF e controle de sessão/JWT
- **[React Hook Form](https://react-hook-form.com/)** (`^7.52.2`) — gerenciamento de formulários
- **[qrcode.react](https://github.com/zpao/qrcode.react)** (`^4.2.0`) — renderização em SVG do QR Code do participante
- **[react-countup](https://github.com/glennreyes/react-countup)** (`^6.5.3`) — contadores animados para métricas do evento
- **[NProgress](https://ricostacruz.com/nprogress/)** (`^0.2.0`) — barra de progresso durante transições de rota
- **next-images** (`^1.8.4`) e **Webpack** (`^5.93.0`) — importação de imagens estáticas e SVGs
- **TypeScript** (`6.0.3`) e **eslint-config-next** (`^15.4.6`) — suporte de tipagem e configuração de lint em desenvolvimento (o código-fonte web utiliza arquivos `.js` com `allowJs: true`)

### Aplicativo Mobile (`app/`)
- **[Expo](https://expo.dev/)** (`~54.0.33`) e **[React Native](https://reactnative.dev/)** (`0.81.5`)
- **Expo Router** (`~6.0.23`) e **React Navigation** (`^7.1.8`)
- **react-native-webview** (`13.15.0`)
- **TypeScript** (`~5.9.2`) e **ESLint** (`^9.25.0`)

---

## Pré-requisitos

- **Node.js** instalado (o projeto não fixa uma versão específica em `.nvmrc` ou `engines`).
- **Yarn** (v1 / Classic) — **obrigatório** para a aplicação web na raiz. O script `preinstall` executa `npx only-allow yarn` e bloqueia instalações via `npm` ou `pnpm`.
- *(Opcional — apenas para builds mobile na nuvem)* **EAS CLI** `>= 18.7.0`, conforme definido em `app/eas.json`.

---

## Instalação e como rodar localmente

### Aplicação Web (Next.js)

1. Clone o repositório e acesse o diretório raiz:
   ```bash
   git clone https://github.com/COSSI-DEV/Site-SSI.git
   cd Site-SSI
   ```

2. Instale as dependências com o **Yarn**:
   ```bash
   yarn
   ```

3. Crie um arquivo `.env.local` na raiz do projeto e preencha as variáveis de ambiente (veja a seção [Variáveis de ambiente](#variáveis-de-ambiente)).

4. Inicie o servidor de desenvolvimento:
   ```bash
   yarn dev
   ```

5. Acesse [http://localhost:3000](http://localhost:3000) no navegador.

### Aplicativo Mobile (`app/`, opcional)

Para executar o wrapper mobile em Expo:

```bash
cd app
npm install
npx expo start
```

---

## Variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto (já ignorado pelo `.gitignore`) com a seguinte estrutura:

```env
# Firebase Authentication
NEXT_PUBLIC_FIREBASE_API_KEY=seu_valor_aqui
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=seu_valor_aqui
NEXT_PUBLIC_FIREBASE_PROJECT_ID=seu_valor_aqui
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=seu_valor_aqui
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=seu_valor_aqui
NEXT_PUBLIC_FIREBASE_APP_ID=seu_valor_aqui

# API Backend (Saphira)
NEXT_PUBLIC_SAPHIRA_URL=https://sua-url-da-api-saphira

# Google Maps Embed API
NEXT_PUBLIC_GOOGLE_MAPS_KEY=sua_chave_google_maps
```

| Variável | Onde é usada | Finalidade | Obrigatoriedade |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | `lib/firebase.js` | Chave de API do projeto Firebase para inicializar o cliente de autenticação. | **Obrigatória** (inicializada globalmente no `AuthProvider`) |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | `lib/firebase.js` | Domínio autorizado do Firebase Auth para login OAuth com Google. | **Obrigatória** para autenticação |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | `lib/firebase.js` | Identificador do projeto no Firebase. | **Obrigatória** para autenticação |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | `lib/firebase.js` | Bucket de armazenamento na configuração do app Firebase. | **Obrigatória** na configuração do cliente Firebase |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | `lib/firebase.js` | Sender ID na configuração do app Firebase. | **Obrigatória** na configuração do cliente Firebase |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | `lib/firebase.js` | App ID da aplicação web registrada no Firebase. | **Obrigatória** na configuração do cliente Firebase |
| `NEXT_PUBLIC_SAPHIRA_URL` | `services/saphira.js`, `contexts/AuthContext.js` | URL base da API **Saphira** (programação, palestrantes, login de estudantes, Nº USP, presenças e brindes). | **Obrigatória** para dados dinâmicos e área logada |
| `NEXT_PUBLIC_GOOGLE_MAPS_KEY` | `pages/index.js` | Chave da **Google Maps Embed API** para o mapa da EACH-USP na seção *"Como chegar?"*. | **Opcional** em dev (sem ela, apenas o `<iframe>` do mapa não carrega) |

---

## Scripts disponíveis

### Aplicação Web (`package.json` na raiz)

| Comando | Script executado | Descrição |
| :--- | :--- | :--- |
| `yarn dev` | `next dev` | Inicia o servidor de desenvolvimento em `http://localhost:3000` com *hot reload*. |
| `yarn build` | `next build` | Compila a aplicação em produção e gera os arquivos estáticos na pasta `out/`. |
| `yarn start` | `next start` | Script padrão do Next.js. **Atenção:** como `next.config.js` usa `output: "export"`, `next start` não serve builds estáticas exportadas em `out/`. |
| *(automático)* | `npx only-allow yarn` | Executado no hook `preinstall` para impedir o uso de outros gerenciadores de pacotes. |

### Aplicativo Mobile (`app/package.json`)

Executados dentro da pasta `app/`:
- `start` (`expo start`) — inicia o servidor Metro Bundler do Expo.
- `android` / `ios` / `web` — inicia o projeto direcionado para Android, iOS ou navegador.
- `lint` (`expo lint`) — executa a verificação do ESLint no projeto mobile.
- `reset-project` (`node ./scripts/reset-project.js`) — script utilitário padrão do template Expo.

---

## Estrutura de pastas

```text
Site-SSI/
├── .github/ISSUE_TEMPLATE/ # Template padrão para abertura de tasks de desenvolvimento
├── app/                    # Subprojeto mobile (Expo / React Native encapsulando o site via WebView)
├── contexts/               # Contextos React (AuthContext.js: login Google + sessão JWT na API Saphira)
├── data/                   # Dados estáticos centralizados do evento:
│   ├── eventDetails.js     #   Ano, edição, datas, contadores e links externos (regulamento, agenda, inscrição CO)
│   ├── gifts.js            #   Catálogo de brindes e número mínimo de presenças por item
│   ├── members.js          #   Membros da Comissão Organizadora, departamentos, fotos, frases e LinkedIn
│   ├── partners.js         #   Empresas parceiras, apoiadoras e patrocinadoras vinculadas às atividades
│   ├── socials.js          #   Redes sociais da SSI e templates mailto: da página "Para Empresas"
│   └── speakers.js         #   Mapeamento local de fotos dos palestrantes (pelos 3 primeiros caracteres do ID)
├── hooks/                  # Hooks customizados (useAuth, useAvailableWidth, useWindowDimensions)
├── lib/                    # Configuração de SDKs externos (firebase.js)
├── pages/                  # Rotas da aplicação (Next.js Pages Router, _app.js, _document.js e 404.js)
├── public/                 # Arquivos públicos estáticos (fontes AT Aero, imagens, robots.txt, sitemap.xml)
├── services/               # Clientes HTTP (saphira.js: endpoints REST e renovação automática de access_token)
├── src/
│   ├── components/
│   │   ├── features/       # Componentes organizados por domínio (auth, co, gifts, home, partners, schedule, speakers, user)
│   │   ├── layout/         # Barra de navegação responsiva (Nav.js) e rodapé (Footer.js)
│   │   └── ui/             # Componentes visuais base (Accordion, Button, SecondaryButton, Dots, logos sociais)
│   ├── infra/seo/          # Componente Meta.js para SEO, Open Graph e Twitter Cards
│   └── patterns/base/      # Layout global (Layout.js) envolvendo todas as páginas
├── styles/                 # Estilos globais, tokens de cor light/dark e helpers CSS (global.js)
└── utils/                  # Utilitários (filtro de palestras por dia, inserção de intervalos, formatação de datas/horas, slugify)
```

---

## Principais funcionalidades e páginas

### Rotas da aplicação

| Rota | Arquivo | Descrição |
| :--- | :--- | :--- |
| `/` | `pages/index.js` | **Home:** destaque da edição e datas, contagem regressiva pré-evento, atalho para transmissões no YouTube, chamada condicional de inscrição na CO, métricas animadas, prévia das próximas atividades durante a semana do evento, guia *"Como chegar?"* (mapa Google Maps + modal com mapa do campus da EACH) e vitrines de Parcerias e Apoiadores. |
| `/schedule` | `pages/schedule.js` | **Programação:** grade diária consumida da API Saphira (`/talks/`), barra fixa responsiva para troca de dias, cálculo automático de intervalos entre atividades, link para salvar no Google Agenda e cronograma especial expansível para visitas das **Etecs** (terças e quintas-feiras). |
| `/about` | `pages/about.js` | **Evento (Sobre):** apresentação institucional da SSI, botão para o regulamento oficial, acordeões sobre palestras, workshops e networking, e cards interativos dos brindes com requisito mínimo de presenças. |
| `/palestrantes` | `pages/palestrantes.js` | **Palestrantes:** lista em ordem alfabética obtida da API Saphira (`/speakers/`), com cards em acordeão exibindo foto, cargo, pronomes, minibio, redes sociais e palestras/workshops relacionados. |
| `/co` | `pages/co.js` | **Comissão Organizadora:** galeria dos membros da CO com filtro horizontal por setor (*Diretoria*, *Sites*, *Palestrantes*, *Parcerias*, *Comercial & Financeiro*, *Criação & Comunicação*, *Infraestrutura* e *Todos*). |
| `/partnerships` | `pages/partnerships.js` | **Para Empresas:** apresentação institucional para captação de empresas, carrossel infinito de parceiros/apoiadores, detalhamento das modalidades *Parceiro* e *Apoiador*, indicadores de alcance e botões de contato via e-mail pré-preenchido. |
| `/user` | `pages/user.js` | **Meu Perfil (autenticada):** dados do participante, cadastro/edição de Número USP, exibição do código SSI e modal com **QR Code** para leitura de presença, contadores de participação, lista de presenças filtrada por dia e trilha visual de brindes conquistados/resgatados. |
| `/404` | `pages/404.js` | **Erro 404:** página personalizada para rotas não encontradas com atalho de retorno à Home. |

A barra de navegação também inclui um link externo para a plataforma de **CTF (Capture The Flag)** (`https://ctf.eits.dpdns.org`).

### Autenticação, API e Design
- **Fluxo de autenticação (Firebase + Saphira):** O participante realiza login com conta Google via popup do Firebase Auth. Com o `idToken` retornado pelo Firebase, a aplicação autentica o usuário em `POST /student/login` na API Saphira, armazenando `student_id`, `access_token` e `refresh_token` no `localStorage` (com renovação automática em `POST /api/token/refresh`) e gravando o cookie de sessão `ssi-student-auth`.
- **Abordagem visual:** Construído com metodologia *mobile-first*, tipografia local `AT Aero` / `AT Aero Bold`, breakpoints responsivos padronizados e suporte automático a **tema claro e escuro** via `prefers-color-scheme` e tokens CSS `light-dark()` em `styles/global.js`.
- **SEO:** Todas as páginas recebem metadados padrão pelo `Layout.js` através do componente `Meta` (`src/infra/seo/Meta.js`), podendo sobrescrever `title`, `description` e `keywords` por rota.

---

## Build e deploy

### Build estático (Web)
O `next.config.js` está configurado com `output: "export"` e `images.unoptimized: true`. Para gerar a versão final de produção:

```bash
yarn build
```

Os arquivos HTML, CSS, JS e assets estáticos serão exportados para o diretório `out/`.

- **Domínio configurado no código:** Os arquivos `src/infra/seo/Meta.js`, `public/robots.txt`, `public/sitemap.xml` e o WebView mobile referenciam o domínio oficial **`https://www.semanadesi.com`** (`https://semanadesi.com`).
- **Fluxo de branches para deploy:** Conforme documentado em [`CONTRIBUTING.md`](./CONTRIBUTING.md), as tarefas concluídas são mescladas inicialmente na branch **`develop`** (economizando a cota mensal de deploys do Netlify) antes de serem promovidas para a branch **`main`**.
- **Diagnóstico de falhas de build:** Caso uma atualização não reflita em produção ou falhe no pipeline de hospedagem, execute `yarn build` localmente para reproduzir e identificar erros de compilação antes de abrir ou atualizar o Pull Request.

### Build do aplicativo mobile (EAS)
O subprojeto em `app/` contém configuração para o **Expo Application Services (EAS)** (`app/eas.json`), com três perfis de build: `development` (*development client* interno), `preview` (geração de APK Android para distribuição interna) e `production` (com `autoIncrement` de versão).

---

## Como contribuir e atualizar conteúdo do evento

### Fluxo de contribuição
O passo a passo completo para membros da equipe está documentado em **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** e as normas de convivência institucional estão no **[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)**.

---

## Licença

Este projeto possui o arquivo [`LICENSE`](./LICENSE) sob a licença **MIT** (*Copyright (c) 2026 Semana de Sistemas de Informação*).

# LSSE — Luis Sousa Software Engineering

Site institucional da **LSSE** ([lsse.agency](https://lsse.agency)), desenvolvido com **Astro + Tailwind CSS v4** e hospedado no **Firebase Hosting** (plano Spark).

## Sobre a marca

* **Tay** — CEO da LSSE (também presente como assistente virtual interativa no site)
* **Luis Sousa (LSSD)** — CVO da LSSE ([luissousa.dev](https://luissousa.dev))
* **LinkedIn:** [linkedin.com/company/lssoftwareengineering](https://www.linkedin.com/company/lssoftwareengineering)
* **WhatsApp:** `+55 71 99291-2967`

### Paleta oficial

| Cor | Hex |
| :--- | :--- |
| Azul Sabedoria Ativa | `#007A93` |
| Verde Flow | `#22C55E` |
| Preto Profundo | `#1A1A1A` |
| Branco Suave | `#F9FAFB` |

## Estrutura principal

```text
├── public/
│   ├── favicon.png
│   ├── robots.txt
│   └── images/
│       ├── lsse-logo-horizontal.png       # Logo corrigida ("Software Engineering")
│       ├── lsse-logo-horizontal-dark.png  # Versão para fundos escuros
│       ├── lsse-logo-vertical.png         # Logo vertical corrigida
│       ├── lsse-symbol.png                # Símbolo isolado transparente
│       ├── og-image.png                   # Preview Open Graph (1200x630)
│       ├── tay-avatar.webp                # Avatar da Tay (botão e mensagens)
│       ├── tay-avatar.jpg                 # Fallback JPG do avatar
│       └── tay-portrait.webp              # Retrato da Tay (palco do chat)
├── src/
│   ├── assets/
│   │   └── tay-reference.jpg              # Imagem original de referência da Tay
│   ├── components/
│   │   ├── ChatAssistant.astro            # Assistente virtual interativa (Tay)
│   │   └── Logo.astro                     # Componente de logo reutilizável
│   ├── layouts/
│   │   └── Layout.astro                   # HTML base, fontes, SEO e JSON-LD
│   ├── pages/
│   │   └── index.astro                    # Landing page institucional
│   └── styles/
│       └── global.css                     # Tailwind CSS v4 + tema da marca
├── astro.config.mjs
├── firebase.json
└── .firebaserc
```

## Como rodar em outra máquina

```bash
git clone https://github.com/luissousadev/lsse-institucional.git
cd lsse-institucional
npm install
npm run dev
```

* Servidor local: `http://localhost:4321`
* Build de produção: `npm run build` (gera `dist/`)
* Preview local do build: `npm run preview`

## Deploy no Firebase Hosting

O projeto já está vinculado ao Firebase **`lsse-institucional`** em `.firebaserc` e configurado em `firebase.json`:

```bash
npx firebase-tools login
npm run build
npx firebase-tools deploy --only hosting
```

> Os domínios `https://lsse.agency` e `https://www.lsse.agency` apontam para esse site no Firebase Hosting (DNS gerenciado no Squarespace Domains, mantendo os registros `MX`/SPF/DKIM do Google Workspace intactos).

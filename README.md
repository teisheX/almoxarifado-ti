<div align="center">

# Almoxarifado TI

**Gestão patrimonial de equipamentos de TI, pensada para usar no celular**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</div>

---

## Sobre

Sistema web responsivo feito para o Grupo 3RN controlar seus ativos de TI: cadastro, localização, responsável e termo de responsabilidade assinado na tela. A evolução do backend para PostgreSQL próprio está em [3rn-ativos](https://github.com/teisheX/3rn-ativos).

## Funcionalidades

| | |
|:--|:--|
| 📷 **Scanner** | Leitura de código de barras pela câmera do celular |
| 📍 **Localizações** | QR Code por localização |
| ✍️ **Termos** | Assinatura na tela e selfie do signatário via ZapSign |
| 📥 **Importação** | Carga de itens por CSV, com validação de duplicados |
| 📤 **Relatórios** | Exportação em PDF e CSV |
| 🔐 **Permissões** | Perfis de acesso com Row Level Security |
| 🧾 **Auditoria** | Logs de ações e exclusão lógica |

## Arquitetura

```mermaid
flowchart LR
    APP["React + Vite"] --> AUTH["Supabase Auth"]
    APP --> DB[("PostgreSQL + RLS")]
    APP --> FN["Edge Functions"]
    FN --> ZS["ZapSign"]
    ZS -->|webhook| FN
    FN --> DB
```

## Como rodar

```bash
npm install
cp .env.example .env   # VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY
npm run dev
```

1. Crie um projeto no Supabase e execute `supabase/schema.sql` e as migrations da pasta `supabase/`.
2. Crie um usuário em **Authentication → Users**.
3. Promova ele a admin: `update public.profiles set role = 'admin' where email = 'voce@exemplo.com';`

## Documentação

- [Integração ZapSign](supabase/INSTRUCOES_ZAPSIGN.md)
- [Deploy no GitHub Pages](INSTRUCOES_GITHUB_PAGES.md)
- [Notas da versão 2.0](RELEASE_2.0.md)

## Estrutura

```text
├── src/pages/            Dashboard, itens, termos, usuários, logs
├── src/components/       Layout, scanner e UI
├── src/lib/              Supabase, importação e exportação
└── supabase/             Schema, migrations e Edge Functions
```

---

<div align="center">Feito por <a href="https://github.com/teisheX">Victor Lino</a></div>

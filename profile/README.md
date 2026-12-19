<div align="center">

<img src="https://www.pytrack.com.br/new-logo.png" alt="PyTrack" width="104" />

# PyTrack

**Do primeiro print() à carreira em Python.** Uma plataforma de ensino com trilhas guiadas, milhares de exercícios corrigidos por IA, uma IDE Python que roda no navegador, projetos para portfólio, comunidade e preparação para entrevista.

[![Plataforma](https://img.shields.io/badge/Plataforma-pytrack.com.br-3776AB?style=for-the-badge)](https://www.pytrack.com.br)
[![Teste grátis](https://img.shields.io/badge/Teste_gr%C3%A1tis-7_dias_sem_cart%C3%A3o-29E0A9?style=for-the-badge&labelColor=1f2937)](https://www.pytrack.com.br/precos)
[![Planos](https://img.shields.io/badge/Planos-a_partir_de_R%24_10%2Fm%C3%AAs-9956F6?style=for-the-badge)](https://www.pytrack.com.br/precos)
[![IDE](https://img.shields.io/badge/IDE-Python_no_navegador-FFD43B?style=for-the-badge&labelColor=3776AB)](#como-funciona)

[O que a PyTrack faz](#o-que-a-pytrack-faz) · [Em números](#em-números) · [Como funciona](#como-funciona) · [Trilhas](#trilhas) · [Planos](#planos) · [Arquitetura](#arquitetura) · [Segurança](#segurança-e-privacidade) · [Repositórios](#repositórios)

</div>

---

### O que a PyTrack faz

Em vez de cursos soltos e tutoriais desconexos, um caminho guiado e prático, com acompanhamento, num lugar só.

| Aprender | Praticar | Chegar ao mercado |
|---|---|---|
| Trilhas por objetivo, do absoluto zero ao avançado | Exercícios com correção por IA e explicação do erro | Roadmaps de carreira completos, já no plano grátis |
| Módulos e lições com conteúdo guiado e exemplos que rodam | IDE Python no navegador (Pyodide): nada para instalar | Consultor de carreira com IA, vagas e banco de perguntas de entrevista |
| Biblioteca de livros e assistente de IA para tirar dúvidas | Projetos para portfólio, do script ao SaaS | Comunidade com posts, ranking e conexões entre alunos |
| Gamificação com XP, níveis e progresso visual | Trilha Suprema Python Mastery com projeto final SaaS | Atendimento personalizado a partir do plano Completo |

### Em números

| | |
|---|---|
| **120+** módulos de conteúdo | **5.000** exercícios com correção por IA |
| **Dezenas** de trilhas guiadas por objetivo | **0** instalação: Python roda no navegador por WebAssembly |
| **7 dias** grátis, sem cartão | **R$ 10/mês** para começar no plano Essencial |

### Como funciona

1. **Crie a conta** em [pytrack.com.br](https://www.pytrack.com.br) e escolha o seu objetivo no onboarding.
2. **Siga a trilha recomendada**: conteúdo guiado, exemplo rodando na IDE do navegador e exercício logo em seguida.
3. **Erre com quem explica**: a IA corrige o exercício e mostra por que o código falhou.
4. **Monte o portfólio** com projetos reais e acompanhe XP, nível e progresso.
5. **Prepare a entrevista** com o roadmap de carreira, o consultor com IA e o banco de perguntas.

### Trilhas

Backend · Dados · Engenharia de Dados · Machine Learning e IA · MLOps · Agentes de IA · DevOps e Cloud · Arquitetura ·
Web Full-Stack · IoT · Automação · Segurança · Blockchain · Quant e Finanças, e mais.

### Planos

| Plano | Preço | Para quem |
|---|---|---|
| **Grátis** | 7 dias | experimentar tudo, com os roadmaps de carreira completos |
| **Essencial** | R$ 10/mês | aprender Python a fundo, com todas as trilhas |
| **Completo** | R$ 19/mês | a plataforma inteira: comunidade, projetos, carreira e atendimento personalizado |
| **Suprema** | [ver preço](https://www.pytrack.com.br/precos) | tudo do Completo e a Trilha Suprema Python Mastery |
| **Vitalício** | R$ 697 (pagamento único) | acesso total e permanente |

Upgrade e downgrade quando quiser, cancelamento a qualquer momento e garantia de reembolso de 7 dias.

### Arquitetura

```mermaid
flowchart LR
  A["Aluno"] --> W["Next.js na Vercel<br/>site, painel e API"]
  W --> PY["IDE no navegador<br/>Pyodide / WebAssembly"]
  W --> S[("Supabase<br/>Postgres com RLS e login")]
  W --> IA["IA<br/>correção e mentoria"]
  W --> ST["Stripe<br/>assinaturas"]
  ST -- "webhook" --> W
```

### Stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Pyodide](https://img.shields.io/badge/Pyodide-3776AB?style=flat-square&logo=webassembly&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

### Segurança e privacidade

- Verificação em duas etapas e login com GitHub.
- Segurança por linha (RLS) no banco: cada aluno só enxerga os próprios dados.
- LGPD: exportação e exclusão dos dados a qualquer momento.
- Pagamentos processados pela Stripe; a PyTrack não guarda cartão.
- Proteção contra spam, abuso e acessos indevidos.

[Termos de uso](https://www.pytrack.com.br/termos) · [Política de privacidade](https://www.pytrack.com.br/privacidade) · [Status](https://www.pytrack.com.br/status)

### Repositórios

| Repositório | O que tem | Acesso |
|---|---|---|
| [.github](https://github.com/PyTrackOrganization/.github) | esta página de apresentação da organização | público |
| [pytrack](https://github.com/micro-saas-de-sucesso/pytrack) | a plataforma: site, painel, IDE no navegador, trilhas, exercícios, biblioteca e assistente de IA | privado, no portfólio [Micro SaaS de Sucesso](https://github.com/micro-saas-de-sucesso) |

Os apps para Android e desktop (Windows, macOS e Linux) estão em desenvolvimento e terão repositório próprio aqui.

### Contato

[pytrack.com.br](https://www.pytrack.com.br) · [Preços](https://www.pytrack.com.br/precos) · [LinkedIn](https://www.linkedin.com/company/pytrack/about/) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · PyTrack</sub>

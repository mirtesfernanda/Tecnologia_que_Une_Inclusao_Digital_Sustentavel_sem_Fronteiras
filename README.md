# Tecnologia que Une
### Inclusão Digital Sustentável · Cabo de Santo Agostinho/PE

> Atividade Extensionista — Plataforma de ensino on-line gratuita e acessível para moradores, idosos e estudantes de escolas públicas do Cabo de Santo Agostinho/PE.

---

## Sobre o projeto

**Tecnologia que Une** é uma plataforma web desenvolvida como **Atividade Extensionista**, com o objetivo de reduzir as barreiras de acesso à tecnologia e à informação enfrentadas por famílias do município do Cabo de Santo Agostinho/PE.

O projeto oferece conteúdo 100% gratuito, acessível e voltado ao dia a dia da comunidade, alinhado aos **ODS 11** (Cidades e Comunidades Sustentáveis) e **ODS 13** (Ação Climática) da ONU.

---

## Público-alvo

| Público | Foco |
|---|---|
| Moradores de comunidades carentes | Ferramentas digitais básicas, e-mail, internet segura, serviços públicos on-line |
| Idosos e iniciantes digitais | Passo a passo, textos grandes, linguagem acolhedora |
| Escolas públicas locais | Material de apoio para professores e estudantes |

---

## Funcionalidades

1. **Cadastro e login** — Tela simples com perfis distintos por público
2. **Trilhas de aprendizagem** — Módulos curtos com textos e exercícios práticos
3. **Mapa de descarte** — Pontos de coleta de lixo eletrônico na região
4. **Painel de progresso** — Acompanhamento visual por porcentagem concluída
5. **Acessibilidade integrada** — Alto contraste, fonte ampliada e navegação por teclado
6. **Apoio às escolas** — Materiais gratuitos para professores usarem em sala de aula

---

## Trilhas de aprendizagem

### 🔒 Trilha 1 — Navegação Segura na Internet
4 aulas · ~1h 30min

- O que é segurança digital e por que ela importa
- Senhas fortes: como criar e nunca esquecer
- Golpes digitais: como reconhecer e se proteger
- Privacidade em redes sociais e WhatsApp

### 📱 Trilha 2 — Ferramentas Digitais
5 aulas · ~2h

- Uso básico de smartphones e aplicativos
- E-mail, Google Drive e ferramentas do dia a dia
- Serviços públicos digitais (Gov.br, INSS, etc.)
- Videochamadas e comunicação online
- Segurança em compras e bancos digitais

### ♻️ Trilha 3 — Sustentabilidade
4 aulas · ~1h 30min

- Consumo consciente de tecnologia
- Impacto ambiental dos resíduos eletrônicos
- Os 5 Rs da sustentabilidade
- Como descartar eletrônicos corretamente

---

## Apoio às Escolas

A seção **Apoio às Escolas** reúne materiais gratuitos, verificados e alinhados à BNCC, para professores usarem em sala de aula complementando as trilhas da plataforma.

### Cidadania Digital e Segurança na Internet
- [Fake News: como trabalhar em sala de aula](https://novaescola.org.br/planos-de-aula/fundamental/4ano/lingua-portuguesa/fake-news-como-trabalhar-em-sala-de-aula/2926) — Nova Escola · 4º ao 9º ano
- [Cidadania Digital — Plano de Aula](https://www.teachy.com.br/pt-BR/planos-de-aula/conteudo/cidadania-digital) — Teachy · Ensino Fundamental
- [Cultura Digital na Sala de Aula — Guia SEDUC-PE](https://portal.educacao.pe.gov.br/wp-content/uploads/2025/02/Cultura-Digital-na-sala-de-aula-Guia-de-orientacoes-didatico-metodologico-para-o-Ensino-Fundamental-Anos-finais-3.pdf) — Secretaria de Educação de Pernambuco · Anos Finais EF

### Sustentabilidade, Resíduos e Lixo Eletrônico
- [Resíduos Tecnológicos: do Luxo ao Lixo](https://novaescola.org.br/planos-de-aula/fundamental/5ano/ciencias/residuos-tecnologicos-do-luxo-ao-lixo/1993) — Nova Escola · 5º ano
- [Aprenda a Separar o Lixo](https://planejamentosdeaula.com/aprenda-a-separar-lixo-plano-de-aula-para-sustentabilidade/) — Planejamentos de Aula/BNCC · 5º ano
- [Sustentabilidade e Tecnologia](https://www.teachy.com.br/planos-de-aula/ensino-medio/1ano/sustentabilidade/sustentabilidade_e_tecnologia) — Teachy · Anos Finais / Ensino Médio

> Todos os materiais são de acesso gratuito e públicos na internet. Links verificados em junho de 2026.

---

## Pontos de descarte de lixo eletrônico

| # | Local | Materiais aceitos | Funcionamento |
|---|---|---|---|
| 1 | **Ecoponto Centro** | Pilhas, baterias e pequenos eletrônicos | Seg.–Sáb., 8h–17h |
| 2 | **E.M. Vista Alegre** | Celulares e cabos | Campanhas trimestrais |
| 3 | **Assoc. Moradores Suape** | Ponto comunitário geral | Quartas-feiras |

📍 [Ver pontos no Google Maps](https://www.google.com/maps/search/ecoponto+lixo+eletronico+cabo+de+santo+agostinho+PE/@-8.2866,-35.0326,13z)

---

## Acessibilidade

O site foi projetado seguindo os **7 Princípios do Desenho Universal**:

- **Alto contraste** — modo ativável pela barra de acessibilidade
- **Fonte ampliada** — tamanho aumentado com um clique
- **Navegação por teclado** — todos os elementos acessíveis via Tab/Enter
- **Skip link** — atalho para pular direto ao conteúdo principal
- **Semântica HTML** — uso correto de `<nav>`, `aria-label`, `role`, `aria-controls`
- **Tipografia legível** — fonte Atkinson Hyperlegible, projetada para baixa visão
- **Design responsivo** — funciona em celulares simples e conexões lentas

---

## Tecnologias utilizadas

| Camada | Tecnologia |
|---|---|
| Estrutura | HTML5 semântico |
| Estilo | CSS3 com variáveis customizadas (Design Tokens) |
| Interatividade | JavaScript puro (vanilla) — sem frameworks |
| Tipografia | Google Fonts: Fraunces + Atkinson Hyperlegible |
| Persistência de progresso | `sessionStorage` (por sessão, sem banco de dados) |
| Mapa | Links externos para Google Maps |

O site é **single-file** (`index.html`) — todo o HTML, CSS e JavaScript em um único arquivo, sem dependências de build, bundlers ou servidores de backend.

---

## Como executar

Por ser um arquivo HTML único sem dependências externas, basta abrir o arquivo no navegador:

```bash
# Clone ou baixe o arquivo index.html e abra diretamente
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Ou sirva localmente para evitar restrições de CORS:

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .
```

Acesse em: `http://localhost:8000`

---

## Estrutura do arquivo

```
index.html
├── <head>
│   ├── Meta tags e acessibilidade
│   ├── Google Fonts
│   └── <style> — todo o CSS (Design Tokens, componentes, responsivo)
│
└── <body>
    ├── Barra de acessibilidade (alto contraste / fonte grande)
    ├── Header + navegação (sticky, mobile-friendly)
    ├── Hero
    ├── #sobre — Estatísticas do projeto
    ├── #publico — Público-alvo
    ├── #solucao — Funcionalidades
    ├── #escolas — Apoio às Escolas (materiais para professores)
    ├── #aprender — Trilhas de Aprendizagem (tabs + aulas em modal)
    ├── #sustentabilidade — Mapa de descarte de lixo eletrônico
    ├── #acessibilidade — Princípios do Desenho Universal
    ├── #participar — Formulário de cadastro
    ├── Footer
    ├── Modal de login/cadastro
    ├── Modal de aula
    └── <script> — todo o JavaScript (auth, progresso, trilhas, aulas)
```

---

## Alinhamento com ODS

| ODS | Meta atendida |
|---|---|
| **ODS 11** — Cidades e Comunidades Sustentáveis | Acesso à informação e serviços digitais para populações vulneráveis |
| **ODS 13** — Ação Climática | Educação sobre descarte correto de resíduos eletrônicos e consumo consciente |

---

## Contexto acadêmico

Este projeto foi desenvolvido como **Atividade Extensionista** universitária, com foco em impacto social direto na comunidade do Cabo de Santo Agostinho/PE — município do litoral sul pernambucano, próximo ao Complexo Portuário de Suape, onde a proximidade com manguezais e o litoral torna o descarte inadequado de eletrônicos especialmente crítico para a biodiversidade local.

---

*Atualizado em junho de 2026.*

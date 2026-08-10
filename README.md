# Di'Poly Opticus — N392

Projeto acadêmico desenvolvido para a disciplina **N392 — Projeto Aplicado Plataforma Web**, da Universidade de Fortaleza (UNIFOR).

## Equipe

- Enzo Linhares Brasil — 2512874 — Gerência de projeto / Desenvolvimento
- Gabriel Damasceno Venancio — 2512883 — Desenvolvimento Full Stack
- João Pedro Saraiva Drummond — 2412832 — Testes e Qualidade
- Antonio Velton de Sousa Monteiro — 2512893 — Desenvolvimento Backend

## Sobre o projeto

O Di'Poly Opticus é uma plataforma web para criação, personalização, visualização e gerenciamento de óculos em 3D.

A solução conecta as principais etapas da experiência do produto:

**Marketplace → Studio 3D → Personalização → Try-On → Salvamento/Publicação → Exportação → Fluxo de produção**

## Problema

A compra e a personalização de óculos on-line geralmente oferecem pouca previsibilidade sobre proporções, estilo e resultado final. O Opticus busca melhorar essa experiência ao permitir que o usuário personalize e visualize o produto digitalmente antes de avançar no fluxo de produção.

## Funcionalidades atuais

- Marketplace de armações com visualização 3D no catálogo
- Busca, filtros, ordenação e favoritos
- Studio 3D em tempo real com Three.js
- Formatos redondo, quadrado e hexagonal
- Controles de largura da armação, tamanho da lente, comprimento da haste e espessura
- Alteração de cor, estilos de haste e ponte, perfis de armação e abertura das hastes
- Configurações para óculos de sol e antirreflexo
- Upload de receita
- Criação, atualização, salvamento local e publicação de designs
- Autosave no navegador
- Exportação em STL, OBJ, GLB e GLTF
- Importação de GLB, GLTF, OBJ e STL
- Try-On utilizando câmera
- MediaPipe FaceLandmarker e sugestões baseadas em landmarks faciais
- Login e cadastro
- Perfis `client`, `factory` e `staff`
- Factory Dashboard e Staff Dashboard
- Tradução Português/Inglês
- Dark mode
- Interface responsiva
- Animações e feedback visual

## Stack atual realmente implementada

### Frontend

- HTML5
- CSS3
- JavaScript

### 3D

- Three.js

### Visão computacional

- MediaPipe Tasks Vision / FaceLandmarker

### Persistência atual

- LocalStorage

### Versionamento

- Git
- GitHub

## Stack planejada / evolução arquitetural

### Frontend

- React
- Vite

### Backend

- Node.js

### Banco de dados

- PostgreSQL

### Arquitetura

- Client-Server
- API entre frontend e backend

> **Estado atual:** Node.js e PostgreSQL representam a evolução arquitetural planejada. Eles não constituem um backend concluído nesta versão do protótipo, cuja persistência funcional permanece no LocalStorage do navegador.

## Arquitetura

O protótipo atual organiza responsabilidades em módulos separados para:

- autenticação;
- marketplace;
- gerenciamento de designs;
- Studio 3D;
- Try-On;
- importação e exportação;
- dashboards;
- internacionalização.

A evolução prevista é separar frontend, backend e banco de dados em uma arquitetura Client-Server, conectada por API.

## Estrutura do projeto

| Arquivo | Responsabilidade principal |
| --- | --- |
| `index.html` | Página inicial e marketplace de armações. |
| `create.html` | Interface do Studio 3D, personalização e Try-On. |
| `import.html` | Interface de importação e visualização de modelos 3D. |
| `login_unified_professional.html` | Login e cadastro dos perfis do protótipo. |
| `factory-dashboard.html` | Painel do perfil de fábrica. |
| `staff-dashboard.html` | Painel do perfil de equipe. |
| `auth.js` | Autenticação, contas demo, sessão e controle de acesso. |
| `main.js` | Comportamentos globais da interface, incluindo tema. |
| `marketplace.js` | Busca, filtros, ordenação e interações do marketplace. |
| `marketplace-viewer.js` | Visualização 3D dos itens do catálogo. |
| `designs.js` | Persistência e gerenciamento dos designs no navegador. |
| `creator.js` | Construção, personalização e exportação do modelo 3D. |
| `creator_tryon_ai.js` | Try-On por câmera e integração com FaceLandmarker. |
| `importer.js` | Importação e visualização de arquivos 3D. |
| `translations.js` | Internacionalização Português/Inglês. |
| `animations.js` | Animações e feedback visual compartilhados. |
| `style.css` | Estilos globais e responsivos. |
| `style_tryon_ai.css` | Estilos específicos do Try-On. |
| `TRADUCAO.md` | Notas sobre a implementação da tradução. |

## Como executar

O projeto deve ser servido por um servidor HTTP local. Abrir os arquivos diretamente por `file://` não é recomendado, pois módulos JavaScript, acesso à câmera e recursos carregados de CDN podem ser bloqueados pelo navegador.

### VS Code + Live Server

1. Abra a pasta do projeto no VS Code.
2. Instale a extensão **Live Server**, caso ainda não esteja disponível.
3. Abra `index.html` e escolha **Open with Live Server**.

### Python

Na raiz do repositório, execute:

```bash
python -m http.server 5500
```

Depois, acesse [http://localhost:5500](http://localhost:5500).

Para usar o Try-On, permita o acesso à câmera quando solicitado. A conexão com a internet também é necessária para carregar Three.js e MediaPipe por CDN.

## Contas demo

| Perfil | E-mail | Senha |
| --- | --- | --- |
| Client | `client@opticus.com` | `123456` |
| Factory | `factory@opticus.com` | `123456` |
| Staff | `staff@opticus.com` | `123456` |

> Estas contas existem apenas para o protótipo acadêmico. Seus dados e as sessões da aplicação ficam armazenados no LocalStorage e não devem ser utilizados como mecanismo de autenticação em produção.

## Observações acadêmicas

Este repositório registra o estado funcional atual do protótipo Opticus para fins acadêmicos. A arquitetura, a segurança, a persistência e a integração com serviços de produção ainda devem evoluir antes de um uso comercial.

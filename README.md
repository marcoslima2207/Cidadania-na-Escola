<div align="center">

<img src="frontend/public/favicon.svg" width="64" alt="" />

# Cidadania na Escola

**Informação de qualidade também é conquista.**

Projeto de extensão universitária da equipe Código Cidadão para a comunidade escolar.

**[Acessar o site](https://cidadanianaescola.com/)** · [Jogar o quiz](https://cidadanianaescola.com/quiz) · [Ver a comunidade](https://cidadanianaescola.com/postagens) · [Consultar a API](https://cidadania-na-escola-api.onrender.com/api/)

<img src="frontend/public/illustrations/learning-together.webp" width="460" alt="Ilustração de dois estudantes conversando com livros nas mãos" />

![Angular 21](https://img.shields.io/badge/Angular-21-002D9A?style=flat-square&logo=angular&logoColor=white)
![Django](https://img.shields.io/badge/Backend-Django-0A901C?style=flat-square&logo=django&logoColor=white)
![Supabase](https://img.shields.io/badge/Dados-Supabase-002D9A?style=flat-square&logo=supabase&logoColor=white)

[Sobre o projeto](#sobre-o-projeto) · [Arquitetura](#arquitetura) · [Executar localmente](#executar-localmente) · [Publicação](#publicar-o-site-e-a-api) · [Guias do projeto](#guias-do-projeto)

</div>

---

## Sobre o projeto

O Cidadania na Escola reúne materiais sobre cidadania, democracia, desinformação, checagem de informações e direitos trabalhistas. A proposta se dirige à comunidade escolar, incluindo estudantes da **Educação de Jovens e Adultos (EJA)**.

### Objetivos

- Disponibilizar conteúdos educativos com linguagem clara e acessível.
- Explicar direitos, deveres e formas de participação cidadã.
- Incentivar a leitura crítica e a verificação de informações.
- Apresentar conhecimentos introdutórios sobre direitos trabalhistas.
- Apoiar a aprendizagem por meio de quizzes e explicações educativas.
- Promover a troca de conhecimentos na comunidade escolar.

## Áreas da plataforma

| Área | Recursos |
| --- | --- |
| Início | Apresentação do projeto, categorias educativas, publicações em destaque e acesso ao quiz |
| Assuntos e busca | Pesquisa de publicações, filtros por categoria, glossário e conteúdos recentes |
| Democracia e Cidadania | Conteúdos sobre direitos, deveres e participação social |
| Desinformação | Informações sobre notícias falsas e compartilhamento responsável |
| Checagem de Informação | Orientações para verificar fontes e contexto |
| Direitos Trabalhistas | Conteúdos introdutórios sobre o mundo do trabalho |
| Quiz | Trilha de aprendizagem, lições, vidas, XP, progresso e desafio diário |
| Sobre | Proposta, história, missão, visão, valores e equipe Código Cidadão |
| Comunidade | Feed com publicações, fotos, vídeos, curtidas e comentários |
| Publicar | Formulário com categoria, título, texto, upload e prévia do arquivo |
| Meu perfil | Biografia, oito avatares ilustrados, upload de foto e imagem por link |
| Acesso | Cadastro e login gerenciados pelo Clerk |

## Design e acessibilidade

<details>
<summary>Detalhes da interface, da identidade visual e da acessibilidade</summary>


A interface foi modernizada na aplicação Angular existente, preservando rotas, autenticação, integrações e regras de negócio.

O redesign inclui:

- Header e rodapé compartilhados.
- Navegação mobile com indicação da página ativa.
- Hero institucional com imagem educativa.
- Cards de assuntos e publicações.
- Carrossel responsivo com avanço de um conteúdo por clique.
- Pesquisa ampla e filtros por categoria.
- Trilha de aprendizagem com etapas conectadas.
- Feed organizado com autor, data, categoria e mídia.
- Formulários com rótulos, validações e feedback.
- Estados de carregamento, erro e ausência de conteúdo.
- Imagens WebP e carregamento das páginas secundárias sob demanda.

Os destaques e resultados de busca utilizam as publicações reais da API. Quando não há dados, a interface apresenta estados vazios.

### Identidade visual

| Cor | Código |
| --- | --- |
| Azul institucional | `#002D9A` |
| Verde institucional | `#0A901C` |
| Amarelo institucional | `#E7B400` |
| Branco creme | `#FFFCF7` |
| Azul vibrante | `#0047F1` |
| Cinza neutro | `#B4B4B4` |

O design system organiza cores, tipografia, espaçamentos, sombras, bordas, botões, campos e estados interativos em variáveis CSS globais.

A representação da marca existente foi preservada. As novas ilustrações são decorativas e não representam integrantes reais da equipe.

### Acessibilidade e responsividade

- Navegação por teclado com foco visível.
- Link para pular diretamente ao conteúdo.
- Menu mobile com fechamento por Escape e retorno do foco.
- Rótulos associados aos campos.
- Mensagens acessíveis de carregamento, sucesso e erro.
- Estados identificados por texto, além das cores.
- Suporte a redução de movimento.
- Layouts adaptados para celular, tablet e computador.

</details>

## Funcionalidades

### Conta e perfil

- Cadastro, login e encerramento de sessão pelo Clerk em produção.
- Validação da sessão pelo Django e vínculo com a conta local.
- Biografia de até 240 caracteres.
- Oito avatares ilustrados.
- Foto por upload ou URL.
- Persistência das preferências na conta.
- Perfil público com nome, foto, biografia e publicações.

### Comunidade e publicações

- Leitura pública de publicações e comentários.
- Filtros por categoria.
- Publicações com texto, mídia ou ambos.
- Prévia do arquivo antes do envio.
- Curtidas que podem ser desfeitas.
- Comentários com edição e exclusão pelo próprio autor.
- Edição e exclusão das próprias publicações.
- Denúncia de publicações e comentários para análise administrativa.
- Limites de frequência na API para publicações, comentários e denúncias.
- Tratamento de erros e bloqueio de envios duplicados durante as requisições.

Publicar, curtir e comentar exigem autenticação. As permissões são verificadas pelo backend.

### Assuntos e busca

- Pesquisa no título, texto e categoria das publicações.
- Normalização de acentos e maiúsculas no servidor.
- Combinação de palavra pesquisada e categoria.
- Glossário local dos principais temas.
- Exibição de publicações recentes e resultados relacionados.

As categorias de publicação e os assuntos educativos são conjuntos distintos, respeitando os contratos existentes da API.

## Quiz gamificado

A trilha inicial possui **seis temas, doze níveis e 36 perguntas**, com explicações educativas.

### Temas

1. Cidadania.
2. Democracia.
3. Desinformação.
4. Checagem de Informação.
5. Direitos Trabalhistas.
6. Educação.

### Regras de aprendizagem

- Duas lições por tema, com três perguntas em cada lição inicial.
- Liberação sequencial após atingir pelo menos **70% de acertos**.
- Nas lições de três perguntas, a aprovação exige três acertos.
- **Cinco vidas por dia**, com perda de uma vida por resposta incorreta.
- Renovação das vidas na primeira interação do novo dia, considerando o horário de Brasília.
- **Dez XP por acerto na primeira conclusão aprovada**.
- Repetir uma lição ou desafio já aprovado não concede novamente a recompensa.
- Tentativas incompletas podem ser retomadas no mesmo dia.
- Progresso e XP permanecem vinculados à conta.

O servidor controla vidas, respostas, pontuação e desbloqueios. O frontend apresenta os dados recebidos da API.

A trilha pode ser consultada sem login. Para jogar e salvar o progresso, é necessário entrar na conta.

### Desafio diário

- Doze perguntas por dia, com duas de cada tema.
- Integração com Gemini para geração de perguntas.
- Banco educativo de reserva quando a integração não estiver configurada ou a geração falhar.
- Identificação da origem na interface: **Gerado por IA** ou **Banco educativo**.
- Conjunto de perguntas salvo por data e compartilhado entre os participantes daquele dia.

A confirmação visual de conclusão do desafio aparece após aprovação confirmada pela API durante a sessão atual da tela.

As integrações externas dependem de configuração e disponibilidade dos respectivos serviços.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Frontend | Angular 21, TypeScript, HTML e CSS |
| Estado e interface | Signals, componentes standalone e RxJS |
| Backend | Python, Django e Django REST Framework |
| Autenticação de produção | Clerk e validação de sessões no Django |
| Banco local | SQLite |
| Banco de produção | PostgreSQL no Supabase |
| Fotos e vídeos de produção | Supabase Storage, com acesso S3 pela API |
| Testes do frontend | Vitest e ferramentas de teste do Angular |
| Hospedagem do frontend | Hostinger em `cidadanianaescola.com` |
| Hospedagem da API | Render |
| Código-fonte | GitHub |

O workflow utiliza Node.js 22. O ambiente local utilizado no desenvolvimento possui Python 3.14.

## Arquitetura

```mermaid
flowchart TD
    visitante["Navegador"] --> frontend["Angular · Hostinger"]
    frontend -->|Cadastro e login| clerk["Clerk"]
    frontend -->|Requisições HTTP| api["Django REST Framework · Render"]
    api -->|Perfis, posts e progresso| banco["Supabase · PostgreSQL"]
    api -->|Fotos e vídeos| arquivos["Supabase · Storage"]

    classDef aplicacao fill:#002d9a,stroke:#0047f1,color:#ffffff;
    classDef dados fill:#eff8ef,stroke:#0a901c,color:#10441b;
    classDef login fill:#fff7d6,stroke:#b58600,color:#382800;
    class frontend,api aplicacao;
    class banco,arquivos dados;
    class clerk login;
```

O Angular organiza as telas em componentes com HTML, CSS e TypeScript. Ao abrir a comunidade, o navegador consulta `GET /api/posts/`. Ao publicar, o Django valida a sessão e os dados recebidos, grava a publicação no banco e envia o arquivo ao Storage.

O progresso do quiz fica associado à conta no servidor. A API calcula a pontuação, aplica as regras de vidas e devolve o progresso à interface. No desenvolvimento, o Django pode rodar com SQLite e guardar uploads no disco local.

| Onde ler o código | Responsabilidade |
| --- | --- |
| [Rotas do Angular](frontend/src/app/app.routes.ts) | Liga as URLs às telas |
| [Endereço da API no build de produção](frontend/src/app/api-config.prod.ts) | Informa ao Angular onde consultar a API |
| [Rotas da API](backend/api/urls.py) | Organiza os endpoints de autenticação, comunidade, perfis e quiz |
| [Views da API](backend/api/views.py) e [views do quiz](backend/api/quiz_views.py) | Processam requisições e aplicam as regras do sistema |
| [Modelos do Django](backend/api/models.py) | Definem os dados e suas relações |

### Organização do repositório

<details>
<summary>Ver a árvore de pastas</summary>

```text
Cidadania-na-Escola/
├── .github/
│   └── workflows/
│       └── deploy-pages.yml
├── backend/
│   ├── api/
│   │   ├── migrations/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   ├── config/
│   ├── manage.py
│   └── requirements.txt
├── frontend/
│   ├── public/
│   │   ├── avatars/
│   │   └── illustrations/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   └── services/
│   │   └── styles/
│   └── package.json
├── docs/
├── render.yaml
└── README.md
```

</details>

## Executar localmente

### 1. Clonar o repositório

```bash
git clone https://github.com/marcoslima2207/Cidadania-na-Escola.git
cd Cidadania-na-Escola
```

### 2. Iniciar o backend

No Windows PowerShell:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py runserver
```

No Linux ou macOS, utilize `.venv/bin/python` no lugar de `.\.venv\Scripts\python.exe`.

A API local ficará disponível em:

```text
http://localhost:8000/api/
```

As migrações também preparam os temas, níveis e perguntas iniciais do quiz.

Na versão de desenvolvimento, o modo **Treino** inclui perguntas originais baseadas em materiais da Câmara dos Deputados, do TSE,
do EducaMídia e do Ministério do Trabalho e Emprego. Após responder, o estudante pode consultar a
fonte. Para acrescentar perguntas de treino nessa versão pelo Django Admin, preencha a categoria, as alternativas,
o gabarito, a explicação e a URL da fonte, deixando o nível em branco. As perguntas extras não
alteram as lições oficiais nem exigem conexão com as fontes durante o quiz.

### 3. Iniciar o frontend

Em outro terminal, partindo da raiz do repositório:

```bash
cd frontend
npm ci
npm start
```

Acesse:

```text
http://localhost:4200/
```

O frontend de desenvolvimento consulta a API local na porta definida em [`api-config.ts`](frontend/src/app/api-config.ts). Se o arquivo apontar para `8002`, inicie o Django com `manage.py runserver 8002`. O build de produção usa o endereço do Render definido em [`api-config.prod.ts`](frontend/src/app/api-config.prod.ts).

## Testes e validação

Na validação do redesign:

- **36 testes Angular passaram em 7 arquivos**.
- O build de produção compilou sem alertas de orçamento.
- As **12 rotas** foram revisadas em **320, 768 e 1280 pixels**.
- O hero também foi conferido em 390 pixels.
- Foram verificados navegação mobile, foco, busca, carrossel, comentários, publicação, perfil e quiz.

Os testes de integração no navegador utilizaram uma API Django local com banco e mídia descartáveis, sem alterar os dados reais.

### Testes do frontend

Na pasta `frontend`:

```bash
npm test -- --watch=false
```

### Verificações do backend

Na pasta `backend`, utilizando o ambiente virtual:

```powershell
.\.venv\Scripts\python.exe manage.py makemigrations --check --dry-run
.\.venv\Scripts\python.exe manage.py test api
```

Os testes das integrações Google e IA simulam os provedores. A validação real dessas integrações depende das configurações e credenciais do ambiente.

## Publicar o site e a API

### Frontend na Hostinger

O site público usa o domínio [cidadanianaescola.com](https://cidadanianaescola.com/). A Hostinger publica os arquivos gerados pelo Angular. Para gerar o build para a raiz do domínio, execute na pasta `frontend`:

```bash
npm ci
npm run build -- --base-href /
```

O build gera `frontend/dist/frontend/browser/`. A regra em [`frontend/public/.htaccess`](frontend/public/.htaccess) encaminha acessos diretos a rotas do Angular, como `/quiz` e `/postagens`, ao `index.html`.

O repositório também mantém um [workflow separado para GitHub Pages](.github/workflows/deploy-pages.yml), com a configuração de caminho desse ambiente.

### API no Render

O Render executa o Django a partir da pasta `backend`. O [`render.yaml`](render.yaml) documenta os comandos do serviço. A conexão de produção com o PostgreSQL e o Storage do Supabase é configurada nas variáveis de ambiente do serviço no Render.

O comando de build instala as dependências e aplica as migrações:

```bash
pip install -r requirements.txt && python manage.py migrate
```

O serviço inicia com:

```bash
gunicorn config.wsgi:application
```

A publicação do frontend e a implantação do backend são processos separados.

## Configuração do ambiente

As credenciais do Django, do PostgreSQL, do Storage e do Clerk ficam nas variáveis de ambiente da API no Render. O build Angular usa a `CLERK_PUBLISHABLE_KEY`, que é a chave pública do Clerk.

| Variável | Finalidade |
| --- | --- |
| `DJANGO_SECRET_KEY` | Chave secreta do Django |
| `DEBUG` | Usar `False` em produção |
| `ALLOWED_HOSTS` | Hosts autorizados a acessar o Django |
| `CORS_ALLOWED_ORIGINS` | Origens autorizadas a consultar a API pelo navegador, incluindo `https://cidadanianaescola.com` |
| `DB_ENGINE` | Usar `postgresql` para habilitar esse banco |
| `DB_NAME` | Nome do banco |
| `DB_USER` | Usuário do banco |
| `DB_PASSWORD` | Senha do banco |
| `DB_HOST` | Endereço do banco |
| `DB_PORT` | Porta do banco |
| `MEDIA_S3_BUCKET`, `MEDIA_S3_ENDPOINT`, `MEDIA_S3_REGION` | Bucket de mídias e conexão com o Supabase Storage |
| `MEDIA_S3_ACCESS_KEY`, `MEDIA_S3_SECRET_KEY` | Credenciais usadas pelo Django para acessar os arquivos |
| `MEDIA_ROOT` | Pasta de uploads quando a aplicação usa armazenamento local |
| `CLERK_ENABLED`, `CLERK_ISSUER`, `CLERK_AUTHORIZED_PARTIES` | Ativação e validação das sessões do Clerk na API |
| `CLERK_SECRET_KEY` | Chave privada do Clerk usada pelo backend |
| `LEGACY_AUTH_ENABLED` | Controle dos endpoints legados de autenticação do Django |
| `GEMINI_API_KEY` | Chave da integração com Gemini |
| `GEMINI_MODEL` | Identificador do modelo compatível com a integração |

Guarde credenciais em variáveis de ambiente e mantenha arquivos `.env`, bancos locais e uploads fora do Git. Quando o Gemini estiver indisponível, o desafio diário usa o banco educativo de reserva.

Consulte [docs/QUIZ.md](docs/QUIZ.md) para os detalhes de configuração.

## Fotos, vídeos e armazenamento

| Uso | Formatos aceitos | Limite |
| --- | --- | --- |
| Fotos de publicações | JPG, JPEG, JFIF, PNG e WEBP | 20 MB |
| Vídeos de publicações | MP4, WEBM e MOV | 20 MB |
| Foto de perfil | JPG, JPEG, JFIF, PNG e WEBP | 5 MB |

Os arquivos são enviados por `multipart/form-data`, com validação no backend.

- Publicações usam o campo `media_file`.
- Fotos de perfil usam o campo `avatar_file`.
- Publicações antigas com mídia por URL continuam compatíveis.
- Em desenvolvimento, os arquivos podem ficar em `MEDIA_ROOT`, por padrão `backend/media`.
- Em produção, as mídias enviadas ficam no Supabase Storage. O PostgreSQL guarda a referência ao arquivo.
- A reprodução dos vídeos depende do suporte do navegador ao codec utilizado.

## Manutenção do site

- **Publicação.** O código fica no GitHub. As telas são compiladas e publicadas na Hostinger. Mudanças na API são implantadas no Render, onde o Django aplica as migrações do banco.
- **Disponibilidade.** Uma automação no Codex verifica de hora em hora se a página do quiz entrega o HTML do Angular e se o endpoint `/api/quiz/temas/` entrega JSON.
- **Recuperação.** O backup precisa cobrir tanto o PostgreSQL quanto o bucket de fotos e vídeos. A exportação e a restauração foram testadas com dados de exemplo. A primeira cópia de produção e seu agendamento estão pendentes.

## Guias do projeto

| Documento | Conteúdo |
| --- | --- |
| [Design system](docs/DESIGN_SYSTEM.md) | Tokens, componentes visuais, responsividade e acessibilidade |
| [Redesign](docs/REDESIGN.md) | Etapas, arquivos alterados, verificações e limites da validação |
| [Assets visuais](docs/ASSETS_VISUAIS.md) | Origem das imagens, otimizações e prompts utilizados |
| [Quiz e login Google](docs/QUIZ.md) | Regras, endpoints e integrações externas |
| [Backend](docs/BACKEND.md) | Estrutura e funcionamento da API |
| [Banco de dados](docs/DATABASE.md) | Organização dos dados |
| [Código comentado](docs/CODIGO_COMENTADO.md) | Guia de leitura do código |

## Próximas melhorias

- Validação de ponta a ponta do cadastro e login em produção com contas novas.
- Configuração do aplicativo LinkedIn no Clerk e teste do fluxo de login.
- Primeira cópia de produção, restauração em ambiente separado e rotina periódica de backups.
- Paginação e carregamento progressivo das publicações.
- Respostas encadeadas aos comentários.
- Notificações de interações.
- Publicação da fila administrativa para acompanhar e resolver denúncias.
- Ampliação dos testes automatizados de ponta a ponta.
- Evolução da acessibilidade e revisão pedagógica dos conteúdos.

## Equipe e contexto acadêmico

Projeto de extensão universitária desenvolvido pela equipe **Código Cidadão**, formada por:

- Marcos Eduardo
- Pedro Henrique
- Guilherme Araujo
- Lauro Vitor
- Caua Vitor

A equipe reúne tecnologia e educação para apoiar a formação cidadã.

Os conteúdos da plataforma têm finalidade informativa e educativa.

---

<div align="center">

**Código Cidadão** · [cidadanianaescola.com](https://cidadanianaescola.com/)

</div>

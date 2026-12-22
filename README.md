# PromptMAP API

API backend do **PromptMAP**, uma plataforma colaborativa para compartilhamento, descoberta e organização de prompts de inteligência artificial. A aplicação fornece os dados e operações usados pelo [frontend em Vue.js](https://github.com/CaioTarso/promptmap-frontend).

## Funcionalidades

- Cadastro, login e logout de usuários com autenticação JWT.
- Consulta e atualização do perfil do usuário autenticado.
- Criação, edição, remoção e consulta de prompts.
- Classificação de prompts por tipo: documento, imagem, código ou vídeo.
- Anexos de uma ou mais imagens aos prompts com Active Storage.
- Organização por tags, incluindo listagem e consulta de tags.
- Busca de prompts por título, descrição ou conteúdo; filtros por tag e tipo.
- Ordenação por mais recentes ou por popularidade (número de favoritos) e paginação.
- Favoritar e desfavoritar prompts, além de consultar a lista de favoritos.
- Comentários em prompts e respostas a comentários (até um nível de resposta).
- Curtidas e remoção de curtidas em comentários.
- Contadores de favoritos, comentários e curtidas nas respostas da API.

As rotas da API ficam sob `/api/v1` e exigem autenticação, exceto pelo endpoint de verificação de saúde `/up`.

## Tecnologias

- Ruby on Rails 8.1, em modo API
- SQLite com Active Record
- Devise e Devise JWT para autenticação
- Active Storage para anexos
- Pagy para paginação
- Active Model Serializers para serialização JSON
- Rack CORS para permitir integração com o frontend

## Requisitos

- Ruby 3.3.5 (conforme o Dockerfile)
- Bundler
- SQLite 3

## Como executar localmente

Instale as dependências, prepare o banco de dados e inicie o servidor:

```bash
bundle install
bin/rails db:prepare
bin/rails server
```

A API ficará disponível em `http://localhost:3000`. O CORS está configurado para aceitar, por padrão, o frontend em `http://localhost:5173`.

Também é possível preparar o ambiente com `bin/setup` (que instala dependências e prepara o banco) e iniciar o processo de desenvolvimento com `bin/dev`.

## Autenticação

O cadastro e o login recebem dados aninhados em `user`. O login retorna um token JWT; envie-o nas chamadas autenticadas no cabeçalho `Authorization: Bearer <token>`. O token expira em 24 horas. O logout invalida o token atual.

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/api/v1/signup` | Criar conta |
| `POST` | `/api/v1/login` | Entrar e obter token JWT |
| `DELETE` | `/api/v1/logout` | Encerrar sessão |
| `GET` | `/api/v1/me` | Consultar perfil autenticado |
| `PATCH` | `/api/v1/me` | Atualizar perfil autenticado |

Exemplo de cadastro:

```json
{
  "user": {
    "name": "Ana",
    "email": "ana@example.com",
    "password": "senha-segura",
    "password_confirmation": "senha-segura"
  }
}
```

## Principais endpoints

Todos os endpoints abaixo pertencem ao prefixo `/api/v1` e requerem autenticação.

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/prompts` | Listar, buscar, filtrar e ordenar prompts |
| `POST` | `/prompts` | Criar prompt |
| `GET` | `/prompts/:id` | Consultar prompt |
| `PATCH` / `PUT` | `/prompts/:id` | Atualizar prompt próprio |
| `DELETE` | `/prompts/:id` | Excluir prompt próprio |
| `GET` | `/me/prompts` | Listar prompts próprios |
| `GET` | `/me/favorites` | Listar prompts favoritados |
| `POST` / `DELETE` | `/prompts/:prompt_id/favorite` | Favoritar ou desfavoritar prompt |
| `GET` / `POST` | `/prompts/:prompt_id/comments` | Listar comentários ou criar comentário/resposta |
| `GET` | `/comments/:id` | Consultar comentário |
| `PATCH` / `PUT` / `DELETE` | `/comments/:id` | Editar ou excluir comentário próprio |
| `POST` / `DELETE` | `/comments/:comment_id/like` | Curtir ou remover curtida de comentário |
| `GET` | `/tags` | Listar tags |
| `GET` | `/tags/:id` | Consultar tag |

Na listagem de prompts, os parâmetros disponíveis incluem `search`, `tag`, `prompt_type`, `sort` e `per_page`. Use `sort=popular` para ordenar pelo total de favoritos; sem esse valor, a ordenação é por data de criação, da mais recente para a mais antiga. A paginação retorna os dados em `data` e metadados em `pagination`.

Para criar ou atualizar um prompt, envie os atributos dentro de `prompt`. Os campos aceitos são `title`, `description`, `content`, `prompt_type`, `tag_names` e anexos `image` ou `images`.

## Banco de dados e arquivos

O ambiente de desenvolvimento usa SQLite em `storage/development.sqlite3`. Execute `bin/rails db:prepare` para criar/preparar o banco e aplicar as migrações. O Active Storage usa armazenamento local em desenvolvimento e testes; a configuração para produção pode ser ajustada em `config/storage.yml`.

## Testes

Os testes de modelos, controllers e serializers ficam em `test/`. Para executar a suíte:

```bash
bin/rails test
```


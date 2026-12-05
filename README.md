# Epa2026

Aplicação web desenvolvida como projeto de estudo. O sistema reúne fluxo de cadastro, autenticação, verificação de e-mail e gerenciamento de fila.

## Tecnologias

- PHP 8.1 ou superior
- PostgreSQL
- PDO
- Composer
- PHPMailer
- PHP dotenv

## Estrutura principal

- `backend/config/`: configurações de conexão e envio de e-mail.
- `backend/dao/`: operações de acesso aos dados.
- `backend/migrations/`: scripts de alteração do banco.
- `backend/scripts/`: scripts auxiliares.
- `frontend/`: recursos da interface.
- `cadastrar.html`, `login.html` e `telaverificacao.html`: páginas do fluxo de conta.
- `.env.example`: modelo de variáveis de ambiente.
- `composer.json`: dependências PHP.

## Configuração

### Requisitos

Instale PHP 8.1 ou superior com a extensão PDO PostgreSQL habilitada, Composer e PostgreSQL.

### Dependências

Na raiz do projeto, execute:

```bash
composer install
```

### Variáveis de ambiente

Copie `.env.example` para `.env` e preencha os dados do ambiente:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=nome_do_banco
DB_USER=usuario_do_banco
DB_PASS=

GMAIL_USER=
GMAIL_APP_PASSWORD=
```

Para o envio de códigos de verificação com Gmail, utilize uma senha de app. Não publique o arquivo `.env` nem credenciais reais.

### Banco de dados

Crie o banco PostgreSQL e prepare as tabelas exigidas pela aplicação antes de iniciar o servidor.

O repositório não contém uma migração inicial completa do banco. O script `backend/migrations/001_senha_varchar_255.sql` altera o tamanho da coluna `senha` em uma tabela `usuario` já existente; não cria toda a estrutura do sistema.

### Servidor local

Na raiz do projeto, execute:

```bash
php -S 127.0.0.1:8000 -t .
```

Acesse:

- [Cadastro](http://127.0.0.1:8000/cadastrar.html)
- [Login](http://127.0.0.1:8000/login.html)

Mantenha o PostgreSQL ativo e confira as configurações do arquivo `.env` caso a conexão ou o envio de e-mails apresente problemas.

## Estado do projeto

O projeto está em desenvolvimento. A preparação do banco pode exigir etapas adicionais conforme a versão do código e a estrutura local utilizada.

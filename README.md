# Lavarel Fullstack Generator

Starter kit e gerador de módulos CRUD para aplicações Laravel 10 e Vue 3. Um escopo em JSON descreve o módulo; templates `.lvt` produzem arquivos de backend e frontend em uma área de saída para revisão e integração manual.

[Documentação publicada](https://leonardo-matheus.github.io/Lavarel-Fullstack-Generator/)

## O que o projeto inclui

- API Laravel com autenticação via Sanctum;
- registro central de módulos e rotas CRUD dinâmicas;
- gerador por linha de comando baseado em escopos JSON;
- frontend Vue 3 com Quasar, Pinia e Naive UI;
- interface para editar escopos;
- módulos administrativos de usuários, papéis, permissões, metadados e notificações;
- componentes reutilizáveis de formulário, tabela e navegação.

## Fluxo do gerador

```text
generator/scopes/<escopo>.json
             +
generator/template/{api,ui}/*.lvt
             ↓
php artisan Lavarel-generate --scope=<escopo>
             ↓
generator/output/<escopo>{Model,Model_H,Migration,Controller,Repository,UI}
             ↓
revisão e integração manual na aplicação
```

Na implementação atual, o comando gera:

- model, model auxiliar, migration, controller e repository para a API;
- páginas de listagem, formulário e detalhe para a UI;
- arquivo Markdown com requisitos derivados do escopo.

## Arquitetura e decisões observáveis

- **Escopos declarativos:** entidades, campos e relações ficam em JSON. Isso torna a entrada do gerador inspecionável e versionável, mas exige manter o schema aceito pelo serviço.
- **Templates separados do código gerado:** arquivos `.lvt` concentram o formato da saída. Alterações nos templates afetam gerações futuras e precisam ser verificadas contra os componentes existentes.
- **Saída intermediária:** os arquivos são gravados em `generator/output`, sem sobrescrever diretamente a aplicação. A integração passa a exigir revisão e cópia manual.
- **Registro central de módulos:** `config/lv_modules.php` define módulos e permite ao backend registrar rotas CRUD de forma uniforme. Adicionar um módulo requer sincronizar configuração, classes e interface.
- **Repositório compartilhado:** o trait `StandardRepo` concentra operações recorrentes de persistência. Isso reduz repetição, enquanto vincula módulos ao mesmo contrato de consulta e resposta.

## Stack

### Backend

- PHP 8.1 ou superior;
- Laravel 10;
- Laravel Sanctum;
- Composer;
- PHPUnit 10.

### Frontend

- Vue 3 e Quasar CLI;
- Quasar 2;
- Pinia;
- Naive UI;
- Axios.

## Instalação local

### Backend

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

O `.env.example` está preparado para MySQL local com banco `laravel`. Ajuste conexão e credenciais antes de executar as migrations.

### Frontend

```bash
cd ui
npm install
npx quasar dev
```

## Gerar um módulo

Use um escopo existente em `generator/scopes`:

```bash
php artisan Lavarel-generate --scope=base
```

A opção curta também está disponível:

```bash
php artisan Lavarel-generate --s=base
```

Revise os arquivos em `generator/output` antes de integrá-los ao backend ou ao frontend. Os exemplos de escopo no repositório servem como referência do formato esperado.

## API modular

Os módulos habilitados em `config/lv_modules.php` recebem rotas padronizadas para listar, consultar, criar, atualizar, excluir logicamente e restaurar registros. As rotas de módulo ficam sob autenticação Sanctum.

A interface de gerenciamento de escopos expõe endpoints próprios para ler e gravar as definições JSON. Ela deve ser usada em ambiente controlado de desenvolvimento, pois altera os artefatos de entrada do gerador.

## Build e implantação da interface

O repositório contém o comando Artisan `Lavarel-deploy`, responsável por copiar o build da UI para a aplicação Laravel e preparar a rota correspondente. Gere o frontend antes de executá-lo:

```bash
cd ui
npx quasar build
cd ..
php artisan Lavarel-deploy
```

Revise o resultado no diretório `public` e a configuração de rota antes da publicação.

## Testes e qualidade

```bash
php artisan test
```

A suíte versionada contém apenas os testes de exemplo criados pelo Laravel e não cobre o comportamento do gerador, o registro dinâmico de módulos ou os fluxos CRUD.

No frontend:

```bash
cd ui
npm run lint
npm run format
```

O script `npm test` atual é apenas um placeholder e não executa testes.

## Limitações atuais

- a saída do gerador requer integração manual;
- não há validação automatizada cobrindo o código gerado;
- os escopos são editáveis por endpoints da aplicação e pressupõem um ambiente de desenvolvimento controlado;
- dados e contas criados pelo seeder são exemplos e devem ser revistos antes de qualquer uso fora do ambiente local;
- o frontend combina Quasar e Naive UI, ampliando a superfície de dependências e estilos a manter.

## Autoria e licença

Desenvolvido por [Leonardo Matheus](https://github.com/leonardo-matheus).

O `composer.json` declara licença MIT. O repositório ainda não contém um arquivo `LICENSE` com os termos completos.

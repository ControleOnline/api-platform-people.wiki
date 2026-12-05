# api-platform-people

<p align="center">
  <img src="https://www.controleonline.com/wp-content/uploads/2018/09/logo_cc_sembranco.svg" alt="Controle Online" width="320" />
</p>

<p align="center">
  <a href="https://www.controleonline.com/">
    <img src="https://img.shields.io/badge/Site%20institucional-controleonline.com.br-0B6B3A?style=for-the-badge" alt="Site institucional" />
  </a>
  <a href="https://github.com/sponsors/controleonline">
    <img src="https://img.shields.io/badge/Doa%C3%A7%C3%A3o-GitHub%20Sponsors-FF5E3A?style=for-the-badge" alt="Doação" />
  </a>
  <a href="https://github.com/ControleOnline/api-community/wiki">
    <img src="https://img.shields.io/badge/Api-Home-api%20platform%20people-5C4D7D?style=for-the-badge" alt="Api-Home" />
  </a>
  <a href="https://github.com/ControleOnline/app-community/wiki">
    <img src="https://img.shields.io/badge/App-Home-api%20platform%20people-2F855A?style=for-the-badge" alt="App-Home" />
  </a>
  <a href="https://ajuda.controleonline.com/">
    <img src="https://img.shields.io/badge/Documenta%C3%A7%C3%A3o%20para%20clientes-ajuda.controleonline.com-2F855A?style=for-the-badge" alt="Documentação para clientes" />
  </a>
</p>

## 💬 Comunidade de developers

Entre no grupo **Controle Online - Developers** no WhatsApp (comunidade Controle Online) para tirar dúvidas, trocar ideias e contribuir: **[entrar no grupo](https://chat.whatsapp.com/EjMN2VQ8jnf2J02FYtzitq)**

## Objetivo

Home base da wiki tecnica do submodulo `api-platform-people`.

## Acesso rapido

| Destino | Link |
| --- | --- |
| Repositorio | https://github.com/ControleOnline/api-platform-people |
| Wiki principal | https://github.com/ControleOnline/api-community/wiki |
| Wiki complementar | https://github.com/ControleOnline/app-community/wiki |
| Documentação para clientes | https://ajuda.controleonline.com/ |
| read.me | https://read.me/ |
| Linkra | https://linkra.co/ |

## Padrão

1. logo institucional
2. botao de doacao e site
3. resumo do proposito do submodulo
4. links para a wiki principal e para a wiki complementar
5. contratos, integracoes e troubleshooting do proprio modulo

## Contexto

Esta pagina deve ser a porta de entrada do modulo. Quando o modulo precisar de detalhe funcional, a documentacao continua nesta wiki e nao no AGENTS.md.

## README migrado do repositorio

- [README](README)

## Documentação técnica (por categoria)

### Pessoas, clientes e vínculos

- [Fluxo de cadastro por finalidade](Cadastro-de-Pessoas) — cliente, fornecedor, vendedor, funcionário, empresa/contato e usuário como última etapa
- [People soft-delete schema](People-Soft-Delete-Schema) — colunas `deleted`/`deleted_at`, migration #83, link para runbook na API
- [Document — metadata `$vehicle`](Document-Vehicle-Metadata-Compatibility) — compatibilidade Doctrine / hotfix #88 (webhook iFood)
- [Cliente × Vendedor — vínculo e permissões](Cliente-Vendedor-Vinculo-e-Permissoes)
- [Cadastro de Pessoas, Contatos, Usuários e Vendedores](Cadastro-de-Pessoas-Contatos-Usuarios-e-Vendedores) — fluxo completo PF/PJ, contatos, User e salesman/sellers-client
- [People — preservação de capitalização (name/alias)](People-Name-Alias-Case)

### Módulos do mesmo fluxo

| Módulo | Wiki |
| --- | --- |
| `ui-crm` (entrada comercial) | https://github.com/ControleOnline/ui-crm/wiki |
| `ui-customers` (detalhe / aba Vendedores) | https://github.com/ControleOnline/ui-customers/wiki |
| `api-platform-people` (backend de vínculos) | https://github.com/ControleOnline/api-platform-people/wiki |
| App home | https://github.com/ControleOnline/app-community/wiki |

### Cadastro e acesso

- [Auto-cadastro (Create Account)](Auto-cadastro-Create-Account) — endpoint público `POST /create-account`, payload e fluxo people → users

## Documentação técnica (por categoria)

### Contratos de leitura

- [Leitura de colaboradores via peopleLink](Leitura-Colaboradores-PeopleLink) — filtros já existentes; sem delta na #981/#967

### Módulos do mesmo fluxo

| Módulo | Entrada |
| --- | --- |
| `ui-people` | https://github.com/ControleOnline/ui-people/wiki |
| `ui-customers` | https://github.com/ControleOnline/ui-customers/wiki |
| `ui-employee` | https://github.com/ControleOnline/ui-employee/wiki |
| App-Home | https://github.com/ControleOnline/app-community/wiki |

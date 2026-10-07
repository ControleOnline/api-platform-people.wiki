# Leitura de colaboradores via peopleLink

Sem delta de backend na trilha [app-community#981](https://github.com/ControleOnline/app-community/issues/981) / [#967](https://github.com/ControleOnline/app-community/issues/967). A coleção de pessoas já filtra por `peopleType` e `link.company` (e `link.linkType` quando o cliente envia).

Página canônica do fluxo de UI: [ui-people — lista de colaboradores](https://github.com/ControleOnline/ui-people/wiki/People-List-LinkType-Filters-Employees-Index).

## Contrato usado pela lista

| Filtro | Uso na regra de colaborador |
| --- | --- |
| `link.company` | IRI `/people/{currentCompany.id}` — não misturar outra empresa |
| `peopleType` | `F` — só pessoa física |
| `link.linkType` | Omitido quando a UI pede qualquer vínculo (`anyLinkType`). Presente nas demais listas de `People`. |

Este módulo não define a tela. Autorização de `people_link` permanece a existente; esta página não altera enforcement.

## Módulos relacionados

| Módulo | Entrada |
| --- | --- |
| `ui-people` | https://github.com/ControleOnline/ui-people/wiki |
| `ui-customers` | https://github.com/ControleOnline/ui-customers/wiki |
| `ui-employee` | https://github.com/ControleOnline/ui-employee/wiki |
| App-Home | https://github.com/ControleOnline/app-community/wiki |

# People soft-delete schema

Documentação do schema de soft-delete de `people` e do incidente **api-community#83**.

## Colunas

| Coluna | Tipo |
| --- | --- |
| `people.deleted` | `TINYINT(1) NOT NULL DEFAULT 0` |
| `people.deleted_at` | `DATETIME NULL` |

Migration canônica:

```text
DoctrineMigrations\People\Version20260820030000
```

Namespace **deve** permanecer `DoctrineMigrations\People` para ser descoberta por `doctrine_migrations.yaml` do parent (`api-community`).

## Runbook e detalhes

A página canônica (incidente, `ModuleVersionComparator`, comando de assert e smoke do webhook) está na wiki da API:

→ **[People soft-delete schema e discovery de migrations](https://github.com/ControleOnline/api-community/wiki/People-Soft-Delete-Schema)**

Cópia no Git do parent:  
[docs/technical/people-soft-delete-schema.md](https://github.com/ControleOnline/api-community/blob/master/docs/technical/people-soft-delete-schema.md)

## Papel deste módulo

`api-platform-people` é a **fonte** da migration e do mapeamento ORM de soft-delete. O parent `api-community` concentra o comparador de versões multi-módulo e o comando CLI de validação de schema por tenant.

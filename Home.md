Welcome to the mt_server_api wiki!

## Request  parameters

### GET list

Name | Required | Type | Notation
--- | --- | --- | ---
`fields` | optional | string\|array |\<field name> \| [\<field name>, \<field name>, ...]
`filter` | optional | array | [\<field name>, [\<filter type>](#filter-types), \<value>]
`order` | optional  | string | \<field name>
`limit` | optional  | integer | \<value>
`offset` | optional  | integer | \<value>

### GET item

Name | Required | Type | Notation
--- | --- | --- | ---
`fields` | optional | string\|array |\<field name> \| [\<field name>, \<field name>, ...]

### More

#### Filter types

Supported filter types

Type | Description
--- | ---
= | equal
LIKE | like
< | less
<= | less or equal
> | greater
>= | greater or equal

## Response header parameters

### GET list

Name | Type | Description
--- | --- | --- | ---
`Content-Type` | string | Content type (e.g. "application/json")
`X-Total-Count` | integer | Total number of elements

### GET item

Name | Type | Description
--- | --- | --- | ---
`Content-Type` | string | Content type (e.g. "application/json")
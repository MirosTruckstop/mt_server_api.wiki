Welcome to the mt_server_api wiki!

## Request  parameters

### GET list

Name | Required | Type | Notation
--- | --- | --- | ---
`fields` | optional | string\|array |\<field name> \| [\<field name>, \<field name>, ...]
`filter` | optional | array | [[\<filter type>](#filter-types), \<field name>, \<value>]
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
`X-Total-Count` | integer | Total number of elements
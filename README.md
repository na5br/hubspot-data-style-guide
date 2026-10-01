# NA5 HubSpot Data Style Guide

Uma abordagem consistente para nomenclatura e modelagem de dados no HubSpot.

> **Status:** convenções em uso nos projetos da NA5.  
> **Idioma oficial:** português brasileiro.

## Sumário

1. [Objetivo](#objetivo)
2. [Conceitos](#conceitos)
3. [Idioma e localização](#idioma-e-localização)
4. [Convenções de nomenclatura](#convenções-de-nomenclatura)
5. [Opções das propriedades](#opções-das-propriedades)
6. [Padrões para arquivos de importação](#padrões-para-arquivos-de-importação)
7. [Uso com ferramentas de inteligência artificial](#uso-com-ferramentas-de-inteligência-artificial)
8. [Adaptações por projeto](#adaptações-por-projeto)
9. [Manutenção](#manutenção)
10. [Licença](#licença)

## Objetivo

Este guia reúne as convenções adotadas pela NA5 para melhorar a consistência, a legibilidade, a integração e a governança dos dados em projetos HubSpot.

As regras devem ser avaliadas em conjunto com o contexto e a governança de cada cliente. Requisitos corporativos ou técnicos documentados para um projeto podem prevalecer sobre as recomendações gerais deste guia.

## Conceitos

### Label e internal name

Toda propriedade do HubSpot possui um **rótulo (`label`)** e um **nome interno (`internal name`)**:

- o `label` é o nome apresentado aos usuários no HubSpot;
- o `internal name` é o identificador técnico utilizado em APIs, integrações e arquivos de importação.

Depois que uma propriedade é criada, seu `label` pode ser alterado. O `internal name` deve ser considerado permanente.

### Label e valor interno das opções

Em propriedades de seleção, cada opção também possui:

- um rótulo apresentado aos usuários;
- um valor interno utilizado tecnicamente pelo HubSpot e por integrações.

Alterar ou traduzir o rótulo não deve alterar o valor interno da opção.

## Idioma e localização

### Idioma oficial do projeto

O português brasileiro (`pt-BR`) é o padrão inicial para projetos da NA5 voltados a operações brasileiras.

Quando o cliente possuir um padrão corporativo global, uma arquitetura internacional ou integrações que exijam outro idioma, o idioma dos nomes internos deverá ser definido no início do projeto e registrado no Dicionário de Dados.

Um projeto não deve misturar nomes internos em português e inglês sem uma justificativa técnica ou corporativa documentada.

### Traduções em contas Enterprise

Contas HubSpot Enterprise utilizadas por usuários de diferentes idiomas podem receber traduções para conteúdos personalizados do CRM.

As traduções modificam os textos apresentados aos usuários, como labels de propriedades e opções. Os nomes e valores internos permanecem inalterados em todos os idiomas e continuam sendo utilizados em APIs, integrações e arquivos de importação.

| Elemento | Português | Tradução para inglês | Valor interno |
| --- | --- | --- | --- |
| Propriedade | Tipo de estoque | Inventory type | `tipo_estoque` |
| Opção | Disponível | Available | `disponivel` |
| Opção | Indisponível | Unavailable | `indisponivel` |

A HubSpot disponibiliza um arquivo para exportação, preenchimento e posterior importação das traduções em **Gerenciamento de Dados → Traduções**. Depois de ativadas, as traduções são exibidas conforme o idioma configurado por cada usuário.

Propriedades padrão são traduzidas automaticamente pela HubSpot e não aceitam traduções personalizadas. De acordo com a documentação atual da plataforma, traduções personalizadas não são suportadas para itens de linha.

Referência: [Traduzir conteúdo personalizado do CRM](https://knowledge.hubspot.com/object-settings/translate-custom-crm-content).

## Convenções de nomenclatura

### Use `snake_case` nos nomes internos

Os nomes internos devem utilizar letras minúsculas, com as palavras separadas por sublinhado (`_`).

```text
// Evite
tipoDeEstoque
Tipo_Estoque
tipo estoque

// Prefira
tipo_estoque
```

### Use o singular

O nome interno deve ser escrito no singular quando a propriedade armazenar um único valor.

```text
// Evite
tipos_estoque

// Prefira
tipo_estoque
```

Para propriedades de seleção múltipla, o nome interno deve ser escrito no plural para indicar que o campo pode conter um conjunto de valores.

```text
// Seleção única
tipo_estoque

// Seleção múltipla
tipos_estoque
```

### Use português brasileiro por padrão

Nos projetos que adotam português brasileiro, os nomes internos devem ser definidos nesse idioma.

```text
// Evite misturar idiomas
inventory_type
data_expiration

// Prefira
tipo_estoque
data_vencimento
```

### Evite palavras desnecessárias

Não utilize artigos, preposições ou outras palavras auxiliares quando puderem ser removidas sem alterar ou tornar ambíguo o significado.

```text
// Evite
tipo_de_estoque
data_de_vencimento

// Prefira
tipo_estoque
data_vencimento
```

Em projetos que adotam inglês, aplique o mesmo princípio às *stop words* desnecessárias:

```text
// Evite
type_of_inventory
date_of_expiration

// Prefira
inventory_type
expiration_date
```

Palavras auxiliares podem ser mantidas quando comunicarem uma condição relevante, especialmente em propriedades booleanas:

```text
is_active
has_consent
can_purchase
```

## Opções das propriedades

O rótulo de uma opção deve ser legível para o usuário. Seu valor interno deve ser estável e adequado para utilização em integrações.

| Label | Valor interno |
| --- | --- |
| Aguardando abastecimento | `aguardando_abastecimento` |
| Bloqueio financeiro | `bloqueio_financeiro` |
| Liberado manualmente | `liberado_manual` |

Os valores internos não devem ser alterados apenas para acompanhar mudanças de redação ou tradução dos labels.

## Padrões para arquivos de importação

Os cabeçalhos e valores dos arquivos de importação devem ser preparados para reduzir ambiguidades e facilitar o mapeamento das colunas para as propriedades correspondentes no HubSpot.

### Contatos

#### Nome e sobrenome

Nas importações de contatos, o nome e o sobrenome devem ser informados em colunas separadas:

- `firstname`: nome ou nomes próprios;
- `lastname`: sobrenome ou sobrenomes.

O nome completo não deve ser concentrado em uma única coluna nem informado integralmente em `firstname`.

```text
// Evite
firstname
Maria Clara Silva Souza

// Prefira
firstname    | lastname
Maria Clara | Silva Souza
```

Quando o arquivo de origem possuir apenas o nome completo, a separação deverá ser validada pelo cliente antes da importação. A separação automática sem validação não é recomendada devido à existência de nomes e sobrenomes compostos.

#### Telefones

Os números de telefone devem ser informados no padrão [E.164](https://www.twilio.com/docs/glossary/what-e164), iniciando com `+`, seguido pelo código do país, código de área e número do telefone.

Não utilize espaços, parênteses ou hifens.

```text
// Evite
(11) 99999-9999
11 99999-9999
5511999999999

// Prefira
+5511999999999
```

### Proprietários dos registros

Nas colunas destinadas à atribuição de proprietários, utilize o email do usuário correspondente no HubSpot.

Embora a HubSpot permita utilizar o nome ou o email do proprietário em uma importação, a NA5 adota o email para evitar ambiguidades entre usuários com nomes iguais.

```text
// Evite
João Silva
João

// Prefira
joao.silva@empresa.com.br
```

A coluna deve ser mapeada para a propriedade de proprietário do objeto correspondente, como Proprietário do contato, Proprietário da empresa, Proprietário do negócio ou Proprietário do ticket.

Referência: [Atribuir proprietários aos registros](https://knowledge.hubspot.com/records/how-to-set-a-record-owner).

## Uso com ferramentas de inteligência artificial

Pessoas e ferramentas de inteligência artificial podem aplicar estas convenções em códigos, bancos de dados, integrações, propriedades do HubSpot e projetos de clientes sem necessidade de atribuição.

A aplicação das convenções não exige a alteração da licença do projeto em que elas forem utilizadas.

A reprodução ou adaptação substancial deste documento deve atribuir o crédito à NA5 e observar a licença CC BY-SA 4.0.

Para fornecer uma versão objetiva destas regras ao ChatGPT, Claude, Cursor ou outra ferramenta, consulte [`AI-INSTRUCTIONS.md`](AI-INSTRUCTIONS.md).

## Adaptações por projeto

Este guia pode ser adaptado às necessidades de cada equipe ou cliente. Registre as exceções no Dicionário de Dados ou na documentação do projeto, indicando a regra adaptada, a justificativa e a convenção adotada.

Manter essas adaptações separadas do guia facilita a consulta às convenções da NA5 e a avaliação de futuras atualizações.

## Manutenção

Este guia é desenvolvido e mantido pela NA5, HubSpot Solutions Partner.

A versão atualizada está disponível no [repositório oficial da NA5](https://github.com/na5br/hubspot-data-style-guide).

## Licença

Este documento está licenciado sob a [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE).

Você pode compartilhar e adaptar este material, inclusive para fins comerciais, desde que atribua o crédito à NA5, indique eventuais alterações e distribua o material derivado sob a mesma licença.

© 2026 NA5

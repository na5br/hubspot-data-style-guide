# NA5 HubSpot Data Style Guide

Uma abordagem consistente para nomenclatura e modelagem de dados no HubSpot.

> **Status:** convenções em uso nos projetos da NA5.  
> **Idioma do guia:** português brasileiro.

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
- o `internal name` é o identificador técnico utilizado em APIs, integrações e como cabeçalho de coluna em arquivos de importação.

Depois que uma propriedade é criada, seu `label` pode ser alterado. O `internal name` deve ser considerado permanente.

### Label e valor interno das opções

Em propriedades de seleção, cada opção também possui:

- um rótulo apresentado aos usuários;
- um valor interno utilizado tecnicamente pelo HubSpot e por integrações.

Alterar ou traduzir o rótulo não deve alterar o valor interno da opção.

## Idioma e localização

### Idioma oficial do projeto

O padrão da NA5 para projetos em português brasileiro (`pt-BR`) é criar tanto os rótulos (`labels`) quanto os nomes internos (`internal names`) em português.

O projeto pode adotar outro padrão, como rótulos e nomes internos em inglês, ou rótulos em português e nomes internos em inglês. Defina o idioma dos rótulos e dos nomes internos conforme as necessidades da organização no início do projeto e registre a escolha no Dicionário de Dados.

Um projeto não deve misturar nomes internos em português e inglês sem uma justificativa técnica ou corporativa documentada.

Este guia está escrito em português brasileiro, mas suas convenções também se aplicam a projetos em outros idiomas. Os exemplos abaixo mostram alternativas conforme o idioma escolhido:

| Padrão adotado no projeto | Rótulo | Nome interno |
| --- | --- | --- |
| Ambos em português (padrão NA5 para projetos em português) | Número da inscrição | `numero_inscricao` |
| Ambos em inglês | Registration number | `registration_number` |
| Rótulo em português e nome interno em inglês | Número da inscrição | `registration_number` |

Adote o par de rótulo e nome interno correspondente ao padrão definido para o projeto. Estas convenções orientam a criação de propriedades personalizadas; preserve os identificadores das propriedades padrão e das propriedades já utilizadas em integrações.

### Traduções em contas Enterprise

Em projetos multilíngues, registre o idioma original dos rótulos e o idioma dos nomes internos, que podem ser diferentes. As traduções dos rótulos para os demais idiomas são uma etapa posterior e preservam os identificadores definidos na criação.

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

Os nomes internos devem utilizar letras minúsculas sem acentos ou cedilha, com as palavras separadas por sublinhado (`_`). Use algarismos quando fizerem parte do significado do campo. Não utilize espaços nem outros caracteres especiais.

Ao preparar os identificadores, remova espaços e quebras de linha nas extremidades e evite sublinhados duplicados. Verifique se a normalização não gera nomes iguais para propriedades diferentes do mesmo objeto ou valores iguais para opções diferentes da mesma propriedade.

```text
// Evite
tipoDeEstoque
Tipo_Estoque
tipo estoque

// Prefira
tipo_estoque
```

### Mantenha o nome interno próximo do rótulo

Prefira nomes internos próximos do texto do rótulo, respeitando o idioma definido para cada um e as regras de normalização. Essa correspondência facilita identificar propriedades nas buscas e nos códigos de integração.

Remova palavras auxiliares dispensáveis e prefira preservar os termos que identificam o conceito. Por exemplo, para **Valor mensal da assinatura**, a primeira escolha é `valor_mensal_assinatura`.

Como boa prática, avalie se é possível encurtar nomes internos longos, inclusive omitindo termos relevantes já suficientemente representados pelo contexto. Essa é uma recomendação de avaliação, não uma exigência de encurtamento. Só adote a forma reduzida se ela continuar clara nas buscas e integrações e não causar ambiguidade ou colisão com outros identificadores.

Por exemplo, em um contexto dedicado exclusivamente a assinaturas, `valor_mensal` pode ser uma alternativa a `valor_mensal_assinatura` se a equipe conseguir identificar seu significado com segurança. Registre a escolha no Dicionário de Dados e aplique-a consistentemente. Quando a redução prejudicar a compreensão, mantenha o nome completo.

Ao propor nomes, inclusive com ferramentas de IA, apresente primeiro o nome completo conforme o padrão do guia. Uma forma encurtada pode ser apresentada em seguida, identificada como **alternativa opcional** e acompanhada do contexto que permite a redução. Não apresente o nome encurtado como recomendação principal nem o adote automaticamente. A decisão final entre o padrão completo e a alternativa encurtada cabe ao humano responsável pelo projeto; a IA deve aguardar essa escolha antes de adotar a forma encurtada.

Prefira rótulos com palavras por extenso. Quando o comprimento prejudicar a leitura, o rótulo pode usar abreviações conhecidas, como **Qtd.** ou **Nº**. No nome interno, expanda abreviações comuns e substitua símbolos por palavras que expressem seu significado:

| Rótulo | Nome interno |
| --- | --- |
| Qtd. de participantes | `quantidade_participantes` |
| N. da inscrição | `numero_inscricao` |
| Nº da inscrição | `numero_inscricao` |
| Ø da embalagem | `diametro_embalagem` |
| Registration no. | `registration_number` |

Interprete a abreviação ou o símbolo no contexto antes de expandi-lo. Por exemplo, `n.` deve virar `numero` quando representar a palavra **número**. Siglas técnicas reconhecidas e unidades de medida seguem as orientações específicas abaixo.

### Una os componentes de termos com hífen

Nos nomes internos, remova o hífen de um termo composto e una seus componentes, sem inserir `_` entre eles. Aplique a mesma regra em português e inglês. As demais palavras do nome continuam separadas por `_`.

| Termo | Forma no nome interno | Exemplo de nome interno |
| --- | --- | --- |
| Log-in | `login` | `last_login_at` |
| Log-out | `logout` | `last_logout_at` |
| Opt-in | `optin` | `email_optin` |
| Opt-out | `optout` | `email_optout` |
| Pré-venda | `prevenda` | `data_prevenda` |
| Check-in | `checkin` | `checkin_date` |
| Follow-up | `followup` | `followup_status` |
| Sign-up | `signup` | `signup_source` |

```text
// Evite
opt_in
opt_out
pre_venda
follow_up_status

// Prefira
optin
optout
prevenda
followup_status
```

Essa normalização se aplica aos identificadores técnicos. Os rótulos mantêm a grafia adequada ao idioma, incluindo acentos e hífens, como em **Pré-venda** e **Opt-in**.

Nos novos identificadores que incluam códigos alfanuméricos, remova também o hífen que une as partes do código: **AB-123** → `ab123` e **Modelo AB-123** → `modelo_ab123`. Preserve o código original no rótulo quando necessário à sua identificação.

Antes de unir os componentes, verifique se isso cria ambiguidade ou colisão: se **AB-123** e **AB123** representarem códigos diferentes na origem, defina identificadores distintos e registre o mapeamento no Dicionário de Dados.

### Preserve números e interprete os separadores

Quando um número aparecer como elemento separado no nome do campo, mantenha-o separado das palavras por `_`. Não o una à palavra anterior ou seguinte. Preserve também os qualificadores que distinguem campos semelhantes e mantenha a mesma estrutura entre eles.

| Rótulo | Nome interno |
| --- | --- |
| Equipamento 1 — Altura | `equipamento_1_altura` |
| Equipamento 2 — Altura | `equipamento_2_altura` |
| Equipment 1 height | `equipment_1_height` |
| Modelo AB-123 | `modelo_ab123` |

Assim, **Equipamento 1 altura** não deve virar `equipamento1_altura` nem `equipamento_1altura`. O número só permanece unido às letras quando integra um código alfanumérico, como `ab123`, originalmente contínuo ou unido por hífen.

Interprete os demais separadores conforme sua função:

- travessões ou barras que apenas separam partes de um mesmo nome podem dar lugar a `_`, como em **Equipamento — Altura** → `equipamento_altura`;
- pontos que separam componentes de códigos ou versões podem dar lugar a `_`, como em **Versão 2.5** → `versao_2_5`;
- intervalos devem manter seu sentido, como em **Faixa 1-9** → `faixa_1_a_9`; não transforme `1-9` em `19`;
- símbolos de grandezas ou relações devem ser expressos por palavras quando sua remoção perder informação; não elimine automaticamente sinais, separadores decimais ou símbolos de unidades.

Para campos definidos por faixas, preserve palavras como **até**, **a** e **acima**, pois elas indicam o limite ou o intervalo. Expanda abreviações conforme o contexto: quando `5x` significar cinco parcelas, use `5_parcelas` no nome interno.

Em uma organização que define percentuais de reajuste conforme o prazo do contrato, os nomes completos recomendados seriam:

| Rótulo | Nome interno recomendado |
| --- | --- |
| Reajuste percentual — prazo do contrato até 5 meses | `reajuste_percentual_prazo_contrato_ate_5_meses` |
| Reajuste percentual — prazo do contrato de 6 a 8 meses | `reajuste_percentual_prazo_contrato_6_a_8_meses` |
| Reajuste percentual — prazo do contrato de 9 a 12 meses | `reajuste_percentual_prazo_contrato_9_a_12_meses` |
| Reajuste percentual — prazo do contrato acima de 12 meses | `reajuste_percentual_prazo_contrato_acima_12_meses` |

Nesses exemplos, cada campo armazena um único reajuste percentual. **Meses** permanece no plural porque expressa a unidade do prazo. As palavras **do** e **de** podem ser removidas, enquanto **até**, **a** e **acima** devem ser preservadas para manter o significado da faixa. A faixa **acima de 12 meses** exclui 12 e dá continuidade à faixa de 9 a 12 meses.

Depois de apresentar o padrão completo, a IA pode sugerir, por exemplo, `reajuste_percentual_ate_5_meses` como **alternativa opcional** a `reajuste_percentual_prazo_contrato_ate_5_meses`. A redução só é adequada se o contexto deixar claro que os meses se referem ao prazo do contrato, sem confusão com outros períodos. Se o humano responsável pelo projeto escolher essa alternativa, registre a decisão e aplique a mesma estrutura às demais faixas.

Essas regras normalizam identificadores, não os valores armazenados nos campos. Quando uma barra ou outro separador indicar alternativas ou reunir conceitos diferentes, defina primeiro o significado e a estrutura do campo no Dicionário de Dados.

### Prefira o singular e use o plural conforme o significado

Prefira o singular para conceitos individuais, preservando o plural necessário à gramática e ao significado. Essa orientação vale para rótulos, nomes internos e grupos de propriedades; não singularize palavras automaticamente.

O rótulo e o nome interno devem representar o mesmo conceito, com flexão coerente no idioma adotado para cada um.

Use o plural quando a propriedade permitir armazenar vários valores, como em uma seleção múltipla. Uma lista com várias opções que permite escolher apenas uma continua sendo uma seleção única e deve usar o singular. A nomenclatura reflete o que o campo pode armazenar, mesmo quando apenas um item estiver selecionado.

| Conteúdo do campo | Rótulo | Nome interno |
| --- | --- | --- |
| Um tipo de estoque | Tipo de estoque | `tipo_estoque` |
| Vários tipos de estoque | Tipos de estoque | `tipos_estoque` |
| Uma contagem de fornecedores, como `12` | Quantidade de fornecedores | `quantidade_fornecedores` |
| Uma contagem de revendedores, como `8` | Quantidade de revendedores | `quantidade_revendedores` |
| Um identificador de revendedor, como `R001` | Código do revendedor | `codigo_revendedor` |
| Vários identificadores de revendedores | Códigos dos revendedores | `codigos_revendedores` |

Em **Quantidade de fornecedores**, o conceito principal é uma quantidade, no singular; **fornecedores** permanece no plural porque indica o conjunto contado. Use `quantidade_fornecedores`, e não `quantidade_fornecedor` ou `quantidades_fornecedores`. O mesmo princípio vale para **Quantidade de revendedores**.

```text
// Evite: singularização automática do complemento
quantidade_participante

// Prefira: uma quantidade referente ao conjunto de participantes
quantidade_participantes
```

Prefira **Quantidade de revendedores** para contagens e **Código do revendedor** para identificadores. Isso evita a ambiguidade de **Número de revendedores**. Use **Códigos dos revendedores** apenas quando o campo representar vários identificadores, e não uma contagem.

O tipo técnico do campo não determina sozinho o singular ou o plural. Um campo de texto de linha única que contenha uma contagem continua representando uma única quantidade. Para novas propriedades de contagem, prefira um campo numérico. Se for necessário representar uma coleção em um campo de texto, documente sua estrutura e avalie se uma seleção múltipla ou uma associação representa melhor os dados.

Em inglês, preserve a construção natural do idioma:

| Rótulo | Nome interno | Significado |
| --- | --- | --- |
| Supplier count | `supplier_count` | Uma contagem de fornecedores |
| Reseller code | `reseller_code` | Um identificador de revendedor |
| Reseller codes | `reseller_codes` | Vários identificadores de revendedores |

Em `supplier_count`, `supplier` qualifica `count` e permanece no singular. Não reproduza mecanicamente o plural de `quantidade_fornecedores` na versão em inglês.

Nos grupos de propriedades, use a flexão que descreve o assunto: **Preferências de comunicação** → `preferencias_comunicacao` e **Endereço de cobrança** → `endereco_cobranca`. Um grupo reunir vários campos não exige que seu nome esteja no plural; esses campos podem descrever um único conceito.

### Respeite o idioma definido para o projeto

Nos projetos em português brasileiro, utilize rótulos e nomes internos em português conforme o padrão da NA5, salvo quando outro padrão estiver registrado no Dicionário de Dados. Quando o idioma definido para os nomes internos for português:

```text
// Evite misturar idiomas
inventory_type
data_expiration

// Prefira
tipo_estoque
data_vencimento
```

Quando o idioma definido para os nomes internos for inglês, mantenha as mesmas convenções de normalização, independentemente do idioma dos rótulos:

```text
registration_number
subscription_start_date
monthly_subscription_amount
email_optin
```

Mantenha siglas técnicas reconhecidas em minúsculas nos nomes internos, como `api` e `url`. Nos rótulos, preserve a grafia reconhecida, como **API** e **URL**. Essas siglas não precisam ser expandidas como abreviações comuns.

Termos estrangeiros consagrados no domínio podem ser mantidos quando sua tradução reduzir a clareza, como **Campanha de marketing** → `campanha_marketing`. Registre no Dicionário de Dados os termos adotados e use-os consistentemente. Essa exceção não autoriza misturar arbitrariamente idiomas nos demais termos do nome.

### Defina abreviações e unidades com o usuário final

O usuário final pode definir as adequações de nomenclatura necessárias ao projeto, incluindo a preferência por unidades abreviadas ou por extenso. Por exemplo, tanto `distancia_km` quanto `distancia_quilometros` são alternativas válidas para o rótulo **Distância (km)**. Registre a escolha no Dicionário de Dados e aplique-a de forma consistente aos campos equivalentes.

Prefira palavras por extenso quando uma abreviação puder gerar ambiguidade. Por exemplo, `duracao_minutos` distingue a unidade de tempo de `duracao_minima`, enquanto `duracao_min` pode representar ambos os sentidos. O rótulo pode manter a unidade abreviada para facilitar a leitura.

Quando a unidade fizer parte do nome da propriedade, mantenha-a ao final do nome interno, separada por `_`. Ao formar o nome interno, remova os parênteses usados no rótulo sem eliminar a unidade. Preserve sua escala e seu significado, inclusive quando escolher escrevê-la por extenso.

| Rótulo | Nome interno |
| --- | --- |
| Distância (km) | `distancia_km` ou `distancia_quilometros` |
| Distância (mi) | `distancia_milhas` |
| Duração (min) | `duracao_minutos` |
| Equipamento 1 — Altura (cm) | `equipamento_1_altura_cm` ou `equipamento_1_altura_centimetros` |
| Tempo de resposta (µs) | `tempo_resposta_microssegundos` |

Não remova um símbolo que altere a escala: **µs** representa microssegundos, e não segundos. Para campos que indiquem mais de uma unidade, registre o significado de cada uma e a ordem adotada; não concatene símbolos sem esclarecer a relação entre eles.

Essas escolhas devem ser feitas ao definir novos identificadores, preservando os nomes internos já existentes.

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

Palavras auxiliares devem ser preservadas quando sua remoção alterar o significado. Por exemplo, mantenha `up` em `followup` e `signup`. Elas também podem comunicar uma condição relevante, especialmente em propriedades booleanas:

```text
is_active
has_consent
can_purchase
```

Em listas de cidades ou localidades, preserve artigos, preposições e outras palavras que compõem o nome oficial. A regra de remover palavras auxiliares dispensáveis não se aplica a esses nomes; veja os exemplos em [Opções das propriedades](#opções-das-propriedades).

## Opções das propriedades

O rótulo de uma opção deve ser legível para o usuário. Seu valor interno deve ser estável e adequado para utilização em integrações.

Ao definir novos valores internos de opções, aplique as mesmas convenções de idioma e normalização dos nomes internos: letras minúsculas, separação por `_`, remoção de acentos, expansão de abreviações comuns, interpretação de símbolos e união dos componentes de termos com hífen. Por exemplo, o rótulo **Pré-venda** pode usar o valor interno `prevenda`.

Em opções de uma lista de cidades ou localidades, mantenha todas as palavras que integram o nome oficial, inclusive artigos e preposições. Normalize apenas a grafia do valor interno: **Rio de Janeiro** → `rio_de_janeiro` e **São José dos Campos** → `sao_jose_dos_campos`. Aplique o mesmo critério a nomes em inglês, como **Isle of Palms** (EUA) → `isle_of_palms` e **The Entrance North** (Austrália) → `the_entrance_north`. Preserve a grafia completa, com acentos quando houver, no rótulo.

Prefira valores internos próximos do texto do rótulo. Para **Pagamento mensal**, a primeira escolha é `pagamento_mensal`. A forma `mensal` também é aceitável quando o contexto da propriedade preserva o significado, mas deve ser uma escolha deliberada e consistente entre as opções, registrada no Dicionário de Dados.

| Label | Valor interno |
| --- | --- |
| Aguardando abastecimento | `aguardando_abastecimento` |
| Bloqueio financeiro | `bloqueio_financeiro` |
| Liberado manualmente | `liberado_manualmente` |
| Pagamento mensal | `pagamento_mensal` |
| Pagamento anual | `pagamento_anual` |
| 12 | `12` |

Opções cujo rótulo seja apenas um número podem manter a mesma representação no valor interno, como **12** → `12`, sem prefixos ou palavras adicionais. Isso não transforma a propriedade de seleção em um campo numérico. Preserve zeros à esquerda quando fizerem parte de um código e não altere valores existentes para uniformizar a apresentação.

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

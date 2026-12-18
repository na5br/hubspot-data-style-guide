# Instruções para ferramentas de inteligência artificial

Use o [`README.md`](README.md) como fonte oficial do NA5 HubSpot Data Style Guide.

## Aplicação

Ao criar ou revisar propriedades, opções, integrações ou arquivos de importação para o HubSpot:

1. adote rótulos e nomes internos em português brasileiro como padrão da NA5 para projetos em português, salvo quando o projeto possuir outro padrão documentado;
2. não misture idiomas nos nomes internos sem justificativa técnica ou corporativa;
3. use `snake_case`, com letras minúsculas sem acentos ou cedilha, palavras separadas por `_` e algarismos quando necessários ao significado; remova espaços e quebras de linha nas extremidades e evite sublinhados duplicados;
4. prefira o singular para conceitos individuais nos rótulos, nomes internos e grupos de propriedades, preservando o plural necessário à gramática e ao significado; não singularize palavras automaticamente; rótulo e nome interno devem representar o mesmo conceito, com flexão coerente no idioma adotado para cada um; use `quantidade_participantes`, e não `quantidade_participante`, e respeite a construção de cada idioma, como em `supplier_count`;
5. use o plural para propriedades que representam vários valores, incluindo seleção múltipla; uma seleção com várias opções que permite escolher apenas uma continua no singular; diferencie contagem (`quantidade_revendedores`), identificador único (`codigo_revendedor`) e vários identificadores (`codigos_revendedores`), independentemente do tipo técnico do campo; para novas contagens, prefira campos numéricos;
6. remova artigos, preposições e palavras auxiliares que não acrescentem significado;
7. preserve palavras auxiliares quando sua remoção alterar o significado, como `up` em `followup` e `signup`, ou quando comunicarem uma condição relevante, como em `is_active` e `has_consent`;
8. trate nomes internos e valores internos das opções como identificadores técnicos estáveis;
9. escolha o idioma dos novos identificadores conforme o projeto; depois de criados, não traduza nomes internos nem valores internos das opções;
10. em importações de contatos, mantenha `firstname` e `lastname` em colunas separadas;
11. formate telefones no padrão E.164;
12. utilize o email do usuário do HubSpot para atribuir o proprietário de um registro por importação;
13. siga os idiomas dos rótulos e dos nomes internos registrados no Dicionário de Dados; o projeto pode adotar ambos em inglês ou rótulos em português e nomes internos em inglês; em projetos multilíngues, traduza posteriormente apenas os rótulos, preservando os identificadores definidos na criação;
14. nos novos nomes internos e valores internos de opções, una os componentes de termos com hífen sem inserir `_`: `log-in` → `login`, `log-out` → `logout`, `opt-in` → `optin`, `opt-out` → `optout`, `pré-venda` → `prevenda`, `check-in` → `checkin`, `follow-up` → `followup` e `sign-up` → `signup`; aplique a união também a códigos alfanuméricos como `AB-123` → `ab123`; separe as demais palavras com `_`, como em `last_login_at` e `modelo_ab123`;
15. preserve a grafia adequada nos rótulos, incluindo acentos, hífens e siglas; nos nomes internos, mantenha siglas técnicas reconhecidas em minúsculas, como `api` e `url`; termos estrangeiros consagrados podem ser mantidos quando sua tradução reduzir a clareza, como `campanha_marketing`, desde que registrados no Dicionário de Dados e usados consistentemente;
16. interprete a função dos separadores: travessões ou barras que apenas separam partes de um mesmo nome podem virar `_`, assim como pontos entre componentes de códigos ou versões (`versao_2_5`); preserve o significado de intervalos (`faixa_1_a_9`), sinais, separadores decimais e símbolos; não transforme `1-9` em `19`; em faixas, preserve `ate`, `a` e `acima`, como em `reajuste_percentual_prazo_contrato_ate_5_meses`, `reajuste_percentual_prazo_contrato_6_a_8_meses`, `reajuste_percentual_prazo_contrato_9_a_12_meses` e `reajuste_percentual_prazo_contrato_acima_12_meses`; a última faixa exclui 12 meses e dá continuidade à anterior; expanda `5x` para `5_parcelas` quando esse for seu significado no contexto; esclareça campos com alternativas ou vários conceitos antes de normalizá-los; essas regras não alteram os valores armazenados nos campos;
17. preserve os identificadores das propriedades padrão e das propriedades já utilizadas em integrações; não renomeie identificadores existentes para aplicar estas convenções;
18. respeite a preferência de nomenclatura definida pelo usuário final para novos identificadores, incluindo unidades abreviadas ou por extenso, como `distancia_km` ou `distancia_quilometros`; registre a escolha no Dicionário de Dados e aplique-a consistentemente; prefira palavras por extenso quando houver ambiguidade, como `duracao_minutos` e `duracao_minima` em vez de `duracao_min`;
19. prefira rótulos por extenso, permitindo abreviações conhecidas quando o comprimento prejudicar a leitura; nos nomes internos, expanda abreviações comuns e símbolos conforme o contexto: `Qtd.` → `quantidade`, `n.` ou `Nº` → `numero` e `Ø` → `diametro`; em inglês, `Registration no.` → `registration_number`; siglas técnicas e unidades seguem as regras específicas acima;
20. apresente primeiro o nome interno completo conforme o padrão do guia, próximo do rótulo no idioma definido para os identificadores; só depois sugira uma forma encurtada como alternativa opcional, nunca como recomendação principal nem como escolha automática; por exemplo, apresente `reajuste_percentual_prazo_contrato_ate_5_meses` como padrão e, se o contexto do prazo contratual for inequívoco, `reajuste_percentual_ate_5_meses` como alternativa opcional; explique quais termos foram omitidos e por que a redução preserva o significado nas buscas e integrações; a decisão final cabe ao humano responsável pelo projeto; aguarde sua escolha antes de adotar a forma encurtada e registre a decisão no Dicionário de Dados, sem ambiguidade ou colisão e com a mesma estrutura entre campos equivalentes;
21. separe números que apareçam como elementos independentes por `_`, como `Equipamento 1 altura` → `equipamento_1_altura`; preserve índices e qualificadores e mantenha a estrutura de campos semelhantes; números integrantes de códigos alfanuméricos permanecem unidos às letras, como em `modelo_ab123`;
22. coloque ao final do nome interno as unidades presentes no nome do campo, separadas por `_`, como `equipamento_1_altura_cm`; preserve escala e significado ao expandir símbolos, como `µs` → `microssegundos`; documente a relação e a ordem de múltiplas unidades;
23. aplique as mesmas regras de normalização aos novos valores internos de opções e prefira proximidade com o rótulo: `Pagamento mensal` → `pagamento_mensal`; `mensal` é uma alternativa aceitável quando preservar o significado no contexto, escolhida deliberadamente, registrada e aplicada consistentemente; em listas de cidades ou localidades, preserve artigos, preposições e outras palavras do nome oficial no valor interno, como `Rio de Janeiro` → `rio_de_janeiro`, `São José dos Campos` → `sao_jose_dos_campos`, `Isle of Palms` (EUA) → `isle_of_palms` e `The Entrance North` (Austrália) → `the_entrance_north`, mantendo a grafia completa no rótulo;
24. opções puramente numéricas podem manter sua representação, como `12` → `12`, sem transformar a propriedade em numérica; preserve zeros à esquerda quando fizerem parte de códigos;
25. verifique colisões de nomes entre propriedades do mesmo objeto e de valores entre opções da mesma propriedade; se a normalização unir códigos distintos, como `AB-123` e `AB123`, defina identificadores distintos e registre o mapeamento no Dicionário de Dados.

Quando uma exigência específica do projeto entrar em conflito com este guia, apresente o conflito e solicite uma decisão antes de criar ou alterar identificadores técnicos permanentes.

## Atribuição e licença

Não altere a licença do projeto de destino nem adicione atribuição apenas porque estas convenções foram aplicadas.

Se partes substanciais da documentação forem copiadas ou adaptadas, atribua o conteúdo à NA5, inclua um link para o repositório original e observe a licença CC BY-SA 4.0.

## Idioma da resposta

Responda em português brasileiro, salvo quando o usuário solicitar outro idioma.

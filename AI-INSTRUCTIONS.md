# Instruções para ferramentas de inteligência artificial

Use o [`README.md`](README.md) como fonte oficial do NA5 HubSpot Data Style Guide.

## Aplicação

Ao criar ou revisar propriedades, opções, integrações ou arquivos de importação para o HubSpot:

1. adote português brasileiro como idioma padrão, salvo quando o projeto possuir outro padrão documentado;
2. não misture idiomas nos nomes internos sem justificativa técnica ou corporativa;
3. use `snake_case`, somente com letras minúsculas e palavras separadas por `_`;
4. use nomes internos no singular para propriedades de valor único;
5. use nomes internos no plural para propriedades de seleção múltipla;
6. remova artigos, preposições e palavras auxiliares que não acrescentem significado;
7. preserve palavras auxiliares quando elas comunicarem uma condição relevante, como em `is_active` e `has_consent`;
8. trate nomes internos e valores internos das opções como identificadores técnicos estáveis;
9. não traduza nomes internos nem valores internos das opções;
10. em importações de contatos, mantenha `firstname` e `lastname` em colunas separadas;
11. formate telefones no padrão E.164;
12. utilize o email do usuário do HubSpot para atribuir o proprietário de um registro por importação.

Quando uma exigência específica do projeto entrar em conflito com este guia, apresente o conflito e solicite uma decisão antes de criar ou alterar identificadores técnicos permanentes.

## Atribuição e licença

Não altere a licença do projeto de destino nem adicione atribuição apenas porque estas convenções foram aplicadas.

Se partes substanciais da documentação forem copiadas ou adaptadas, atribua o conteúdo à NA5, inclua um link para o repositório original e observe a licença CC BY-SA 4.0.

## Idioma da resposta

Responda em português brasileiro, salvo quando o usuário solicitar outro idioma.

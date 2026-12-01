# Como atualizar o mapa

Os serviços ficam em uma lista dentro do arquivo [`docs/index.html`](../docs/index.html). Não é preciso programar: basta editar os textos seguindo o modelo.

## Passo a passo

1. **Confira a informação** em uma fonte oficial e anote o link e a data da conferência.
2. **Abra `docs/index.html`** em um editor de texto (o VS Code funciona bem) ou use o lápis de edição no próprio GitHub.
3. **Procure por `var PLACES = [`**. Cada serviço é um bloco entre chaves `{ ... }`.
4. **Edite, adicione ou remova** os campos (veja a tabela abaixo).
5. **Atualize também** [`dados/lugares.csv`](../dados/lugares.csv) com as informações públicas do serviço e a data em `verificado_em`.
6. **Teste:** abra `docs/index.html` no navegador (duplo clique) e confira o card, o botão **Como chegar** e os filtros.
7. **Salve no GitHub** (commit) com uma mensagem curta, por exemplo `Atualiza endereço do CRAS Sul`. A página é atualizada em poucos minutos.

## Campos de cada serviço

| Campo | Como preencher |
| --- | --- |
| `id` | Identificador único, sem espaços ou acentos (ex.: `cras-sul`). |
| `cat` | `saude`, `direitos`, `social` ou `acolhe`. |
| `tipo` | Ex.: `Órgão público`, `ONG`, `Associação`, `Coletivo`. |
| `nome` e `sub` | Nome curto e nome por extenso (`sub` pode ficar vazio `""`). |
| `rua` e `bairro` | Endereço usado no botão **Como chegar**. |
| `semEndereco: true` | Use para serviços sem endereço divulgado. O card fica sem endereço e sem rota. |
| `pub` | `["m", "l"]` para mulheres e LGBTQIAPN+, ou `["m"]` só para mulheres. |
| `publico` | Texto de quem pode procurar o serviço. |
| `servico` | O que o serviço oferece, em uma ou duas frases. |
| `nota` | Informação extra útil para quem vai procurar. Pode ficar vazio `""`. |
| `tel` | DDD e número, só dígitos (ex.: `5500000000`). |
| `email` | Apenas e-mail institucional. Deixe `""` se não houver. |
| `insta` | Perfil sem o `@`. Deixe `""` se não houver. |
| `fonte` | Link da página ou documento consultado. |

## Cuidados com dados pessoais

- Use **somente canais institucionais** divulgados publicamente pela própria instituição.
- **Não** publique telefone ou e-mail pessoal de ninguém. Se o único contato disponível for pessoal, deixe o campo vazio e use o Instagram ou outro canal da instituição.
- A planilha de levantamento (`.xlsx`) fica fora do repositório. O arquivo `.gitignore` já impede que ela seja enviada por engano.

## Trocar a logo

Os arquivos originais ficam em [`assets/`](../assets/). A página usa as versões leves de `docs/img/`. Para trocar, substitua `logo-cigs-claro.png` (fundo claro) e `logo-cigs-escuro.png` (fundo escuro), mantendo os mesmos nomes.

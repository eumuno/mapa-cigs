# Dados

Este diretório reúne as informações públicas e institucionais dos serviços que aparecem no mapa.

## Arquivo

**`lugares.csv`** (codificação UTF-8, separador vírgula)

| Coluna | O que é |
| --- | --- |
| `id` | Identificador curto, sem espaços ou acentos. Igual ao usado no mapa. |
| `nome` | Nome ou sigla do serviço. |
| `descricao` | Nome por extenso ou complemento, quando existir. |
| `categoria` | Saúde, Proteção e direitos, Assistência social ou Acolhimento comunitário. |
| `tipo` | Órgão público, ONG, associação ou coletivo. |
| `publico` | Quem pode procurar o serviço. |
| `servico` | O que o serviço oferece. |
| `endereco` | Rua e número, quando o endereço é divulgado. |
| `bairro` | Bairro, quando o endereço é divulgado. |
| `instagram` | Perfil institucional, quando existir. |
| `fonte` | Link da página ou documento consultado. |
| `verificado_em` | Data da última conferência (AAAA-MM-DD). |

## Regras

- Registrar apenas informações de acesso público e de caráter institucional.
- Sempre indicar a `fonte` e preencher `verificado_em` ao conferir um registro.
- Não incluir informações de pessoas, apenas dos serviços e das instituições.
- Para atualizar o mapa e este arquivo, siga o guia em [`documentacao/como-atualizar.md`](../documentacao/como-atualizar.md).

# Migração das notas do BlackNote para Markdown

Este pacote contém uma exportação das notas encontradas no backup SQLite do BlackNote.

## Conteúdo
- `reviews/`: um arquivo Markdown (`.md`) por nota.
- `manifest.csv`: índice para auditoria, com IDs originais, títulos, datas, contagem de caracteres e hashes do conteúdo original.
- `README.md`: estas instruções.

## Importante
- A exportação inclui todos os registros da tabela `note`, inclusive notas sem conteúdo.
- Os textos foram copiados para UTF-8. Os arquivos incluem metadados em YAML front matter e o título como cabeçalho.
- Este pacote não contém imagens, checklists ou categorias porque as tabelas correspondentes do backup estavam vazias.
- O banco original não foi alterado.
- Revise algumas notas comparando-as com o BlackNote antes de considerar a migração concluída.
- Para preservar a privacidade, envie estes arquivos para um repositório GitHub **privado** se as reviews ainda não forem públicas.

## Como usar
1. Extraia o ZIP.
2. Abra algumas notas em `reviews/` e confira acentos, parágrafos e conteúdo.
3. Crie um repositório privado no GitHub.
4. Envie a pasta `reviews/`, `manifest.csv` e este README.
5. Guarde também uma cópia do ZIP fora do GitHub.

Os hashes em `manifest.csv` correspondem ao texto original de cada nota e ajudam a conferir a integridade do conteúdo exportado.

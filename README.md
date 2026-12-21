# Portal de Escalas 5x2

Site estático (GitHub Pages). Não usa SharePoint, OneDrive nem Microsoft Entra: os dados são dois arquivos JSON na pasta `dados/`.

| Arquivo | O que tem | Quem gera |
|---|---|---|
| `dados/hierarquia.json` | técnicos, supervisores, coordenadores, AT, situação | `tools/gerar_hierarquia.py`, a partir do Excel |
| `dados/escala.json` | última escala publicada | o próprio portal, no modo gestor |

Quem abre o portal só consulta. Quem altera é quem tem permissão de escrita neste repositório.

## Atualizar a hierarquia (quando entrar ou sair alguém)
1. `pip install openpyxl` (só na primeira vez).
2. `python tools/gerar_hierarquia.py "C:/caminho/PO_GERAL.xlsx"`
3. Commit de `dados/hierarquia.json`.

O script deixa de fora data de nascimento e qualquer outra coluna, e grava a situação só como ATIVO, DUPLADO ou AFASTADO, sem o motivo.
Se os títulos das colunas da planilha forem outros, ajuste `COLUNAS` no começo do script.

## Publicar uma escala
1. Abra o portal com `#gestor` no final do endereço (`https://escala5x2.github.io/#gestor`).
2. Aba **Gerar escala**, confira a prévia e clique em **Publicar escala**.
3. O navegador baixa o `escala.json`. Coloque-o em `dados/` (substituindo o anterior) e faça o commit.
4. Em 1 ou 2 minutos todos veem a escala nova.

Até o commit, a escala existe só no navegador de quem gerou. O `#gestor` não é senha: ele só mostra o gerador. Quem protege a escala é a permissão de escrita no repositório.

## Banco de horas
O PDF é lido no navegador de cada pessoa e não é guardado em lugar nenhum.

## Sobre dados pessoais (LGPD)
Este repositório e o site são públicos. Tudo que está em `dados/` pode ser lido por qualquer pessoa que souber o endereço.
Nunca suba a planilha `PO_GERAL.xlsx` (o `.gitignore` bloqueia `.xlsx`). Antes de publicar dados reais, confirme com a segurança da informação ou o DPO.

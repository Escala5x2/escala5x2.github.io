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

## Simulador e caixa de solicitações
1. Na Gestão, o supervisor escolhe o nome dele e o técnico, clica nos dias que quer trocar e vê se a mudança cabe.
2. Cada técnico alterado fica na lista **Alterações para enviar**, que continua lá se a página for fechada. No fim, ele envia tudo de uma vez por e-mail (ou copia para o Teams). O pedido vai dentro do link.
3. O gestor abre o link, e o pedido cai na aba **Solicitações**. Lá ele aprova ou recusa e clica em **Publicar aprovadas**, que baixa o `escala.json` novo para subir em `dados/`.

A caixa fica no navegador de quem abriu o link. Dois gestores não veem a mesma caixa.

**Folga BH** é a folga paga com hora do banco (código `BH`). Ela entra em qualquer dia de trabalho, não substitui as 2 folgas da semana e não é bloqueada por falta de gente: o portal só avisa. O painel de horas do técnico precisa do PDF da folha anexado. Ao gerar a escala de novo, a folga BH é mantida, a não ser que caia num dia que já virou folga normal.

Uma mudança cabe quando não cria nenhuma quebra de regra, mantém as folgas da semana e não deixa a AT abaixo do mínimo do dia. No fim de semana e feriado, o mínimo é o pedido da AT. No dia útil, é o normal da AT menos a folga de carga.

Ajustes em `dados/configuracao-portal.json`:

| Campo | O que faz |
|---|---|
| `emailGestor` | e-mail que recebe os pedidos (mais de um: separe por vírgula). Fica público, como o resto do repositório |
| `jornadaDiaria` | horas que cada folga BH desconta do banco. Padrão `"08:24"` (42h por semana em 5 dias) |
| `folgaDeCarga` | quanto a carga por técnico pode subir num dia útil, em %. Padrão 10 |
| `maximoServicosPorTecnico` | limite de serviços por técnico por dia (opcional, usado junto com `servicos`) |
| `servicos` | serviços previstos por AT: `{"LP": {"diaUtil": 145, "sabado": 60, "domingo": 30}}` (opcional) |

## Modo escuro
O botão de lua ou sol no topo troca o tema, e a escolha fica salva no navegador. Na primeira vez vale o tema do computador.

## Banco de horas
O PDF é lido no navegador de cada pessoa e não é guardado em lugar nenhum.
Cada mês vale 6 meses, até o último dia do sexto mês seguinte: horas de junho vencem em 31 de dezembro. O portal calcula esse prazo e usa a legenda do PDF só para conferir.
Os avisos do PDF e quem tem horas vencendo no mês aparecem no sininho.

## Sobre dados pessoais (LGPD)
Este repositório e o site são públicos. Tudo que está em `dados/` pode ser lido por qualquer pessoa que souber o endereço.
Nunca suba a planilha `PO_GERAL.xlsx` (o `.gitignore` bloqueia `.xlsx`). Antes de publicar dados reais, confirme com a segurança da informação ou o DPO.

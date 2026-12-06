---
title: Novidades
sidebar_position: 0.5
---

# Novidades

O que há de novo e o que melhorou em cada versão do Buinoz.

## Versão 2.20.7

- **Vendas de Dias Anteriores (POS07)**: ecrã novo para registar vendas feitas fora do sistema, por exemplo quando a loja fica sem energia. Escolhe o dia da venda (só dias do mês actual, antes de hoje), os produtos e o pagamento. A venda fica com a data desse dia e com a marca **Entrada posterior** na lista e no PDF. O stock é verificado como na venda normal. Só o dono ou quem pode emitir Notas de Crédito usa este ecrã. Veja [POS07](/pos#pos07).

  ![Venda de um dia anterior](/img/guias/pos/POS07_01_venda.webp)

## Versão 2.20.6

- **Facturas com várias páginas (transporte)**: quando a factura tem 2 ou mais páginas, o fim de cada página mostra **A transportar:** com a soma, sem IVA, das linhas já impressas. A página seguinte começa com **Transportado:** e o mesmo valor, por cima da tabela de artigos. O valor acumula de página em página. Totais, notas e carimbo continuam só na última página. Uma factura de uma só página fica igual. Vale para os modelos Clássico, Simples, Moderno, Moderno Boldado, Minimalista e Comercial.

  ```
  Página 1                  Página 2                  Página 3
                            Transportado:  74 100,00  Transportado: 124 100,00
  linhas 1 a 11             linhas 12 a 22            linhas 23 a 24
  A transportar: 74 100,00  A transportar: 124 100,00 Subtotal / IVA / TOTAL
  ```

  ![Fim da página 1: A transportar](/img/novidades/2-20-6-a-transportar.png)

  ![Início da página 2: Transportado](/img/novidades/2-20-6-transportado.png)

- **Preço com 4 casas quando é preciso**: se o preço unitário não é exacto com 2 casas (por exemplo, um preço convertido para USD ou um preço gravado com 4 casas), o PDF mostra até 4 casas. Assim, preço × quantidade dá o total da linha. Exemplo: 10 000,00 MT a 66 MT/USD = 151,5152 USD; × 2 = 303,03 USD. Nenhum total muda.

  ![Preços com 4 casas em USD: preço × quantidade = total](/img/novidades/2-20-6-preco-4-casas.png)
- **Incidência do IVA certa**: no Resumo do IVA, a **Incidência** passa a somar só as linhas com IVA. As linhas isentas aparecem numa linha nova, **Isento**. Assim, Incidência × taxa = Total IVA.

  ![Resumo do IVA com Incidência e Isento](/img/novidades/2-20-6-incidencia-isento.png)
- **Letra da tabela**: as linhas da tabela de artigos (do Item ao Total) ficam com letra mais pequena do que os totais. O TOTAL continua a ser o valor maior.

## Versão 2.20.5

- **Logotipo e Carimbo (ADM18)**: o dono da loja cria o carimbo no Buinoz (redondo ou rectangular, quatro cores) ou carrega a foto do carimbo em papel. Depois escolhe em que documentos sai o logotipo e o carimbo: facturas, vendas a dinheiro A4, cotações, notas de crédito, recibos, extratos, guias, transferências, ordens de compra, F12, Modelo A e Microcrédito. Veja [ADM18](/administracao#adm18).

  ![Criar o carimbo no Buinoz](/img/novidades/2-20-5-criar-carimbo.png)

  ![Onde usar o logotipo e o carimbo](/img/novidades/2-20-5-onde-usar.png)
- **Texto "Carimbo"**: com o carimbo ligado, o documento mostra o carimbo e o texto **Carimbo**. Sem carimbo, fica a linha **Assinatura e Carimbo** como antes.

  ![Factura com o carimbo da loja](/img/novidades/2-20-5-factura-carimbo.png)
- **Visto "Logo" nos Detalhes**: segue a escolha da loja para aquele tipo de documento. Só o dono o muda.

  ![Visto Logo nos Detalhes](/img/novidades/2-20-5-visto-logo.png)
- **Declaração de inexistência de documentos (F12)**: nos períodos sem documentos, o F12 gera a declaração. Pode escolher vários tipos de documento (VD e FA por defeito).

  ![Declaração de inexistência de documentos](/img/novidades/2-20-5-f12-declaracao.png)

## Versão 2.20.4

- **Venda a Dinheiro sem internet (POS02)**: o botão Mudar Vendedor funciona sem rede. O PIN é validado no aparelho.

  ![Escolher o vendedor na venda a dinheiro offline](/img/novidades/2-20-4-vendedor-pos02.png)
- **Número do documento**: a venda fechada sem rede mostra o número real quando chega ao servidor. O talão reimpresso também.
- **Ordem dos números**: as vendas feitas sem rede são enviadas da mais antiga para a mais nova.
- **Venda fechada**: depois de Mudar Vendedor, a venda fechada já não aparece como aberta.
- **Mesas**: trocar de mesa abre a conta dessa mesa.
- **Subscrição no menu**: os funcionários de uma loja com subscrição já não vêem "Teste grátis".

## Versão 2.20.3

- **Posto com botão Novo (POS03)**: depois de fechar a venda, **Novo** abre uma venda nova no mesmo posto, sem sair do ecrã. Serve para lojas com vários caixas: um posto por caixa. Veja [Vários caixas ao mesmo tempo](/pos#varios-caixas).

  ![Fecho da venda com o botão Novo](/img/novidades/2-20-3-fecho-novo.png)

  ![Um posto por caixa](/img/novidades/2-20-3-um-posto-por-caixa.png)
- **Pedido vazio no posto**: um pedido sem produtos já não pode ser finalizado. Quem o abriu pode cancelá-lo.
- **Troco depois de finalizar**: no posto e na venda a dinheiro offline, o troco continua no ecrã depois de fechar a venda.
- **Venda a dinheiro offline (POS02)**: o botão **Novo** abre logo um carrinho novo, sem pergunta.

## Versão 2.19.10

- **Número de lote obrigatório (CD02 e entradas de stock)**: ao escolher **lote novo** na quantidade de um produto, o Buinoz já não deixa gravar sem o número do lote. Mostra o aviso **Indique o número do lote.** e não fecha a janela. Antes, a quantidade ficava gravada e o lote não era criado. O número do lote costuma vir na factura do fornecedor.

## Versão 2.19.7

- **Modelo A com as compras (F14)**: os campos 07 (existências) e 08 (outros bens e serviços) passam a ter o IVA das compras (CD02) e das despesas (CD03) do mês. Antes ficavam a zero e o IVA a entregar saía a mais. Entradas de stock não são compras e não entram.
- **CBL23 passa a ser o Modelo A da contabilidade**: o mesmo impresso do F14, preenchido a partir dos lançamentos lançados, com o crédito do mês anterior no campo 17. Os dois devem dar o mesmo resultado; se não derem, há documentos por contabilizar.

## Versão 2.19.5

- **Despesas na conta certa**: ao contabilizar uma despesa, o Buinoz lê o nome e escolhe a conta. "Electricidade de Novembro" vai para a 63212, "Água" para a 63211, "Renda" para a 63232. Veja a lista em [Contabilidade por cenários](/contabilidade-cenarios#despesas).
- **Despesa paga sem conta**: se a conta de caixa ou de banco da configuração não existir no plano, o Buinoz avisa e não contabiliza. Antes, a despesa ficava como dívida a fornecedores.
- **CBL03** passa a chamar-se **Compras e Despesas para Contabilizar**.
- **Guia novo**: [Contabilidade por cenários](/contabilidade-cenarios), com imagens de cada passo.

## Versão 2.19.4

- **Plano de contas oficial**: o Buinoz traz as 488 contas do PGC-NIRF (Decreto 70/2009). Veja a lista em [Plano de contas](/plano-de-contas).
- **IRPS com as cinco categorias**: a retenção na fonte usa as categorias do Código do IRPS (Primeira a Quinta), com a taxa de cada uma.
- **Retenção nas compras (CBL03)**: escolha a categoria ao contabilizar a compra. O Buinoz calcula a retenção sobre o valor sem IVA e lança-a na conta certa (4421 a 4425).
- **Lançamento manual (CBL05)**: o botão **IRPS** da linha mostra as cinco categorias e preenche a taxa.
- **Guias novos**: [Contabilidade passo a passo](/contabilidade-passo-a-passo), para quem não é contabilista, e [Manual do contabilista](/manual-contabilista).

## Versão 2.18.9

- **Título do documento**: dê um título à factura (ex.: "Renda Abril") em **F06 Observações**. O título aparece no PDF, no I02 Exploração e no Extrato de Cliente, e serve para pesquisar.
- **Grupos de clientes (F15)**: junte clientes num grupo e junte-os de uma só vez. Veja o extrato e os documentos de todo o grupo.
- **Extrato de Cliente (F05)**: escolha um cliente ou um grupo. O título do documento aparece no ecrã, no PDF e no Excel.
- **Exploração (I02)**: novo filtro **Cliente / Grupo**. A pesquisa encontra também pelo nome do cliente, do grupo e pelo título.
- **Calendário mais simples**: em todos os relatórios escolhe primeiro a data inicial e depois a data final, numa janela pequena.
- **Telemóvel**: os filtros do F05 e do I02 cabem em duas linhas.
- **Relatórios (I01)**: o Aging de clientes, o Balanço e o Fluxo de Caixa têm a seta para voltar aos Relatórios.

## Versão 2.18.7

- **Marcações (POS05)**: marque clientes em salões e reserve mesas. O Buinoz recusa a mesma funcionária ou a mesma cadeira ou mesa no mesmo horário.
- **Tela de Produção**: mostra quem abriu a conta e os serviços. No fecho, mostra o número do documento.
- **Vendas e caixa**: a venda conta para quem abre a conta. O dinheiro conta na caixa de quem fecha.
- **Cliente na venda a dinheiro**: pode escolher um cliente, se quiser. Não é obrigatório.
- **Extracto do cliente**: a venda a dinheiro aparece como paga.
- **Fidelização**: as vendas a dinheiro com cliente também contam.
- **Stock com casas decimais**: registe quantidades como 1,5 kg.
- **Importar produtos por Excel**: carregue a sua lista de produtos de uma só vez.
- **Novo tipo de loja Padaria** e novas categorias: Mercearia, Limpeza, Padaria e Pastelaria, Matéria-prima e Ingredientes.
- **Painel I06**: novos cartões Compras e Custo das vendas.
- **Auditoria**: mostra as anulações com o número do documento.
- **Notas de crédito**: a app avisa quando ainda não há motivos criados.
- **Criar loja**: a janela fecha com uma mensagem de sucesso e respeita o limite de lojas.
- **Mudar de loja**: a app pede o vendedor da nova loja.
- **Menu mais limpo**: esconde os ecrãs para os quais não tem permissão.
- **Teste grátis**: até 10 documentos por tipo.

## Versão 2.15.0

- **Documentos sem papel (POS01, POS02, Posto)**: depois de fechar uma venda a dinheiro, aparece um código QR. O cliente lê o código e descarrega o talão em PDF.
- **Partilhar o documento**: os botões WhatsApp e SMS enviam ao cliente a loja, o número do documento, o total e o link. "Copiar link" copia o endereço.
- **Abrir PDF na app**: o documento abre dentro do Buinoz. Pode descarregar, partilhar ou imprimir.
- **Link seguro**: o link só funciona para vendas a dinheiro fechadas. Facturas e cotações não ficam disponíveis por link.
- **Ecrã depois da venda**: o talão fica por baixo dos totais, ao lado dos botões.

## Versão 2.12.4

- **Produtos compostos (P06)**: crie produtos feitos de outros produtos, por exemplo um prato. Vende-se como um produto normal e o stock sai dos componentes.
- **Despesas**: fluxo mais simples e painel de acompanhamento melhorado.
- **Séries por loja (ADM15)**: crie séries de documentos para cada loja, com numeração própria.
- **Painel I06**: os cartões de Lucro, Margem, Receita, Custo, Despesas, Perdas e Stock abrem o detalhe.
- **Stock nas vendas**: o Buinoz confirma o stock disponível ao adicionar um produto, mesmo com várias caixas ao mesmo tempo.
- **Remover produto da venda**: o botão segue as permissões da função.
- **Preços decimais**: pode adicionar produtos com preço decimal à venda.
- **Detalhes de inventário**: valores com separador de milhares e diferença ao custo.

## Versão 2.11.5

- **Vendas bloqueadas durante o inventário**: enquanto conta o stock, as vendas ficam paradas. Pode ligar e desligar o bloqueio.
- **Imprimir documentos (F12)**: exporte e imprima os documentos em PDF, em formato de talão.
- **Apoio a Encomenda**: exporta só o documento escolhido.
- **Preços com casas decimais**: por exemplo 12,50, em toda a app.

## Versão 2.10.7

- **Painel Visual (I06)**: novo painel na página inicial, com os dados de hoje e do período escolhido.
- **Filtro de período**: mês actual, mês passado, últimos 3 meses, semana actual e semana passada.
- **Gráfico de vendas diárias**: mostra a média e os dias de maior e menor venda.
- **Top 50 produtos por valor**, com o stock ao lado.
- **Vendedores e formas de pagamento**: rankings do período.

## Versão 2.10.4

- **App mais rápida**: novos servidores mais perto de Moçambique. A app ficou muito mais rápida.
- **Estantes e prateleiras (P04)**: desenhe o seu armazém e diga que produtos ficam em cada prateleira.
- **Localizar produtos (P05)**: pesquise por nome ou leia o código de barras para ver onde está o produto.
- **Prateleira nas listas**: os produtos mostram a prateleira e a cor da categoria.
- **Produtos por categoria (P03)**: mude vários produtos de categoria de uma só vez.
- **Categorias por tipo de loja**: cada loja vê só as categorias do seu tipo.

## Versão 2.10.3

- **Guia de Remessa (F11)**: escolha a factura e gere a guia de remessa em PDF.
- **Gestão de IVA**: crie, edite, active e desactive taxas de IVA.
- **Nota de crédito em PDF (F08)**: cada nota de crédito tem um botão para gerar o PDF.
- **Recriar factura**: as facturas com nota de crédito têm a etiqueta "Tem NC".
- **Anexos de compras (CD06)**: anexe a factura do fornecedor (imagem ou PDF) a cada compra.
- **Recriar e converter factura**: o stock passa a ser actualizado como numa venda normal.
- **Novo produto**: o IVA por defeito é a taxa activa de 16%.

## Versão 2.10.1

- **Corrigir IVA (F10)**: corrija a taxa de IVA dos produtos de um documento já emitido. Os totais são recalculados.
- **Etiquetas na F10**: "IVA 17%" mostra os documentos com a taxa antiga. "IVA Corrigido" mostra os já corrigidos.
- **Nota de crédito**: quem tem a permissão de criar notas de crédito pode emiti-las.

## Versão 2.9.9

- **Quadrante (I05)**: os 20 melhores produtos num gráfico de quantidade e total, em quatro grupos.
- **Legenda interactiva**: mostre ou esconda cada grupo.
- **Quadrante em PDF**: exporte o relatório com os filtros escolhidos.

## Versão 2.9.8

- **Permissões**: cada utilizador vê só as opções que pode usar.

## Versão 2.9.7

- **Recriar facturas**: crie uma factura nova a partir de outra.
- **Despesas com aprovação**: pedido, aprovação e registo, como nas compras (CD03, CD04, CD05).
- **IVA no extracto do cliente**: colunas separadas para Isento, Reduzido, Normal e IVA a pagar.
- **Sincronização offline (POS04)**: veja as vendas feitas sem internet e envie-as quando quiser.
- **Termos e condições**: edite-os nas configurações da loja.
- **Vendas sem internet**: sincronizam melhor.
- **Notas nos documentos**: edição e gravação melhoradas.
- **Utilizadores e funções**: remover utilizadores de uma função ficou mais simples.

## Versão 2.9.0

- **POS e Tesouraria juntos**: venda, abra e feche a caixa no mesmo menu.
- **Contabilidade**: lançamentos, balancete, balanço, demonstração de resultados, SAF-T e modelos fiscais, dentro do Buinoz.
- **Talão com logótipo**: o logótipo da loja sai no talão, em impressoras USB e de rede.
- **Vendas sem internet**: a forma de pagamento escolhida fica registada.

---
title: Administração
sidebar_position: 13
---

import YouTube from '@site/src/components/YouTube';

# Administração (ADM01 - ADM18)

A base do sistema: lojas, utilizadores, funções (permissões), vendedores, postos, câmbios, licença e séries de documentos. Tudo o resto depende destas definições, por isso só os administradores devem ter acesso completo.

[Descarregar este guia em PDF](/pdf/buinoz-guia-administracao.pdf)

### Vídeo

<YouTube id="BlwvdgTq9gg" title="Sessão 1: Gestão de utilizadores e Roles" />



```
Conta (e-mail) -> Loja (ADM01) -> Utilizador na loja (ADM04) -> Função com permissões (ADM05)
```

A mesma pessoa pode ser **Gerente** na Loja A e **Caixa** na Loja B.

## Primeiros passos numa conta nova

1. **ADM01**: crie a loja.
2. **ADM05**: crie as funções (ex.: Caixa, Gerente, Contabilista).
3. **ADM04**: junte os utilizadores e dê a cada um a sua função.
4. **ADM08**: crie os postos de venda (caixas).
5. **ADM09**: confirme a licença.

## ADM01 - Gestão de Lojas {#adm01}

Sem loja, os menus não aparecem. Carregue em **+ Nova Loja** e preencha o **Nome**, o **Tipo** (Restaurante, Supermercado, Mercado, Bottle Store, Take Away, Caseiros, Padaria...), a **Cidade** e a **Moeda**. A loja fica logo activa para quem a criou.

## ADM02 - Histórico RPA {#adm02}

O histórico das facturas de fornecedores importadas em **CD05 RPA de Compra**.

## ADM03 - Mudar de Loja {#adm03}

Escolha outra loja onde trabalha. O Buinoz recarrega tudo (permissões, produtos, contas). Os relatórios mostram só a loja activa; a **CBL26 Consolidação Multi-Loja** junta várias.

## ADM04 - Gestão de Utilizadores {#adm04}

1. O novo utilizador abre **I04 Sua Informação**, copia o **Full ID** e envia-o ao administrador.
2. O administrador abre **ADM04**, carrega em **Adicionar usuário**, cola o Full ID e escolhe a função. Escreva pelo menos os **8 primeiros caracteres** do Full ID; o Buinoz mostra só esse utilizador.
3. Carregue em **Actualizar**.

As permissões individuais ("Perfil: Sem perfil") são poucas; ver [Permissões](./permissoes.md).

Apagar um utilizador tira-lhe o acesso à loja; os documentos que criou ficam.

## ADM05 - Gerir Funções {#adm05}

Uma função é um conjunto de permissões (ex.: criar VD, criar factura, aprovar requisições, lançar na contabilidade, ver relatórios). Carregue em **+ Nova Função**, dê um nome e marque só as permissões necessárias.

Ver a lista completa e a diferença entre permissões individuais e da função em [Permissões](./permissoes.md).

## ADM06 - Gerir Vendedores {#adm06}

Os vendedores do POS, com o **PIN de 6 dígitos** que usam em **POS01**. Serve para saber quem vendeu e calcular comissões.

- Cada vendedor tem o seu PIN. Sem o PIN certo, não pode vender com esse nome.
- Numa conta aberta (POS03), a venda fica com o vendedor que abriu a conta.
- O fecho fica com o vendedor que fecha a conta: o dinheiro recebido conta para ele.

## ADM07 - Taxas de Câmbio {#adm07}

Para vender ou facturar noutras moedas (USD, ZAR...): defina a taxa de cada moeda face ao metical.

## ADM08 - Gestão de Postos {#adm08}

Cada terminal ou caixa que vende é um posto (ex.: Caixa 1, Cozinha). O nome do posto aparece nos talões e nos relatórios.

## ADM09 - Ver Licença {#adm09}

O estado da licença (teste, activa ou expirada), os módulos incluídos e os limites de lojas e utilizadores. A 30 dias do fim aparece um aviso. Depois de expirar, as vendas ficam bloqueadas, mas os relatórios continuam a funcionar.

No período de teste, o menu mostra **Teste grátis até (data) · máx. 10 documentos por tipo**. Ao chegar aos 10 documentos de um tipo, o Buinoz recusa o seguinte e pede para activar a subscrição em **Administração > Subscrição**.

## ADM11 - Motivos {#adm11}

Os motivos das notas de crédito (ex.: Erro de facturação, Devolução). Escolhem-se ao emitir uma nota de crédito.

## ADM12 - Guia do App (PDF) {#adm12}

Gera o guia completo do Buinoz em PDF, dentro da aplicação.

## ADM14 - Auditoria da Loja {#adm14}

O registo das acções feitas na loja (quem, o quê, quando).

## ADM15 - Séries de Documentos {#adm15}

As séries de numeração de cada tipo de documento (FA, VD, PO, EX...) por loja, por exemplo **FA 6/LOJA56-2026**.

## ADM16 - Trocar Proprietário {#adm16}

Passa a propriedade da loja para outra conta.

## ADM18 - Logotipo e Carimbo {#adm18}

Põe o carimbo da loja e o logotipo nos documentos que saem para clientes, fornecedores e AT. Só o **dono da loja** vê este ecrã e só ele grava. Os outros utilizadores vêem o resultado nos documentos.

### Criar o carimbo

1. Abra **ADM18** e escolha **Criar no Buinoz**.
2. Escolha **Redondo** ou **Rectangular**.
3. Confirme o **Nome** e o **NUIT**. No centro do redondo, escolha **Logotipo**, **Iniciais** ou **Vazio**.
4. Escolha a **cor** (azul, preto, vermelho ou verde).
5. Carregue em **Guardar**.

![Criar o carimbo no Buinoz](/img/guias/administracao/adm18_01_criar.webp)

### Carregar a imagem do carimbo

Se a loja já tem um carimbo em papel, carimbe uma folha branca, tire uma foto e escolha **Carregar imagem**. Deixe marcado **Tirar o fundo branco**: sem isto o carimbo tapa o documento. O melhor resultado é uma imagem quadrada.

![Carregar a imagem do carimbo](/img/guias/administracao/adm18_02_carregar.webp)

### Onde usar

A tabela **Onde usar** diz em que documentos sai o **Logotipo** e o **Carimbo**: Factura, Venda a Dinheiro (A4), Cotação, Nota de Crédito, Recibo, Extrato de Cliente (F05), Guia de Remessa (F11), Transferência entre armazéns, Ordem de Compra, F12, Modelo A (F14) e Microcrédito. Marque, desmarque e carregue em **Guardar**. Os próximos documentos já saem assim.

![Onde usar o logotipo e o carimbo](/img/guias/administracao/adm18_03_onde_usar.webp)

No documento, o carimbo sai com o texto **Carimbo** por baixo. Sem carimbo ligado, os modelos que já tinham a linha **Assinatura e Carimbo** ficam como antes, para assinar à mão.

![Factura com logotipo e carimbo](/img/guias/administracao/adm18_04_factura.webp)

:::note
- O talão da impressora térmica não leva carimbo.
- O carimbo digital é uma imagem: vale como assinatura simples, não como assinatura electrónica certificada.
- Sem internet, o ADM18 não grava e avisa. Tente de novo quando tiver rede.
:::

## ADM10 - Admin {#adm10}

Opções reservadas à equipa Buinoz.

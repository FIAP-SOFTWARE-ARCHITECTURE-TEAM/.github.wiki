# Fluxos do Sistema de Oficina Mecânica

Este documento descreve os principais fluxos de processo de uma oficina mecânica, desde a entrada do veículo até a entrega ao cliente, incluindo os fluxos de orçamento, manutenção, peças e financeiro.

---

## 1. Entrada do Veículo e Abertura de Orçamento (Simplificado)

Fluxo inicial de atendimento: o cliente entrega o veículo na recepção, que realiza o cadastro e abre o orçamento encaminhado à manutenção para análise.

```mermaid
flowchart LR
    Cliente -->|1 - Entrega| Veiculo[Veículo]
    Veiculo --> Recepcao[Recepção]
    Recepcao -->|4| OrcamentoDoc[Orçamento]
    OrcamentoDoc -->|para| Manutencao[Manutenção]

    Recepcao -->|2| CadastroVeiculo[Cadastro do Veículo]
    Recepcao -->|3 - Abre| OrcamentoSec[Orçamento]
```

**Passos:**
1. Cliente entrega o veículo.
2. Recepção realiza o cadastro do veículo no sistema.
3. Recepção abre um orçamento.
4. Orçamento é encaminhado para a manutenção analisar.

---

## 2. Entrada do Veículo e Abertura de Orçamento (Completo)

Versão completa do fluxo de entrada, incluindo o cadastro do cliente e do veículo antes da abertura do orçamento.

```mermaid
flowchart LR
    Cliente -->|1 - Entrega| Veiculo[Veículo]
    Veiculo --> Recepcao[Recepção]
    Recepcao -->|2| CadastroCliente[Cadastro do Cliente]
    Recepcao -->|3| CadastroVeiculo[Cadastro do Veículo]
    Recepcao -->|4 - Abre| Orcamento[Orçamento]
    Recepcao -->|5| OrcamentoDoc[Orçamento]
    OrcamentoDoc -->|para| Manutencao[Manutenção]
```

**Passos:**
1. Cliente entrega o veículo na recepção.
2. Recepção cadastra os dados do cliente no sistema.
3. Recepção cadastra os dados do veículo.
4. Recepção abre o orçamento de serviços.
5. Orçamento é encaminhado à manutenção para análise técnica.

---

## 3. Elaboração do Orçamento pela Manutenção

Após receber o orçamento em aberto, a equipe de manutenção inspeciona o veículo, identifica os problemas e fecha o orçamento, que é enviado para o cliente e para a recepção.

```mermaid
flowchart LR
    Recepcao[Recepção] -->|1| Orcamento1[Orçamento]
    Orcamento1 -->|para| Manutencao[Manutenção]
    Manutencao -->|2 - analisa| Veiculo[Veículo]
    Manutencao -->|3 - fecha| Orcamento2[Orçamento]
    Orcamento2 --> Recepcao2[Recepção]
    Orcamento2 --> Cliente[Cliente]
```

**Passos:**
1. Recepção envia o orçamento em aberto para a manutenção.
2. Manutenção inspeciona e analisa o veículo.
3. Manutenção fecha o orçamento com os serviços necessários e seus valores.
4. Orçamento é enviado à recepção e ao cliente para aprovação.

---

## 4. Fluxo com Orçamento Reprovado — Devolução do Veículo

Quando o cliente não aprova o orçamento, a recepção emite uma ordem de preparo e o veículo é devolvido sem que os reparos sejam executados.

```mermaid
flowchart LR
    Cliente -->|1| OrcamentoReprovado[Orçamento Reprovado]
    OrcamentoReprovado -->|para| Recepcao1[Recepção]
    Recepcao1 -->|2| OrdemPreparo[Ordem para preparar o veículo para entrega]
    OrdemPreparo --> Manutencao[Manutenção]
    Manutencao -->|3 - prepara| Veiculo[Veículo]
    Veiculo -->|envia| Recepcao2[Recepção]
    Recepcao2 -->|4| Veiculo2[Veículo]
    Veiculo2 -->|Entrega| Cliente2[Cliente]
```

**Passos:**
1. Cliente reprova o orçamento.
2. Recepção emite uma ordem para a manutenção preparar o veículo para devolução.
3. Manutenção prepara o veículo (limpeza, posicionamento) e envia à recepção.
4. Recepção entrega o veículo ao cliente.

---

## 5. Fluxo com Orçamento Aprovado — Execução Normal do Serviço

Fluxo padrão quando o cliente aprova o orçamento. A recepção abre uma Ordem de Serviço (OS), a manutenção executa o reparo e o financeiro emite a Nota Fiscal para pagamento.

```mermaid
flowchart LR
    Cliente1[Cliente] -->|1| OrcAprovado[Orçamento Aprovado]
    OrcAprovado -->|para| Recepcao1[Recepção]
    Recepcao1 -->|2 - abre| OS[Ordem de Serviço OS]
    OS --> Manutencao[Manutenção]
    Manutencao -->|4 - prepara| Veiculo[Veículo]
    Manutencao -->|5 - fecha| OSfechada[OS]
    OSfechada -->|para| Financeiro[Financeiro]
    OSfechada -->|para| Recepcao2[Recepção]
    Financeiro -->|6 - emite| NF[Nota Fiscal NF]
    NF --> Cliente2[Cliente]
    Cliente2 -->|7 - paga| NF
    Veiculo -->|envia| Recepcao2
    Recepcao2 -->|8 - entrega| Veiculo2[Veículo]
    Veiculo2 -->|para| Cliente2
```

**Passos:**
1. Cliente aprova o orçamento.
2. Recepção abre a Ordem de Serviço (OS).
3. OS é encaminhada à manutenção.
4. Manutenção executa os reparos e prepara o veículo.
5. Manutenção fecha a OS.
6. OS fechada vai para o Financeiro e para a Recepção.
7. Financeiro emite a Nota Fiscal ao cliente.
8. Cliente efetua o pagamento.
9. Recepção entrega o veículo ao cliente.

---

## 6. Fluxo com Novo Problema Encontrado — Novo Orçamento Aprovado

Durante a manutenção, a equipe identifica um problema adicional não previsto no orçamento original. Um novo orçamento é gerado e o cliente o aprova. A OS é atualizada e o serviço segue até a conclusão.

```mermaid
flowchart LR
    Cliente1[Cliente] -->|1| OrcAprovado[Orçamento Aprovado]
    OrcAprovado -->|para| Recepcao1[Recepção]
    Recepcao1 -->|2 - abre| OS[Ordem de Serviço OS]
    OS --> Manutencao1[Manutenção]
    Manutencao1 -->|3 - encontra novo problema| Veiculo1[Veículo]
    Manutencao1 -->|4| NovoOrc[Novo Orçamento]
    NovoOrc -->|para| Cliente2[Cliente]
    NovoOrc -->|para| Recepcao2[Recepção]
    Cliente2 -->|5 - aprovado| NovoOrcAprov[Novo Orçamento Aprovado]
    NovoOrcAprov -->|para| Recepcao2
    Recepcao2 -->|6| OSAtualizada1[OS Atualizada]
    OSAtualizada1 -->|para| Manutencao2[Manutenção]
    OSAtualizada1 -->|8 - para| Manutencao2
    Manutencao2 -->|7 - prepara| Veiculo2[Veículo]
    Veiculo2 -->|pronto| Recepcao3[Recepção]
    OSAtualizada2[OS Atualizada] -->|para| Financeiro[Financeiro]
    Financeiro -->|10 - emite| NF[Nota Fiscal NF]
    Recepcao3 -->|12 - entrega| Veiculo3[Veículo]
    Veiculo3 -->|para| Cliente3[Cliente]
    Cliente3 -->|11 - paga| NF
```

**Passos:**
1. Cliente aprova o orçamento original.
2. Recepção abre a OS e encaminha à manutenção.
3. Durante a manutenção, um novo problema é identificado no veículo.
4. Manutenção gera um novo orçamento adicional.
5. Novo orçamento é enviado ao cliente e à recepção.
6. Cliente aprova o novo orçamento.
7. Recepção atualiza a OS com os novos serviços.
8. OS atualizada é enviada à manutenção para prosseguir.
9. Manutenção finaliza os reparos e prepara o veículo.
10. OS atualizada é encaminhada ao financeiro.
11. Financeiro emite a Nota Fiscal.
12. Cliente realiza o pagamento.
13. Recepção entrega o veículo ao cliente.

---

## 7. Fluxo com Novo Problema Encontrado — Novo Orçamento Reprovado

Semelhante ao fluxo anterior, porém o cliente recusa o orçamento adicional. A manutenção finaliza apenas os serviços do orçamento original e o veículo é entregue.

```mermaid
flowchart LR
    Cliente1[Cliente] -->|1| OrcAprovado[Orçamento Aprovado]
    OrcAprovado -->|para| Recepcao1[Recepção]
    Recepcao1 -->|2 - abre| OS[Ordem de Serviço OS]
    OS --> Manutencao1[Manutenção]
    Manutencao1 -->|3 - encontra novo problema| Veiculo1[Veículo]
    Manutencao1 -->|4| NovoOrc[Novo Orçamento]
    NovoOrc -->|para| Cliente2[Cliente]
    NovoOrc -->|para| Recepcao2[Recepção]
    Cliente2 -->|5 - reprovado| NovoOrcReprov[Novo Orçamento Reprovado]
    NovoOrcReprov -->|para| Recepcao2
    Recepcao2 -->|6| OSdoc[OS]
    OSdoc -->|8 - para| Manutencao2[Manutenção]
    Manutencao2 -->|7 - prepara| Veiculo2[Veículo]
    Veiculo2 -->|pronto| Recepcao3[Recepção]
    OSdoc2[OS] -->|para| Financeiro[Financeiro]
    Financeiro -->|9 - emite| NF[Nota Fiscal NF]
    Recepcao3 -->|11 - entrega| Veiculo3[Veículo]
    Veiculo3 -->|para| Cliente3[Cliente]
    Cliente3 -->|10 - paga| NF
```

**Passos:**
1. Cliente aprova o orçamento original.
2. Recepção abre a OS e encaminha à manutenção.
3. Manutenção identifica um problema adicional.
4. Novo orçamento é gerado e enviado ao cliente e à recepção.
5. Cliente recusa o novo orçamento.
6. A OS original permanece inalterada; apenas os serviços contratados são executados.
7. Manutenção prepara o veículo com os reparos do escopo original.
8. OS é encaminhada ao financeiro.
9. Financeiro emite a Nota Fiscal referente apenas ao serviço original.
10. Cliente paga.
11. Recepção entrega o veículo ao cliente.

---

## 8. Solicitação de Peças — Estoque Disponível

Fluxo simples de retirada de peças do almoxarifado quando o estoque disponível é suficiente para atender à solicitação da manutenção.

```mermaid
flowchart LR
    Manutencao[Manutenção] -->|1| SolPecas[Solicitação de peças]
    SolPecas --> Almoxarifado[Almoxarifado]
    Almoxarifado -->|2 - separa peças| Pecas[peças]
    Almoxarifado -->|3 - dá baixa no sistema| Sistema[Sistema]
    Pecas -->|entrega| Manutencao2[Manutenção]
```

**Passos:**
1. Manutenção faz uma solicitação de peças ao almoxarifado.
2. Almoxarifado separa as peças disponíveis em estoque.
3. Almoxarifado registra a baixa das peças no sistema.
4. Peças são entregues à manutenção.

---

## 9. Solicitação de Peças — Com Reposição Automática de Estoque

Além do fluxo anterior, o sistema detecta que o estoque atingiu o nível mínimo e automaticamente gera uma solicitação de compra para o setor de Compras.

```mermaid
flowchart LR
    Manutencao[Manutenção] -->|1| SolPecas[Solicitação de peças]
    SolPecas --> Almoxarifado[Almoxarifado]
    Almoxarifado -->|2 - separa peças| Pecas[peças]
    Almoxarifado -->|3 - dá baixa no sistema| Laptop[Sistema]
    Laptop --> Sistema[Sistema]
    Pecas -->|entrega| Manutencao2[Manutenção]
    Sistema -->|identifica estoque mínimo| Sistema
    Sistema -->|4| SolCompra[Solicitação de compra]
    SolCompra -->|para| Compras[Compras]
```

**Passos:**
1. Manutenção solicita peças ao almoxarifado.
2. Almoxarifado separa as peças e as entrega à manutenção.
3. Almoxarifado registra a baixa no sistema.
4. O sistema verifica que o estoque atingiu o nível mínimo configurado.
5. Sistema gera automaticamente uma solicitação de compra e envia ao setor de Compras para reposição.

---

## 10. Solicitação de Peças — Compra Emergencial com Fornecedor

Quando o almoxarifado não possui todas as peças necessárias em estoque, o setor de Compras entra em contato diretamente com fornecedores para adquirir as peças faltantes.

```mermaid
flowchart LR
    Manutencao[Manutenção] -->|1| SolPecas[Solicitação de peças]
    SolPecas -->|para| Almoxarifado[Almoxarifado]
    Almoxarifado -->|2 - separa peças existentes| PecasEstoque[peças]
    Almoxarifado -->|3| SolCompra[Solicitação de compra]
    SolCompra -->|para| Compras[Compras]
    Compras -->|4| Telefone[Contato]
    Telefone --> Fornecedor[Fornecedor]
    Fornecedor -->|5| PecasFornecedor[peças]
    PecasEstoque -->|entrega| Manutencao2[Manutenção]
    PecasFornecedor -->|para| Manutencao2
```

**Passos:**
1. Manutenção solicita peças ao almoxarifado.
2. Almoxarifado separa apenas as peças disponíveis em estoque.
3. Almoxarifado gera uma solicitação de compra das peças em falta.
4. Compras entra em contato com o fornecedor.
5. Fornecedor entrega as peças adquiridas.
6. Manutenção recebe tanto as peças do estoque quanto as adquiridas do fornecedor.

---

## 11. Preparação e Entrega do Veículo (Orçamento Reprovado)

Fluxo específico da preparação física do veículo quando o orçamento foi recusado. A recepção ordena que a manutenção coloque o veículo em condições de devolução.

```mermaid
flowchart LR
    Recepcao1[Recepção] -->|1| OrdemPreparo[Ordem para preparar veículo]
    OrdemPreparo -->|para| Manutencao[Manutenção]
    Manutencao -->|2| Veiculo[Veículo]
    Veiculo --> Recepcao2[Recepção]
    Recepcao2 -->|3| Veiculo2[Veículo]
    Veiculo2 -->|para| Cliente[Cliente]
```

**Passos:**
1. Recepção emite uma ordem de preparo de veículo para devolução.
2. Manutenção prepara o veículo e o envia à recepção.
3. Recepção entrega o veículo ao cliente.

---

## 12. Identificação de Novo Problema Durante Manutenção (Continuação de OS em Andamento)

Fragmento de fluxo que representa a etapa dentro de uma OS já em execução, onde a manutenção recebe as peças do almoxarifado e o orçamento aprovado, e então identifica um problema adicional, gerando um novo orçamento para análise.

```mermaid
flowchart TD
    Almoxarifado[Almoxarifado - Solicita as peças] -->|6| Manutencao[Manutenção]
    Recepcao1[Recepção] -->|6| OrcAprovado[Orçamento aprovado]
    OrcAprovado -->|para| Manutencao
    Manutencao -->|7 - encontra| Problema[Problema]
    Manutencao -->|8| OrcNovo[Orçamento novo]
    OrcNovo --> Recepcao2[Recepção]
    OrcNovo --> Cliente[Cliente]
```

**Passos (continuação de OS em andamento — a partir do passo 6):**

> **Nota:** Este diagrama representa a etapa intermediária de um fluxo maior. Os passos 1–5 correspondem à abertura da OS e ao início dos trabalhos (ver Fluxos 5, 6 e 7).

6. Almoxarifado entrega as peças necessárias e a recepção encaminha o orçamento aprovado para a manutenção iniciar o trabalho.
7. Manutenção encontra um problema adicional não previsto.
8. Manutenção gera um novo orçamento e o encaminha para a recepção e o cliente decidirem (ver Fluxos 6 e 7 para os desdobramentos).
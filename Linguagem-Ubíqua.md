# Linguagem Ubíqua — Sistema de Oficina Mecânica

> Documento de referência do domínio. Todos os termos aqui definidos devem ser usados de forma consistente no código, na documentação e nas conversas entre membros do time e stakeholders.

---

## Contexto: Atendimento ao Cliente

| Termo | Definição |
|---|---|
| **Ordem de Serviço (OS)** | Documento central que registra todos os serviços, peças, cliente e veículo envolvidos em um atendimento. Possui ciclo de vida próprio com status bem definidos. |
| **Status da OS** | Estado atual da ordem de serviço. As transições são automáticas conforme as ações realizadas no sistema. Valores possíveis: `Recebida`, `Em diagnóstico`, `Aguardando aprovação`, `Em execução`, `Finalizada`, `Entregue`. |
| **Orçamento** | Valor total calculado automaticamente com base nos serviços solicitados e nas peças necessárias. Enviado ao cliente para aprovação antes do início da execução. |
| **Aprovação do orçamento** | Ação do cliente de aceitar ou recusar o orçamento via API ou aplicativo. Quando aprovado, dispara a transição de status para `Em execução`. Quando recusado, encerra a OS como cancelada. |
| **Histórico do cliente** | Conjunto de ordens de serviço anteriores vinculadas a um cliente ou veículo. Permite rastreabilidade e análise de recorrência de serviços. |
| **Cliente** | Pessoa física (identificada por CPF) ou jurídica (identificada por CNPJ) que solicita serviços na oficina. Identificado unicamente pelo documento fiscal. |

---

## Contexto: Veículo

| Termo | Definição |
|---|---|
| **Veículo** | Automóvel identificado pela placa, com atributos de marca, modelo e ano. Pertence a um cliente e é o objeto sobre o qual os serviços são executados. |
| **Placa** | Identificador único do veículo no sistema. Validado no formato padrão brasileiro (Mercosul ou antigo). Imutável após o cadastro. |

---

## Contexto: Execução de Serviços

| Termo | Definição |
|---|---|
| **Serviço** | Atividade técnica executada pelo mecânico (ex: troca de óleo, alinhamento). Possui preço de mão de obra e tempo estimado de execução. |
| **Diagnóstico** | Avaliação técnica inicial do veículo para identificar os problemas e os serviços necessários. Precede a geração do orçamento. |
| **Tempo médio de execução** | Métrica administrativa calculada com base nos históricos de OSs finalizadas. Utilizada para planejamento e monitoramento de eficiência da oficina. |
| **Mecânico / Técnico** | Profissional responsável pela execução dos serviços registrados na OS. Identificado internamente no sistema como usuário autenticado via JWT. |

---

## Contexto: Gestão de Estoque

| Termo | Definição |
|---|---|
| **Peça / Insumo** | Componente físico utilizado na execução de um serviço (ex: filtro de óleo, pastilha de freio). Controlado pelo estoque da oficina e associado a uma ou mais OSs. |
| **Estoque** | Quantidade disponível de cada peça ou insumo. Decrementado automaticamente ao ser associado a uma OS aprovada. Gera alerta quando a quantidade atinge o nível mínimo configurado. |
| **Movimentação de estoque** | Registro de entrada ou saída de peças/insumos. Toda saída está vinculada a uma OS. Toda entrada é registrada manualmente pelo almoxarife. |

---

## Contexto: Identidade e Segurança

| Termo | Definição |
|---|---|
| **Usuário interno** | Profissional da oficina com acesso às APIs administrativas (recepcionista, mecânico ou almoxarife). Autenticado via JWT. |
| **JWT Token** | Token de autenticação gerado no login do usuário interno. Obrigatório para acesso a todos os endpoints administrativos do sistema. |
| **Validação de documento** | Verificação do formato e dígitos verificadores de CPF, CNPJ e placa de veículo. Realizada na entrada dos dados antes de qualquer persistência. |

---

## Atores do Sistema

| Ator | Tipo | Responsabilidades principais |
|---|---|---|
| **Recepcionista** | Usuário interno | Abre a OS, identifica o cliente, cadastra o veículo e os serviços, realiza a entrega do veículo. |
| **Mecânico / Técnico** | Usuário interno | Inicia o diagnóstico, executa os serviços e registra a conclusão. |
| **Almoxarife** | Usuário interno | Cadastra peças e insumos, controla o estoque e registra reposições. |
| **Cliente** | Usuário externo | Acompanha o status da OS via API pública e aprova ou recusa o orçamento. |
| **Sistema** | Ator automatizado | Gera orçamentos, baixa o estoque, calcula tempo médio de execução e dispara alertas de estoque mínimo. |

---

## Ciclo de vida da Ordem de Serviço

```
Recebida → Em diagnóstico → Aguardando aprovação → Em execução → Finalizada → Entregue
                                      ↓
                               (recusado) → Cancelada
```

### Regras de transição

| De | Para | Gatilho |
|---|---|---|
| `Recebida` | `Em diagnóstico` | Mecânico inicia o diagnóstico |
| `Em diagnóstico` | `Aguardando aprovação` | Sistema gera o orçamento |
| `Aguardando aprovação` | `Em execução` | Cliente aprova o orçamento |
| `Aguardando aprovação` | `Cancelada` | Cliente recusa o orçamento |
| `Em execução` | `Finalizada` | Mecânico registra conclusão de todos os serviços |
| `Finalizada` | `Entregue` | Recepcionista confirma a entrega do veículo |

---

## Eventos de Domínio

| Evento | Disparado quando |
|---|---|
| `ClienteIdentificado` | Cliente é localizado ou cadastrado pelo CPF/CNPJ |
| `OSCriada` | Nova ordem de serviço é aberta no sistema |
| `OrçamentoGerado` | Sistema calcula e registra o valor total da OS |
| `OrçamentoAprovado` | Cliente aceita o orçamento |
| `OrçamentoRecusado` | Cliente recusa o orçamento |
| `DiagnósticoIniciado` | Mecânico começa a avaliação técnica do veículo |
| `ServiçoEmExecução` | Execução dos serviços da OS é iniciada |
| `OSFinalizada` | Todos os serviços da OS foram concluídos |
| `VeículoEntregue` | Veículo é devolvido ao cliente |
| `PeçaAssociadaOS` | Peça ou insumo é vinculado a uma OS |
| `EstoqueBaixado` | Quantidade de uma peça é decrementada após aprovação da OS |
| `EstoqueMínimoAtingido` | Quantidade de uma peça atinge ou fica abaixo do nível mínimo |
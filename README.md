
<img src="./logo_whatsfood.png" alt="Logo" width="200">

# WhatsFood

WhatsFood uma plataforma de pedidos para estabelecimentos de fastfood, desenvolvida para simplificar e agilizar a experência de compra dos clientes diretamente pelo Whatsapp.

O objetivo é permitir que os clientes visualizem o cardápio, personalizem seus pedidos, escolham opções de entrega ou retirada e finalizem suas compras de maneira rápida, intuitiva e prática, sem sair do Whatsapp.

A solução também permitem que os clientes realizem chamadas pelo Whatsapp para solicitar seus pedidos em tempo real, contanto com um atendimento virtual humanizado, conduzido por inteligência artificial.


## Requisitos (FURPS+)

### Requisitos Funcionais (F - Funcionalidade)

| ID | Nome | Descrição | Prioridade |
| :--- | :--- | :--- | :---: |
| **RF001** | Cadastro de Cliente | Cadastro do cliente via WhatsApp. | Essencial |
| **RF002** | Login | Autenticação do cliente no sistema. | Essencial |
| **RF003** | Logout | Encerramento da sessão do cliente. | Essencial |
| **RF004** | Cardápio Interativo | Exibição de produtos e categorias via listas e botões do WhatsApp. | Essencial |
| **RF005** | Personalização de Pedido | Adição, remoção de itens e observações no pedido. | Essencial |
| **RF006** | Modalidade de Entrega | Escolha entre entrega (delivery) ou retirada no balcão. | Essencial |
| **RF007** | Pagamento Integrado | Geração de código Pix e link de pagamento via Mercado Pago. | Essencial |
| **RF008** | Alocação de Entregador | Solicitação automática de entregador parceiro via integração iFood. | Importante |
| **RF009** | Atendimento por Voz (IA) | Realização de pedidos por chamada de voz em tempo real com IA. | Desejável |

### Requisitos Não Funcionais (URPS+)

| ID | Categoria (FURPS+) | Nome | Descrição | Prioridade |
| :--- | :--- | :--- | :--- | :---: |
| **RNF001** | **U**sabilidade | Fluxo Conversacional | Navegação guiada por menus, botões e telas interativas (WhatsApp Flows). | Essencial |
| **RNF002** | **R**eliability (Confiabilidade) | Segurança e Webhooks | Validação de assinatura dos webhooks e criptografia de tokens de acesso. | Essencial |
| **RNF003** | **R**eliability (Confiabilidade) | Idempotência de Pedidos | Prevenção de pedidos ou cobranças duplicadas em falhas de rede. | Essencial |
| **RNF004** | **P**erformance (Desempenho) | Baixa Latência | Resposta rápida nos webhooks do WhatsApp e baixa latência no áudio da IA. | Importante |
| **RNF005** | **S**uportabilidade | Logs e Monitoramento | Registro estruturado de erros e eventos nas integrações externas. | Importante |
| **RNF006** | **+** Implementação | Linguagem de Programação | Desenvolvimento da aplicação utilizando Java. | Essencial |
| **RNF007** | **+** Implementação | Framework Back-end | Utilização do framework Spring Boot na construção da API. | Essencial |
| **RNF008** | **+** Interface Externa | APIs de Terceiros | Comunicação via REST/Webhooks com Meta, Mercado Pago, OpenAI e iFood. | Essencial |


## Recursos
- Cardápio interativo
- Telas interativas (WhatsApp Flows)
- Mensagens interativas
- Alocação automático de entregador 
- Ligação em tempo real

## Integrações
- **WhatsApp Business Cloud** — API Oficial da Meta
- **Mercado Pago** — Pagamento via Pix e link de cartão
- **OpenAI** — ChatGPT e ChatGPT Live (Realtime API)
- **iFood** — Alocação logística de entregador

## Autor
- [@eyenessus](https://www.github.com/eyenessus)


## Links
[![linkedin](https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/emersoon/)



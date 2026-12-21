# Plataforma E-commerce D2C — Full Stack (Next.js + Node.js + MySQL)

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

Plataforma completa de e-commerce D2C (*Direct-to-Consumer*) desenvolvida para operação real de varejo de vestuário, cobrindo desde o catálogo com variações por SKU (cor × tamanho) até checkout transparente com múltiplos gateways, cálculo de frete em tempo real, emissão de etiquetas logísticas e painel administrativo com controle de estoque e relatórios financeiros.

---

## Problema de Negócio Resolvido

Lojas de vestuário D2C precisam de controle preciso de estoque por grade (Cor × Tamanho), checkout sem atrito com pagamento instantâneo (PIX e cartão tokenizado), cálculo dinâmico de frete por CEP e automação operacional pós-venda (baixa de estoque, confirmação de pagamento, emissão de etiqueta e notificações transacionais) — sem depender de mensalidades ou taxas extras de plataformas engessadas.

---

## Arquitetura e Fluxo de Funcionamento

```mermaid
flowchart LR
    U[Cliente / Navegador] -->|HTTPS| FE[Frontend Next.js<br/>Vercel + Blob Storage]
    A[Administrador] -->|JWT Admin| FE
    FE -->|REST API + JWT| BE[Backend Node.js / Express<br/>Railway]
    BE -->|Transactions SQL| DB[(MySQL 8<br/>Produtos, SKUs, Pedidos)]
    BE -->|mTLS + OAuth2| INTER[API Banco Inter PIX]
    BE -->|Tokenização SDK v2| MP[API Mercado Pago Cartão]
    BE -->|Cotação + Etiqueta| ME[API Melhor Envio]
    BE -->|HTTP API| EMAIL[Provedor Transacional<br/>Brevo / SMTP]
    INTER -->|Webhook / Sync Ativo| BE
    MP -->|Webhook| BE
```

### Fluxo Principal de Compra
1. **Catálogo e Grade de SKUs:** O cliente navega por linhas e categorias, seleciona cor (atualizando a galeria de fotos dinamicamente) e tamanho, com validação de disponibilidade em tempo real.
2. **Frete e Checkout Transparente:** O backend consulta a API do Melhor Envio por CEP e pesos/dimensões dos itens, calcula descontos elegíveis no servidor (nunca confiando em totais enviados pelo cliente) e abre transação no MySQL.
3. **Pagamento e Reserva de Estoque:**
   - **Cartão de Crédito:** O frontend tokeniza os dados do cartão via **Mercado Pago SDK v2** (sem trafegar dados sensíveis pelo servidor da loja) e envia apenas o `token` gerado.
   - **PIX:** O backend autentica via **mTLS (certificado + chave privada)** no Banco Inter, gera a cobrança `cob` com `txid` único e reserva o estoque temporariamente (`reserved_stock`).
4. **Confirmação Idempotente:** A confirmação ocorre via **Webhook** ou **Sincronização Ativa** (`GET /pix/v2/cob/{txid}`) dentro de uma transação SQL com `FOR UPDATE`, evitando baixa dupla de estoque ou disparo duplicado de e-mails.
5. **Expedição e Pós-Venda:** No painel administrativo, o gestor gera a etiqueta no Melhor Envio (com validação explícita de saldo em carteira antes de alterar o status do pedido) e dispara o código de rastreio por e-mail.

---

## Stack Tecnológica e Decisões de Engenharia

- **Frontend:** Next.js 16 (App Router), React 19, Tailwind CSS e Vercel Blob para armazenamento de imagens de produtos.
- **Backend:** Node.js + Express em arquitetura modular (`auth`, `products`, `checkout`, `payments`, `shipping`, `customer`, `admin`, `notifications`).
- **Banco de Dados:** MySQL 8 com `mysql2/promise` em pool de conexões e transações ACID para criação de pedidos e baixa de estoque.
- **Segurança & Validação:**
  - Senhas com hash `bcrypt` e autenticação via JWT separado para clientes e administradores (`requireAuth` / `requireAdmin`).
  - Verificação de e-mail pós-compra: o cliente conclui a compra sem atrito, mas precisa confirmar o e-mail para acessar a área de acompanhamento (`/conta`).
  - Preços, fretes e descontos recalculados exclusivamente no backend a partir dos registros do banco.
- **Resiliência em Integrações:**
  - Fallback de transporte de e-mail: suporte a HTTP API (Brevo / Resend na porta 443) além de SMTP tradicional, contornando bloqueios de porta 587 em ambientes PaaS.
  - Validação estrita de resposta em APIs externas (Mercado Pago e Melhor Envio) para impedir falso-positivo de pedido pago ou enviado sem confirmação real.

---

## Exemplos de Entrada e Saída (Payloads Fictícios)

### 1. Criação de Pedido (`POST /api/v1/checkout/orders`)

**Entrada (Request):**
```json
{
  "customer": {
    "name": "João Silva",
    "email": "joao.silva@exemplo.com",
    "phone": "11999990000",
    "cpf": "12345678900"
  },
  "shipping": {
    "fee": 14.90,
    "serviceName": "Correios PAC",
    "postalCode": "01001000",
    "street": "Praça da Sé",
    "number": "100",
    "complement": "Apto 12",
    "neighborhood": "Sé",
    "city": "São Paulo",
    "state": "SP"
  },
  "items": [
    {
      "skuId": 42,
      "quantity": 2
    }
  ],
  "paymentMethod": "pix"
}
```

**Saída (Response `201 Created`):**
```json
{
  "status": "success",
  "message": "Pedido gerado com sucesso!",
  "data": {
    "orderId": 1048,
    "status": "pendente",
    "totalAmount": 134.70,
    "paymentMethod": "pix",
    "pixCopyPaste": "00020101021226850014BR.GOV.BCB.PIX...",
    "pixQrCode": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."
  }
}
```

---

## Demonstração

> Insira abaixo capturas de tela ou GIFs do sistema em funcionamento após subir as imagens na pasta `docs/screenshots/`:

- **Vitrine e Seleção de Variantes (Cor × Tamanho):**
  `![Vitrine da Loja](docs/screenshots/vitrine.png)`
- **Checkout Transparente (PIX e Cartão Tokenizado):**
  `![Checkout Transparente](docs/screenshots/checkout.png)`
- **Painel Administrativo (Pedidos, Estoque e Etiquetas):**
  `![Painel Admin](docs/screenshots/admin.png)`

---

## Configuração Local

1. Copie `.env.example` para `backend/.env` e `frontend/.env.local` preenchendo suas credenciais de teste.
2. Instale as dependências e inicie os serviços:
   ```bash
   cd backend && npm install && npm run dev
   cd frontend && npm install && npm run dev
   ```

---

> **Aviso Legal:** Todos os direitos reservados. Este repositório é exclusivamente para fins de demonstração técnica e portfólio; a cópia, redistribuição ou uso comercial não são autorizados.

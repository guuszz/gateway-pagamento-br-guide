<div align="center">

# 💳 Gateway de Pagamento BR

**Guia opinativo e sem enrolação pra escolher gateway de pagamento no Brasil.**

Mantido por [@guuszz](https://github.com/guuszz) · v1 publicado em 2026-05-28

<p>
  <img src="https://img.shields.io/badge/Status-v1-blue?style=flat-square" alt="Status v1" />
  <img src="https://img.shields.io/badge/Idioma-PT--BR-009c3b?style=flat-square" alt="PT-BR" />
  <img src="https://img.shields.io/github/stars/guuszz/gateway-pagamento-br-guide?style=flat-square" alt="Stars" />
  <img src="https://img.shields.io/github/last-commit/guuszz/gateway-pagamento-br-guide?style=flat-square" alt="Last commit" />
</p>

</div>

---

> Este guia é **opinião baseada em pesquisa + alguma vivência real**, não wiki neutra. Se quiser tabelas frias e neutras, vai no site de cada gateway. Aqui eu te digo o que escolher e por quê, com transparência sobre o que usei na pele e o que só estudei.

## 📜 Índice

- [Pra quem é isso](#-pra-quem-é-isso)
- [TL;DR: escolha em 30 segundos](#-tldr-escolha-em-30-segundos)
- [Os players em 2026](#-os-players-em-2026)
- [Por caso de uso](#-por-caso-de-uso)
- [Comparativo técnico](#-comparativo-técnico)
- [Pegadinhas que ninguém te conta](#-pegadinhas-que-ninguém-te-conta)
- [Sobre PIX especificamente](#-sobre-pix-especificamente)
- [Checklist final](#-checklist-final-antes-de-escolher)
- [Como contribuir](#-como-contribuir)

---

## 👋 Pra quem é isso

- Dev brasileiro que precisa **receber dinheiro num projeto** (SaaS, e-commerce, marketplace, freelance)
- Está olhando 10 gateways e não sabe escolher
- Já errou pelo menos uma vez e quer ouvir alguém que errou primeiro

**Não é pra ti se:**
- Quer tutorial passo a passo de integração. Vai na doc oficial de cada gateway.
- Quer comparativo neutro de marketing. Esse aqui é opinativo.
- Não cobra em real. Esse guia é específico do mercado BR.

---

## ⚡ TL;DR: escolha em 30 segundos

| Seu caso | Use isto |
|---|---|
| SaaS BR pra brasileiros | **[Asaas](#asaas)** + PIX |
| SaaS internacional | **[Stripe internacional](#stripe-internacional)** |
| E-commerce BR pequeno/médio | **[Yampi](#yampi)** |
| E-commerce ticket alto / internacional | **[Cartpanda](#cartpanda)** |
| Checkout pro consumidor BR | **[Mercado Pago](#mercado-pago)** (com ressalva) |
| Marketplace com split | **[Pagar.me](#pagarme)** |
| Freelancer PJ recebendo | PIX direto via banco, sem gateway |
| Recorrência mensal automática | **[Asaas](#asaas)** |
| Banking-as-a-Service | **[Stark Bank](#stark-bank)** |

> ⚠️ Recomendações acima são opinião do mantenedor. Valida com tua realidade antes de implementar.

---

## 🎯 Os players em 2026

> **Como ler:** cada gateway tem uma linha de TL;DR honesta sobre meu nível de experiência com ele. "Já usei" significa em projeto real. "Só pesquisei" significa que analisei docs e pricing mas não rodei em produção.

### <a id="pix-direto"></a>PIX direto (via Banco Central)

> **TL;DR:** Modalidade nativa do Banco Central. O BCB cobra zero por transação. Cada banco define a taxa dele (geralmente R$0 pra PF e variável pra PJ). Pra integração direta, precisa de certificado ICP-Brasil, que não é o mesmo do e-CNPJ comum.

- 🔗 **Fonte oficial:** https://www.bcb.gov.br/estabilidadefinanceira/pix
- **Forças:** zero taxa pelo BCB. Disponibilidade universal. Confirmação em segundos.
- **Onde dói:** integração direta exige certificado pago. API varia por banco. Recorrência automática (Pix Automático) ainda em ramp-up nos bancos em 2026.
- **Use se:** ticket baixo, freelance, doação, ou já tem certificado por outro motivo.
- **Não use se:** precisa de recorrência, antecipação de recebíveis, ou de dashboard com relatórios prontos.
- **Experiência:** só pesquisei.

---

### <a id="asaas"></a>Asaas

> **TL;DR:** Gateway PJ-only brasileiro com PIX gratuito até 30 transações/mês (depois R$2). Sem mensalidade, API REST que dá pra ler em 10 minutos. Olhei a fundo quando estava estruturando cobrança no OFICINA, ainda não conectei em produção. Pra começar SaaS BR, é o caminho de menor atrito que achei.

- 🔗 **Fonte oficial:** https://www.asaas.com/precos-e-taxas
- **Taxas verificadas em 2026-05-28:**
  - PIX: 30 grátis/mês PJ, depois R$2/transação (promo 3 meses: R$0,99)
  - Boleto: R$1,99 (promo 3m: R$0,99)
  - Débito: 1,89% + R$0,35
  - Crédito à vista: 2,99% + R$0,49
  - Crédito 2-6x: 3,49% + R$0,49
  - Crédito 7-12x: 3,99% + R$0,49
  - NF-e automática: R$0,49/documento
- **Forças:** PIX free no início ajuda em CAC, doc clara, recorrência funciona, sem mensalidade.
- **Onde dói:** PJ-only (não aceita PF). Dashboard não é o mais bonito do mercado. Antecipação de recebíveis tem juros que podem assustar (1,25%/mês cartão, 5,79%+/mês boleto).
- **Use se:** começando SaaS BR, tem CNPJ, ticket médio/baixo.
- **Não use se:** é pessoa física, ou vende internacional.
- **Experiência:** só pesquisei (no contexto do OFICINA).

```ts
// Cria cobrança PIX no Asaas (Node)
// Doc oficial: https://docs.asaas.com/reference/criar-nova-cobranca
// Token vai em env, NUNCA hardcoded
const response = await fetch('https://api.asaas.com/v3/payments', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'access_token': process.env.ASAAS_API_KEY!,
  },
  body: JSON.stringify({
    customer: 'cus_xxx',          // ID do cliente já cadastrado
    billingType: 'PIX',
    value: 49.90,
    dueDate: '2026-06-15',        // formato YYYY-MM-DD
    description: 'Assinatura Pro',
  }),
});

const payment = await response.json();
// payment.id é o ID. Busque o QR code via:
// GET https://api.asaas.com/v3/payments/{payment.id}/pixQrCode
```

> Snippet baseado em padrão público da doc. Testar em sandbox antes de subir em prod.

---

### <a id="stripe-br"></a>Stripe BR (operação local)

> **TL;DR:** Operação local da Stripe, resultado da aquisição da Pagar.me. Cartão nacional 3,99% + R$0,39, PIX 1,19% mas com acesso por convite. Não cheguei a integrar. Pelos números, é caro pra ticket baixo BR, e PIX por convite atrasa MVP. Faz sentido quando o projeto justifica o ticket.

- 🔗 **Fonte oficial:** https://stripe.com/br/pricing
- **Taxas verificadas em 2026-05-28:**
  - Cartão nacional: 3,99% + R$0,39
  - Cartão internacional: +2% sobre a taxa nacional
  - PIX: 1,19% (acesso por convite)
  - Boleto: R$3,45 por boleto pago
- **Forças:** doc é referência mundial, API limpa, integração rápida pra dev experiente.
- **Onde dói:** ticket caro pra começar BR. PIX bloqueado por convite. Comunidade reporta KYC mais rígido que concorrentes.
- **Use se:** projeto com ticket alto, time experiente, planeja crescer ao ponto de justificar a taxa.
- **Não use se:** começando do zero com volume baixo.
- **Experiência:** só pesquisei.

---

### <a id="stripe-internacional"></a>Stripe internacional

> **TL;DR:** Stripe original, operando em USD/EUR/outras moedas. Não aceita BRL pra empresa BR. Use só se tua empresa é PJ no exterior ou recebe em moeda estrangeira. Quase caí nessa quando comecei a olhar Stripe pelo Twitter dos gringos, achando que era a mesma. Não é.

- 🔗 **Fonte oficial:** https://stripe.com/pricing
- **Use se:** PJ no exterior, recebe em moeda estrangeira, ou vai abrir LLC nos EUA.
- **Não use se:** empresa BR recebendo BRL. Vai descobrir só no KYC.
- **Experiência:** só pesquisei.

---

### <a id="mercado-pago"></a>Mercado Pago

> **TL;DR:** Maior plataforma BR de pagamento ao consumidor. Checkout familiar pro brasileiro, conversão alta na teoria. **Usei em e-commerce e a dor real foi outra:** o antifraude é agressivo, **nega muitos pedidos válidos**. Cliente com cartão certo, saldo, dados batendo, e MP cancelando. Conversão sofre, especialmente em ticket alto. Bom checkout mas você paga em pedido perdido.

- 🔗 **Fonte oficial:** https://www.mercadopago.com.br/ajuda/custo-receber-pagamentos_220
- **Taxas:** não consegui extrair via web no momento da publicação. Verifica direto no link oficial.
- **Forças:** brand recognition no consumidor BR, checkout sem fricção, integração simples.
- **Onde dói:** antifraude que recusa pedidos válidos. Dashboard pesado. Hold de saldo nos primeiros recebimentos (especialmente conta nova). Webhooks às vezes disparam evento duplicado.
- **Use se:** vende direto pro consumidor final BR e prioriza confiança da marca no checkout.
- **Não use se:** ticket alto onde cada pedido recusado dói, ou sem ter um gateway secundário pra capturar o que MP nega.
- **Experiência:** ✅ usei em e-commerce.

---

### <a id="pagarme"></a>Pagar.me

> **TL;DR:** Plataforma BR fundada em 2013, hoje parte do Stripe BR. Forte em split de pagamento (marketplace). Pricing via vendas, não publica número no site. Não cheguei a usar.

- 🔗 **Fonte oficial:** https://pagar.me/precos
- **Taxas:** pricing por contato. Não publica no site público.
- **Forças:** split nativo robusto, usado por marketplaces BR consolidados. Doc decente.
- **Onde dói:** sem self-service pricing. Onboarding via comercial pode atrasar projeto pequeno.
- **Use se:** marketplace com split de pagamento. Volume razoável que justifica negociação.
- **Não use se:** projeto solo começando.
- **Experiência:** só pesquisei.

---

### <a id="iugu"></a>Iugu

> **TL;DR:** Foco em SaaS e recorrência. Plataforma madura, integrada por muitos SaaS BR conhecidos. Pricing via contato. Não cheguei a usar. Reputação na comunidade é "robusto mas caro pra começar".

- 🔗 **Fonte oficial:** https://iugu.com/precos
- **Taxas:** pricing customizado. Sem self-service.
- **Forças:** módulos de cobrança, recorrência e split bem desenvolvidos. 140+ endpoints na API.
- **Onde dói:** sem pricing público, onboarding via comercial, ticket inicial pode ser alto.
- **Use se:** SaaS com volume já justificando negociação.
- **Não use se:** começando do zero sem MRR.
- **Experiência:** só pesquisei.

---

### <a id="vindi"></a>Vindi

> **TL;DR:** Especialista em assinatura. Foco em clubes de assinatura, faculdades, SaaS. Pricing customizado. Não cheguei a usar. Vale considerar se recorrência é o core do produto.

- 🔗 **Fonte oficial:** https://vindi.com.br/precos/
- **Taxas:** customizado por contato.
- **Use se:** produto baseado 100% em recorrência, com volume razoável.
- **Não use se:** uso geral one-shot.
- **Experiência:** só pesquisei.

---

### <a id="stark-bank"></a>Stark Bank

> **TL;DR:** Banking-as-a-Service. Não é gateway de pagamento tradicional, é infra bancária. Use se precisa abrir conta bancária white-label dentro do teu produto. Pra cobrança comum, é overkill.

- 🔗 **Fonte oficial:** https://starkbank.com
- **Use se:** fintech, produto financeiro, infra bancária integrada.
- **Não use se:** quer só receber pagamento. Existem opções mais simples.
- **Experiência:** só pesquisei.

---

### <a id="efi"></a>EFI (ex-Gerencianet)

> **TL;DR:** Gateway brasileiro independente. Aceita PF e PJ, sem mensalidade. PIX 1,19% depois de 30 grátis/mês, boleto R$3,45. Não cheguei a usar. Forte em boleto e carnê, então faz sentido se teu público ainda compra por boleto (boa parte do interior BR).

- 🔗 **Fonte oficial:** https://sejaefi.com.br/tarifas
- **Taxas verificadas em 2026-05-28:**
  - PIX app: 30 grátis/mês, depois 1,19%
  - PIX API: 1,19%
  - PIX Automático: R$3,50
  - Boleto: R$3,45 por folha paga (emissão grátis)
  - Carnê: R$3,45 por folha paga
  - Crédito à vista: 3,49%
  - Crédito 2-6x: 3,99%
  - Crédito 7-12x: 4,39%
- **Forças:** aceita PF (raro no mercado), sem mensalidade, forte em boleto/carnê.
- **Onde dói:** marca menos conhecida que MP/Stripe, então cliente pode estranhar se não usar checkout transparente.
- **Use se:** seu público compra por boleto, ou você é PF/MEI sem CNPJ pra abrir Asaas.
- **Não use se:** seu cliente é 100% urbano e nunca usou boleto.
- **Experiência:** só pesquisei.

---

### <a id="cartpanda"></a>Cartpanda

> **TL;DR:** Plataforma de checkout focada em dropshipping e info-produto, com forte presença em vendas internacionais. **Já usei em e-commerce.** Dos que rodei, foi o mais leve em conversão, especialmente em ticket alto e operação fora do Brasil. Cobra mensalidade em USD ($29 a $299) mais ~9% por venda. Só faz sentido se ticket médio alto, senão a margem some.

- 🔗 **Fonte oficial:** https://www.cartpanda.com/pricing
- **Planos verificados em 2026-05-28:**
  - Basics: $0/mês
  - Light: $0,99/mês + 9,9% + $1 por venda
  - Starter: $29/mês + 9,5% + $1 por venda
  - Premium: $99/mês + 9% + $1 por venda
  - Advanced: $299/mês + 8,5% + $1 por venda
- **Forças:** conversão alta em dropshipping, suporte a venda internacional (USD), checkout otimizado.
- **Onde dói:** taxa por venda alta (~9%). Mensalidade em USD pesa em real desvalorizado. Não é puro gateway, é plataforma de checkout completa.
- **Use se:** dropshipping ou info-produto com ticket médio/alto, principalmente venda internacional.
- **Não use se:** ticket baixo BR. A taxa de 9% come a margem.
- **Experiência:** ✅ usei em e-commerce.

---

### <a id="yampi"></a>Yampi

> **TL;DR:** Plataforma BR de e-commerce com checkout próprio. **Já usei.** Plano grátis tem 2,5% por pedido sem mensalidade, planos pagos vão de R$47 a R$527/mês com taxa caindo até 1,5%. Mais barata que Cartpanda mas com foco menor em conversão internacional. Boa pra operação BR pequena/média que quer loja completa, não só checkout.

- 🔗 **Fonte oficial:** https://www.yampi.com.br/planos
- **Planos verificados em 2026-05-28:**
  - Basic: R$0/mês + 2,5% por pedido pago
  - Essential: R$47/mês + 2,5%
  - Starter: R$157/mês + 2,0%
  - Pro: R$527/mês + 1,5%
  - Business: customizado
- **Forças:** plano grátis com 2,5% é difícil de bater. Loja virtual completa, não só checkout. Suporte BR.
- **Onde dói:** foco BR (não brilha em internacional). Cobra cartão de crédito mesmo no plano free (charge só se houver venda).
- **Use se:** operação e-commerce BR pequena ou média, quer loja completa e checkout no mesmo lugar.
- **Não use se:** vende internacional ou só precisa de checkout standalone.
- **Experiência:** ✅ usei em e-commerce.

---

## 🧩 Por caso de uso

### SaaS BR com recorrência mensal

- **Principal:** Asaas. PIX gratuito até 30/mês é único no mercado, recorrência funciona, onboarding PJ rápido.
- **Alternativa:** Iugu. Mais maduro pra SaaS mas pricing via contato, só vale quando MRR justifica.
- **Trade-off:** Se vende internacional, esquece Asaas, vai pra Stripe.

### E-commerce BR pequeno ou médio

- **Principal:** Yampi. Plano grátis com 2,5% é difícil de bater. Loja completa.
- **Alternativa:** Mercado Pago Checkout Pro. Conversão alta no consumidor final mas com o antifraude que recusa pedidos válidos.
- **Trade-off:** Yampi é a casa completa, MP é o checkout familiar. Se você só quer plug-and-play de checkout num site próprio, MP. Se quer loja inteira, Yampi.

### E-commerce ticket alto ou internacional (dropshipping, info-produto)

- **Principal:** Cartpanda. Dos que usei, foi o mais leve em conversão. Caro se ticket baixo.
- **Alternativa:** Shopify + gateway, se quer plataforma global mais conhecida.
- **Trade-off:** Cartpanda é otimizado pra conversão BR/internacional. Vale a taxa só se ticket sustenta.

### Freelancer PJ recebendo de clientes

- **Principal:** PIX direto via app do banco. R$0 de taxa.
- **Alternativa:** Asaas link de pagamento. Use se precisa de NF-e automática ou cobrança recorrente.
- **Trade-off:** Pra volume baixo, gateway é overhead. PIX manual basta.

### Marketplace com split payment

- **Principal:** Pagar.me. Split nativo robusto, usado por marketplaces BR consolidados.
- **Alternativa:** Mercado Pago Marketplace API.
- **Trade-off:** Split feito à mão é meses de implementação e risco regulatório. Vale o ticket do gateway.

### Plataforma educacional (cursos)

- **Modelo mensal (assinatura):** Asaas, com recorrência nativa.
- **Modelo vitalício (one-shot):** Cartpanda (se internacional + ticket alto) ou Yampi (se BR).
- **Alternativa creator economy:** Hotmart ou Kiwify, se você quer vender via afiliados.
- **Trade-off:** Cursos têm 2 modelos opostos. Escolha o gateway pelo modelo de receita.

### Doações / financiamento coletivo

- **Principal:** PIX direto via QR Code estático. Zero taxa.
- **Alternativa:** Asaas link de pagamento, se precisa de comprovante automático.
- **Trade-off:** Ticket pequeno e variável. Qualquer taxa percentual corta margem demais.

---

## 📊 Comparativo técnico

> Taxas conferidas em 2026-05-28 nas fontes oficiais linkadas. Confirma sempre antes de decidir.

| Critério | Stripe BR | Asaas | EFI | MP | Cartpanda | Yampi |
|---|---|---|---|---|---|---|
| Modelo | Gateway | Gateway PJ | Gateway | Gateway | Checkout+Loja | Checkout+Loja |
| Taxa cartão à vista | 3,99% + R$0,39 | 2,99% + R$0,49 | 3,49% | _verificar_ | ~9% + $1 | 2,5% (plano free) |
| Taxa PIX | 1,19% (convite) | R$2 após 30 grátis | 1,19% após 30 | _verificar_ | via gateway | via gateway |
| Taxa boleto | R$3,45 | R$1,99 | R$3,45 | _verificar_ | via gateway | via gateway |
| Mensalidade | Não | Não | Não | Não | $0 a $299 | R$0 a R$527 |
| Aceita PF | _verificar_ | Não (PJ-only) | Sim | Sim | Sim | Sim |
| Split payment | _verificar_ | Sim (subcontas) | _verificar_ | Sim | N/A | N/A |
| Sandbox grátis | Sim | Sim | Sim | Sim | Sim | Sim |
| Vivência minha | Só pesquisei | Só pesquisei | Só pesquisei | E-commerce ✅ | E-commerce ✅ | E-commerce ✅ |

---

## 🪤 Pegadinhas que ninguém te conta

> **A seção mais valiosa.** Coisa que só se descobre apanhando.

1. **Stripe BR ≠ Stripe internacional.** São produtos separados. Pra empresa BR receber em BRL, tem que ser Stripe BR (que era a Pagar.me). Se você abre conta na Stripe global achando que serve, descobre só no KYC.

2. **Mercado Pago nega muitos pedidos por antifraude agressivo.** Aprendi fazendo e-commerce: cliente com cartão válido, dados certos, saldo na conta, e a transação cancelava. Você paga em conversão perdida. Pra ticket alto, dói mais ainda. Vale ter um gateway secundário pra capturar o que MP recusa.

3. **Webhook de gateway pode disparar o mesmo evento duas vezes.** Gateway não garante exactly-once delivery. Sem idempotência (check do `transaction_id` antes de processar), você cobra cliente duas vezes ou cria pedido duplicado. Solução: tabela `processed_webhooks` com transaction_id como PK + check antes de qualquer side effect. 10 linhas que evitam pesadelo.

4. **PIX direto via Banco Central exige certificado digital ICP-Brasil.** Não é o e-CNPJ comum. Custa R$150 a R$400/ano e tem que renovar. Pra começar, gateway compensa porque já cuida disso por você.

5. **Asaas é PJ-only.** Não adianta tentar abrir conta como pessoa física, precisa CNPJ ativo. Pra freelancer PF, vai de PIX direto via app do banco pessoal.

> 💡 Achou pegadinha nova? Abre um PR. Essa seção cresce com contribuição.

---

## 🚀 Sobre PIX especificamente

### Quando vale a pena ir direto via Banco Central (sem gateway)

Vale se: (1) você já tem certificado ICP-Brasil por outro motivo, (2) volume alto o suficiente pra justificar a complexidade de manter integração com Banco Central + banco emissor, (3) zero tolerância a taxa percentual. Pra maioria dos projetos começando, gateway compensa porque já cuida do certificado e de N detalhes.

### QR Code dinâmico vs estático

- **Estático:** mesmo QR code pra todas cobranças. Use pra doação, pagamento PF, gorjeta. Sem rastreio individual.
- **Dinâmico:** 1 QR code por cobrança, com valor + descrição embutidos. Use pra cobrança de SaaS, e-commerce, qualquer caso onde você precisa saber quem pagou o quê.

### BR-Code parsing

Recomendação: usar lib existente. Vou publicar uma própria (`pix-utils`) no npm em breve. Por enquanto, alternativas BR conhecidas resolvem.

### Webhook de PIX recebido: quais bancos suportam

> Tabela em construção. Bancos relevantes em 2026: Inter, Sicoob, Bradesco, Itaú, Santander, BB, Caixa, Nubank, C6, Original. Doc de webhook varia por banco. Inter e Sicoob têm reputação de doc mais limpa.

### PIX recorrente automático (Pix Automático)

Lançado em out/2025. Em 2026 ainda em ramp-up nos bancos. Asaas e EFI já tem suporte. Use só se seu caso de uso justifica (assinatura recorrente sem cartão), porque a maturidade ainda é nova.

---

## ✅ Checklist final antes de escolher

Responde essas perguntas honestamente. A escolha quase sempre cai sozinha depois.

- [ ] Tem CNPJ ativo?
- [ ] Vai cobrar cartão internacional?
- [ ] Precisa de recorrência mensal/anual?
- [ ] Precisa de split (marketplace)?
- [ ] Vai integrar em SaaS, e-commerce ou marketplace?
- [ ] Qual ticket médio esperado?
- [ ] Qual MRR esperado em 12 meses?
- [ ] Volume de transações esperado por mês?
- [ ] Tem time pra implementar webhook reliable?
- [ ] Precisa de NF-e automática?
- [ ] Vai vender pra PJ ou PF?

---

## 🤝 Como contribuir

Esse guia melhora com cada experiência real. Ver [CONTRIBUTING.md](./CONTRIBUTING.md) pra detalhes, mas resumão:

- ✅ **Taxa errada?** Abre PR corrigindo + link oficial atualizado
- ✅ **Experiência diferente?** Abre issue contando o caso
- ✅ **Novo gateway?** PR seguindo o mesmo template das seções existentes
- ✅ **Opinião enviesada?** Issue com argumento. Vou considerar honestamente.

---

## 📅 Histórico

- **2026-05-28** — v1 publicado. Cobertura inicial de 12 plataformas, taxas verificadas em fonte oficial pros 5 principais, vivência real em 3 (MP, Cartpanda, Yampi).

---

## 📜 Licença

[MIT](./LICENSE). Use, copie, modifique, distribua. Atribuição apreciada mas não exigida.

---

<div align="center">
  <sub>Feito com cafeína em Vitória da Conquista, BA, por <a href="https://github.com/guuszz">@guuszz</a></sub>
</div>

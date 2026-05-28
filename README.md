<div align="center">

# 💳 Gateway de Pagamento BR

**Guia opinativo e sem enrolação pra escolher gateway de pagamento no Brasil.**

Mantido por [@guuszz](https://github.com/guuszz) · Última revisão: 2026-05-28

<p>
  <img src="https://img.shields.io/badge/Status-WIP-yellow?style=flat-square" alt="Status WIP" />
  <img src="https://img.shields.io/badge/Idioma-PT--BR-009c3b?style=flat-square" alt="PT-BR" />
  <img src="https://img.shields.io/github/stars/guuszz/gateway-pagamento-br-guide?style=flat-square" alt="Stars" />
  <img src="https://img.shields.io/github/last-commit/guuszz/gateway-pagamento-br-guide?style=flat-square" alt="Last commit" />
</p>

</div>

---

> Este guia é **opinião baseada em experiência real**, não wiki neutra. Se quiser tabelas frias, vai no site de cada gateway. Aqui eu te digo **o que escolher e por quê**.

## 📜 Índice

- [Pra quem é isso](#-pra-quem-é-isso)
- [TL;DR — escolha em 30 segundos](#-tldr--escolha-em-30-segundos)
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
- Quer tutorial passo-a-passo de integração (vai na doc oficial de cada gateway)
- Quer comparativo neutro de marketing (esse aqui é **opinativo**)
- Não cobra em real (esse guia é específico do mercado BR)

---

## ⚡ TL;DR — escolha em 30 segundos

| Seu caso | Use isto |
|---|---|
| SaaS BR pra brasileiros | **[Asaas](#asaas)** + PIX |
| SaaS internacional | **[Stripe internacional](#stripe-internacional)** |
| E-commerce simples | **[Mercado Pago Checkout Pro](#mercado-pago)** |
| Marketplace com split | **[Pagar.me](#pagarme)** |
| Freelancer PJ recebendo | **PIX direto via banco — sem gateway** |
| Recorrência mensal automática | **[Asaas](#asaas)** ou **[Iugu](#iugu)** |
| Banking-as-a-Service | **[Stark Bank](#stark-bank)** |

> ⚠️ As recomendações acima são opinião do mantenedor. Valida com tua realidade antes de implementar.

---

## 🎯 Os players em 2026

Cada seção segue o mesmo template: TL;DR opinativo · Forças · Onde dói · Quando usar / não usar · Link oficial de preços.

### <a id="pix-direto"></a>PIX direto (via Banco Central)

> **TL;DR:** _preencher em 1 linha opinativa_

- 🔗 **Fonte oficial:** https://www.bcb.gov.br/estabilidadefinanceira/pix
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="asaas"></a>Asaas

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://www.asaas.com/precos
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

```ts
// Código mínimo pra cobrar PIX — preencher snippet real
```

---

### <a id="stripe-br"></a>Stripe BR (operação local)

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://stripe.com/br/pricing
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="stripe-internacional"></a>Stripe internacional

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://stripe.com/pricing
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="mercado-pago"></a>Mercado Pago

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://www.mercadopago.com.br/developers
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="pagarme"></a>Pagar.me

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://pagar.me/precos
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="iugu"></a>Iugu

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://iugu.com/precos
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="vindi"></a>Vindi

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://vindi.com.br/precos/
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="stark-bank"></a>Stark Bank

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://starkbank.com/pt-br/precos
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

### <a id="efi"></a>EFI (ex-Gerencianet)

> **TL;DR:** _preencher_

- 🔗 **Fonte oficial:** https://www.efipay.com.br/precos
- **Forças:** _preencher_
- **Onde dói:** _preencher_
- **Use se:** _preencher_
- **Não use se:** _preencher_

---

## 🧩 Por caso de uso

### SaaS com recorrência mensal

**Recomendação principal:** _preencher_
**Alternativa:** _preencher_
**Por quê:** _preencher_

### E-commerce one-shot (produtos físicos)

**Recomendação principal:** _preencher_
**Alternativa:** _preencher_
**Por quê:** _preencher_

### Freelancer PJ recebendo de clientes

**Recomendação principal:** _preencher_
**Alternativa:** _preencher_
**Por quê:** _preencher_

### Marketplace com split payment

**Recomendação principal:** _preencher_
**Alternativa:** _preencher_
**Por quê:** _preencher_

### Plataforma educacional (cursos)

**Recomendação principal:** _preencher_
**Alternativa:** _preencher_
**Por quê:** _preencher_

### Doações / financiamento coletivo

**Recomendação principal:** _preencher_
**Alternativa:** _preencher_
**Por quê:** _preencher_

---

## 📊 Comparativo técnico

> Valores conferidos em [DATA]. Cada cifra tem link pra fonte oficial. Sempre confirma antes de decidir.

| Critério | Stripe BR | Asaas | Mercado Pago | Pagar.me | Iugu |
|---|---|---|---|---|---|
| Taxa cartão crédito | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Taxa cartão débito | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Taxa PIX | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Taxa boleto | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Onboarding (dias úteis) | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Aceita PF (sem CNPJ)? | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Recorrência nativa? | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Split payment? | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Sandbox grátis? | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| NF-e automática? | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |
| Qualidade da API (1-10) | _opinião_ | _opinião_ | _opinião_ | _opinião_ | _opinião_ |
| Confiabilidade do webhook | _opinião_ | _opinião_ | _opinião_ | _opinião_ | _opinião_ |
| Suporte humano em PT-BR | _verificar_ | _verificar_ | _verificar_ | _verificar_ | _verificar_ |

---

## 🪤 Pegadinhas que ninguém te conta

> **A seção mais valiosa.** Coisa que só se descobre apanhando.

1. _Pegadinha 1 — preencher com situação real_
2. _Pegadinha 2_
3. _Pegadinha 3_
4. _Pegadinha 4_
5. _Pegadinha 5_

> 💡 Achou pegadinha nova? **Abre um PR** — essa seção cresce com contribuição.

---

## 🚀 Sobre PIX especificamente

### Quando vale a pena ir direto via Banco Central (sem gateway)

_preencher_

### QR Code dinâmico vs estático

_preencher_

### BR-Code parsing

_preencher (mencionar lib quando publicada)_

### Webhook de PIX recebido — quais bancos suportam

_preencher tabela: Inter, Sicoob, Bradesco, Itaú, BB..._

### PIX recorrente automático — status em 2026

_preencher_

---

## ✅ Checklist final antes de escolher

Responda essas perguntas honestamente. A escolha quase sempre cai sozinha depois.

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

Este guia melhora com cada experiência real. Ver [CONTRIBUTING.md](./CONTRIBUTING.md) pra detalhes, mas resumão:

- ✅ **Taxa errada?** Abre PR corrigindo + link oficial atualizado
- ✅ **Experiência diferente?** Abre issue contando o caso
- ✅ **Novo gateway?** PR seguindo o mesmo template das seções existentes
- ✅ **Opinião enviesada?** Issue com argumento — vou considerar honestamente

---

## 📅 Histórico

- **2026-05-28** — Esqueleto inicial publicado.

---

## 📜 Licença

[MIT](./LICENSE). Use, copie, modifique, distribua. Atribuição apreciada mas não exigida.

---

<div align="center">
  <sub>Feito com cafeína em Vitória da Conquista, BA · por <a href="https://github.com/guuszz">@guuszz</a></sub>
</div>

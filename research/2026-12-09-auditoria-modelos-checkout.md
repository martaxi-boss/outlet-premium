# Auditoria inversa — plataformas e negócios de comércio integrado
Data: 09/12/2026. Pesquisa pública; sem registos, contratação, pagamentos ou encomendas. Documento de investigação, não alteração das regras do BOOTSTRAP. 

## Objetivo e método
Partir de projetos reais, identificar a infraestrutura documentada, conferir as condições atuais do comprador e do parceiro, distinguir rede comercial de simples software de checkout. Outlet Premium pretende moda casual, calçado casual, malas/carteiras, joalharia, perfumaria e acessórios de marcas conhecidas; descontos genuínos; montra independente; checkout integrado, comerciante vendedor e recebedor, expedição/devoluções a cargo do comerciante e comissão verificável. Sem prioridade tecnológica à Shopify nesta investigação; excluir Awin segundo orientação comercial recente. Priorizar adesão sem custo fixo e redes de comerciantes já integrados, sem presumir adesão automática. Antes de publicar, revelar identidade do vendedor conforme a lei aplicável.

## 1. Casos identificados
| Negócio | Plataforma documentada | Fonte e natureza da evidência | Limitação |
|---|---|---|---|
| RetailMeNot (EUA, ofertas) | Firmly Branded Commerce | https://www.firmly.ai/destinations ; https://www.firmly.ai/blog/series-a (novembro 2026) | Checkout integrado demonstrado pelo fornecedor; não há prova de acesso de Outlet Premium ao catálogo, nem taxas públicas. |
| Furniture.com (EUA, mobiliário) | Firmly | https://www.prnewswire.com/news-releases/furniturecom-partners-with-firmly-to-launch-seamless-multi-brand-checkout-eliminating-the-final-friction-point-in-furniture-shopping-302525631.html ; https://www.digitalcommerce360.com/2026/02/24/furniture-com-launches-ai-powered-discovery-platform/amp/ | Anúncio próprio agosto 2025, confirmação imprensa fevereiro 2026; 77+ retalhistas anunciados no site (não necessariamente todos com checkout). Exemplos Rooms To Go, Raymour & Flanigan, Z Gallerie, Rugs USA. Cada comerciante gere a sua venda e expedição. |
| IndyBest/The Independent (Reino Unido) | Bolt Checkout Everywhere (antiga Tipser) | https://www.retailtouchpoints.com/features/uk-publication-shoppers-retail-point-inspiration-independent-bolt-checkout-everywhere-affiliate-marketing/118959/ (2022) | Participantes históricos Weekday, ARKET, Panda, FaceGym, Love Brand & Co., Molton Brown. Continuidade atual da parceria não confirmada. |
| Elle, Cosmopolitan, InStyle (Alemanha) | Tipser | https://www.fipp.com/news/ecommerce-opportunities-for-media-companies/ (2020) | Experiência histórica de artigos compráveis e montras; não prova rede atual aberta a publishers. |
| Throne (presentes) | Violet e Rye, em casos de estudo diferentes | https://violet.io/case-study/throne ; https://rye.com/case-studies/helping-throne-scale-to-become-the-leading-creator-gifting-platform | Demonstra encomendas automatizadas; não prova fluxo de pagamento conforme requisito nem acesso universal a comerciantes. |
| Bored of Lunch e Kings Klean | ShopThru | https://shopthru.com/platform/storefronts ; https://uk.linkedin.com/company/shopthru-com | Exemplos identificados pelo próprio fornecedor, sem teste independente de compra. Montra alojada não é prova de API gratuita para domínio próprio. |
| Complex SHOP; BuzzFeed, Vox, Refinery29, Well+Good | Bonsai | https://www.prnewswire.com/news-releases/complex-networks-partners-with-bonsai-to-launch-the-complex-shop-a-curated-marketplace-that-seamlessly-blends-content-and-commerce-300970987.html (2019); https://betakit.com/bonsai-closes-21-million-to-scale-embedded-commerce-solution-for-publishers-like-buzzfeed-vox/ (2022) | Casos históricos; 350+ integrações anunciadas em 2022, sobretudo moda/beleza; não são contagem atual nem confirmação de acesso. |
| MyBestBrands (Alemanha, outlet/designer) | Grupo ICG criado a partir de Bonsai; aquisição anunciada em abril 2024 | https://www.newswire.ca/news-releases/bonsai-enables-global-commerce-with-mybestbrands-acquisition-launches-inspiration-commerce-group-878483327.html ; https://www.mybestbrands.de/online-shops/ ; https://www.mybestbrands.de/about/versand-rueckgabe/ | Oferta de referência (Dress-for-less, YOOX, GANT, Ralph Lauren, Montblanc, Thomas Sabo, etc.). FAQ e condições atuais confirmam redirecionamento para o comerciante, não checkout integrado. Não reutilizar dados da montra sem autorização comercial. |
| Lyst (moda) | Stripe Checkout e links diretos | https://www.lyst.com/help/terms-and-conditions/ | Em Stripe Checkout Lyst é merchant of record e responde financeiramente por chargebacks. Benchmark de catálogo; não rede de API para o projeto. |
| Styla (moda) | Checkout do comerciante dentro da app/site; Shopify nas lojas ligadas e Stripe em serviços de pagamento | https://shopstyla.com/terms ; https://shopstyla.com/subprocessors | Termos descrevem comissão pós-venda, vendedor/recebedor comerciante. Não há demonstração de API B2B aberta a montras externas, rede comercial elegível ou volume efetivo. |

## 2. Seleção de plataformas
Prioridade inicial de validação comercial: ShopThru, depois Firmly (se custo e catálogo satisfatórios). Nenhuma plataforma nem país está aprovado.

### ShopThru
- https://shopthru.com/ ; https://shopthru.com/solutions/publishers ; https://shopthru.com/platform/storefronts
- https://shopthru.com/publisher-terms ; https://shopthru.com/advertiser-terms ; https://gene.co.uk/work/products-and-innovation/shopthru
- Condições públicas de publishers (datadas 26/10/2023) indicam adesão gratuita (2.1.4), comissões por anunciante, admissão por anunciante (3.3), restrição de contornar a rede (3.4), confirmação de transações e limiar de pagamento GBP 25 (secção 6); verificar versão contratual atual, condições de API e país. Não prova que API e implementação própria sejam gratuitas.
- A página apresenta Radley, eBay, Conran Shop, etc.; Radley UK anuncia encerramento de loja online e lojas, administradores nomeados em maio de 2026: https://www.radley.co.uk/collections/sale-handbags . Logo não equivale a comerciante ativo. Não contar Radley como fornecedor disponível. Não há catálogo público exaustivo nem taxas líquidas do nicho ou prova de acesso em Portugal/UE.
- Decisão: primeira consulta comercial (sem abrir conta, pedir lista real e condições).

### Firmly
- https://developers.firmly.ai/faq/ ; https://developers.firmly.ai/solutions/marketplace/why-firmly/ ; https://developers.firmly.ai/solutions/branded-commerce/integration-patterns/
- Integração multicomerciante, checkout com PSP do comerciante, catálogo e atribuição, sem operações logísticas pelo parceiro. Modos BYO e Firmly-managed; a segunda modalidade gere relações e liquida comissões segundo contrato. Pode incluir redes de afiliação; exigir oferta sem Awin.
- Preço de produção negociado; sandbox de avaliação disponível, não prova plano gratuito em produção. CJ refere pequena mensalidade compensável por comissões na sua parceria: https://junction.cj.com/article/cj-firmly?hs_amp=true .
- Clientes recentes documentados, incluindo RetailMeNot e Furniture.com. Não há lista de marcas de moda/perfumaria elegíveis para a nossa conta nem tabela de comissões.
- Decisão: alternativa técnica de evidência mais forte; não contratar antes de receber condições.

### Bolt / Tipser
- https://www.bolt.com/checkout-everywhere ; https://www.boltapp.com/pricing ; https://www.boltapp.com/Checkout-everywhere-TOS
- Checkout Everywhere anunciado gratuito na tabela Bolt; a tabela está orientada a comerciantes. Não confirma acesso gratuito a catálogo de terceiros, remuneração de publisher ou continuidade do modelo comercial Tipser. Casos históricos são relevantes para entender o modelo.
- Decisão: reserva, só reavaliar mediante prova de rede comercial acessível.

### Bonsai / ICG
- https://www.inspo.group/companies ; https://docs.shopbonsai.ca/ ; https://docs.shopbonsai.ca/docs/bonsai-ui/checkout/ ; https://docs.shopbonsai.ca/docs/api/orders/orders-api/
- Documentação mostra feeds/API e checkout no domínio próprio; chaves fornecidas por gestor de conta. Orders API diferencia pagamentos detidos pela Bonsai e pelo parceiro (com faturação do custo da encomenda ao parceiro); não confirma pagamento direto ao comerciante. Atual disponibilidade comercial externa, catálogo, preços e comissão não comprovados. A página getbonsai.com não pôde ser aberta nesta pesquisa.
- Decisão: excelente benchmark de moda/beleza, não avançar sem confirmação de modelo de pagamento e programa B2B ativo. MyBestBrands atual redireciona.

### Shoppable
- https://shoppable.com/ ; https://about.shoppable.com/pricing ; https://about.shoppable.com/help/do-i-need-to-hold-inventory-to-sell-through-shoppable ; https://about.shoppable.com/help/what-commission-do-merchants-pay-shoppable
- Catálogo aberto com comissões previamente negociadas. Recomenda que comerciantes ofereçam pelo menos 10%, não equivale a 10% líquido do publisher. Startup USD 99/mês até 3 merchants, Universal Checkout API no Growth USD 999/mês faturado anualmente ou USD 1250 mensal, até 8 comerciantes dos EUA na lista aberta; global sob orçamento Enterprise. Adesão gratuita anunciada aos comerciantes não significa gratuita aos publishers.
- Decisão: excluir do arranque de baixo custo.

### Rye / Violet
- https://rye.com/blog/commissioned-merchant-catalog-developer-guide ; https://rye.com/solutions/for-developers ; https://violet.io/ ; https://docs.violet.io/prism/merchants
- Rye anuncia 260+ comerciantes diretamente conectados em maio 2026, 14–17,5% em determinados fluxos diretos; não é garantia por marca/produto. Há divergências entre páginas de marketing e documentação anterior quanto a merchant of record; exigir esclarecimento contratual e logístico. Evitar fluxos sem adesão do comerciante e sem direitos de catálogo comprovados. Violet é infraestrutura de integração com conexão autorizada de cada comerciante, não prova rede de fornecedores pré-aprovados; fluxos de pagamentos merecem validação.
- Decisão: não registar nesta fase.

## 3. Conclusão comercial e critérios de seleção
Amostra de casos documentados, não auditoria exaustiva do universo mundial. Nenhuma rede reúne, com prova pública suficiente, todos os requisitos simultaneamente: marcas conhecidas das sete categorias, produtos Outlet, checkout incorporado, recebedor comerciante, comissão líquida suficiente, integração própria gratuita, acesso a empresa portuguesa, entrega competitiva por país. Não inventar taxas nem confundir casos históricos, anúncios de logótipos e produção autorizada.

Solicitar primeiro à ShopThru, sem aderir a programas, um ficheiro atual de comerciantes ativos, marcas, categorias, países de envio, desconto real, comissão líquida por SKU (incluindo saldos), portes/prazos/devoluções, direito a imagens/feeds, possibilidade de domínio próprio/API e preços completos, aceitação de empresa portuguesa, regras de atribuição e mínimos de pagamento, e demonstração/sandbox. Pedir à Firmly a mesma informação apenas se a primeira não satisfizer. Um único fornecedor de infraestrutura deve ser preferido se cobrir o nicho e mercados adequadamente. Se não houver proposta viável, reavaliar requisitos com o proprietário; não construir arquitetura nem selecionar país por suposição.

Mercados: Reino Unido é a pista geográfica mais concreta da ShopThru; EUA é a de Firmly. Alemanha/UE é benchmark de catálogo pela MyBestBrands, não integração autorizada. Nenhum país de lançamento escolhido; confirmar expedição e autorização territorial, impostos, transportabilidade de perfumes e rentabilidade por país.

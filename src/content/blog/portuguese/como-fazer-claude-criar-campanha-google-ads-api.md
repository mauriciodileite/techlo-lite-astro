---
title: "Como Fiz o Claude Criar Campanha no Google Ads: Do MCP que Só Lia até a API Direta"
metaTitle: "Claude + Google Ads API: Criar Campanhas | Maurício Leite"
description: "Eu já usava o Claude para ler minhas contas do Google Ads via MCP, mas ele não criava nem editava nada. Veja como resolvi permissão no Google Cloud e ferramenta com a API direta em Python para criar a primeira campanha de teste."
metaDescription: "Veja como conectar o Claude Code à Google Ads API em Python sem token de desenvolvedor, superar o MCP só de leitura e criar campanhas com segurança."
image: "/images/blog-post/como-fazer-claude-criar-campanha-google-ads-api.webp"
imageAlt: "Google Ads + IA: como a API deixou o Claude criar campanhas em Python com pausa de segurança"
date: 2026-12-02
author: "Maurício Leite"
avatarUrl: "/images/perfil.jpg"
categories:
  - "Google Ads"
  - "Automações & IA"
tags:
  - "Google Ads API"
  - "Claude Code"
  - "MCP"
  - "Python"
  - "Google Cloud"
  - "Cloudflare Code Mode"
  - "Tráfego Pago"
  - "Automações"
keywords:
  - "claude criar campanha google ads"
  - "google ads api claude code"
  - "mcp google ads permissao basica"
  - "google ads python service account"
  - "cloudflare code mode mcp"
  - "automatizar google ads com ia"
readTime: 8
featured: true
draft: false
---

**Resumo:** eu já usava o Claude para ler minhas contas do Google Ads, mas ele não criava nem editava nada. Demorei para perceber que eram dois problemas diferentes, um de permissão e um de ferramenta. Resolvi os dois, e agora ele cria campanha e orçamento quando eu peço, com resumo e o meu "sim" antes de cada mudança. Aqui está o caminho até a primeira campanha de teste e o que eu faria diferente.

---

## O ponto de partida: um MCP que só lê

Eu usava o MCP oficial do Google Ads, um projeto open-source do Google que roda no meu computador. Para consultar ele servia: listar contas, puxar campanhas, gasto, cliques.

Quando pedi para criar uma campanha, não deu. E nos primeiros testes com esse MCP, o retorno dizia que o token não tinha permissão básica.

Olhando o código do MCP, vi que eram dois problemas empilhados:

| Camada | O que acontecia |
|---|---|
| Permissão | O token usado pelo MCP não tinha o nível de acesso necessário (a mensagem de "permissão básica"). |
| Ferramenta | Mesmo com permissão, o MCP só tem duas ferramentas: listar contas acessíveis e consultar dados (`search`). Não existe nenhuma para criar ou editar. |

Ou seja, mesmo que eu resolvesse a permissão, o Claude continuaria sem um botão de "criar campanha".

---

## A pista: o aviso na central de API

Na central de API do Google Ads apareceu um aviso que mudou o jogo. Os tokens de desenvolvedor não são mais necessários para usar a API, e os níveis de acesso agora são gerenciados só no console do Google Cloud.

Isso pode explicar por que a minha configuração antiga, baseada em token de desenvolvedor, travava. Mas essa ligação entre o aviso e o erro de permissão é hipótese minha, o Google não me disse isso. O que eu posso afirmar é o que testei: no meu caso, a chamada funcionou sem token de desenvolvedor.

---

## Os 5 passos que deram acesso

1. Ler o aviso na central de API e entender que o acesso agora fica no Google Cloud.
2. Criar uma conta de serviço (service account) no IAM. Ela é uma identidade de robô, com uma chave em arquivo JSON.
3. Ativar a [Google Ads API](/blog/google-ads-api-psychologist-campaigns-case-study/) no projeto do Google Cloud.
4. Dar acesso à conta de serviço dentro do Google Ads, em Administração > Acesso e segurança. Se você tem uma MCC (conta gerente), dê o acesso nela: uma permissão só já vale para as contas dentro dela.
5. Fazer uma chamada de API para ver se tudo conecta.

O passo 4 é o que mais engana. Sem ele a chamada é recusada mesmo com a chave certa, porque a chave só prova quem é o robô. O que ele pode ver quem decide é a conta de anúncios.

---

## A virada: chamar a API do Google Ads direto em Python

Com o acesso pronto, faltava a ferramenta. Em vez de procurar outro MCP, o Claude usou a biblioteca oficial do Google em Python, a `google-ads`, autenticada com a conta de serviço. Ele escreve um script curto e roda no terminal.

Instalação:

```bash
python -m pip install google-ads
```

Arquivo `google-ads.yaml`:

```yaml
json_key_file_path: C:\caminho\seguro\chave-da-conta-de-servico.json
# só use a linha abaixo se for acessar contas por uma MCC:
# login_customer_id: "ID_DA_SUA_MCC"
use_proto_plus: true
```

Primeiro teste, só leitura, listando as contas que a conta de serviço enxerga:

```python
from google.ads.googleads.client import GoogleAdsClient

client = GoogleAdsClient.load_from_storage("google-ads.yaml")
svc = client.get_service("CustomerService")
print(svc.list_accessible_customers().resource_names)
```

Funcionou de primeira, sem token de desenvolvedor no arquivo.

---

## A campanha de teste

Para ver se a escrita também funcionava, pedi uma campanha chamada `[TESTE] [CRIAÇÃO] [CLAUDE CODE]` com objetivo de vendas. O Claude criou um orçamento de R$ 1,00 por dia e uma campanha de Pesquisa com CPC manual, pausada, para não gastar nada.

O núcleo do script:

```python
import uuid
from google.ads.googleads.client import GoogleAdsClient

CID = "ID_DA_CONTA_SEM_HIFEN"
client = GoogleAdsClient.load_from_storage("google-ads.yaml")

# 1) orçamento
budget_op = client.get_type("CampaignBudgetOperation")
b = budget_op.create
b.name = f"[TESTE] orçamento {uuid.uuid4().hex[:6]}"
b.amount_micros = 1_000_000          # 1,00 na moeda da conta
b.delivery_method = client.enums.BudgetDeliveryMethodEnum.STANDARD
b.explicitly_shared = False
budget = client.get_service("CampaignBudgetService").mutate_campaign_budgets(
    customer_id=CID, operations=[budget_op]).results[0].resource_name

# 2) campanha (pausada)
op = client.get_type("CampaignOperation")
c = op.create
c.name = "[TESTE] [CRIAÇÃO] [CLAUDE CODE]"
c.status = client.enums.CampaignStatusEnum.PAUSED
c.advertising_channel_type = client.enums.AdvertisingChannelTypeEnum.SEARCH
c.campaign_budget = budget
c.manual_cpc.enhanced_cpc_enabled = False
c.network_settings.target_google_search = True
c.network_settings.target_search_network = False
c.network_settings.target_content_network = False
c.contains_eu_political_advertising = (
    client.enums.EuPoliticalAdvertisingStatusEnum.DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING)
print(client.get_service("CampaignService").mutate_campaigns(
    customer_id=CID, operations=[op]).results[0].resource_name)
```

Três coisas que valem para quem for repetir:

- "Objetivo de vendas" não existe na API. É um atalho do painel. Na API você escolhe o tipo de campanha (Pesquisa, Performance Max, Shopping) e a estratégia de lance. Usei CPC manual porque lance por conversão exige uma ação de conversão já configurada.
- O orçamento vem primeiro, porque a campanha precisa apontar para um que já existe.
- Os valores são em micros: R$ 1,00 é `1_000_000`.

---

## Por que não precisei de um MCP novo

Dá para montar um MCP de escrita, mas não foi necessário. O Claude já escreve e roda código, e isso é mais flexível do que uma lista fixa de botões. Para o que eu uso do Google Ads (consultar, criar campanha, grupo e anúncio, mexer em orçamento), a biblioteca oficial resolve.

---

## E se a API for enorme? O Code Mode da Cloudflare

Esse jeito de deixar a IA escrever código tem uma versão industrial, o Code Mode da Cloudflare. Ele nasceu de um problema real. No MCP tradicional, cada operação da API vira uma ferramenta, e o modelo precisa carregar a descrição de todas na memória antes de agir. Numa API com milhares de rotas, isso estoura a janela de contexto. O material que li fala em mais de 2.500 endpoints na API da Cloudflare e mais de 1 milhão de tokens só para descrevê-los. Esses números não aparecem na página do guia, então não os verifiquei.

Segundo o guia oficial, o Code Mode funciona assim:

- Em vez de milhares de ferramentas, o servidor expõe uma só, que executa código. O modelo escreve JavaScript, que roda isolado num Worker da Cloudflare, encadeia várias operações e devolve só o resultado final.
- Para APIs grandes descritas em OpenAPI, são duas ferramentas: `search` (o código consulta a especificação) e `execute` (o código chama a API). As credenciais ficam no servidor, fora do alcance do código gerado.
- Por padrão, o código roda sem acesso direto à internet. Ele só alcança sistemas externos pelas ferramentas ou pelo callback que você implementa.

O próprio guia avisa de algumas limitações:

- O recurso é experimental e pode mudar. A Cloudflare recomenda cautela em produção.
- Não há aprovação por operação. Autorização e confirmação antes de qualquer efeito colateral ficam por sua conta.
- Segredos não devem aparecer em resultados de ferramentas nem no documento OpenAPI, porque o código do modelo enxerga os dois.
- A resposta final é limitada a cerca de 6.000 tokens estimados.

Quando vale a pena? Para APIs gigantes, para quem usa o Claude sem terminal (navegador ou celular) e para guardar credenciais longe do computador. No meu caso, a parte do Google Ads que uso é pequena e o [Claude Code](/blog/dataforseo-claude-code-alternativa-semrush-ahrefs/) já tem terminal, então não montei o Worker. Fica como próximo passo se eu quiser usar isso de qualquer lugar.

Para começar, o guia da Cloudflare é este: [Build a Code Mode MCP server](https://developers.cloudflare.com/agents/model-context-protocol/guides/build-codemode-mcp-server/). Ele mostra como criar um Worker gratuito que faz a ponte entre o Claude e a API.

---

## Cuidados de segurança antes de copiar

- A chave JSON da conta de serviço é uma senha. Guarde fora de pastas sincronizadas e de repositórios, e nunca cole em post, print ou chat de terceiros. Se vazar, apague e gere outra.
- Comece com uma campanha pausada e orçamento mínimo, como fiz.
- Peça confirmação antes de qualquer alteração. Em conta real, quero ver o resumo (o que muda, em qual conta, qual valor) e só então dizer "sim".
- Se a conta for de cliente, avise o cliente antes de testar.
- Confira no painel se o que foi criado é o que você pediu.

---

## O que fica de lição

Quando a IA "não consegue", separe permissão de ferramenta antes de culpá-la. Se a sua configuração antiga do Google Ads não funciona, olhe a central de API e o console do Google Cloud, porque o acesso mudou. Um [MCP](/blog/instalar-mcp-google-search-console-claude-desktop-windows/) que só lê foi desenhado assim, e se você precisa escrever, procure a API que está por baixo dele. E hoje, para usar uma API, deixar a IA escrever o código tem sido mais flexível para mim do que uma lista fixa de ferramentas. A Cloudflare apostou na mesma ideia em escala industrial.

O que vem a seguir é criar o grupo de anúncios com palavras-chave e anúncio, mudar o orçamento e consultar volume de busca pelo Planejador de Palavras-chave, tudo pela mesma API.

---

## FAQ — Perguntas frequentes

<div id="faq" class="not-prose space-y-4 my-6">
  <details class="group bg-[#1A1A1A] border border-[#C6C6C6]/20 rounded-xl p-5 sm:p-6 transition-all duration-200 hover:border-[#00A39E]/50">
    <summary class="flex justify-between items-center cursor-pointer list-none text-base sm:text-lg font-semibold font-sora text-white select-none">
      <span>1. É difícil ter acesso à API do Google Ads?</span>
      <span class="ml-4 text-[#00A39E] transition-transform duration-200 group-open:rotate-180 flex-shrink-0">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="6 9 12 15 18 9"></polyline>
        </svg>
      </span>
    </summary>
    <p class="mt-4 text-[#D4D4D4] text-base leading-relaxed font-instrument border-t border-white/10 pt-4">
      Não, basta que siga o passo a passo acima descrito. Se você sentir dificuldade, cole essa URL na sua IA e ela te guiará.
    </p>
  </details>

  <details class="group bg-[#1A1A1A] border border-[#C6C6C6]/20 rounded-xl p-5 sm:p-6 transition-all duration-200 hover:border-[#00A39E]/50">
    <summary class="flex justify-between items-center cursor-pointer list-none text-base sm:text-lg font-semibold font-sora text-white select-none">
      <span>2. O acesso é feito na central de API do MCC?</span>
      <span class="ml-4 text-[#00A39E] transition-transform duration-200 group-open:rotate-180 flex-shrink-0">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="6 9 12 15 18 9"></polyline>
        </svg>
      </span>
    </summary>
    <p class="mt-4 text-[#D4D4D4] text-base leading-relaxed font-instrument border-t border-white/10 pt-4">
      Não, o Google mudou isso e agora é feito em um projeto no Google Cloud Console.
    </p>
  </details>

  <details class="group bg-[#1A1A1A] border border-[#C6C6C6]/20 rounded-xl p-5 sm:p-6 transition-all duration-200 hover:border-[#00A39E]/50">
    <summary class="flex justify-between items-center cursor-pointer list-none text-base sm:text-lg font-semibold font-sora text-white select-none">
      <span>3. O Google pode banir minha conta se eu conectar ao Claude Code?</span>
      <span class="ml-4 text-[#00A39E] transition-transform duration-200 group-open:rotate-180 flex-shrink-0">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="6 9 12 15 18 9"></polyline>
        </svg>
      </span>
    </summary>
    <p class="mt-4 text-[#D4D4D4] text-base leading-relaxed font-instrument border-t border-white/10 pt-4">
      Não testei.
    </p>
  </details>

  <details class="group bg-[#1A1A1A] border border-[#C6C6C6]/20 rounded-xl p-5 sm:p-6 transition-all duration-200 hover:border-[#00A39E]/50">
    <summary class="flex justify-between items-center cursor-pointer list-none text-base sm:text-lg font-semibold font-sora text-white select-none">
      <span>4. Qual e-mail devo adicionar às contas de anúncios do Google Ads?</span>
      <span class="ml-4 text-[#00A39E] transition-transform duration-200 group-open:rotate-180 flex-shrink-0">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="6 9 12 15 18 9"></polyline>
        </svg>
      </span>
    </summary>
    <p class="mt-4 text-[#D4D4D4] text-base leading-relaxed font-instrument border-t border-white/10 pt-4">
      É o e-mail criado na conta de serviço, ele está presente na aba IAM &gt; Contas de serviço e termina com <code>iam.gserviceaccount.com</code>.
    </p>
  </details>
</div>

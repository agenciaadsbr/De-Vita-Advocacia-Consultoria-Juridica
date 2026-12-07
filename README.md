# De Vita Advocacia e Consultoria Jurídica — Landing Pages

Landing pages estáticas do escritório De Vita (Dr. Júnior, RJ), mantidas pela ADS BR.

| Página | Caminho | Campanha |
|---|---|---|
| Direito Trabalhista | `/trabalhista` | Meta Ads, estado do RJ |
| Direito Criminal | `/criminal` | Google Ads, município do Rio de Janeiro |
| Pós-envio | `/redirect?area=trabalhista\|criminal` | Abre o WhatsApp (21) 96884-2316 |

## Fluxo do formulário

1. Nome + WhatsApp, com validação e máscara.
2. O lead é gravado no Supabase **ADS BR CLIENTES**, tabela `public.lp_leads`
   (`site` = `de-vita-trabalhista` ou `de-vita-criminal`, `servico` = área, `origem` = UTM/gclid/fbclid ou `direto`).
3. Redireciona para `/redirect` com a query string original (gclid/UTMs preservados) + `area`.
4. O `/redirect` conta 3 s e abre o WhatsApp na janela principal (`window.top`), para funcionar dentro do iframe do WordPress.

Se o envio falhar, o formulário mostra um aviso e não redireciona.

## Estrutura

```
trabalhista/index.html
criminal/index.html
redirect/index.html
assets/            logo, monograma, ilustrações e fotos (Freepik/Magnific, licença da conta ADS BR)
vercel.json        cleanUrls e redirect de / para /trabalhista
```

Site estático, sem build. Push na `main` = deploy automático no Vercel.

## WordPress

As LPs entram no WordPress do cliente (devita.adv.br, HostGator) via iframe em tela cheia, conforme o padrão ADS BR
(sandbox com `allow-top-navigation` para o `/redirect` conseguir abrir o WhatsApp).

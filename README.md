# Expctral — Landing Hub V2

Landing page da **Expctral**, ecossistema open-core de criação 3D no navegador (WebGPU + TSL, Apache 2.0), de Gabriel Mezzetti — Mezzetti⁴⁰⁹⁶ Studio.

- Página no ar: https://mezzetti4096.github.io/expctral/
- Idiomas: inglês, português e chinês (`?lang=en`, `?lang=pt`, `?lang=zh`)

## Apoie a Expctral / Sponsor
[![Sponsor](https://img.shields.io/badge/sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/MEZZETTI4096)

- **Pessoas:** US$ 5, 15 ou 50 por mês em [github.com/sponsors/MEZZETTI4096](https://github.com/sponsors/MEZZETTI4096).
- **Empresas:** a partir de US$ 250 por mês (logo na landing, no Registry e neste README). Formatos sob medida: gabrielmezzetti173@gmail.com.
- **Fundos de open source:** o [`funding.json`](funding.json) segue o padrão do FLOSS/fund.
- **Investidores e parcerias:** gabrielmezzetti173@gmail.com, assunto "Expctral — investor/company inquiry".

### Patrocinadores
<!-- sponsors: empresas do tier de US$ 250+ entram aqui, como <a href="URL"><img src="LOGO" alt="NOME" height="40"></a> -->
Seja o primeiro: [github.com/sponsors/MEZZETTI4096](https://github.com/sponsors/MEZZETTI4096).

Licença: [Apache 2.0](LICENSE).

## O que tem na V2
- **Sinapse Engine real no hero e no Prism Studio**: `THREE.WebGPURenderer` (three r186, via CDN) com TSL — compute shader em storage buffer no WebGPU, fallback automático para WebGL2 e, sem GPU, para Canvas 2D.
- **Telemetria ao vivo**: FPS, tempo de quadro e renderizador medidos no navegador de quem visita (nada fixo).
- **Protótipo do Prism Studio**: grafo de nós arrastável, 4 frequências (Visual/Math/TSL/WebGPU) com som sintético (Web Audio), Primordial Spectra, Refract e Eject TypeScript — o `.ts` ejetado é a mesma TSL que desenha a prévia.
- Design System Obsidian: Thermal Radiance (esmeralda, cobre, violeta, ciano), squircles de 28px, vidro tático, retículas `+` a 40% e brand patterns (raio, vórtice, ejeção).
- Schema.org (AIO/GEO): Organization, Person e SoftwareApplication.

## V3 (prompts de implementação executados)
- **Prism Studio**: Quick-Add em anel radial com busca fuzzy (`Tab`/`Espaço` sob o cursor), nós modificadores (Turbulence, Twist, Pulse, Scale) que entram na TSL real, Node Wrangler (`Alt`+clique isola a prévia do nó), bypass com `M`, pulso luminoso nos fios ao mexer nos sliders, Path Editor ("Trajeto") da câmera em Catmull-Rom e sourcemap bidirecional nó ↔ linhas de TSL.
- **Multiplayer**: CRDT Yjs (Y.Map / Y.Array) sincronizando abas do mesmo navegador via BroadcastChannel, com presença e cursores. A sincronização na borda (y-websocket em Cloudflare Workers) fica para a Fase 2.
- **Spectral Registry**: catálogo de pacotes `.exp` com busca e filtros, Refract com árvore de linhagem imutável, simulação do split 85/15, importar (arrastar e soltar) e exportar `.exp`.
- **Eject** no formato de editor (abas, numeração de linhas, cabeçalho SPDX Apache-2.0).
- **Dra. Ada**: dock com diagnóstico e auto-fix por regras, lendo o estado real do grafo. O modelo local (ONNX Runtime Web + Transformers.js) é Fase 2 — a página não finge que ele está rodando.
- **Apoio**: os botões levam ao GitHub Sponsors (pessoas) e ao e-mail B2B (empresas); as barras de meta usam `FUNDING.raisedBRL`. O menu tem o link "Apoiar" e a seção de governança tem o bloco "Investidores e empresas".
- Runtime WebGPU carregado de forma lazy (após o load, em tempo ocioso, quando o canvas fica visível).

## V4 — Central de atualizações (12/10/2026)
- **Página `/atualizacoes/`**: status de cada face da Expctral (agora ↔ próxima versão, com evidências), linha do tempo das Fases 0–4 com "você está aqui", changelog com datas reais e o explorador dos **52 nós** do Prism Studio (ficha técnica = NodeRegistry do Station).
- **Seção `#atualizacoes` na landing** com o resumo das 8 faces e chips de status nos cards das superfícies.
- **Fonte única:** `atualizacoes/data.json`. Para atualizar o status, edite esse arquivo (textos em `en`/`pt`/`zh`) e dê `git push`; a landing e a página leem dele.
- Vocabulário de status: `live` (no ar), `built` (implementado, roda localmente), `prototype`, `spec`, `dev`, `planned`, `pending`, `paused`.
- Meta-prompt Awwwards da página: `../meta-prompt-atualizacoes-awwwards.md`.

## Qualidade web (03/11/2026)
- **3D fora da linha principal:** o vórtice da Sinapse Engine (hero, prévia do Prism e `/atualizacoes/`) roda em `sinapse-worker.js` com OffscreenCanvas. A montagem do shader e cada quadro não travam mais a página. Sem worker com canvas, roda na própria página, como antes. A ordem continua WebGPU → WebGL2 → Canvas 2D.
- **`sinapse.js`:** o motor de GPU compartilhado pelas duas páginas e pelo worker.
- **Fontes:** os `@font-face` ficam dentro do `<style>` (Exo 2 e DM Mono do Google, Satoshi e Switzer variáveis do Fontshare). Não há CSS de fonte bloqueando a primeira pintura.
- **`content-visibility: auto`** nas seções abaixo da dobra. A seção `#prism` fica de fora porque o menu de presets usa `position:fixed` no celular.
- **CSP** por `<meta http-equiv>` nas duas páginas, porque o GitHub Pages não envia cabeçalhos. O único script inline é o import map, numa linha só. Se mudar a versão da three, atualize a URL também em `sinapse-worker.js` e recalcule o hash:
  `node -e "const s=require('fs').readFileSync('index.html','utf8');console.log('sha256-'+require('crypto').createHash('sha256').update(s.match(/<script type=\"importmap\">(.*?)<\/script>/)[1]).digest('base64'))"`
- **Scripts:** o código saiu do HTML para `app.js` e `atualizacoes/app.js`, para a CSP não depender de hash de script grande.

## Configuração
Sem build. No início de `app.js`, o objeto `LINKS` guarda os links externos. `support` aponta para o GitHub Sponsors e `b2b` para o e-mail de patrocínio (ativos desde 29/11/2026). WhatsApp, Discord e X continuam vazios: enquanto estiverem assim, não aparecem. `FUNDING.raisedBRL` (logo abaixo) alimenta as barras de progresso das metas: atualize com o total recebido no Sponsors, convertido para reais.

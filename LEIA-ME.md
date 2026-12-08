# Landing page — Judson Massena · Enfermeiro

Página única em HTML, CSS e JavaScript puros, sem dependências nem etapa de build.

## Arquivos
- `index.html` — a página completa, com a logo embutida em SVG.
- `assets/judson-massena-logo-marinho.svg` e `assets/judson-massena-logo-branco.svg` — versões da logo para uso avulso.

## Como abrir
Abra o `index.html` direto no navegador ou envie a pasta para qualquer hospedagem estática, como Hostinger, Netlify, Vercel ou cPanel.

## Como editar
No fim do `index.html` há um bloco `CONFIGURAÇÃO`:

```js
whatsapp: "",       // só números, com DDI e DDD. Ex.: "5584999999999"
coren: "",          // Ex.: "COREN-RN 000.000"
formacao: "",
qualificacoes: "",
cidade: "",
endereco: "",
modalidade: ""
```

Preencha esses campos. Os selos "a confirmar" somem sozinhos e todos os botões de WhatsApp passam a abrir a conversa com o número informado, já com a mensagem pré-preenchida.

## Fotos
Os espaços marcados com "(foto)" são `<div class="photo">`. Para trocar por uma foto real, substitua o conteúdo por:
`<img src="assets/judson.webp" alt="Judson Massena em atendimento" style="width:100%;height:100%;object-fit:cover">`

- Abertura: retrato vertical 4:5 (recorte em arco).
- Laserterapia: 16:11 (foto do equipamento ou miniatura do vídeo).
- Sobre: retrato vertical 4:5 em ambiente de atendimento.

## Antes de publicar
Defina a URL canônica (`<link rel="canonical">`) e a imagem de compartilhamento (`og:image`) quando o domínio e a foto estiverem definidos.

## Imagens e velocidade
As fotos estão em WebP (cerca de metade do tamanho do JPG). Para trocar uma foto, salve a nova em WebP com o mesmo nome dentro de `assets/`.
A imagem do topo é pré-carregada; as demais carregam só quando a pessoa chega perto delas.

## Publicação no GitHub Pages
Envie o conteúdo completo desta pasta (index.html + assets) para o repositório, substituindo os arquivos antigos.

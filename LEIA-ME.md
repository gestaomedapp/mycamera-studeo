# Site My Camera Studeo: como atualizar e publicar

O site é uma página única, pensada para o link da bio do Instagram.
Não precisa de instalação nem de banco de dados: são só arquivos.

```
site/
├── index.html      ← a página (textos e lista de trabalhos)
├── assets/         ← monograma, logo e ícone da aba
└── midia/          ← coloque aqui o reel, o carrossel e (opcional) o guia
```

## Regras da marca aplicadas no site

- Fundos sempre **creme** ou **sálvia**. O **marrom cacau** aparece só em detalhes (textos, linhas e a cor do botão ao passar o mouse).
- Assinatura: **Studeo**. Não usar "Creative Studio" nem "Conteúdo para a saúde".
- Fontes: Cormorant Garamond (títulos), Jost Light (textos) e Pinyon Script (só um toque).

## 1. Colocar os trabalhos recentes (1 reel e 1 carrossel)

Salve os arquivos na pasta `midia/` com estes nomes:

| Arquivo | O que é | Formato sugerido |
|---|---|---|
| `reel.mp4` | o vídeo | MP4 (H.264), vertical 1080 × 1920, até ~15 MB |
| `reel.jpg` | a capa do vídeo | JPG vertical 1080 × 1920 |
| `carrossel-1.jpg`, `carrossel-2.jpg`, … | as páginas, na ordem | JPG 1080 × 1350 |

Depois abra o `index.html`, procure por **TRABALHOS** e ajuste:

```js
{ tipo: "reel", titulo: "Dermatologia", formato: "Reel",
  capa: "midia/reel.jpg", video: "midia/reel.mp4" },

{ tipo: "carrossel", titulo: "Cuidados com a pele", formato: "Carrossel",
  imagens: ["midia/carrossel-1.jpg", "midia/carrossel-2.jpg", "midia/carrossel-3.jpg"] }
```

- Troque `"Em breve"` pelo título de cada trabalho.
- Se o carrossel tiver mais ou menos páginas, ajuste a lista de `imagens`.
- Enquanto um arquivo não existir, o site mostra um cartão "Em breve". Nada quebra.

> Use apenas trabalhos com autorização do cliente. Imagens de pacientes precisam de autorização própria.

## 2. Guia gratuito (opcional)

Salve o PDF como `midia/guia.pdf`. O bloco "Material gratuito" aparece sozinho quando esse arquivo existe.

## 3. Mudar textos ou contatos

Abra o `index.html` e procure o texto que quer mudar.
O número do WhatsApp fica em `WHATS = "5544991227522"` (só números, com 55 e DDD).
As mensagens prontas do WhatsApp ficam nos atributos `data-wa`.

## 4. Publicação (GitHub Pages)

O site fica publicado pelo GitHub Pages: tudo que é enviado para a branch `main` vai ao ar sozinho em 1 ou 2 minutos.

**Atualizar pelo navegador:** no repositório do GitHub, entre na pasta, clique em *Add file → Upload files*, solte os arquivos e confirme com *Commit changes*.

**Atualizar pelo terminal** (dentro desta pasta):

```
git add -A
git commit -m "Atualiza trabalhos"
git push
```

**Domínio próprio (opcional):** registre por exemplo `mycamera.com.br` no registro.br (cerca de R$ 40 por ano) e conecte em *Settings → Pages → Custom domain*.

Depois é só colocar o endereço no link da bio do Instagram.

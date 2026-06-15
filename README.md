mit# FS21 — Treino Físico Funcional

Landing page institucional do studio **FS21 Treino Físico Funcional**, localizado em Americana/SP.
Site estático (HTML, CSS e JavaScript puros), sem dependências de build.

## Estrutura do projeto

```
fs21/
├── index.html              # Página principal
├── README.md               # Este arquivo
└── assets/
    ├── css/
    │   └── styles.css       # Estilos (paleta preto / azul / branco)
    ├── js/
    │   └── main.js          # Interações (menu, scroll, contadores)
    └── images/              # Logo e foto de fundo (ver placeholders abaixo)
        ├── logo.png         # (a adicionar)
        └── hero.jpg         # (a adicionar)
```

## Como visualizar

Abra o arquivo `index.html` diretamente no navegador (duplo clique) ou sirva a pasta
com um servidor local, por exemplo:

```bash
# Python
python -m http.server 8000
# depois acesse http://localhost:8000
```

## Conteúdo a personalizar (placeholders)

Todos os pontos editáveis estão marcados no código com o comentário `PLACEHOLDER:`.

| Item | Onde editar | O que substituir |
|------|-------------|------------------|
| **WhatsApp** | `index.html` (link `wa.me/...`) | Número real: `55` + DDD + número (só dígitos) |
| **Vídeo do YouTube** | `index.html` (iframe `youtube.com/embed/VIDEO_ID`) | `VIDEO_ID` pelo ID do vídeo |
| **Planos e preços** | `index.html` (seção `#planos`) | Nomes, valores e itens reais |
| **Horários** | `index.html` (seção `#planos`) | Horários reais de funcionamento |
| **Logo** | `assets/images/logo.png` | Arquivo do logo (PNG ou SVG) |
| **Foto do hero** | `assets/images/hero.jpg` | Foto de fundo do topo |

> Os arquivos de imagem têm fallback automático: sem o logo, aparece o logo em texto;
> sem a foto, o hero exibe apenas o gradiente azul/preto.

## Seções da página

Hero · Modalidades · Diferenciais · Vídeo · Planos & Horários · Parcerias (Wellhub/TotalPass) · Localização · Contato

## Links oficiais

- Instagram: https://www.instagram.com/studiofs21/
- Wellhub: https://wellhub.com/pt-br/search/partners/fs21-treino-fisico-funcional-vila-rio-branco/
- TotalPass: https://totalpass.com/br/academias/fs21-treino-fisico-funcional/
- Endereço: Avenida Carmine Feola, 167 — Vila Rio Branco, Americana — SP

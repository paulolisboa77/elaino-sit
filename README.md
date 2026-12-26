# ELAINO — Loja online

Página de vendas da **Elaino**, com catálogo e páginas de produto para encomendas em Luanda (Angola). Tudo o que o cliente precisa — apresentação do produto, preços, provas de confiança, perguntas frequentes e formulário de encomenda — está numa página só, sem backend: a encomenda é confirmada por WhatsApp.

## Produtos

| Produto | Preço | Preço antigo | 2 unidades | Notas |
| --- | --- | --- | --- | --- |
| Esfregona Giratória | 18 500 Kz | 23 000 Kz | 31 450 Kz (15% desc.) | Kit completo com balde e cesto de rotação |
| Máquina de Algodão Doce | 24 000 Kz | 32 900 Kz | 40 800 Kz (15% desc.) | — |
| Escorredor e Organizador de Louça | 39 500 Kz | 49 900 Kz | — | Só 1 unidade; entrega e montagem grátis, pagamento após montagem |

Todas as encomendas têm entrega grátis em Luanda e pagamento só na entrega.

## Como funciona

- **Página inicial (`/`)** — banner rotativo dos três produtos, faixa de selos, catálogo, benefícios, secção "Quem tem, recomenda" (rolagem infinita), mensagens de clientes e FAQ.
- **Página de produto** — hero com fotografia/vídeo do produto, benefícios, blocos imagem + descrição, cartões de preço (1 ou 2 unidades), formulário de encomenda (nome, bairro, data/hora de entrega opcionais) e link discreto para voltar à loja.
- **Encomenda** — ao submeter o formulário, a página abre o WhatsApp com a mensagem já preenchida (produto, quantidade, total, dados do cliente).
- **Barra fixa** — botão de encomenda sempre visível no telemóvel.
- **Detalhes técnicos** — vídeos em reprodução automática sem controlos, rolagem infinita das recomendações sem fim no telemóvel, animação de neve de Natal e suporte a `prefers-reduced-motion` (desliga animações).

### Endereços (rotas)

| Endereço | Vista |
| --- | --- |
| `/` ou `#/` | Página inicial da loja |
| `?produto=esfregona-giratoria` ou `#/esfregona-giratoria` | Esfregona Giratória |
| `?produto=maquina-algodao-doce` ou `#/maquina-algodao-doce` | Máquina de Algodão Doce |
| `?produto=escorredor-organizador` ou `#/escorredor-organizador` | Escorredor e Organizador de Louça |

O parâmetro `?produto=...` permite apontar anúncios diretamente para a página do produto. O link "Ver outros produtos da Elaino" no fim de cada produto usa `#/`, que tem prioridade sobre o `?produto=` para o cliente poder voltar à loja.

## Tecnologia

- **HTML + CSS + JavaScript puros**, num único ficheiro: `index.html`.
- Sem build, sem dependências, sem framework nem backend.
- Recursos externos: a tipografia *Plus Jakarta Sans* (Google Fonts) e o Meta Pixel.
- Imagens e vídeos ficam em ficheiros separados na pasta `assets/`, referenciados a partir do `index.html`.

## Como abrir localmente

Basta abrir `index.html` no navegador. Para testar com um servidor local (recomendado para o comportamento de vídeo e rotas):

```bash
python -m http.server 8080
# depois abre http://localhost:8080
```

## Publicação

O site é totalmente estático: pode ser publicado em qualquer alojamento de ficheiros estáticos (GitHub Pages, Netlify, Vercel, cPanel). A branch de produção é `main`; basta estar o `index.html` na raiz.

## Personalização

Tudo se edita em `index.html`:

- **Número de WhatsApp** — constante `NUMERO` (formato internacional, ex.: `244952326824`).
- **Produtos** — objeto `PRODUTOS`: nomes, preços, descontos, textos, imagens/vídeos, recomendações, duração da rolagem e quantidades.
- **Contactos e redes** — presentes na função `rodape()` (email `elainocomercial@gmail.com`, Instagram e Facebook).
- **Cores e estilos** — variáveis CSS no início do `<style>` (`--verde`, `--vermelho`, `--dourado`, `--texto`, etc.).

## Estrutura do repositório

```
elaino-sit/
├── index.html        # Site (HTML, CSS, JS e dados dos produtos)
├── assets/           # Imagens (jpg, webp) e vídeos (mp4) usados no site
├── favicon.png       # Ícone do site (aba do navegador)
└── README.md
```

## Contactos da marca

- WhatsApp: [+244 952 326 824](https://wa.me/244952326824)
- Email: elainocomercial@gmail.com
- Instagram: [@elaino_comercial](https://www.instagram.com/elaino_comercial/)

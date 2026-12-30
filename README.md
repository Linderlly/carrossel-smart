# Smart Projects — Carrossel de Filamentos 3D

Catálogo visual em carrossel para apresentação de filamentos de impressão 3D da Smart Projects Brasil. Os produtos passam continuamente pela tela em quatro fileiras, como uma vitrine animada para loja.

🔗 **Site publicado:** https://linderlly.github.io/carrossel-smart/

## Funcionalidades

- Catálogo com 81 filamentos cadastrados em arquivo de dados próprio
- Quatro fileiras de carrossel em loop contínuo, com direções e velocidades diferentes
- Arrasto manual com mouse ou toque, com retomada automática da animação após alguns segundos
- Cards com imagem, tipo do material, variação, cor, preço e preço com 5% de desconto no Pix
- Materiais como PLA, PLA+, PETG, ABS, TPU e Tritan, em variações como Matte, Silk, Lite, Flex e MG94
- Tema claro e escuro, com preferência salva no navegador
- Remoção do fundo branco das imagens dos produtos no próprio navegador, com cache do resultado
- Imagem ilustrativa gerada em SVG quando a foto do produto não está disponível
- Links para o site oficial e o Instagram da Smart Projects Brasil

> Os dados exibidos são baseados no catálogo público da Smart Projects Brasil e podem ficar desatualizados em relação à loja.

## Tecnologias

- HTML5
- CSS3, com animações do carrossel
- JavaScript puro, sem framework e sem etapa de build
- Canvas API para o tratamento das imagens
- `localStorage` para salvar o tema escolhido

## Como rodar localmente

Não é necessário instalar dependências. Clone o repositório e sirva a pasta com um servidor estático simples:

```bash
git clone https://github.com/Linderlly/carrossel-smart.git
cd carrossel-smart
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000` no navegador.

## Estrutura do projeto

```text
data/     # cadastro dos produtos e mapa de imagens
images/   # fotos dos filamentos
js/       # carrossel, cards, tema e tratamento de imagem
index.html
style.css
```

---

Desenvolvido por [Linderlly Santana](https://github.com/Linderlly) — Engenheira de Software.

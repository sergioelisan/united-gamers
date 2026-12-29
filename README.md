# Site da United Gamers of America

Publicado em https://sergioelisan.github.io/united-gamers/ pelo GitHub Pages, direto do branch `main`. São páginas HTML e CSS prontas, sem compilação: um push na `main` atualiza o site em um ou dois minutos.

Para ver no computador, na pasta de cima desta:

```bash
python3 -m http.server 8000
```

e abra http://localhost:8000/united-gamers/.

## Pôr um jogo novo

1. Crie uma pasta com o nome do jogo, como `a-thousand-banners/`, com `index.html`, `game.css` e as imagens. `assets/site.css` traz o que é comum; as cores e letras do jogo ficam no `game.css` dele.
2. Em `index.html`, copie o bloco `<article class="game">` e troque imagem, nome, texto e endereços. O jogo mais novo vai em cima.
3. Acrescente o jogo na lista do rodapé e ajuste a frase da abertura.

## Versão nova de A Thousand Banners

Em `a-thousand-banners/index.html`, na parte `id="baixar"`, troque os endereços dos arquivos, os tamanhos, a versão e a data. As imagens são capturas do próprio jogo.

## Domínio próprio

Além de configurar o domínio no GitHub Pages e no DNS, troque `https://sergioelisan.github.io/united-gamers/` pelo endereço novo nas duas páginas e tire `/united-gamers` dos endereços de `404.html`.

## Letras

Chakra Petch, Playfair Display SC e Alegreya Sans, sob a licença SIL Open Font License; os textos estão em `assets/fonts/`.

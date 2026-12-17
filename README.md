# Herói das Chamas

## Descrição

### O que faz
Mini jogo de aventura em que o jogador é um bombeiro que precisa encontrar o cômodo onde ainda há uma pessoa em uma casa em chamas. O jogo começa na rua e, a cada página, mostra o local atual e as opções de passagem (porta, janela, corredor). O jogo termina com sucesso quando o jogador entra no cômodo de destino, o quarto de cima. O jogo não dá dicas, só permite navegar pela casa seguindo o mapa.

### Com o que foi construído
- **HTML5**: cada cômodo é uma página, e os links (`<a href>`) fazem a navegação entre eles.
- **CSS3**: arquivo `style.css` com o visual do jogo (fundo em tons de fogo, botões e tela verde de vitória).

### Por que foi construído
Exercício do curso para praticar HTML, links e a organização de várias páginas de um projeto. O desafio é transformar um mapa de casa em uma experiência navegável, com pouca ajuda, e fazer isso de forma autônoma.

### Pré-requisitos
- Um navegador atualizado (Google Chrome, Firefox, Edge ou similar).
- Um editor de código, como o **VS Code** (opcional, só para editar).
- Não precisa instalar bibliotecas nem servidor.

### Passos
1. Baixe ou clone o projeto.
2. Confirme que os 9 arquivos estão **na mesma pasta**:

```
HeroiDasChamas/
├── index.html
├── rua.html
├── sala.html
├── corredor.html
├── cozinha.html
├── quarto-cima.html
├── quarto-baixo.html
├── banheiro.html
├── style.css
└── README.md
```

### Casos específicos
- Os nomes dos arquivos devem ser em minúsculo, sem acento e sem espaço (por exemplo, `quarto-cima.html`), porque os links dependem desses nomes.
- Se o visual não aparecer, confira se o `style.css` está na mesma pasta dos arquivos `.html`.

## Instruções de uso

1. Abra o `index.html` no navegador (dois cliques no arquivo ou **Open with Live Server** no VS Code).
2. Leia o objetivo e clique em **Começar**.
3. Em cada tela, escolha uma das opções para se mover pela casa.
4. Entre no **quarto de cima** para vencer o jogo.
5. Clique em **Jogar novamente** para recomeçar.

### Mapa de ligações

| Espaço | Opções |
|---|---|
| Rua | porta (sala), janela (quarto de baixo) |
| Sala | porta (rua), porta ao lado (quarto de baixo), corredor |
| Quarto de baixo | porta (sala), janela (rua) |
| Corredor | sala, cozinha |
| Cozinha | corredor, quarto de cima, banheiro |
| Banheiro | cozinha |
| Quarto de cima | **destino final** |

**Observação:** o mapa mostra o jogo completo, mas ele é só para quem está desenvolvendo. Quem joga não deve ver essa tabela.

# caca-moedas
Primeiro jogo simples para alunos de 8 a 10 anos que consistem em pegar moedas com um personagem e conseguirem projetar alguma animação (no exemplo: tocar um som e aumentar pontuação) ao pegar as moedas.

# Caça-Moedas

Um jogo simples feito com **HTML, CSS e JavaScript puro** (Canvas API), sem bibliotecas externas.

Controle um personagem, pegue as moedas e fuja das lesmas. A cada 5 moedas você sobe de nível: o personagem fica mais rápido, mas aparece uma nova lesma!

## Como jogar

- **Mover:** setas do teclado ou `W A S D` (no celular, arraste o dedo na tela)
- **Objetivo:** pegar o máximo de moedas possível
- **Vidas:** você tem 3. Tocar em uma lesma tira uma vida
- **Reiniciar:** `Enter` (ou toque na tela) após o fim de jogo

## Como rodar

Basta abrir o arquivo `index.html` no navegador. Não precisa instalar nada.

## O que acontece ao pegar uma moeda

- A pontuação aumenta e toca um som
- Uma explosão de partículas e um texto "+1" aparecem
- A cada 5 moedas: sobe de nível, a velocidade aumenta e surge um novo inimigo

## Conceitos praticados

- Game loop com `requestAnimationFrame`
- Detecção de colisão (círculo/círculo)
- Estado do jogo (jogando / fim de jogo)
- Sistema de partículas e animações simples
- Entrada por teclado e toque
- Áudio com Web Audio API
- Recorde salvo com `localStorage`

## Ideias para evoluir

- Moedas especiais (valem mais, ou dão vida extra)
- Menu inicial e pausa
- Sprites no lugar de formas geométricas
- Versão em Python (pygame) para comparar

## Hospedar de graça

Em **Settings → Pages** do repositório, escolha a branch `main` e a pasta raiz. O jogo fica online em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

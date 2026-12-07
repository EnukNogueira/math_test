# Math Test

Um jogo de soma no terminal que fiz enquanto estudava Python. Minha ideia era ir além de dizer se a resposta estava certa: guardar cada rodada em JSON e mostrar um gráfico com o total de acertos e erros.

## Como funciona

O [script](mat.py) sorteia dois números de 1 a 100 e pede a soma. Se a entrada não for um inteiro, ele pede de novo. No fim de cada rodada, você decide se quer continuar.

O histórico fica em `resultados.json`. Ao sair, o Matplotlib mostra os acertos e erros registrados para o nome informado, incluindo rodadas anteriores com o mesmo nome.

## Como executar

Na pasta do projeto, com Python 3:

```bash
python -m pip install matplotlib
python mat.py
```

Esse exercício me ajudou a praticar laços, tratamento de erros e leitura e escrita de arquivos em um programa pequeno.

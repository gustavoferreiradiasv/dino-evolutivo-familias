# 🦖 Dino Evolutivo por Famílias Independentes

Simulador interativo de *Dino Runner* 2D construído em **HTML5 Canvas, CSS3 e JavaScript puro** (arquivo único, sem dependências externas), onde famílias independentes competem e evoluem ao longo das gerações para superar obstáculos e atingir a meta de sobrevivência.

## ✨ Funcionalidades principais

* **Famílias independentes:** cada família (`FAM-01`, `FAM-02`, ...) possui seu próprio genoma/rede neural (`[14, 10, 6, 3]`), histórico de desempenho, sequência de vitórias e cor própria no *roster*, na tabela e no *canvas*.
* **Aprendizado sem mutação automática:** os genomas não sofrem mutação aleatória automática entre gerações. As mudanças ocorrem pelo **treino por reforço (REINFORCE com otimizador Adam)** nas famílias que ainda não completaram a meta ou por **operações manuais** no laboratório.
* **Laboratório de mutação manual:** permite agendar para o início da próxima geração:
  * Mutação em todas as famílias ou na família selecionada (com ajuste de `σ` e `% de pesos`).
  * Pulso forte de mutação.
  * Randomização manual de genoma.
  * Exportação e importação de cérebros em formato **JSON** (`dino-familias-v1`).
* **Obstáculos e dificuldade configuráveis:**
  * Base com cactos variados (1 a 3 unidades, tamanhos pequeno e grande).
  * Opções para ativar/desativar e lançar na pista: **Ptero baixo**, **Ptero médio**, **Ptero alto**, **Cacto parede** e **Cacto gigante**.
  * Ajustes de aceleração, velocidade máxima, densidade de obstáculos, meta de obstáculos, gerações seguidas (`K`) para domínio 100% e quantidade de famílias (4 a 12 ao resetar).
* **Acompanhamento e modos de visualização:**
  * **Famílias & Adaptação:** resumo da geração, semente, estado do treino e tabela detalhada por família.
  * **Gráfico:** curvas de **Sobrevivência (%)**, **Obstáculos** e **Distância (m)** com marcadores de novos obstáculos e domínio 100%.
  * **Jogar Você:** controle manual com `Espaço` / `↑` (pular) e `↓` (abaixar / acelerar queda no ar), pausando automaticamente a simulação enquanto você joga.
  * **Registro:** log filtrável por categoria (*Gerações*, *Mutações*, *Marcos 100%*, *Obstáculos*, *Ações*).

## 🚀 Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, etc.) — não é necessário instalar pacotes nem rodar servidor local.

## 🎮 Controles (modo *Jogar Você*)

* `Espaço` ou `↑`: pular (e reiniciar após *Game Over*).
* `↓`: abaixar no chão ou cair mais rápido quando estiver no ar.

## 🛠️ Tecnologias utilizadas

* **HTML5 Canvas** para renderização da pista, obstáculos e gráficos de evolução.
* **CSS3** com variáveis de tema, layout responsivo em grade e painéis de controle.
* **JavaScript (ES6+)** com PRNG determinístico (`mulberry32`), rede neural *feedforward*, REINFORCE + Adam e serialização JSON.

## 👤 Autor

Desenvolvido por **Gustavo Ferreira Dias** ([github.com/gustavoferreiradiasv](https://github.com/gustavoferreiradiasv)).

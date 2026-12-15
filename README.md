# 🦖 Dino Evolutivo por Famílias Independentes

Simulador evolutivo baseado no clássico jogo do dinossauro do navegador, onde múltiplas famílias independentes evoluem em paralelo utilizando redes neurais próprias e aprendizado por reforço — sem mutação automática e sem depender da extinção simultânea de todas as famílias para gerar descendentes.

---

## Como funciona a evolução independente

* **Descendência imediata por família:** cada família possui um único representante correndo na pista (`FAM-01`, `FAM-02`, etc.). Assim que o membro de uma família colide e morre, **apenas aquela família** processa o aprendizado e gera imediatamente o próximo descendente (`G2`, `G3`, etc.), sem esperar que as demais famílias morram.
* **Sobrevivência e imortalidade natural:** não existe modo de colisão desligada ou trapaça. Um dinossauro só deixa de morrer quando sua própria rede neural aprende a lidar com todos os obstáculos, velocidades e intervalos (*gaps*) do cenário ativo.
* **Sem mutação automática:** os pesos das redes neurais só são alterados pelo **treino por reforço** (quando um membro morre e o treino está ligado) ou por **mutações manuais** armadas na aba *Laboratório & Treino*.

---

## Leitura da interface

### Painel de Famílias (*Roster*)
* **Borda verde:** indica que o representante atual daquela família **já atingiu a meta de obstáculos** definida para a fase (ex.: 40 obstáculos) e continua correndo.
* **Sem borda verde:** o representante atual está vivo e correndo, mas ainda não alcançou a meta de obstáculos da fase.
* **Modo Turbo:** acelera a execução processando centenas de *ticks* por quadro. Se novos descendentes continuarem surgindo no modo Turbo, significa que pelo menos uma família ainda possui falhas pontuais de *timing* em alguma combinação de obstáculos ou velocidade.

### Abas do painel
* **Famílias & Adaptação:** mostra o descendente ativo de cada família, o motivo da última morte (obstáculo e se estava no chão ou no ar), obstáculos superados, sequência de estabilidade (`K`), tempo simulado de adaptação total (em anos simulados, onde `1 ano = 1 minuto simulado`), pulos duplos usados e episódios de treino.
* **Obstáculos & Pulo Duplo:** permite ativar ou lançar na hora novos obstáculos (**Pterodáctilo baixo/médio/alto**, **Cacto parede**, **Cacto gigante** e **Fileira de espinhos grande**), além de ajustar aceleração, velocidade máxima, densidade, meta de obstáculos, janela de estabilidade (`K`) e quantidade de famílias.
* **Laboratório & Treino:** controles para mutação manual (individual, em lote, pulso forte ou randomização de genoma), parâmetros do treino por reforço (episódios por morte e taxa de aprendizado) e exportação/importação dos cérebros em JSON.
* **Gráfico:** acompanha a evolução dos descendentes acumulados, recordes de obstáculos e distância percorrida.
* **Jogar Você:** pausa a simulação para você testar os mesmos obstáculos ativos na pista (`Espaço` / `↑` para pular e dar pulo duplo; `↓` para abaixar ou cair mais rápido).
* **Registro:** histórico filtrável por gerações, famílias, mutações, marcos de 100%, obstáculos e ações manuais.

---

## Mecânica do pulo duplo

* Todo salto a partir do chão concede **1 carga aérea**, recarregada ao tocar o solo novamente.
* O segundo pulo exige uma **nova ativação no ar** (manter o botão pressionado não aciona o pulo duplo).
* A rede neural recebe 3 sensores dedicados a essa mecânica (carga aérea disponível, segundo pulo já utilizado e estado do pulo no *tick* anterior) e descobre sozinha, via treino por reforço, quando utilizar o salto simples ou o pulo duplo.

---

## Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (não requer servidor ou dependências externas).

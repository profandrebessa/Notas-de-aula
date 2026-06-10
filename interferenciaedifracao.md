
# Interferência e Difração

Quando duas ou mais fontes de luz estão presentes, a onda resultante envolverá a superposição de todas as ondas. Matematicamente, isso corresponde à soma algébrica das funções de onda, uma para cada fonte. Utilizaremos as palavras "superposição", "soma" e "interferência" para indicar essa situação.

Em princípio, as funções de onda que serão consideradas corresponderão a ondas com periodicidade espacial e temporal. Serão ondas harmônicas planas ou esféricas, com certo comprimento de onda e frequência. Em cada ponto do espaço, as funções de onda oscilarão como um seno ou cosseno, admitindo valores positivos ou negativos. Assim, a soma de várias funções de onda podem levar ao reforço ou ao cancelamento da oscilação local. Teremos, portanto, situações em que a interferência de duas fontes de luz levam à ausência de luz em certos pontos do espaço, ou mesmo em toda uma região.

As múltiplas fontes que serão consideradas podem corresponder, de fato, a diferentes fontes de ondas, ou podem ser as inúmeras frentes de ondas esféricas utilizadas no Princípio de Huygens para compreender a evolução temporal (propgação) de uma onda. A figura abaixo mostra uma situação experimental com ondas na água que é incompatível com a óptica geométrica e que manifesta o Princípio de Huygens:
:::{figure} ./figures/interferenciaHuygens.png
---
width: 300px
name: interferenciaHuygens
---
Foto do comportamento de uma onda plana na água quando atinge um anteparo com uma pequena fenda.
:::

Neste contexto, o estudo da interferência abrange uma grande gama de fenômenos, incluindo os efeitos conhecidos como difração. Além disso, sua aplicação não está restrita às ondas eletromagnéticas, aplicando-se, por exemplo, ao som. As particularidades da natureza ondulatória serão relevantes quando os comportamentos dependerem da frequência, seja pela geometria do problema, seja pela dependência da velocidade de propagação na frequência (dispersão).

Os assuntos aqui tratados não podem ser abordados pela óptica geométrica. Isso ocorre porque a óptica geométrica se ocupa apenas da direção de propagação de raios. Efeitos que envolvem a fase da onda, bem como os desvios da propagação retilínea, precisam de outra abordagem.


## Interferência e diferença de fase

Considere duas ondas que se propagam em uma direção $x$. Vamos analisar como muda a interferência das duas ondas ao longo do eixo $x$. Para simplificar, vamos considerar duas ondas harmônicas de mesma amplitude, frequência $(\omega)$ e comprimento de onda
$\lambda = 2\pi/k$. O que distingue as ondas? Será apenas a constante de fase. Em termos de funções de onda, temos:
\begin{equation}
y_1(x,t) = A \,\sin(kx -\omega t)
\end{equation}
e
\begin{equation}
y_2(x,t) = A \,\sin (kx -\omega t + \delta)
\end{equation}

O que distingue $y_1$ de $y_2$ é apenas a constante de fase $\delta$. Que fenômenos essa situação modela? Modela a interferência de ondas provenientes de fontes idênticas, mas que acumularam uma defasagem. Essa defasagem pode ter várias origens, dentre elas:

1) **As fontes são idênticas, mas têm defasagem na geração**. 

Considere as duas fontes da figura abaixo. Enquanto a onda da fonte 1 está numa crista, a da fonte 2 está quase em um vale. Consequentemente, um ponto no meio do caminho irá observar uma defasagem entre as ondas, correspondendo a uma interferência parcialmente destrutiva.

:::{figure} ./figures/interferenciadiferencafase.png
---
width: 700px
name: interferenciadiferencafase
---
Duas fontes são emitidas fora de fase. Um observador no meio do caminho entre as fontes irá observar a diferença de fase.
:::

2) **A defasagem surgiu por que os percursos das ondas tiveram tamanhos distintos**.

Perceba que, agora, as duas fontes estão em fase: no mesmo instante, a onda da fonte 1 está numa crista e da fonte 2, também. Porém, pela diferença de caminho percorrido, as ondas chegarão ao observador com fases distintas, em geral. 

:::{figure} ./figures/interferenciadiferencafase2.png
---
width: 700px
name: interferenciadiferencafase2
---
Duas fontes emitem em fase. Porém pela diferença de caminho, as ondas chegam defasadas em um observador.
:::
Pode acontecer de as ondas chegarem em fase. Isso acontece, por exemplo, se a diferença de caminho é igual a exatamente 1 comprimento de onda: uma onda estará $2\pi$ à frente da outra; mas, pela periodicidade da função seno, as ondas estarão em fase. Em geral, se a diferença de caminho é $\Delta r$, a diferença de fase correspondente é
\begin{equation}\label{eq:deltaigualkdeltar}
\delta \;=\;2\pi\,\frac{\Delta r}{\lambda}\, = k\,\Delta r,
\end{equation}
sendo $k$ o módulo do vetor de onda. Como a fase de uma onda harmônica é o argumento do seno, ou seja, é: 
\begin{equation}
\hbox{fase } = kx -\omega t + \delta_0\,,
\end{equation}
é esperado que a defasagem entre duas ondas idênticas envolva o produto de $k$ pela diferença de caminho.

3) **A defasagem surgiu devido à mudança de velocidade da onda**.

Neste caso, as duas fontes estão em fase e os caminhos até o observador têm o mesmo tamanho. Porém, uma das ondas viajou uma parte do caminho em um meio mais refringente, onde se propagou com velocidade diferente, gerando uma defasagem. Note que na mudança de meio, a frequência se mantém e o comprimento de onda muda. 
:::{figure} ./figures/interferenciadiferencafase3.png
---
width: 700px
name: interferenciadiferencafase3
---
Duas fontes emitem em fase. Porém pela diferença de caminho, as ondas chegam defasadas em um observador.
:::

Este caso e o caso anterior são agrupados com o conceito de **caminho óptico**, que leva em conta o produto do deslocamento $\delta r$ e o índice de refração. O caminho óptico acumulado é, em geral, uma integral ao longo da direção de propagação:
\begin{equation}
\hbox{diferença de caminho óptico }\;=\;\;\;\int n(r)dr\;.
\end{equation}

\begin{equation}
\delta \;=\;2\pi\,\frac{(\hbox{diferença de caminho óptico })}{\lambda_0}\;,
\end{equation}
onde $\lambda_0$ é o comprimento de onda da luz no vácuo.


4) **A defasagem foi gerada pela reflexão da onda**.

Quando a onda passa de um meio em que a velocidade é maior (menos refringente) para um meio em que a velocidade é menor (mais refringente), a onda é refletida de forma invertida. Vimos isso para a corda com extremidade fixa e é um comportamento comum. Inverter a função seno é o mesmo que deslocar seu argumento (fase) por $\pi$, pois $\sin(\theta + \pi) = -\sin(\theta)$. 
:::{figure} ./figures/interferenciaaragua180.png
---
width: 400px
name: interferenciaaragua180
---
O desenho não mostra, mas quando uma onda passa de um meio menos refringente para um meio menos refringente, a onda refletida volta invertida em relação à onda incidente. 
:::
Nas aplicações, uma fase de $\pi$ pode ser considerada uma diferença de caminho óptico de meio comprimento de onda, pois, pela equação [](eq:deltaigualkdeltar), $\pi = 2\pi\,\Delta r/\lambda$ para $\Delta r = \lambda/2$.

Vamos retornar agora à análise da interferência de duas ondas harmônicas defasadas. Algebricamente, temos que a superposição de $y_1$ com $y_2$ é a onda
\begin{equation}
y(x,t) = y_1(x,t) + y_2(x,t) =  A \,\sin (kx -\omega t) +  A \,\sin (kx -\omega t + \delta)\;.
\end{equation}
Mostraremos agora que $y(x,t)$ é também uma onda harmônica de mesmo comprimento de onda e frequência
que as ondas originais, mas com amplitude e constante de fase diferentes daquelas das ondas originais. Para isso, vamos usar a identidade trigonométrica:
\begin{equation}\label{idtrigonometrica1}
sin \alpha + \sin \beta = 2 \cos\frac{1}{2}(\alpha-\beta)\,\sin\frac{1}{2}(\alpha + \beta)\;.
\end{equation} 
Obtemos:
\begin{equation}\label{auxsomaseno3}
y(x,t) = 2A \,\cos (\delta/2)\,\sin (kx -\omega t + \delta/2)\;,
\end{equation} 
A equação [](auxsomaseno3) está indicando que $y(x,t)$ é uma onda harmônica com amplitude $2A\,\cos(\delta/2)$ e constante de fase $\delta/2$. 

Uma quantidede importante nas medidas de fenômenos ondulatórios é a **intensidade**. Ela corresponde à energia média por unidade de área. Vamos relacionar a intensidade da onda resultante ($I$) com a intensidade das ondas individuais ($I_0$). Como a intensidade é proporcional ao quadrado da amplitude, teremos o seguinte resultado:
\begin{equation}\label{eqIsobreI0}
\frac{I}{I_0} = 4\,\cos^2 (\delta/2);.
\end{equation} 

A intensidade da superposição depende da defasagem $\delta$ entre as ondas originais. Se $\delta$ é igual a $\pi$, teremos
$2A\,\cos(\delta/2) = 0$, pois $\cos (\pi/2) = 0$. Neste caso, teremos:
\begin{equation}\label{auxsomaseno4}
y(x,t) = y_1(x,t) + y_2(x,t) \;=\;0\;,\;\;\; \forall x,t.
\end{equation} 
Essa é uma característica marcante dos fenômenos ondulatórios: a superposição
de duas ondas pode resultar na ausência de ondas! Assim, a superposição de dois sons pode resultar em silêncio e a superposição de
duas luzes pode resultar em escuridão! Esse fenômeno é denominado **interferência destrutiva** e dizemos que as ondas estão em **oposição de fase**.

O caso em que $\delta = \pi$ dá origem a uma interferência destrutiva total. O mesmo se dá quando $\delta = -\pi, \pm 3\pi, \pm 5\pi$, etc, pois em todos esses casos $\cos(\delta/2)$ se anula. 
:::{note}
Defasagem: $\delta = (2 n+1)\pi\;,\; n=0,\pm 1, \pm 2, \ldots\;\;\;\;$ (interferência destrutiva)\
Intensidade = 0.
:::

Quando $\delta$ é diferente desses valores, mas ainda é próximo a um deles, temos que $\cos (\delta/2)$ não será zero, mas um número bem menor que 1. Por exemplo, para $\delta = 0,9\pi$, temos que $\cos (\delta/2) \approx 0,16$. Nesse caso, dizemos que ainda há interferência destrutiva, embora as ondas não se aniquilem totalmente.

Por outro lado, quando a constante de fase é igual a $0$ (ou $\pm 2\pi, \pm 4\pi,\pm 6\pi$, etc), temos que $\cos(\delta/2)$ vale 1 ou -1 e a amplitude da onda resultante fica o dobro da amplitude das ondas originais. Nesse caso, dizemos que há **interferência totalmentne construtiva**. Perceba que a intensidade é 4 vezes a intensidade original de cada onda. 
:::{note}
Defasagem: $\delta = 2 n\pi\;,\; n=0,\pm 1, \pm 2, \ldots\;\;\;\;$ (interferência construtiva)\
Intensidade = 4$I_0$.
:::

Quando $\cos(\delta/2)$ for diferente de 1 ou -1, mas ainda próximo a esses valores, haverá uma intensificação parcial da onda resultante. Embora sua amplitude não chegue a dobrar, ela certamente irá aumentar e diremos que há interferência construtiva.

Na sequência, vamos explorar situações físicas importantes com diferentes origens para a diferença de fase e, portanto, diferentes padrões de interferência.


### Difração através de uma fenda

Neste experimento, luz de uma fonte distante atinge um anteparo em que foi feita uma fenda estreita, isto é, com espessura menor que o comprimento de onda da luz incidente. Pelo Princípio de Huygens, a fenda funciona como múltiplas fontes pontuais de ondas esféricas, como sugere a [](difracao1fendaestreita). 

:::{figure} ./figures/difracao1fendaestreita.png
---
width: 250px
name: difracao1fendaestreita
---
Luz monocromática atinge anteparo com uma fenda horizontal de espessura menor que o comprimento de onda da luz. Perceba as ondas planas chegando e as ondas esféricas emitidas. 
:::

Em um ponto de um anteparo, a intensidade maior ou menor da luz será consequência da interferência entre as ondas dessas múltiplas fontes, especialmente por conta da diferença de caminho.  O resultado observado no anteparo está mostrado na foto da [](difracao1fendaestreitafoto). Nela, observa-se uma franja central larga, mas também regiões sem luz, onde ocorre interferência destrutiva. Mais à frente, tentaremos fazer uma análise quantitativa desta situação para prever a localização destes mínimos de interferência.
:::{figure} ./figures/difracao1fendaestreitafoto.jpg
---
width: 450px
name: difracao1fendaestreitafoto
---
Como resultado da interferência, vê-se uma franja central larga, e outras menos intensas, separadas por regiões de interferência destrutiva. 
:::

A este tipo de fenômeno damos o nome de **difração**. Dizemos que a luz se difratou través da fenda. 

A difração é um fenômeno de interferência resultante da sobreposição de múltiplas fontes pontuais esféricas emitidas, no contexto do Princípio de Huygens, quando a luz atinge uma abertura ou um obstáculo.

Caso a fenda não fosse estreita, haveria interferência também entre múltiplas fontes pontuais ao longo da espessura da fenda, como ilustra a figura abaixo:
:::{figure} ./figures/difracao1fendalarga.png
---
width: 250px
name: difracao1fendalarga
---
Luz monocromática atinge anteparo com uma fenda horizontal de espessura comparável ou maior que o comprimento de onda da luz. Neste caso, há mais fontes pontuais interagindo. 
:::
Neste caso, o padrão de interferência seria mais complicado, como na foto da [](difracao1fendavariavelfoto).
:::{figure} ./figures/difracao1fendavariavelfoto.png
---
width: 450px
name: difracao1fendavariavelfoto
---
Mudança do padrão de difração através de uma única fenda quando se muda a largura fenda (indicada à direita). Quando a fenda é larga, a franja central se encurta pois surgem novas regiões de interferência destrutiva onde antes havia luz.
:::



### Experimento da dupla fenda (Young)

Vamos considerar que a luz de uma fonte distante atinge um anteparo em que foram feitas **duas** fendas idênticas, separadas pela distância $d$. Agora, além da difração em cada fenda, haverá a interferência entre as ondas provenientes de uma fenda com as ondas provenientes da outra fenda. O resultado da interferência em um anteparo distante exibirá vários padrões como o da [](difracao1fendaestreitafoto), um paralelo ao outro, como sugere a [](interferenciaduplafendayoung).
:::{figure} ./figures/interferenciaduplafendayoungfina.png
---
width: 350px
name: interferenciaduplafendayoung
---
Luz monocromática atinge anteparo com duas fendas horizontais de espessura menor que o comprimento de onda da luz. Perceba as ondas planas chegando e as ondas esféricas interferindo, gerando um padrão de interferência com franjas na tela. 
:::

Como entender a formação desses múltiplos padrões? Para simplificar, vamos considerar que as fendas são estreitas. Pela distância da fonte, a onda atige o anteparo com frentes de onda praticamente planas. Cada fenda dará origem a muitas fontes pontuais diminutas, distribuidas ao longo de seu comprimento. Como a frente de onda que atinge as fendas é tipo onda plana, todas as fontes diminutas nas duas fendas estarão em fase. A diferença de fase que se observará na sequência será devida à diferença de caminho.

Vamos considerar o efeito da interferência de duas fontes diminutas localizadas em um mesmo plano perpendicular às fendas. Qual será a fase da onda em um ponto de altura $y$ (em relação à altura do ponto médio entre as fendas)? Pela figura, vemos que a diferença de caminho é $d\sin\theta$, com $\tan \theta = y/L$, sendo $L$ a distância das fendas ao anteparo de projeção. 
:::{figure} ./figures/interferenciaduplafendayoung2.png
---
width: 600px
name: interferenciaduplafendayoung2
---
Detalhe da diferença de caminho entre as ondas provenientes das duas fendas.
:::

Se a diferença de caminho for igual a um número inteiro de comprimentos de onda, a interferência será construtiva:
\begin{equation}
d\,\sin\theta = m\lambda,\;\;\;m=0,1,2,\ldots \;\;\;\;\text{(máximo de intensidade)}
\end{equation}
O caso $m=0$ corresponde a pontos equidistantes das fendas.  

Por outro lado, a intensidade será mínima (zero) quando 
\begin{equation}
d\,\sin\theta = \bigg(m-\frac{1}{2}\bigg)\lambda,\;\;\;m=1,2,\ldots \;\;\;\;\text{(mínimos de intensidade)}
\end{equation}
Vamos denotar por $y_m$ e $\theta_m$ a coordenada e o correspondente ângulo da $m$-ésima raia de intensidade máxima. Considerando pontos próximos à região central, podemos usar a aproximação em que $\tan\theta_m = \sin\theta_m$. Neste caso, podemos escrever a condição de máxima intensidade em termos da coordenada $y_m$:
\begin{equation}
y_m = m\frac{\lambda L}{d},\;\;\;m=0,1,2,\ldots \;\;\;\;\text{(máximos de intensidade),}
\end{equation}
e a quantidade $\lambda L/d$ é a distância entre duas franjas consecutivas.

:::{figure} ./figures/interferenciaduplafendayoung3.png
---
width: 400px
name: interferenciaduplafendayoung3
---
Foto das franjas de interferência de um experimento de Young. Abaixo, o gráfico correspondente da intensidade em função da coordenada local.
:::
#### Exercício: dupla fenda

Um anteparo tem duas fendas estreitas separadas por 1,5 mm. Luz amareala de uma lâmpada de sódio (comprimento de onda de 589 nm) ilumina o anteparo. Encontre o espaçamento das franjas de interferência que se formam em uma tela à distância de 3 m do anteparo. Resposta: 1,8 mm.

Quando se faz o experimento de Young com luz branca, observa-se a franja central branca, mas as demais franjas variam em posição e largura a depender da cor. Portanto, observam-se franjas coloridas.
:::{figure} ./figures/interferenciaduplafendayoung4.jpg
---
width: 400px
name: interferenciaduplafendayoung4
---
Acima, o resultado do experimento da dupla fenda para a luz branca. Observam-se os efeitos da dispersão da luz. Abaixo, as franjas obtidas com três frequências fixas.
:::

### Interferência em lâminas delgadas 

Antes de entrarmos numa análise mais quantitativa da difração, vamos analisar um outro fenômeno de interferência. Trata-se da incidência da luz em lâminas delgadas (finas). Vamos considerar que a luz se propaga no ar e incide com ângulo de incidência $\theta_1$ em um meio de material de índice de refração $n$. 

Sabemos que haverá uma onda refletida e outra transmitida. Como o índice de refração da lâmina $(n)$ é maior que o índice de refração do ar $(n_0=1)$ a onda refletida adquirirá uma defasagem de $\pi (180^\circ)$ na reflexão. 

A onda transmitida, por sua vez, sofrerá reflexão ao atingir a outra extremidade da lâmina, e haverá uma onda transmitida para o ar. Haverá múltiplas reflexões e transmissões dentro da lâmina. Neste caso, as ondas refletidas não adquirirão a fase $\pi$ uma vez que isso só ocorre na interface quando a onda vem de um meio menos refringente para um meio mais refringente.

A [](interferencialaminadelgada) exibe a geometria do problema.

:::{figure} ./figures/interferencialaminadelgada.png
---
width: 500px
name: interferencialaminadelgada
---
Análise de múltiplas reflexões e transmissões em uma lâmina fina. 
:::
Na figura, a diferença de caminho óptico entre o raio refletido 2 e o raio refletido 1 é dada por:
\begin{equation}
[2]-[1] = n\,\overline{AB} + n\,\overline{BA'} + n\,\overline{A'C} -\left(n_0\overline{AC'}+\frac{\lambda_0}{2}\right)\;. 
\end{equation}
O termo $\lambda_0/2$ corresponde à fase de $\pi$ adquirida pelo raio 1 ao passar do meio menos refringente (ar) para o meio mais refringente (material da lâmina). O raio 2 não sofre esse tipo de reflexão.
 
Agora, observe que $n_0\overline{AC'} = n_0\,L\sin \theta_1$ e $n\overline{A'C} = n\,L\,\sin\theta_2$. Pela Lei de Snell, eles são iguais. Agora, note que $\overline{AB} + \overline{BA'} = \overline{A\overline{A}}\,\cos\theta_2=2d\cos\theta_2$. Portanto, a diferença de caminho óptico dos raios refletidos é
\begin{equation}
([2]-[1])_{reflexão}\;=\;2 n d \cos\theta_2 \;-\;\frac{\lambda_0}{2}. 
\end{equation}

Por simetria, podemos escrever diretamente a diferença de caminho entre os raios transmitidos $2'$ e $1'$:
\begin{equation}
([2']-[1'])_{transmissão}\;=\;2 n d \cos\theta_2\,. 
\end{equation}
Como não reflexão do ar para o meio mais refringente, não tem a diferença de fase adicional de meio comprimento de onda.

Observe que os raios refletidos $3,4,\ldots$ têm o mesmo caminho óptico do raio $2$. A inteferência construtiva de $2,3,4,\ldots$ interfere com o raio $1$, que tem mais intensidade. Argumentos análogos valem para a análise dos raios transmitidos. O cálculo completo, que leva em conta a refletividade e a transmissividade pode ser feito.

Finalmente, observam-se as seguintes condições:
\begin{equation*}
2 n d \cos\theta_2 = m\,\lambda_0\;\;\;\;(m=0, 1, 2, \ldots)\;\;\Rightarrow \begin{cases}\hbox{Mínimo de reflexão}\\\hbox{Máximo de transmissão}\end{cases} 
\end{equation*}
\begin{equation*}
2 n d \cos\theta_2 = \left(m+\frac{1}{2}\right)\,\lambda_0\;\;\;\;(m=0, 1, 2, \ldots)\;\;\Rightarrow \begin{cases}\hbox{Máximo de reflexão}\\\hbox{Mínimo de transmissão}\end{cases} 
\end{equation*}
Em particular, no limite $d\rightarrow 0$, teremos interferência destrutiva.

Para observação próxima à normal ($\theta_1=\theta_2 =0$), ao irmos aumentando a espessura da lâmina a partir do zero, o primeiro máximo de reflexão acontece para
\begin{equation}
d = \frac{1}{4}\frac{\lambda_0}{n} = \frac{\lambda}{n}, 
\end{equation}
onde $\lambda$ é o comprimento de onda da luz no meio com índice de refração $n$.

Se tivermos um meio de espessura variável no ar, as condições de interferência construtiva e destrutiva para luz monocromática (uma só frequência) se darão para várias espessuras. É isso que acontece, por exemplo, com bolhas de sabão. Por gravidade, o líquido tem espessura variável, sendo maior embaixo. Na parte de cima, a espessura pode ser tão pequena (menor que $\lambda/4$) que não há luz refletida. Como a formação das faixas de máximos e mínimos de reflexão dependem do comprimento de onda, se a luz incidente envolve várias frequência, vemos bonitos efeitos coloridos. típicos das bolhas de sabão.
:::{figure} ./figures/interferencialaminasdelgadasfoto.jpg
---
width: 400px
name: interferencialaminasdelgadasfoto
---
Interferência em lâmina de sabão.  
:::
É esse efeito que explica também os chamados **anéis de Newton**, mostrados na figura abaixo:
:::{figure} ./figures/interferencialaminasdelgadasaneisnewton.png
---
width: 700px
name: interferencialaminasdelgadasaneisnewton
---
Nos anéis de Newton, as regiões de igual espessura são anéis.
:::
Outros exemplos de interferência de lâminas delgadas são as manchas de óleo sobre o asfalto molhado, a plumagem das asas de beija-flores e das asas das borboletas. As asas desses animais têm 
:::{figure} ./figures/interferencialaminasdelgadasborboleta.png
---
width: 600px
name: interferencialaminasdelgadasborboleta
---
As asas de algumas borboletas têm várias camadas de lâminas que dão a coloração das asas.
:::

### Coerência da radiação

Padrões de interferência construtiva e destrutiva não são encontrados facilmente no dia-a-dia. Por exemplo, quando ligamos duas lâmpadas em uma sala, o que vemos nas paredes é um resultado homogêneo. Isso não está relacionado ao pequeno comprimento de onda da luz visível. A explicação está nas características do espectro de emissão da fonte.

Vimos que as fontes de ondas eletromagnéticas são as emissões atômicas e a emissão relacionada à desaceleração das cargas elétricas. Em seu movimento errático, um elétron sofre grandes acelerações entre duas colisões. Cada processo desses é seguido da emissão de um pulso de ondas eletromagnéticas. Isso ocorre, por exemplo, nas antigas lâmpadas de filamento, onde a luz era o resultado da emissão de uma grande quantidade de pacotes sucessivos, gerados de forma aleatória pelos elétrons no filamento. Essa onda resultante não é uma onda harmônica, uma vez que:
- os pulsos começam em instantes diferentes.
- as fases dos pulsos são aleatórias.
- cada pulso dura um pequeno intervalo de tempo.

Assim, tudo se passa como se houvesse a sobreposição de todas as fases possíveis. Vimos na discussão da equação [](eqIsobreI0) que a intensidade da superposição de duas ondas harmônicas era dada por $I = 4I_0\,\cos^2(\delta/2)$. Se a fase $\delta$ é aleatória, teremos para a média da intensidade:
\begin{equation}
<I> = 4I_0\,<\cos^2(\delta/2)>  = 2\,I_0.
\end{equation}
Reproduzimos, assim o resultado observado normalmente: a intensidade da sobreposição de duas fontes de intensidade $I_0$ é o dobro da intensidade de cada fonte. 

Para que possamos observar padrões de interferência, é preciso que as ondas que interferem possuam uma fase bem definida. A essa propriedade damos o nome de **coerência**. 

Luz coerente pode ser obtida por meio de fontes que emitem de forma coerente, como os *lasers*. Nesse tipo de fonte, os elétrons são forçados a ocuparem um mesmo nível elevado de energia dos átomos. Um mecanismo de emissão estimulada leva à produção de fótons (partículas de luz) com frequência e fase bem definidos.

No caso da lâmpada incandescente, a radiação emitida por um elétron é coerente até que ele colida. A questão é que, pela extensão da fonte, mesmo neste pequeno intervalo de tempo a não coerência prevalece, pela emissão dos elétrons em ourtas partes da fonte. A não coerência de fontes extensas pode ser reduzida observando-se apenas uma pequena região angular da fonte. Isso pode ser feito por meio de um pequeno orifício ou simplesmente aumentando a distância até a fonte. Nessas condições, a geometria da observação seleciona uma região efetivamente menor da fonte emissora, aumentando a correlação entre as ondas que chegam ao observador. 

Esse procedimento foi feito por Young em sua experiência da dupla fenda: a luz de uma fonte externa (luz solar) passava primeiro através de uma fenda estreita. O efeito desse procedimento era selecionar uma pequena região da fonte externa, aumentando a coerência da radiação antes de seguir para as duas fendas. 

### O princípio dos interferômetros

No estudo da interferência com lâminas, para um dado comprimento de onda, estudamos as espessuras de lâminas que correspondiam a interferência construtiva ou destrutiva. Podemos usar as relações obtidas para, a partir de uma lâmina com espessura $d$ conhecida, medir deslocamentos, comprimentos de onda ou índices de refração. Ou seja, utilizamos o resultado da interferência para inferir propriedades. Equipamentos que se baseiam neste princípio são chamados de **interferômetros**.  Usando interferômetros foi possível caracterizar a estrutura fina e hiperfina do espectro dos elementos químicos.  

Um tipo particular é o interferômetro de Michelson. Nele, um feixe de luz coerente é dividido, usando um espelho divisor de feixes, em dois caminhos distintos. Após percorrerem trajetórias diferentes, os feixes são recombinados e interferem entre si. A intensidade observada depende da diferença de caminho óptico entre os dois feixes. 

:::{figure} ./figures/Interferometrodemic.png
---
width: 400px
name: interferometrodemic   
---
Esquema do interferômetro de Michelson.  
:::

## Padrão de difração por uma fenda 

Os cálculos para obtenção das figuras de difração são bastante difíceis. O que vamos fazer aqui é um cálculo aproximado na situação simplificada de uma fenda de espessura $a$.

Vimos que quando a luz difrata por uma fenda estreita, produz-se sobre um anteparo distante um padrão de difração como mostrado na figura abaixo, juntamente com um gráfico que modela a variação da intensidade:
:::{figure} ./figures/difracaofotoplot.png
---
width: 500px
name: difracaofotoplot
---
Figura de difração (anteparo distante) através de fenda simples e respectivo gráfico da modelagem da intensidade.  
:::
Perceba que, pela modelagem, os mínimos de intensidade acontecem quando 
\begin{equation}\label{eq:difracaocondicaominimos}
a\sin\theta = m\lambda. 
\end{equation}

Antes de seguirmos na análise, perceba que a largura do máximo central é limitada pela posição do primeio mínimo de interferência. Quando a espessura $a$ da fenda é muito maior que $\lambda$, o ângulo é pequeno e a figura de difração se assemelha ao que prevê a óptica geométrica. Por outro lado, quando $a$ é da ordem de $\lambda$, o máximo central ocupa uma região muito maior. 

Agora vamos tentar justificar quantitativamente a relação [](eq:difracaocondicaominimos). Para isso, vamos considerar que há $N$ fontes pontuais igualmente espaçadas (no espírito do Princípio de Huygens), como sugere a figura:
:::{figure} ./figures/difracaoNfontes.png
---
width: 250px
name: difracaoNfontes
---
Fenda com N fontes equidistantes.  
:::

A ideia é pensar as $N$ fontes em duas partes: $N/2$ fontes acima e $N/2$ fontes abaixo. Cada fonte de um conjunto tem uma fonte correspondente localizada a uma distância $a/2$ abaixo. 

Se a diferença de caminho entre os pares de fontes corresponder a $\lambda/2$, teremos a primeira condição de interferência destrutiva. Considerando que o anteparo está longe, a diferença de caminho entre as ondas do par é $\Delta r = (a/2)\sin\theta$. Assim, a condição de interferência destrutiva é 
\begin{equation}
\frac{a}{2}\sin \theta = \frac{\lambda}{2}\,,
\end{equation}
de modo que 
\begin{equation}
a\sin \theta = \lambda\,.
\end{equation}
Explicamos, portanto, o primeiro mínimo $(m=0)$ da [](eq:difracaocondicaominimos). 

Se dividirmos o conjunto das $N$ fontes em 4 subconjuntos de fontes cuja distância agora é $a/4$. Haverá interferência destrutiva entre as duas fontes de cima e também entre as duas respectivas de baixo se $\Delta r = (a/4)\sin\theta = \lambda/2$, ou seja, se $a\sin\theta = 2\lambda$. 

Repetindo o argumento para $6, 8, 10, \ldots$ divisões das $N$ fontes, obtamos a condição [](eq:difracaocondicaominimos).

Os argumentos simples usados nesta seção permitiram obter os ângulos para os quais a interferência era completamente destrutiva. Utilizando-se fasores, os mesmos que usamos para resolver o circuito RLC com corrente alternada, pode-se mostrar que a intensidade em função do ângulo é dada pela relação:
\begin{equation}
I = 4I_0\bigg(\frac{\sin \phi/2}{\phi/2}\bigg)^2\,,
\end{equation}
onde $\phi = 2\pi a\sin\theta/\lambda$.

## Difração de Fraunhofer e de Fresnel

Os padrões de interferência e difração que temos analisado têm considerado que o anteparo onde se observa o padrão está localizado a uma distância grande comparado às dimensões geométricas do problema (como a largura ou a distância entre as fendas). Dizemos que são padrões de **Fraunhofer**.
Os padrões mudam bastante de aspecto quando o anteparo se aproximada do objeto que difrata a luz. Nas proximidades do objeto, o padrão é chamado de padrão de **Fresnell**. Como não podemos mais usar que os raios chegam paralelos ao anteparo, as figuras de difração de Frensel são muito mais difíceis de serem calculadas.

A figura abaixo traz uma representação de como um pico de intensidade da difração por fenda simples muda à medida em que se aproxima da fenda:
:::{figure} ./figures/difracaofraunfresnel.png
---
width: 550px
name: difracaofraunfresnel
---
À esquerda: o padrão de Fraunhofer para uma fenda simples. À direita: o respectivo padrão de Fresnel. Da esquerda para a direita, a transição, ao aproximar-se o anteparo da fenda.  
:::

### Difração de Fresnel de um disco opaco

Quando a luz contorna um disco opaco que se apresenta como obstáculo, como sugere a [](difracaodiscoopaco), como é o padrão de Fresnel?
:::{figure} ./figures/difracaodiscoopaco.png
---
width: 350px
name: difracaodiscoopaco

---
Como é o padrão de difração de Frensel quando a luz se difrata através de um disco opaco?  
:::

É possível fazer os cálculos. Como são bem elaborados, não o faremos aqui. O que se observa é a existência de regiões concêntricas de interferência destrutiva. Além disso, a teoria prevê algo não intuitivo: o ponto central, atrás do disco, deve ser um ponto de interferência construtiva: todas as pequenas fontes de ondas circulares previstas pelo Princípio de Huygens percorrem o mesmo caminho desde o entorno do disco até o ponto no eixo do círculo. Historicamente, isso gerou dúvidas e escárnio sobre a teoria ondulatória da luz, proposta por Fresnel. No entento, Frensnel fez o experimento e demonstrou que, de fato, o padrão de difração apresenta esse ponto luminoso ao centro, como indica a figura [](difracaofresneldiscoopaco).

:::{figure} ./figures/difracaofresneldiscoopaco.png
---
width: 250px
name: difracaofresneldiscoopaco
---
Figura de difração de Frensel de disco opaco, com nítido ponto iluminado ao centro.  
:::

### Difração de Fresnel por uma abertura circular

Considere agora uma tela com uma abertura (fenda) circular de diâmetro $D$. Uma fonte pontual coerente ilumina o anteparo, como mostra a figura abaixo. 
:::{figure} ./figures/difracaoaberturacircular1.png
---
width: 550px
name: difracaoaberturacircular1

---
Como é o padrão de difração de Frensel quando a luz se difrata através de uma abertura circular?  
:::

O resultado experimental é exibido na figura a seguir:
:::{figure} ./figures/difracaoaberturacircular0.png
---
width: 250px
name: difracaoaberturacircular

---
Figura de difração da luz de uma fonte através de uma abertura circular distante.  
:::

É possível fazer os cálculos e mostrar que o ângulo para o qual haverá o primeiro mínimo de interferência é tal que:
\begin{equation}
\sin \theta = 1,22 \frac{\lambda}{D}.
\end{equation}
Em muitas aplicações esse ângulo será pequeno, de modo que poderemos utilizar a aproximação $\sin\theta \approx \theta$, obtendo:
\begin{equation}
\theta \approx 1,22 \frac{\lambda}{D}.
\end{equation}
Perceba que se o diâmetro da abertura é pequeno comparado ao comprimento de onda, o disco central definirá um ângulo grande. Isso pode limitar a observação de fontes pontuais próximas, como estrelas vistas através de um telescópio. 

#### Poder de resolução

O que acontece quando há duas fontes pontuais? A figura abaixo traz duas imagens da difração através de uma abertura.  
:::{figure} ./figures/difracaoresolucao2.png
---
width: 550px
name: difracaoresolucao2
---
Imagem de duas fontes difratada através de uma única abertura. Na imagem da esquerda, ainda se distinguem as duas fontes. Na da direita, as imagens se confundem. 
:::

A geometria do problema está mostrada na figura a seguir:
:::{figure} ./figures/difracaoresolucao1.png
---
width: 550px
name: difracaoresolucao1
---
Geometria do problema da difração da luz de duas fontes pontuais através de uma abertura circular.  
:::
Se o ângulo $\alpha$ é bem maior que $1,22 \lambda/D$, as iamgens das duas fontes não se sobrepõem e elas não são confundidas. O critério para conseguir distinguir duas fontes quando vistas através de uma abertura é chamado de **poder de resolução**. O **critério de Rayleigh** usado para calcular o poder de resolução de uma abertura $D$ para luz de comprimento de onda $\lambda$ é:
\begin{equation}
\alpha > 1,22\frac{\lambda}{D}\,.
\end{equation}
O poder de resolução de um telescópio ou um micrioscópio é uma propriedade muito importante. Telescópios utilizam grandes aberturas por dois motivos: receber muita luz e aumentar o poder de resolução. Microscópios eletrônicos utilizam elétrons para produzir as imagens. O comprimento de onda dos elétrons é muitíssimo menor do que da luz visível, o que aumenta enormemente o poder de resolução.

### Redes de difração

Redes de difração correspondem a uma rede periódica de centros difratores (fendas ou anteparos). A figura de difração, com seus máximos e mínimos de interferência, trarão informações sobre a estrutura da rede. 

Redes de difração artificiais são construídas com milhares de fendas por milímetro! O resultado é que os picos de intensidade são muito estreitos, o que dá um grande poder de resolução para, por exemplo, separar comprimentos de onda e medi-los om precisão.
:::{figure} ./figures/difracaorede1.png
---
width: 350px
name: difracaorede1
---
Quando luz de diferentes comprimentos de onda passam em uma rede de difração, a figura de difração em um anteparo distante exibe máximos estreitos em diferentes posições, a depender de $\lambda$.
:::
A estrutura cristalina dos materiais sólidos funciona como redes de difração naturais. Diferentes arranjos cristalinos (cúbico, hexagonal, etc) produzem figuras diferentes, o que permite a caracterização do material. 

:::{figure} ./figures/difracaocristalhexagonal.png
---
width: 350px
name: difracaocristalhexagonal
---
Figura de difração de cristal com estrutura hexagonal.
:::
Os antigos CDs são redes de difração simples que podem ser utilizadas para se estudar o espectro da luz.Veja, por exemplo, este [link](https://www.xciencia.org/2023/06/14/espectroscopio-de-papelao/).


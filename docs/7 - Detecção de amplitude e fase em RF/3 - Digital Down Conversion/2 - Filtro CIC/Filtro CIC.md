# Filtro CIC

Na eletrônica e telecomunicações, o filtro CIC (*Cascaded Integrator-Comb*) é uma classe especial de filtro que altera a taxa de amostragem de um sinal (diminuindo ou aumentando). Ele opera sem usar multiplicadores, o que o torna incrivelmente eficiente em hardware (como chips FPGA ou ASICs) para aplicações de rádio digital e processamento de áudio.

**Função principal:** Realizar *decimation* (redução da taxa de amostragem) ou *interpolation* (aumento da taxa de amostragem).

**Como funciona:** Ele é composto por duas partes em cascata: uma parte integradora e uma parte pente (*comb*). Geralmente, reduz taxas de amostragem muito altas para valores intermediários, economizando poder computacional antes do uso de filtros FIR tradicionais.

## Três números definem um CIC

Antes de qualquer outra coisa, vale fixar as três letras — elas aparecem em todas as seções seguintes:

| Letra | O que é | O que faz |
| --- | --- | --- |
| $R$ | fator de decimação | de quanto a taxa de amostragem cai: fica 1 amostra a cada $R$ |
| $D$ | atraso diferencial | quantos registradores o comb tem ($z^{-D}$) |
| $M$ | número de estágios | quantas vezes o filtro é repetido. Parte da literatura chama esse número de $N$ |

A **janela** do filtro — quantas amostras de entrada entram em cada soma — tem

$$\text{janela} = R \cdot D \ \text{amostras}$$

São as mesmas letras da seção 3 de [Digital Down Conversion](../Digital%20Down%20Conversion.md), onde o CIC aparece como $M$ integradores, $\downarrow R$ e $M$ pentes de atraso $D$, com

$$|H(f)| = \left| \frac{\sin(\pi D f / f_{out})}{\sin(\pi f / f_{in})} \right|^{M}
\qquad \text{e zeros em } k\,\frac{f_s}{R D}$$

O exemplo deste texto começa com $R = 1$, $D = 4$ e $M = 1$ — uma janela de 4 amostras — e daí em diante muda **um parâmetro de cada vez**:

| | $R$ | $D$ | $M$ | janela $R\cdot D$ |
| --- | --- | --- | --- | --- |
| seções 1 a 8 | 1 | 4 | 1 | 4 — o filtro ainda não decima |
| seção 9 | 2, 4, 8, 16 | 1 | 1 | igual a $R$ |
| seções 10 e 11 | 4 | 1 | 1 | 4 — o exemplo de referência |
| seção 12 | 4 | 1, 2, 4 | 1 | 4, 8, 16 |
| seção 13 | 4 | 1 | 1 a 4 | 4 |

Repare nas duas primeiras linhas de valores fixos: a janela continua valendo 4 tanto com $R = 1,\ D = 4$ quanto com $R = 4,\ D = 1$. É o mesmo filtro, com a janela vindo de lugares diferentes — e é isso que a seção 11 explica.

## 1. Lendo o diagrama de blocos

Antes da matemática, vale saber ler o desenho. Um diagrama de CIC tem só quatro símbolos:

| Símbolo | O que é | O que faz |
| --- | --- | --- |
| **Seta** | um fio | por onde as amostras andam: **uma amostra nova a cada ciclo de clock** |
| **$\Sigma$ em um círculo** | somador | junta o que chega pelas setas; o `+` ou `−` ao lado de cada entrada diz o sinal |
| **Caixa $z^{-1}$** | registrador (*flip-flop*) | guarda a amostra deste ciclo e a devolve no ciclo seguinte |
| **Ponto cheio** | nó (derivação) | o mesmo valor segue por dois caminhos ao mesmo tempo — ele é **copiado, não dividido** |

O registrador é a memória do circuito, e é dele que vem todo o comportamento do filtro: no ciclo $n$ a amostra entra e fica guardada; no ciclo $n+1$ ela sai, atrasada de um ciclo.

Duas consequências que explicam o filtro inteiro:

- $z^{-D}$ não é um símbolo novo: são **$D$ registradores em fila**. O valor leva $D$ ciclos para atravessar a fila e sair pela outra ponta.
- Se um fio **volta** para um bloco anterior, há **realimentação** (memória infinita). Se nenhum fio volta, o bloco só olha um pedaço finito do passado.

## 2. A estrutura: integrador + comb

É exatamente essa última diferença que separa as duas metades do CIC. Com os quatro símbolos já dá para ler o filtro inteiro:

`x[n] → Integrador → Comb → y[n]`

**Integrador.** O somador recebe a amostra nova e, por um fio que **volta**, o que o registrador guardou no ciclo anterior:

$$I[n] = I[n-1] + x[n]$$

Esse laço fechado é o que faz o integrador lembrar de tudo o que já passou.

**Comb (pente).** O mesmo $I[n]$ chega a um nó e segue por dois caminhos: por cima, direto ao somador; por baixo, para uma fila de registradores, chegando ao somador 4 ciclos depois. O sinal da entrada de baixo é **negativo** — o ramo atrasado é subtraído do atual:

$$y[n] = I[n] - I[n-4]$$

Aqui nenhum fio volta: é só para frente.

E é essa estrutura que explica a popularidade do CIC: **só somas, subtrações e registradores — nenhum multiplicador**. É por isso que ele é tão barato em FPGA e ASIC, e é ele que decima (ou interpola) antes dos filtros FIR, que são caros.

## 3. O integrador, ciclo a ciclo

O Integrador é o bloco que faz o trabalho bruto de guardar absolutamente tudo o que entra. Matematicamente, ele é a soma contínua de todo o histórico do sinal desde que o sistema foi ligado.

$$I[n] = I[n-1] + x[n]$$

Seguindo as amostras dentro do laço, um ciclo de clock de cada vez, com a entrada `2, 1, 3, 1, 2`:

| $n$ | $x[n]$ | $z^{-1}$ (guardado) | $I[n]$ |
| --- | --- | --- | --- |
| 0 | 2 | 0 | 2 |
| 1 | 1 | 2 | 3 |
| 2 | 3 | 3 | 6 |
| 3 | 1 | 6 | 7 |
| 4 | 2 | 7 | 9 |

No ciclo 0 o registrador começa zerado, então ele entrega 0 ao somador. No ciclo 1 o resultado do ciclo anterior volta pelo laço e entra na soma de hoje. E repare: **nada nunca sai do laço** — ele só vai somando. Quando a amostra chega no instante 4, o integrador pegou a amostra nova e somou com todo o seu passado:

$$I[4] = x[4] + x[3] + x[2] + x[1] + x[0]$$

### O integrador sozinho só cresce

Sozinho, o integrador não filtra nada. Sem ninguém para segurar, $I[n]$ cresce para sempre: com a mesma entrada se repetindo, a curva é uma rampa que não para.

Em uma FPGA isso estoura o número de bits do registrador — e tudo bem. O *overflow* é proposital: em aritmética de complemento de dois o comb desfaz esse estouro e a saída final continua correta, desde que o acumulador tenha largura suficiente (veja a contagem de bits na seção 13).

Quem transforma esse acumulador em filtro é o próximo bloco.

## 4. O comb, ciclo a ciclo

O Comb (pente) é o bloco que "puxa o freio". A função dele é olhar para o valor gigante acumulado do Integrador agora e subtrair o valor que ele tinha no passado (neste caso, 4 amostras atrás).

$$y[n] = I[n] - I[n-4]$$

O comb recebe o $I[n]$ do integrador e o manda por dois caminhos: por cima vai direto ao somador (entrada `+`); por baixo entra na fila de quatro registradores e só chega ao somador (entrada `−`) quatro ciclos depois.

Ciclo a ciclo: no ciclo 0 a fila ainda está vazia, não há nada para subtrair. Nos ciclos seguintes a fila vai enchendo. No ciclo 4 ela encheu e o primeiro valor cai pela ponta: sai o $I[0] = 2$, que é subtraído do $I[4] = 9$. Daqui para frente é sempre assim — **o valor de agora menos o de 4 ciclos atrás**.

### O que a subtração realmente corta

Cada $I$ é uma soma do passado inteiro — e uma contém a outra. Escrevendo as duas lado a lado:

$$y[4] = \underbrace{(x[4] + x[3] + x[2] + x[1] + x[0])}_{I[4]} - \underbrace{(x[0])}_{I[0]}$$

O $x[0]$ aparece dos dois lados e se anula: o passado distante é cortado. Sobra

$$y[4] = x[4] + x[3] + x[2] + x[1]$$

Integrador + comb = a soma de uma **janela de 4 amostras**. E essa janela tem sempre 4 amostras, não importa há quanto tempo o sistema está ligado.

## 5. Os dois juntos: uma janela que desliza

É aqui que a mágica acontece. Pondo entrada, acumulador e saída na mesma linha de tempo, o que o par faz fica visível: a cada instante existe uma **janela** marcando quais entradas estão dentro da soma, e ela **desliza** um passo por ciclo.

$$y[n] = x[n] + x[n-1] + x[n-2] + x[n-3]$$

Cada saída é a soma das 4 entradas que estão dentro da janela naquele instante. Dividindo por 4, é literalmente a **média móvel** das 4 últimas amostras.

Dito de outro jeito: se entrar um único 1, saem quatro 1 — a resposta ao impulso do CIC é `1 1 1 1`. Ou seja, ele é um **filtro FIR de 4 coeficientes iguais a 1**; a diferença é que ele chega nesse resultado sem nenhum multiplicador, só com um somador, um subtrator e registradores.

## 6. Por que essa soma filtra

Essa janela é o que atua como **filtro passa-baixa**, distinguindo o que é ruído do que é sinal útil. Duas entradas extremas, a mesma janela de 4 amostras, mostram o mecanismo:

### Entrada rápida: os picos e vales se cancelam (0)

O ruído de alta frequência varia muito rápido. A cada instante ele muda de fase (sobe e desce).

- **Entrada rápida:** `+1, -1, +1, -1`
- **Ação dos blocos:** Como a janela matemática do CIC é obrigada a somar esses 4 itens juntos, os picos positivos encontram os vales negativos no mesmo exato momento dentro da equação.
- **Resultado ($0$):** O ruído se auto-cancela. O filtro barrou com sucesso a alta frequência.

### Entrada lenta: a soma acumula (4)

O seu sinal útil (a banda base onde está a informação que você quer demodular) varia de forma extremamente lenta. O "topo" de uma onda de baixa frequência dura dezenas ou centenas de amostras.

- **Entrada lenta:** `+1, +1, +1, +1`
- **Ação dos blocos:** Como a onda quase não mudou de valor durante essas 4 amostras, não há nada negativo para cancelar a soma.
- **Resultado ($4$):** A soma se acumula perfeitamente. O sinal sobrevive ao filtro. Ele sai 4 vezes maior (o que chamamos de *ganho intrínseco* do filtro), mas a forma da onda e a informação continuam intactas.

E a janela pode deslizar: o resultado não muda em nenhuma das duas. Barrar o rápido e deixar passar o lento é exatamente o que um filtro passa-baixa faz.

### O mesmo efeito em um sinal ruidoso

Num caso realista — um seno lento afundado em ruído, como o que sai de um ADC — os dois efeitos aparecem juntos: os espinhos rápidos se diluem na soma e a variação lenta sobrevive. A saída precisa ser dividida por 4 (o ganho intrínseco da janela) para ficar na mesma escala da entrada, e sai levemente atrasada, porque a janela olha para trás.

Mas quanto exatamente cada frequência é atenuada? É o que a próxima seção mede.

## 7. Medindo a resposta em frequência

Os dois cenários acima testam só duas frequências. A **resposta em frequência** é o mesmo teste feito para *todas* elas.

A receita é sempre a mesma: entra uma senoide pura de frequência $f$, mede-se a amplitude que sai, e o ganho é a razão entre as duas. Repetindo para cada $f$ entre 0 e $f_s/2$ (o limite de Nyquist, a maior frequência que um sinal amostrado consegue representar), o rastro dos pontos medidos desenha a curva de $|H(f)|$.

Medindo ponto a ponto, para a janela de 4 amostras ($R = 1$, $D = 4$, $M = 1$):

| Frequência | Amostras por período | Ganho | Normalizado ($\div 4$) | O que acontece na janela |
| --- | --- | --- | --- | --- |
| $0$ (DC) | ∞ | 4,00 | 1,000 | as 4 amostras são iguais e somam |
| $f_s/16$ | 16 | 3,63 | 0,906 | a senoide já curva um pouco |
| $f_s/8$ | 8 | 2,61 | 0,653 | já perdeu mais de um terço |
| $f_s/4$ | 4 | **0** | 0 | **um período inteiro** na janela |
| ≈ $0{,}37\,f_s$ | ≈ 2,7 | 1,09 | 0,272 (−11,3 dB) | não cancela tudo: sobra um resto |
| $f_s/2$ | 2 | **0** | 0 | **dois períodos inteiros** na janela |

A lógica dos zeros é geométrica, e vale a pena ler a última coluna com atenção: toda vez que um **número inteiro de períodos** cabe dentro da janela, a soma dá exatamente zero — em $f_s/4$ a janela vê `+1, 0, −1, 0`, e em $f_s/2$ vê `+1, −1, +1, −1`.

## 8. Lendo o gráfico $|H(f)|$

Com a curva construída ponto a ponto, fica o gráfico que todo artigo sobre CIC mostra. Como ler:

- **Eixo horizontal:** a frequência da senoide que entra, de 0 (DC) até $f_s/2$, o limite de Nyquist.
- **Eixo vertical:** o ganho — por quanto a amplitude daquela frequência é multiplicada.
- **Em DC o ganho é $D = 4$:** é o ganho intrínseco. Dividir a saída por ele normaliza o filtro.
- **Os zeros** estão em $f_s/4$ e $f_s/2$, ou seja, nos múltiplos de $f_s/D$.
- **Lóbulo principal:** a faixa que o filtro deixa passar, do DC até o primeiro zero.
- **Lóbulos laterais:** o que escapa entre um zero e o próximo. Aqui o pico do primeiro lóbulo lateral vale 1,09 contra 4 em DC — cerca de **−11 dB** apenas. É o ponto fraco do CIC, e a razão de ele quase nunca andar sozinho.

Somar $D$ senoides defasadas tem forma fechada, e é ela que descreve a curva inteira — aqui o $D = 4$ do comb *é* a janela, porque $R = 1$:

$$|H(f)| = \left| \frac{\sin(\pi D f / f_s)}{\sin(\pi f / f_s)} \right|$$

- o **numerador** zera sempre que $D f / f_s$ é inteiro — são os zeros, em $f_s/D,\ 2f_s/D,\ 3f_s/D \dots$;
- em $f = 0$ numerador e denominador zeram juntos e a razão vale exatamente $D = 4$;
- é o mesmo formato de um *sinc*, só que amostrado: o "sinc digital" (núcleo de Dirichlet).

Com a janela $R \cdot D$ no lugar de 4, essa fórmula descreve **qualquer** CIC de um estágio:

$$|H(f)| = \left| \frac{\sin(\pi R D f / f_s)}{\sin(\pi f / f_s)} \right|$$

## 9. Agora decimando: $R = 2, 4, 8, 16$

Até aqui o filtro não decimava: a janela de 4 vinha do comb ($R = 1$, $D = 4$), sem jogar nenhuma amostra fora. A partir daqui o CIC **decima**: a janela passa a vir do $R$, e o comb fica com um registrador só ($D = 1$). Tudo o que foi dito continua valendo — só os números mudam, e de forma previsível:

| | $R = 2$ | $R = 4$ | $R = 8$ | $R = 16$ |
| --- | --- | --- | --- | --- |
| Janela $R \cdot D$ | 2 | 4 | 8 | 16 |
| Ganho em DC | 2 | 4 | 8 | 16 |
| Primeiro zero | $f_s/2$ | $f_s/4$ | $f_s/8$ | $f_s/16$ |
| Taxa de saída | $f_s/2$ | $f_s/4$ | $f_s/8$ | $f_s/16$ |
| Banda útil | $\approx f_s/4$ | $\approx f_s/8$ | $\approx f_s/16$ | $\approx f_s/32$ |

A regra é sempre a mesma: **primeiro zero em $f_s/(R \cdot D)$ e ganho $R \cdot D$ em DC**. Com $R = 2$ a janela é mínima e o filtro é larguíssimo — quase não filtra. Quanto maior o $R$, mais estreito o filtro e mais lenta a saída.

### O mesmo sinal com quatro fatores

Passando a mesma entrada ruidosa por cada um deles:

- $R = 2$: quase nada muda — são só duas amostras somadas.
- $R = 4$: o ruído já cai bastante e a onda continua inteira. É a mesma janela de 4 das seções anteriores — o mesmo filtro, agora com a janela vindo do $R$.
- $R = 8$: bem mais limpo, com uma amostra de saída a cada oito.
- $R = 16$: liso, mas a própria onda já perde amplitude. Para um seno de período de 40 amostras, o ganho normalizado cai para 0,758 — uma perda de cerca de 24%, o chamado ***droop***.

Esse é o compromisso: **janela maior deixa a saída mais suave e mais barata, mas mais lenta e com mais droop na banda útil**.

## 10. Por que o CIC serve para decimar

Até aqui o CIC foi tratado como um passa-baixa qualquer. Agora o detalhe que explica por que justamente *ele* acompanha o decimador.

Decimar por $R$ é ficar com 1 amostra a cada $R$. No espectro, isso **dobra** tudo o que estiver em torno de $f_s/R,\ 2f_s/R,\ 3f_s/R \dots$ para cima da banda base — e, depois de dobrado, não há mais como separar o que era sinal do que era lixo (*aliasing*).

Agora compare com a lista de zeros do CIC, que estão nos múltiplos de $f_s/(R \cdot D)$: com $D = 1$ eles caem em **exatamente essas mesmas frequências**, no centro de cada faixa que vai dobrar. O que ia dobrar para cima do sinal é justamente o que o CIC apaga. Ele não é um passa-baixa que por acaso serve; ele é o filtro anti-aliasing feito **sob medida** para o fator de decimação que vem logo depois dele.

A ressalva é que o zero é um ponto, não uma faixa: nas **bordas** dessas bandas a atenuação é bem menor (os tais −11 dB do lóbulo lateral). Por isso a cadeia padrão é **CIC primeiro, FIR depois**: o CIC derruba o grosso na taxa alta e barata, e o FIR, já rodando na taxa baixa, limpa o que sobrou e corrige o droop.

## 11. Onde o decimador entra

Falta decidir *onde* o decimador fica. O caminho óbvio é filtrar tudo e só então jogar amostras fora; o caminho usado em hardware é outro.

- **Ingênua:** `x[n] → Integrador (f_s) → Comb z⁻⁴ (f_s) → ↓4 → y[m]`. Funciona, mas o comb trabalha em $f_s$ e 3 de cada 4 resultados vão direto para o lixo — além de precisar de 4 registradores.
- **Hogenauer:** `x[n] → Integrador (f_s) → ↓4 → Comb z⁻¹ (f_s/4) → y[m]`. Mesma saída, com o comb rodando a 1/4 da taxa e usando **um único registrador**.

Ou seja: o decimador entra **no meio do CIC**, entre o integrador e o comb. E o comb passa a precisar de 1 registrador, não de 4.

### Por que dá no mesmo

O integrador continua acumulando na taxa rápida, amostra por amostra. O decimador apenas faz o comb **ver** só 1 de cada 4 desses valores. Para o comb, portanto, "a amostra anterior" é a de 4 ciclos rápidos atrás:

$$z^{-1} \text{ no tempo lento} \ = \ z^{-4} \text{ no tempo rápido}$$

É só isso que o truque explora. Cada saída continua sendo a soma de um bloco de 4 entradas — mesmo resultado, a 1/4 da taxa e com 1/4 do hardware no comb.

A janela de 4 amostras pode então ser obtida de duas maneiras: sem decimar, com o comb olhando 4 amostras para trás ($R = 1$, $D = 4$); ou decimando por 4, com o comb olhando uma só ($R = 4$, $D = 1$). Em hardware real usa-se a segunda, e é ela o exemplo de referência daqui para frente.

Na interpolação a ordem se inverte: comb → $\uparrow R$ → integrador.

## 12. O atraso diferencial $D$

Dos três parâmetros, o $D$ é o único que ainda não foi mexido. Na seção anterior o comb da taxa lenta ficou com $z^{-1}$: ele olha **uma** amostra lenta para trás, ou seja $D = 1$. Mas nada obriga que seja uma — o comb pode ter $z^{-D}$, com $D$ registradores. Esse $D$ é o **atraso diferencial**.

Como cada passo lento vale $R$ passos rápidos, a janela equivalente no tempo rápido é

$$\text{janela no tempo rápido} = R \cdot D \ \text{amostras}$$

E é por isso que a janela do exemplo é 4 desde o começo: só mudou de onde ela vem.

| | $R$ | $D$ | $R \cdot D$ |
| --- | --- | --- | --- |
| sem decimar | 1 | 4 | 4 |
| decimando por 4 | 4 | 1 | 4 |

A mesma janela de 4 amostras, vinda de dois lugares diferentes — e é por isso que a resposta em frequência é idêntica nos dois casos.

### O que $D$ faz com o gráfico

Aqui está a diferença importante em relação à seção 9. Lá, aumentar a janela aumentava junto o fator de decimação, e portanto mudava a **taxa de saída**. Agora $R$ fica fixo em 4 — a taxa de saída é a mesma nos três casos — e $D$ muda **só o formato do filtro**, em relação a marcos que não se movem:

- a **banda útil**, de 0 a $f_s/16$ (o que queremos guardar);
- o **Nyquist da saída**, em $f_s/(2R) = f_s/8$;
- as **faixas que dobram** ao decimar por 4, em torno de $f_s/4$ e $f_s/2$ (o que vai dobrar por cima).

Os zeros ficam nos múltiplos de $f_s/(RD)$, então aumentar $D$ os traz para a esquerda, para cima desses marcos:

| | $D = 1$ | $D = 2$ | $D = 4$ |
| --- | --- | --- | --- |
| janela equivalente $R\cdot D$ | 4 amostras | 8 amostras | 16 amostras |
| 1º zero | $f_s/4$ | $f_s/8$ | $f_s/16$ |
| topo da banda útil ($f_s/16$) | −0,9 dB | −3,9 dB | **zero** |
| pior vazamento ao decimar | −9,9 dB | −13,0 dB | −20,1 dB |
| registradores no comb | 1 | 2 | 4 |

- $D = 1$ põe um zero no centro de cada faixa que dobra — é o exemplo de referência, e exatamente o argumento da seção 10.
- $D = 2$ dobra o número de zeros, e o primeiro cai **em cima do Nyquist da saída**. É o limite natural: o zero pousa na borda do que a saída ainda consegue representar, e isso compra 3 dB de rejeição a mais.
- $D = 4$ leva os zeros ainda mais para a esquerda, e eles **invadem a banda útil**: o filtro passa a apagar o próprio sinal que deveria preservar.

### Por que $D$ real é 1 ou 2

Lendo a tabela de cima para baixo: **mais $D$ é mais rejeição, pago em banda útil**. Como a terceira coluna apaga o próprio sinal, um CIC real usa $D = 1$ ou $D = 2$, e quase nunca mais que isso. Quando é preciso rejeitar mais, aumenta-se $M$ (seção 13), não $D$.

> A curva de $D = 2$ é a mesma de uma janela de 8 na seção 9 — afinal $R \cdot D = 8$ nos dois casos. O que muda é o motivo: lá a janela maior vinha junto com uma decimação maior; aqui a taxa de saída não mudou.

## 13. O número de estágios $M$

Tudo até aqui descreveu um CIC de **um estágio**: $M = 1$, um integrador e um comb. Um CIC de verdade quase nunca tem um só. Um **estágio** é esse par completo, e usar $M$ estágios é aplicar o mesmo filtro $M$ vezes seguidas — a saída de um é a entrada do próximo. Daí o *Cascaded* do nome. Parte da literatura chama esse número de $N$; é o mesmo parâmetro.

Na prática ele não é desenhado assim. Como integrar e decimar comutam (seção 11), os blocos iguais podem ser agrupados: **$M$ integradores, o decimador, $M$ combs**. É o mesmo filtro, redesenhado.

### O que $M$ faz com a janela

A maneira mais concreta de ver o efeito de $M$ é olhar a janela que o filtro aplica. Filtrar duas vezes é convoluir a resposta ao impulso consigo mesma:

$$h_M = \underbrace{h_1 * h_1 * \cdots * h_1}_{M \text{ vezes}}$$

Com uma janela de 4 amostras:

| $M$ | Resposta ao impulso | Forma | Comprimento | Ganho em DC |
| --- | --- | --- | --- | --- |
| 1 | `1 1 1 1` | retangular | 4 | 4 |
| 2 | `1 2 3 4 3 2 1` | triangular | 7 | 16 |
| 3 | `1 3 6 10 12 12 10 6 3 1` | um sino | 10 | 64 |

Com um estágio a janela é plana: as 4 amostras pesam igual. O segundo estágio filtra a saída do primeiro, e a janela deixa de ser plana; com três, já é quase um sino. Fazer a média das médias deixa de pesar todas as amostras igualmente: as do meio entram em várias janelas e passam a pesar mais que as das pontas.

É daí que vem tudo o mais — a rejeição melhor (transição suave em vez de corte seco) e o atraso maior, já que a janela passa a ter $M(RD-1)+1$ amostras.

### O mesmo gráfico, agora com $M = 4$

Como os estágios são idênticos e em cascata, as respostas se multiplicam:

$$|H_M(f)| = |H_1(f)|^M$$

Vale olhar isso primeiro no **mesmo gráfico da seção 8** — eixo linear, ganho normalizado para 1 em DC, com a janela $R \cdot D = 4$ nos três casos. Três coisas mudam, e uma não muda:

| | $M = 1$ | $M = 2$ | $M = 4$ |
| --- | --- | --- | --- |
| pico do lóbulo lateral | 0,272 | 0,074 | 0,0055 |
| o mesmo em dB | −11 dB | −23 dB | −45 dB |
| ganho em $f_s/16$ | 0,91 | 0,82 | 0,67 |
| posição dos zeros | $f_s/4$, $f_s/2$ | $f_s/4$, $f_s/2$ | $f_s/4$, $f_s/2$ |
| ordem dos zeros | 1 | 2 | 4 |

- **Os zeros não se movem.** Quem posiciona os zeros é $D$ (seção 12); $M$ não mexe neles. O que muda é a **ordem**: com $M = 4$ o zero é quádruplo, e a curva deixa de cruzar o eixo em bico — ela encosta e fica rente a ele, o que alarga a região de atenuação forte em torno de cada zero.
- **O lóbulo lateral praticamente desaparece**: $0{,}272^4 = 0{,}0055$. É o ponto fraco do CIC (seção 8) sendo resolvido.
- **A banda útil afunda**: o ganho em $f_s/16$ cai de 0,91 para 0,67. O droop é o preço.
- E, na escala linear, o lóbulo de $M = 4$ simplesmente **não se vê mais** — é essa a razão de todo artigo sobre CIC mostrar a resposta em dB.

### Em dB: o lóbulo cai 11 dB por estágio

Em dB (assunto 9), aquela multiplicação vira uma soma: elevar a $M$ é só multiplicar a curva inteira por $M$.

| | Lóbulo lateral | Droop em $f_s/16$ | Droop em $f_s/8$ | Atraso | Bits a mais |
| --- | --- | --- | --- | --- | --- |
| $M = 1$ | −11 dB | −0,9 dB | −3,7 dB | 1,5 amostras | +2 |
| $M = 2$ | −23 dB | −1,7 dB | −7,4 dB | 3,0 amostras | +4 |
| $M = 3$ | −34 dB | −2,6 dB | −11,1 dB | 4,5 amostras | +6 |
| $M = 4$ | −45 dB | −3,4 dB | −14,8 dB | 6,0 amostras | +8 |

Para baixo é ótimo: cada estágio tira cerca de **11 dB** do lóbulo lateral. Mas a banda útil afunda junto — o droop multiplica na mesma proporção. E cada estágio cobra atraso e registrador mais largo: o atraso é $M(RD-1)/2$ amostras, e o crescimento do acumulador (seção 3) passa a exigir $M\log_2(RD)$ bits a mais.

### O mesmo sinal com 1, 2, 3 e 4 estágios

Aqui vale desfazer uma expectativa. Passando o mesmo sinal ruidoso por 1, 2, 3 e 4 estágios, com a janela $R \cdot D = 4$, o desvio-padrão do ruído cai assim:

| $M$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $\sigma$ do ruído | 0,25 | 0,21 | 0,19 | 0,18 |

Ou seja: **o sinal quase não fica mais liso**. O primeiro estágio faz quase todo o trabalho de suavização; do segundo para o terceiro o ganho em suavidade já é bem menor, e o quarto é quase idêntico ao terceiro — só com 6 amostras de atraso.

Então por que usar mais estágios? O ganho real não está na aparência do sinal — está no que o lóbulo lateral **rejeita**. Com $M = 1$, uma interferência que caia num lóbulo é atenuada só 11 dB antes de dobrar sobre a banda base na decimação (seção 10); com $M = 3$, são 34 dB. Mais estágios não deixam o sinal mais bonito: deixam a **decimação mais segura**.

O preço é o droop, e é por isso que depois do CIC vem um **FIR compensador**, que corrige essa inclinação e termina a filtragem.

## Resumo

- **Três parâmetros:** $R$ (decimação), $D$ (atraso do comb) e $M$ (estágios) — a janela é $R \cdot D$.
- **No diagrama:** $\Sigma$ soma, $z^{-1}$ guarda uma amostra, o nó copia o valor.
- **Integrador:** tem realimentação, soma tudo — $I[n] = I[n-1] + x[n]$.
- **Comb:** só para frente, $y[n] = I[n] - I[n-D]$; $z^{-D}$ são $D$ registradores em fila.
- **Juntos:** a soma de uma janela de $R \cdot D$ amostras — uma média móvel sem multiplicador.
- **Resposta:** $|H(f)| = |\sin(\pi R D f/f_s) / \sin(\pi f/f_s)|$ — ganho $R \cdot D$ em DC, zeros nos múltiplos de $f_s/(R \cdot D)$.
- **Janela maior:** mais suave e mais lenta, com droop na banda útil.
- **Anti-aliasing sob medida:** os zeros caem onde o espectro dobra ao decimar por $R$.
- **Decimador entre integrador e comb:** o comb roda a $f_s/R$ com $z^{-1}$, ou seja $D = 1$.
- **$M$ estágios:** a janela vira um sino; −11 dB de lóbulo por estágio, e droop na mesma proporção.

# Apresentação de Seminário de Programação Paralela - Roteiro B

Esta página contém o roteiro "B" para a apresentação do seminário. Ela foca na explicação não linear de conceitos intrínsecos na disciplina de Programação Paralela ministrada pelo IESB, na turma 2026/2 (Noturno), em relação ao projeto implementado.

---

# Roteiro B — suporte de estudos e arguição cruzada

**Comece pela pergunta que você não sabe responder.** Cada trilha pode ser lida separadamente. Para treinar a defesa de outra frente, tente responder em voz alta antes de consultar a explicação.

A seção 9 do projeto permite consultar o próprio repositório durante a defesa, mas proíbe apoio de colegas e IA na arguição.[^1]

> **Como ler a evidência**
>
> - **O que o C++ faz?** Siga o link para as linhas do programa.
> - **Por que pode fazer isso?** A nota numérica indica a seção do livro ou da norma.
> - **Qual resultado esperar?** Acompanhe as contas no texto. No tutorial de 30 minutos, bastam papel e lápis.

| Trilha                                                                | Duração sugerida | Resultado                                        |
| --------------------------------------------------------------------- | ---------------: | ------------------------------------------------ |
| [Matemática da convolução 2D](#1-matemática-da-convolução-2d--90-min) |           90 min | Derivar fórmula, justificar paralelismo e bordas |
| [Tutorial em papel](#2-tutorial-em-papel--30-min)                     |           30 min | Calcular uma imagem inteira e interpretar        |
| [Intensivão OpenMP](#3-intensivão-openmp--90-min)                     |           90 min | Seguir duas threads por dois passes do blur      |
| [Intensivão MPI](#4-intensivão-mpi--90-min)                           |           90 min | Rastrear faixas, mensagens e coletivas           |
| [Arguição cruzada](#arguicao)                                         |        adicional | Localizar a linha antes de responder             |

**Como os tempos foram dimensionados:** o percurso principal de cada intensivo tem entre 10,4 mil e 11,3 mil palavras de leitura no próprio roteiro, descontados os blocos de código, os endereços dos links e a bibliografia. A 120 palavras por minuto, isso corresponde a aproximadamente 87 a 94 minutos; o alvo é 90. Os blocos §3.19 e §4.27 são consulta de arguição e ficam fora dessa conta. Os 30 minutos do tutorial são para desenhar e calcular os dois passes. Para uma dúvida pontual, use os atalhos em cada trilha.

---

## 1. Matemática da convolução 2D — 90 min

**Leitura guiada (~90 min).** Use os blocos como pontos de entrada independentes:

| Min aproximados | Pergunta para orientar a leitura                                                     | Onde entrar                                                                                                                                                                                   |
| --------------: | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|            0–18 | O que é uma saída? Que dependência há entre passes?                                  | §§1.1–1.8; acompanhe o [centro no baseline](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L28-L37) pelas duas notações.[^2][^3] |
|           18–40 | O que o filtro preserva e o que muda na imagem?                                      | §§1.9–1.12: entrada do gerador, normalização, rampa e quina.[^4]                                                                                                                              |
|           40–60 | Duas convoluções 1D, dois passes 2D e um único passe 5×5 dão a mesma coisa?          | §§1.13–1.16: superposição, simetria, separabilidade e caminhos.[^2][^5]                                                                                                                       |
|           60–78 | Por que o buffer antigo precisa sobreviver ao passe?                                 | §§1.17–1.20: moldura, contraexemplo *in-place*, grafo e prova de equivalência.                                                                                                                |
|           78–90 | Por que este filtro vale a pena paralelizar? Como descrever visualmente o resultado? | §§1.21–1.23: área versus corte, perguntas de defesa e padrão alternado.                                                                                                                       |

### 1.1 Imagem como função discreta

**Cada par de coordenadas `(y,x)` identifica uma intensidade.** Podemos representar a imagem em tons de cinza por essa função discreta `A(y,x)`. No programa, é uma matriz quadrada `N×N` representada por vetor contíguo `a`. Um `float` é uma aproximação de número real; não estamos guardando necessariamente um inteiro entre 0 e 255 depois do filtro.

**Da coordenada ao índice:** `a[y*N+x]` representa a posição `(y,x)`. Em ordem de linhas, vêm primeiro todos os elementos da linha 0, depois os da linha 1. Tome `N=5`:

1. A linha `y=2` começa no índice `2*5=10`.
2. Avance `x=3` colunas: o pixel está em `a[13]`.

Os vetores `a` e `b` têm `N*N` floats cada. A expressão `((i*131)%256)` preenche `a`; `b` começa com zeros por inicialização de `vector<float>(N*N)`.

O fato de haver valores entre 0 e 255 **na entrada** é uma convenção da imagem sintética, não prova de que ela seja um arquivo de 8 bits. O programa não carrega canais RGB, não lê uma imagem externa e não grava uma imagem filtrada. `checksum` é a soma final das posições, calculada como `double` e impressa com duas casas.

**Siga um endereço.** Fixe `(y,x)=(2,3)` em uma imagem `5×5`. Na [expressão de leitura do baseline, L34](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L34), `dy=-1, dx=-1` conduz ao índice 7; `dy=0, dx=0` conduz a 13. As três linhas da janela contêm os índices `7,8,9`; `12,13,14`; `17,18,19`. Nove endereços são lidos, mas [só `b[13]` recebe a média (L35)](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L35). O passo de cinco entre as linhas do vetor é justamente o que preserva a geometria da imagem no armazenamento linear.

---

### 1.2 Qual a operação?

Um kernel, ou máscara, associa pesos às posições de uma vizinhança. Neste caso:

```text
K = 1/9 × | 1  1  1 |
          | 1  1  1 |
          | 1  1  1 |
```

Para um pixel interno, o resultado é a média dada pelo *box kernel* da figura 3.31(a) de Gonzalez & Woods.[^2][^4] Aplicada a [L31–35 do baseline](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L31-L35), a fórmula se lê:

$$
B(y,x)=\frac{1}{9}\sum_{dy=-1}^{1}\sum_{dx=-1}^{1} A(y+dy,x+dx).
$$

Os índices `dy` e `dx` deslocam o centro em uma linha ou coluna para trás, mantêm a posição ou avançam uma. Há `3×3=9` pares. A soma dos pesos é 1; se os nove valores forem iguais a uma constante `c`, a saída interna será `c`.

Se alguns forem maiores que os vizinhos, a média reduz o contraste local; se forem menores, a média os eleva. É isso que se chama suavização ou *blur*.

Exemplo local: janela `[[0,0,0],[0,9,0],[0,0,0]]`. A soma é 9 e a saída central é 1. Se a janela contiver nove valores 18, a saída será 18. A posição de saída corresponde ao centro da janela, não ao canto. Como é uma média com pesos positivos que somam 1, cada saída exata fica entre o menor e o maior valor da janela; o arredondamento de ponto flutuante é uma consideração adicional.

**Por que chama *blur*?**

Matloff explica a suavização como a substituição de uma intensidade por um valor representativo da vizinhança; menciona tanto média quanto mediana.[^6] As duas operações não são intercambiáveis: na janela com oito zeros e um 9, a mediana é zero, mas a média é um. O [acumulador seguido de divisão (baseline L31–35)](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L31-L35) escolhe a segunda operação. O livro dá a ideia de suavização; o código determina quais vizinhos participam e qual é o peso.

**O salto `0 → 90` vira uma transição `0 → 30 → 60 → 90`.** Imagine um corte vertical longe das bordas: todas as linhas são iguais, com pixels de valor 0 à esquerda e 90 à direita. Deslize a janela:

| Posição do centro | O que a janela vê | Média |
| --- | --- | ---: |
| Longe do corte, no escuro | Nove zeros | 0 |
| Última coluna escura | Duas colunas escuras e uma clara | `3×90/9 = 30` |
| Primeira coluna clara | Uma coluna escura e duas claras | `6×90/9 = 60` |
| Longe do corte, no claro | Nove valores 90 | 90 |

O número de pixels na imagem não mudou; mudou a distribuição das intensidades.

**Da média móvel em 1D à janela 2D.**

Em uma linha, a média de três amostras tem pesos `h=[1,1,1]/3`.[^7] Tire mentalmente a média de três pixels em cada uma de três linhas e depois a média dos três resultados. Um pixel contribui primeiro com um fator `1/3` e depois com outro `1/3`: seu peso final é `1/9`. Em aritmética exata, obtemos $K(u,v)=h(u)h(v)$, um kernel **separável**. É uma derivação da fórmula, não uma descrição de duas varreduras do programa: [no fonte há uma única divisão após as nove acumulações](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L31-L35).

“Separável” descreve os pesos; “paralelizável” descreve as dependências entre cálculos. Uma coisa não exige a outra.

---

### 1.3 Convolução ou correlação?

**As duas fórmulas lado a lado:** Gonzalez & Woods, equações (3-34) e (3-35), pp. 158–159.[^2] Compare o sinal dos deslocamentos com o sinal em [L34](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L34).

**Aqui, convolução e correlação dão o mesmo valor.** O motivo é a simetria da máscara à rotação de 180°, não uma equivalência geral entre as operações.

- **Convolução discreta:** na definição do livro, cada peso `K(dy,dx)` multiplica `A(y-dy,x-dx)`.
- **Correlação:** a janela percorre `A(y+dy,x+dx)`, sem inverter o kernel. É o sinal que aparece no C++.

Com os nove pesos iguais, a inversão não altera a soma. Para um kernel assimétrico, o sentido precisa ser especificado.

**Faça a troca de índices.** Defina `u=-dy` e `v=-dx`. Os novos índices ainda visitam o conjunto `{-1,0,1}` nos dois eixos. O somatório não perde nem duplica termos; o peso antes associado a `(dy,dx)` passa a ser `K(-u,-v)`. Neste filtro ele ainda vale `1/9`.

Para sentir por que essa condição importa, imagine uma máscara que vale 1 apenas **à direita** do centro. Com amostras `2,5,8` na linha central, usar o deslocamento com sinal positivo seleciona 8; inverter o sinal seleciona 2. Com nossa máscara de média não existe essa preferência de direção.

---

### 1.4 Por que 2D, e não 3D?

**Base da distinção:** a dimensão é a do domínio da função, conforme Marschner & Shirley, §10.2, p. 209.[^5]

Porque o domínio do problema fornecido é uma imagem endereçada por **duas coordenadas espaciais**, linha e coluna. O kernel percorre dois deslocamentos espaciais, `dy` e `dx`. Os passes representam iterações dependentes, não uma terceira coordenada espacial. Uma convolução 3D pode operar sobre um volume, como uma sequência de fatias espaciais, com vizinhança `3×3×3` e 27 posições.

Uma imagem colorida pode ter canais sem que necessariamente se faça uma convolução espacial 3D sobre eles: é preciso especificar como os canais são combinados. Não existe ganho em chamar nosso problema de 3D apenas porque há três laços ou várias passagens.

---

### 1.5 Domínio interno e bordas reais

Com índices de 0 a `N-1`, um centro precisa de `y-1`, `y+1`, `x-1`, `x+1`. Por isso o programa só calcula `1 ≤ y < N-1` e `1 ≤ x < N-1`. São `(N-2)²` posições para `N≥2`; para `N=1` não há interior. Não há leitura fora da matriz no laço do stencil válido.

Não confunda três políticas diferentes:

1. **Preservar a borda de entrada a cada passe:** copiar a borda correta para a saída em cada iteração. Não é o que o baseline faz.
2. **Padding zero para calcular também bordas:** definir valores fora da imagem como zero e computar toda a saída. Também não é o que faz.
3. **Comportamento real:** não escreve bordas em nenhum dos dois buffers. `a` começa com borda sintética, `b` com borda zero. Após um passe, `a` passa a apontar para o antigo `b`, cuja borda é zero; após dois, volta ao antigo `a`, cuja borda é original; e assim por diante. Para zero passes, a imagem inteira continua sendo a entrada.

Não são apenas detalhes visuais: no segundo passe, pixels internos próximos da borda leem a borda zero; no terceiro, leem a borda sintética. Isso integra a definição operacional do baseline. A versão MPI aloca os dois vetores locais com zeros, distribui a entrada para o primeiro e respeita esse mesmo mecanismo para as bordas globais. A saída das colunas extremas também nunca é escrita.

**Uma conta que distingue as políticas.** Em uma imagem didática `3×3`, escolha 9 em toda a moldura e 0 no centro. Há apenas uma saída interna. No primeiro passe a média é `(8×9+0)/9=8`; a moldura da imagem resultante é zero.

No segundo passe, o centro vê oito zeros e um 8, então vale `8/9`. Só *depois* dessa conta a moldura original volta a ser a moldura corrente. Se alguém obtiver `(72+8)/9` no segundo passe, usou a moldura do destino para fazer leituras do passe atual. A [criação dos dois vetores, L23–25](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L23-L25), o [intervalo dos centros, L29–30](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L29-L30) e a [troca, L37](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L37) determinam juntos a resposta.

---

### 1.6 Por que dois buffers e vários passes?

**Os dois buffers separam o estado antigo do novo.** Se fizéssemos a atualização diretamente em `a`, uma célula posterior poderia ler um vizinho já alterado no mesmo passe, misturando valores antigos e novos.

O resultado dependeria da ordem de varredura ou de agendamento das threads. O uso de dois buffers é uma atualização simultânea lógica: todas as leituras do passe vêm do estado antigo e todas as saídas vão para o estado novo. `swap` troca os objetos/buffers ao final sem copiar todos os `N²` valores.

Mais passes repetem o filtro sobre a saída anterior. Em geral, suavizam estruturas ao espalhar influência local, mas com esta política particular de borda não se deve prometer conservação global de brilho nem limite uniforme. No espaço de dependências, uma saída de um passe depende dos nove pixels anteriores.

Após dois passes, a região de entrada que **pode** influenciar um pixel chega até distância 2 em cada eixo, exceto por efeitos das bordas. Isso não significa que o código MPI use halo de duas linhas: ele troca um halo de uma linha **antes de cada passe**.

**Dois passes não equivalem a uma média uniforme `5×5`.** Longe da moldura, para um deslocamento horizontal final de −2, os dois movimentos de raio 1 só podem ser `(−1,−1)`. Para −1 podem ser `(−1,0)` e `(0,−1)`. Para zero há três caminhos: `(−1,+1)`, `(0,0)` e `(+1,−1)`. Por simetria as multiplicidades em uma dimensão são `1,2,3,2,1`. A escolha vertical é independente da horizontal. Multiplicando essas contagens, obtemos os pesos em duas dimensões:

```text
1/81 ×   1  2  3  2  1
         2  4  6  4  2
         3  6  9  6  3
         2  4  6  4  2
         1  2  3  2  1
```

O denominador é `9×9`: há nove escolhas no segundo passe para cada uma das nove do primeiro. A soma dos numeradores é 81, mas o peso central é `9/81` e o de um canto é `1/81`; portanto não cabe dividir todos os 25 pixels por 25.

Esse raciocínio vale onde todos os centros intermediários são calculados; junto à moldura, volte às regras da §1.5. Ele também explica os halos: basta receber a linha que o vizinho **já calculou**, pois ela carrega a influência do passe anterior. Confira a ordem [trocar linhas (MPI L86–95)](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L86-L95), [calcular e trocar buffers (L97–109)](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L109).[^3]

---

### 1.7 Por que paralelizar?

Para `N≥2`, há `(N-2)²` saídas internas por passe, cada qual com nove contribuições: `9P(N-2)²` contribuições em `P` passes. `N=2000`, `P=30` dá 119.760.120 saídas e 1.077.841.080 contribuições. É uma contagem de fonte, não uma contagem medida de instruções nem de acessos à DRAM.

As saídas do mesmo passe são independentes **para escrita**, embora suas janelas de leitura se sobreponham. Múltiplas leituras do mesmo dado não são uma corrida. A dependência importante é entre passes. As linhas têm trabalho semelhante; isso favorece divisão estática simples.

O paralelismo não é gratuito: há barreiras por passe no OpenMP e comunicação de halos no MPI, além de possíveis limites de cache e memória. Em entradas pequenas, o custo de coordenação pode superar o trabalho economizado.

No MPI, uma faixa com `L` linhas próprias precisa de até duas linhas adicionais com `N` floats por passe. À medida que `L` diminui, a comunicação se torna mais relevante frente ao trabalho local proporcional a `L*N`.

Processos nas extremidades têm um vizinho; se só houver um rank ativo não há troca com outro rank. Esta é uma análise de escala, não prova de que rede, banda ou latência domina os tempos medidos.

**Conte uma fronteira antes de contar todas.** Entre duas faixas adjacentes há uma linha enviada em cada sentido, cada qual com `N` floats. Com `q` ranks ativos existem `q−1` cortes, portanto os envios de halos somam `2N(q−1)` floats por passe, considerando somente mensagens com vizinho real. Não conte a recepção como outro envio.

Para `N=8, q=2`, são 16 floats enviados para viabilizar 36 saídas internas; para `N=8, q=4`, são 48 floats para as mesmas 36 saídas. Não estamos dividindo floats por segundos aqui: a conta mostra por que o custo de comunicação ganha importância na escalabilidade forte. A [quantidade enviada em cada chamada, MPI L89–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L94), e o [laço das saídas, L97–105](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L105), são as duas metades desse argumento.[^3]

---

### 1.8 Autoteste de matemática

1. Quantos pixels internos há para `N=5`?
2. O próprio centro entra na média?
3. Uma janela com oito zeros e um 9 dá sempre 1?
4. Checksums iguais implicam imagens iguais?
5. Por que não distribuir os passes entre threads independentes?
6. Qual é a moldura com `P=3`? E com `P=4` ou `P=0`?

> [!note]- Gabarito · matemática
> 1. **Nove:** três linhas de centros (1, 2, 3) por três colunas.
> 2. **Sim:** o par `(dy,dx)=(0,0)` está entre os nove.
> 3. **Sim, para esse kernel.** Toda janela com essa composição produz 1, não apenas a centrada no 9.
> 4. **Não.** `[1,2]` e `[0,3]` têm a mesma soma. Imprimir só duas casas decimais esconde ainda outras diferenças.
> 5. **Há dependência entre estados.** O passe `p+1` precisa da saída de `p`; distribuí-los livremente muda o algoritmo.
> 6. **Três passes:** borda do `b` original, zero. **Quatro:** borda original de `a`. **Zero:** permanece a imagem inteira de entrada.

---

### 1.9 Do índice à intensidade: uma imagem do próprio gerador

**Dois pixels na mesma coluna têm índices que diferem por `N` quando estão em linhas consecutivas.** Vamos localizar um deles numa imagem pequena do gerador. Escolha `N=4` na [inicialização L21–25](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L21-L25). O índice zero recebe zero; o índice um recebe 131; o dois recebe o resto de 262 dividido por 256, ou seja, 6.

Não há uma unidade de comprimento chamada “índice dois”: esse número identifica uma localização no vetor. Para saber sua posição na imagem, usamos quociente e resto na divisão por `N`.

O índice dois identifica a linha zero e a coluna dois. O índice seis tem o **mesmo** resto, mas quociente um: está logo abaixo dele, na linha um. Essa é a geometria que os parênteses da [L34](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L34) reconstroem a cada leitura.

```text
A antes do passe (N=4; o número é intensidade, não índice)
           x=0  x=1  x=2  x=3
y=0          0  131    6  137
y=1         12  143   18  149
y=2         24  155   30  161
y=3         36  167   42  173
```

**Centro `(1,1)` → destino `b[5]`.** Some uma linha da janela de cada vez:

1. Linha superior: `0+131+6 = 137`.
2. Linha central: `12+143+18 = 173`.
3. Linha inferior: `24+155+30 = 209`.

A soma é 519; a média é `519/9 = 173/3`, aproximadamente 57,67. A intensidade inicial do centro era 143 e entrou **uma única vez**, com o mesmo peso de qualquer vizinho.

Entradas inteiras podem produzir intensidades fracionárias. O C++ divide em ponto flutuante; no papel mantemos a fração para não introduzir um arredondamento diferente a cada etapa.[^2][^4]

Passe à janela vizinha, `(1,2)`, sem mudar de imagem de entrada. Na primeira linha retiramos o 0 e acrescentamos 137. Na segunda retiramos 12 e acrescentamos 149. Na terceira retiramos 24 e acrescentamos 161. A diferença total das somas é `137+137+137=411`. A janela anterior somava 519, portanto a nova soma é 930 e a saída vale `310/3`.

Esse é um modo de **conferir** a conta por diferença de colunas, não a ordem de operações do fonte. Ele expõe a sobreposição que a notação de soma dupla pode esconder. Janelas vizinhas compartilham seis intensidades e diferem em duas colunas de três intensidades.

Se alguém disser que compartilham seis *saídas*, peça para apontar os índices de `b`: as saídas são posições distintas; a interseção é entre suas entradas.

Os outros dois centros são `(2,1)` e `(2,2)`. Para o primeiro, a janela de `(1,1)` perde a linha de soma 137 e ganha a linha `36+167+42=245`. O novo total é 627, média `209/3`. Para o segundo, podemos mover a janela da direita para baixo: saem `131+6+137=274` e entram `167+42+173=382`. O total passa de 930 para 1038; a média é `346/3`.

Veja o que foi preservado nos quatro cálculos. Cada soma tem nove parcelas; o peso de cada parcela é sempre um nono; não há leitura de `b` nas contas seguintes. A forma de conferir somando diferenças é legítima em aritmética exata, mas não transforma a conta de `(1,2)` em **dependente**, no algoritmo fornecido, do resultado de `(1,1)`.

Após a primeira troca, o interior é o bloco com numeradores `173,310,209,346`, todos divididos por 3. A soma desses quatro valores é 346. A moldura corrente é zero. Neste tamanho particular, **todo centro interno vê os quatro centros internos** em sua janela do segundo passe: experimente traçar as janelas de `(1,1)` e de `(2,2)`.

O restante de cada janela é parte da moldura zero. Logo os quatro próximos resultados valem a mesma coisa, `346/9`. A moldura do destino do segundo passe, porém, não é essa moldura zero; a folha de destino ainda tem os valores externos do gerador.

Não conclua que a imagem toda ficou constante: a conclusão exata é sobre o bloco interno `2×2`. Nenhuma propriedade geral do filtro obriga centros diferentes de uma imagem maior a se tornarem iguais após dois passes. Foi o encontro entre o raio da máscara e o tamanho do domínio interno que produziu a coincidência.

---

### 1.10 Que multiplicação existe numa convolução?

**Cada janela produz um escalar:** sobrepomos os nove pesos aos nove vizinhos. É diferente do produto denso entre uma linha e uma coluna inteiras. Olhe o [corpo de L31–35](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L31-L35). A cada saída não estão sendo combinadas uma linha inteira da imagem e uma coluna inteira do kernel.

Pense numa janela de nove entradas dispostas num quadrado e num quadrado de nove pesos. Sobreponha os dois quadrados, multiplique **cada** entrada por **seu** peso e some os nove produtos para produzir **um** número. Depois desloque a janela.

É o somatório de produtos em torno de um centro que caracteriza essa filtragem. Os sinais dos deslocamentos e a orientação dos pesos distinguem correlação de convolução. O número de linhas da imagem não muda o número de coeficientes da máscara.[^2]

Então por que não vemos um `*` por peso no laço?

Veja separadamente o papel do `* N` e o da divisão. O produto por `N` participa do cálculo do **endereço**, não do valor filtrado. O peso numérico de cada vizinho é `1/9`. Como os nove pesos são iguais, em aritmética exata é possível fatorar o mesmo `1/9` para fora do somatório.

Em vez de fazer nove produtos explícitos, calcula-se a soma de `a[...]` e divide-se uma vez. A figura 3.31(a) do livro escreve a matriz de uns com um fator comum na frente. O código é quase uma tradução literal dessa escolha de escrita: os uns não precisam ser armazenados e o fator comum só aparece quando `s` está completo.[^2][^4]

Para testar a distinção, imagine um kernel cujo centro tivesse peso 2 e cujos oito vizinhos tivessem peso 1. Dividiria por 10 se a intenção continuasse sendo uma média normalizada, mas mudar apenas o divisor no código não bastaria. Seria preciso contar o centro duas vezes ou multiplicar sua contribuição por 2.

Agora suponha que só o peso à direita fosse diferente. Rotacionar o kernel poderia mudar a resposta mesmo mantendo a soma dos pesos. Portanto, conhecer o divisor não basta para conhecer um filtro; precisamos tanto dos pesos individuais quanto das posições em que atuam. No projeto as duas informações ficam condensadas em “janela quadrada completa, todos com o mesmo peso”.

Há uma maneira mais abstrata de responder se isto **poderia** ser representado como multiplicação matricial. Numere todos os pixels de entrada e numere as saídas internas. Construa mentalmente uma matriz enorme `H`: uma linha por saída e uma coluna por entrada.

Na linha correspondente a `(y,x)`, apenas nove coeficientes são não nulos; coloque `1/9` nas colunas das nove entradas daquela janela e zero nas demais. O produto de `H` pelo vetor de entrada produz as médias internas.

Essa matriz seria muito esparsa e regular. Não está declarada no programa, pois os dois deslocamentos permitem reconstruir seus nove coeficientes úteis a custo constante. A interpretação é útil para a defesa porque distingue a **linearidade matemática** da **estrutura de dados efetivamente alocada**. Dizer que o programa faz um produto denso `N²×N²` seria confundir a representação conceitual com o trabalho realizado.

Com essa matriz mental fica mais simples responder “de onde vem a independência?”. Cada linha de `H` corresponde a uma saída e pode ser aplicada ao vetor antigo sem conhecer o resultado das outras linhas. Há colunas com não zeros em várias linhas, pois um pixel de entrada participa de várias janelas.

Ter uma coluna usada várias vezes significa *reutilizar uma entrada*, não esperar por uma saída. A dependência entre saídas só surgiria se passássemos a usar o vetor de resultados, ainda incompleto, como operando. O segundo buffer funciona como o lado esquerdo que separa os resultados em construção do vetor no lado direito da operação.

---

### 1.11 Média ponderada, limite de intensidade e conservação

**A média fica entre o menor e o maior valor da janela.** O kernel define uma combinação convexa: todos os pesos são não negativos e sua soma é um. Isso dá uma prova curta de um limite útil. Escolha o menor valor `m` e o maior `M` da janela.

- **Limite inferior:** substitua os nove valores por `m`. A soma só pode diminuir ou se manter; dividida por nove, dá `m`.
- **Limite superior:** substitua-os por `M`. A soma só pode aumentar ou se manter; dividida por nove, dá `M`.

Logo, a média exata está em `[m,M]`. Esse limite é **local** à janela.

Não se pode inferir que todos os pixels da imagem se tornaram menores só porque um pico ficou menos intenso. Um vizinho que era escuro pode ficar mais intenso ao receber a influência do pico.[^4]

Uma segunda propriedade, igualmente local, é a resposta a um campo constante. Se a janela contém nove cópias de `c`, o somatório vale `9c` e a média vale `c`. Não há viés aditivo. O divisor não é um ajuste cosmético para que o resultado “pareça” intensidade: sem ele, um interior uniformemente claro seria multiplicado por nove num único passe.

Isso seria uma operação linear diferente, com ganho nove sobre uma região constante. A normalização escolhida fixa esse ganho em um. Também explica por que a fórmula não precisa recortar explicitamente valores acima do máximo de uma janela neste tipo de média matemática.[^4]

Surge agora uma pergunta mais difícil: se o ganho sobre uma região constante é um, a soma de **toda** a imagem tem de ser conservada?

O teste do campo constante soma pesos **por saída**: para cada célula perguntamos quanto dão seus nove pesos. A soma global de saídas é uma pergunta **por entrada**: quantas vezes a intensidade de uma entrada entra em todas as saídas que de fato calculamos? Perto da moldura há menos centros válidos que podem lê-la.

Portanto, as duas perguntas são diferentes. Num domínio infinito ou periódico com filtragem em todos os centros, cada entrada participa de todas as posições relativas e a normalização se traduz em conservação do total sob condições apropriadas. Isso não descreve a janela deslizante limitada ao interior do baseline.[^2][^4]

Tome uma imagem de lado pelo menos cinco, toda zero exceto por um único 9 na quina superior esquerda. Qual centro interno pode vê-lo? Em `y`, apenas 1: zero não é centro válido, e a linha 2 já está a distância maior que o raio. Em `x`, também apenas 1.

O único resultado não nulo do primeiro passe é, pois, `b[1*N+1]=1`. A moldura do primeiro resultado é zero. A soma global passou de 9 para 1. Mova o mesmo 9 para o meio de uma imagem com margem de pelo menos duas células em todos os lados.

Agora nove centros internos o enxergam e cada um vale 1. Neste outro caso, a soma do primeiro resultado é 9. O filtro foi o mesmo, mas as condições de contorno alteraram o número de cópias da influência que puderam ser registradas.

Podemos generalizar essa conta sem enumerar janelas. Para uma entrada de linha `u`, conte os inteiros na interseção de `[u−1,u+1]` com `[1,N−2]`. Chame esse número de `c(u)` e adote zero se a interseção for vazia. A quantidade de centros que leem `(u,v)` será `c(u)c(v)` porque a escolha de linha e coluna é independente.

No primeiro passe, o peso desse pixel na soma de **todas as saídas internas** é `c(u)c(v)/9`. Para `N=5`, os fatores por coordenada são `1,2,3,2,1`. Na quina o peso é `1/9`, no centro é 1 e numa entrada lateral da linha do meio é `3/9`.

Essa expressão explica por que o exercício do impulso central pode conservar a soma depois de um passe e deixar de conservá-la depois do segundo: os novos valores passam a ocupar posições com multiplicidades diferentes. Não é preciso atribuir a diferença ao arredondamento de `float`.

Ao final do segundo passe some ainda as bordas do buffer que passou a ser atual. Elas não foram produzidas pelo somatório das janelas. O [checksum em L41–43](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L41-L43) percorre `N*N` índices, portanto inclui moldura e interior.

Se a pergunta for sobre conservação, declare de qual total está falando: soma sobre uma janela, sobre todos os centros calculados ou sobre todo o vetor depois da troca? Sem distinguir os conjuntos, é possível demonstrar corretamente um fato sobre a janela e usá-lo para chegar a uma conclusão falsa sobre o checksum.

---

### 1.12 Três imagens que permitem prever o efeito do blur

A mesma máscara pode **preservar uma rampa**, **alargar uma faixa** ou **suavizar uma quina**. A diferença depende das nove intensidades sob a janela.

#### Uma rampa

Longe das bordas, considere intensidades que aumentam três unidades por coluna e seis por linha. Se o centro vale 100, em `(dy,dx)` a intensidade vale `100+6dy+3dx`. Na soma das nove amostras, para cada contribuição `+6` de uma linha inferior há um `−6` correspondente da linha superior; para `+3` da direita há `−3` da esquerda.

Os deslocamentos médios são zero em cada eixo. O único termo que sobrevive é nove vezes 100, e a saída é 100. A janela não era constante, mas sua média permaneceu igual ao valor do centro. Assim, “suavizar” não significa necessariamente modificar todo pixel não uniforme: uma variação linear centrada é compatível com a simetria da máscara.[^2][^4]

Generalize escrevendo `f(y,x)=a+by+cx`. Para os nove vizinhos, o valor é `f(y,x)+b·dy+c·dx`. Depois da divisão, os termos de deslocamento se cancelam porque `−1+0+1=0`. A propriedade vale no interior em que todos os nove valores seguem a rampa.

Não a aplique à moldura do buffer de destino, nem à linha imediatamente interna de um passe que lê uma moldura artificialmente zero: nessa janela a hipótese de rampa pode já não ser verdadeira.

No código, é o [domínio de L29–30](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L29-L30) que precisa ser examinado junto com os dados lidos. Um experimento em papel sem nenhuma mudança visual num pedaço de rampa, portanto, seria perfeitamente compatível com a convolução correta.

#### Uma faixa fina

Pense numa linha vertical brilhante de intensidade 90 com fundo zero, distante dos lados da imagem. A mesma coluna brilhante se estende por muitas linhas. Uma janela centrada na faixa contém exatamente três valores 90; uma janela imediatamente à esquerda ou à direita também contém três; a duas colunas de distância não contém nenhum.

O perfil horizontal após um passe é `0,30,30,30,0`. A faixa ficou menos intensa no centro, mais larga e visível em mais posições. Compare com um ponto brilhante isolado de 90: onde entra, contribui só uma vez e dá 10 por centro.

A diferença entre 10 e 30 não vem de pesos maiores para linhas verticais; vem da quantidade de intensidades brilhantes que a vizinhança incluiu. O mesmo argumento vale para uma faixa horizontal porque o kernel permanece igual quando trocamos os dois eixos.

#### Uma quina brilhante

Imagine agora um quadrante cujo interior vale 90 e o resto vale zero; a quina está longe da moldura externa da imagem. No primeiro pixel brilhante junto à quina a janela cobre duas linhas e duas colunas desse quadrante, quatro amostras brilhantes.

A média é `4×90/9=40`. Num ponto imediatamente fora, na diagonal escura, a janela alcança apenas uma amostra, a média é 10. Afastando-se para dentro por uma linha e uma coluna, chega-se a um centro cujos nove vizinhos pertencem ao quadrante, e a média volta a 90.

Ao atravessar um lado reto, haveria três ou seis vizinhos brilhantes; ao atravessar a quina, esse produto de contagens muda. O contorno se suaviza de modo que depende da geometria da vizinhança, mesmo com pesos iguais nas nove direções relativas.

Essas três imagens usam o mesmo operador para responder a perguntas diferentes sobre preservação de estrutura. Para a rampa, a simetria dos deslocamentos cancela mudanças lineares. Para a faixa, as intensidades brilhantes são diluídas na direção perpendicular à faixa.

Para a quina, a janela vê uma fração menor da área brilhante do que veria junto a uma borda reta. Todos os resultados podem ser obtidos com uma contagem de amostras ou uma soma de termos, sem adivinhar o efeito de uma foto borrada.

São bons contraexemplos à afirmação de que o blur simplesmente “deixa tudo mais escuro”. Ele substitui cada valor interno pela média local; o sentido da mudança depende dos vizinhos. Para relacionar a interpretação visual com a bibliografia, compare o exemplo de filtro de caixa de Gonzalez & Woods com a descrição de filtragem discreta de Marschner & Shirley.[^4][^5]

---

### 1.13 Linearidade, impulso e superposição sem confundir o resultado com o kernel

Seja `F` a operação que calcula **o interior de um passe** em aritmética exata. Tome duas imagens quaisquer `A` e `C` da mesma forma e dois escalares `α` e `β`.

Para cada um dos nove pares de deslocamento, a entrada combinada fornece `αA+βC`. Somar todos esses termos e dividir por nove dá `αF(A)+βF(C)` no mesmo centro. A demonstração usa distributividade e o fato de que os pesos não dependem dos valores de entrada.

Se o filtro escolhesse pesos após observar qual dos vizinhos é maior, a prova já não seria automática. Se escolhesse a mediana, a soma não representaria a operação. Para o blur real é possível separar contribuições, raciocinar sobre cada uma e depois recombiná-las.[^2][^6]

O impulso é uma imagem que vale zero em quase toda parte e tem um único pixel não nulo. Uma janela só pode produzir algo não nulo se incluir esse pixel. Longe da borda, o resultado para um impulso de valor 1 tem nove intensidades iguais a `1/9` em torno dele.

Isso faz a imagem de saída *lembrar* a máscara de coeficientes colocada sobre o fundo zero. Ainda são objetos diferentes. O kernel tem nove posições relativas e vale para qualquer centro; a resposta ao impulso é uma imagem inteira cujas nove posições não nulas estão em coordenadas absolutas que dependem de onde foi colocado o impulso.

Mover o impulso move o quadradinho no interior. Aproximar o impulso da moldura pode truncar esse quadradinho, justamente porque alguns dos centros correspondentes não são calculados.[^2]

Acrescente um segundo impulso, agora em um vizinho horizontal. Suponha que o primeiro valha 9 e o segundo 18 e que ambos estejam suficientemente afastados da moldura. Uma janela que contém apenas o primeiro produz 1. Uma que contém apenas o segundo produz 2.

Onde as duas vizinhanças de influência se cruzam, o resultado é 3. Quantas posições recebem cada um desses valores? São dois quadrados `3×3` deslocados de uma coluna: a interseção tem três linhas por duas colunas, seis posições; há três posições exclusivas em cada lado.

O perfil de cada linha dessa faixa é `1,3,3,2`. Somando os valores nas três linhas temos `3×(1+3+3+2)=27`, o valor combinado dos impulsos. Isso confirma a superposição e ao mesmo tempo as unidades do divisor, sem recorrer a uma matriz grande.

Mova o segundo impulso para uma posição diagonalmente adjacente ao primeiro. Agora os dois quadrados de influência se sobrepõem em duas linhas e duas colunas, quatro posições; cada quadrado tem cinco posições exclusivas. Nas quatro compartilhadas o valor continua sendo 3, mas o formato da região mudou. Na soma das saídas teremos `5×1+4×3+5×2=27`.

Uma soma igual esconde perfeitamente a diferença entre a distribuição horizontal e a diagonal. Aqui a comparação entre soma e imagem tem um exemplo construtivo: não estamos dizendo só que uma colisão *poderia* ocorrer. Produzimos duas saídas distintas com o mesmo total, usando exatamente a regra de média que está sendo apresentada.

Há um detalhe na palavra “linear”. Para o domínio interno em um passe, a prova por soma é direta. Para a imagem inteira em múltiplos passes precisamos especificar como a borda acompanha a entrada; não podemos aplicar uma propriedade de convolução de domínio infinito ignorando essa especificação.

E para a execução em `float`, operações algébricas equivalentes em números reais podem sofrer arredondamentos diferentes. Ao usar superposição no papel, deixe claro que se trata de calcular a contribuição **matemática** de cada impulso. Isso ajuda a explicar o filtro e prever o padrão, sem fazer promessas de identidade binária para toda reordenação de operações.

---

### 1.14 O que uma máscara simétrica preserva, e o que ela não preserva

Há mais de uma simetria possível num kernel de duas dimensões. A igualdade entre convolução e correlação, para pesos reais, exige que cada coeficiente coincida com o da posição oposta ao centro, `K(u,v)=K(−u,−v)`. Essa é a simetria central, a rotação de 180 graus. Não exige que todos os nove pesos sejam iguais.

Por exemplo, um centro de peso dois e oito vizinhos de peso um ainda satisfariam essa condição. Não exige sequer que uma vizinhança inteira seja constante no tempo: é o arranjo espacial dos **coeficientes**, não o conteúdo da imagem, que está sendo comparado. No caso do projeto todas as nove posições têm o mesmo peso, então a condição se verifica imediatamente.[^2]

Imagine que o professor rotacione a própria **imagem** em 180 graus e pergunte se a saída também gira. No interior, em aritmética exata, sim: cada par `(dy,dx)` antes da rotação corresponde a `(−dy,−dx)` depois dela e tem o mesmo peso. É preciso girar também a posição que estamos chamando de centro.

Se tratamos a moldura conforme o baseline, uma moldura inicial girada continua girada nos passes pares e zeros continuam zeros nos ímpares. Logo, ao comparar as duas imagens sob a mesma rotação, a geometria da regra é compatível.

Isso é diferente de dizer que uma rotação de uma imagem arbitrária produz uma imagem idêntica a si mesma sem reordenar coordenadas. A propriedade é acompanhar a transformação, não apagar orientações da cena.

Uma translação merece mais cuidado. Desloque um ponto brilhante três colunas para a direita, mantendo-o no interior e ainda com margem suficiente. Todas as janelas relevantes podem ser deslocadas da mesma forma, e a mancha resultante acompanha a nova posição.

Mas se o deslocamento aproximar o ponto da borda, alguns centros que antes o viam deixam de ser calculados. Com essa regra finita, o operador não se comporta em toda parte como uma convolução invariante a translações no plano infinito.

O que se mantém sempre é a mesma fórmula para os centros visitados; o conjunto de centros visitados limita onde uma equivalência por deslocamento pode ser aplicada. É por isso que inferir as regras da moldura olhando apenas o desenho de um ponto no centro seria insuficiente.

Finalmente, simetria central não significa simetria perfeita em **todos os ângulos**. A janela é um quadrado alinhado à grade, com nove posições discretas. Um deslocamento de uma linha e uma coluna tem distância euclidiana maior que um deslocamento de apenas uma coluna, embora os dois recebam `1/9`.

Um filtro que atribuísse peso estritamente em função de uma distância contínua poderia tomar decisões diferentes sobre os cantos. Aqui entram os quatro cantos porque `dy` e `dx` podem assumir independentemente os valores −1, 0 e 1. A noção de raio relevante é uma célula por eixo: o maior dos módulos dos dois deslocamentos vale, no máximo, um.

Essa observação será útil no MPI: para cobrir os cantos da janela basta incluir as colunas vizinhas na linha recebida, não inventar uma mensagem para cada distância euclidiana.[^2][^5]

---

### 1.15 Duas médias 1D: a prova da equivalência e a condição nas bordas

**O peso `1/9` de cada pixel pode ser fatorado em `1/3 × 1/3`.**

Para demonstrar, acompanhe uma única saída com duas janelas estreitas. Defina `H(y,x)` como a média dos três valores de entrada situados na **mesma linha**, nas colunas `x−1`, `x` e `x+1`. Faça isso não apenas na linha do centro, mas também na linha imediatamente acima e na imediatamente abaixo. Há agora três valores de `H` na mesma coluna.

Tome a média **vertical** desses três valores. Substituindo cada um pela sua definição, obtemos três somas de três valores com um fator de um terço em cada uma. O fator externo também é um terço. Cada pixel entra exatamente uma vez, com peso um nono.

O resultado, em aritmética exata, é a média quadrada descrita antes. Marschner & Shirley apresentam essa construção como o produto de dois filtros unidimensionais; Gonzalez & Woods a descrevem também em termos de uma matriz de pesos de posto um.[^2][^5]

Há um detalhe nessa demonstração que aparece quando `y` vale 1, o primeiro centro interno. Para calcular a média vertical correspondente, precisamos de `H(0,x)`. A linha 0 é moldura da imagem, mas a média **horizontal** nela está perfeitamente definida para `x` interno: suas três entradas existem.

Se alguém calculasse a etapa horizontal somente nas linhas internas por supor que já estava produzindo a imagem final, faltaria um dos três valores da média vertical. A igualdade entre as duas fórmulas não falhou; foi o domínio de um passo intermediário que mudou.

Um cálculo em duas etapas teria de produzir também os valores intermediários que as saídas perto da moldura vão consumir. Ele não precisaria, por outro lado, de `H(y,0)` para produzir uma média vertical centrada num `x` interno. A ordem escolhida para as duas direções importa para especificar a forma do intermediário.

Use a janela do [centro `(1,1)` da §1.9](#19-do-índice-à-intensidade-uma-imagem-do-próprio-gerador). As somas das linhas são 137, 173 e 209. As médias horizontais seriam `137/3`, `173/3`, `209/3`; a vertical seria `(137/3+173/3+209/3)/3=519/9`. Não arredonde cada terço para um inteiro.

Se isso fosse feito, seria introduzida uma operação adicional, a quantização do intermediário, que a identidade algébrica não contém. O mesmo cuidado vale para a representação de ponto flutuante: dois agrupamentos matematicamente equivalentes podem arredondar parcelas em momentos diferentes. Para o [algoritmo efetivo, L31–35](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L31-L35), há um único acumulador e uma divisão depois das nove contribuições. O texto do projeto não declara a imagem intermediária `H`.

Podemos também contar onde estaria a economia da separabilidade. Para `N≥3`, haveria `N(N−2)` médias horizontais de três valores e `(N−2)²` médias verticais de três valores, contra `(N−2)²` médias diretas de nove.

Em uma imagem grande isso dá aproximadamente seis contribuições por centro em vez de nove; a forma separada escreve e lê intermediários. Para `N=3`, em contrapartida, o procedimento em duas etapas precisa calcular três médias horizontais e uma vertical, doze contribuições para uma saída que custava nove na forma direta.

Logo a economia não está na palavra “separável” por si só. Ela surge da possibilidade de **reutilizar** médias horizontais entre muitas janelas verticais sucessivas. A contagem depende do domínio de trabalho e a velocidade depende dos custos de memória além das operações aritméticas.[^2][^3]

Essa é uma boa resposta a uma pergunta capciosa: “Se o filtro é separável, então devia haver duas threads, uma por direção?”. Não. Uma pessoa pode executar as duas médias em série; a segunda, aliás, depende dos intermediários da primeira. Ao mesmo tempo, várias pessoas podem calcular centros independentes da forma direta, sem explorar a fatoração.

Separabilidade descreve os coeficientes do operador. Paralelismo descreve quais cálculos podem avançar sem aguardar resultados uns dos outros. No código do seminário essas duas propriedades coexistem; apenas a segunda descreve a estratégia adotada para dividir o trabalho. Aponte o `s` declarado dentro do centro e a divisão única se lhe pedirem evidência dessa escolha.

---

### 1.16 Após vários passes: distância alcançada e peso recebido

> Qual entrada mais distante pode influir no centro após três passes?

**Até três células em cada eixo**, desde que os centros intermediários estejam no domínio calculado. Imagine um caminho para trás no tempo. Do terceiro estado para o segundo, escolhemos um dos nove vizinhos, podendo nos mover uma célula em cada eixo. Repetimos do segundo para o primeiro e do primeiro para a entrada.

A maior variação acumulada é de três linhas e três colunas. Logo o conjunto potencial longe da moldura é um quadrado `7×7`. O canto desse quadrado só pode ser alcançado repetindo o deslocamento extremo nos três passos. Sua influência é pequena, mas existe.

Isso não quer dizer que o laço do terceiro passe fez 49 leituras para formar aquele pixel: foram nove leituras de valores que já continham influências mais antigas.[^2][^3]

Como saber o peso de uma posição desse quadrado?

Conte caminhos com o mesmo deslocamento líquido. Num único eixo, comece pela sequência `[1]` antes de qualquer movimento. No primeiro passo ela vira `[1,1,1]`: uma maneira de ir para cada posição −1, 0, +1. Para obter cada elemento da próxima sequência, some o elemento anterior naquela posição e seus vizinhos, tratando como zero as posições ainda inalcançáveis.

Depois de dois passos resulta `[1,2,3,2,1]`. Depois de três, o centro tem `2+3+2=7`, seu vizinho tem `1+2+3=6`, e a sequência inteira é `[1,3,6,7,6,3,1]`. Somando os sete elementos, obtemos 27, exatamente três escolhas por passo feitas três vezes. Essa conferência garante que nenhum caminho foi contado duas vezes sob deslocamentos diferentes.

Em dois eixos, cada caminho horizontal pode ser combinado com qualquer caminho vertical: o kernel inclui todas as nove combinações de um passo. Por isso os pesos de três passes têm como numeradores os produtos entre elementos daquela última sequência e denominador `9³=729`.

No centro o numerador é `7×7=49`. Na posição três colunas à direita e nenhuma linha acima é `1×7=7`. Na quina superior direita é `1×1=1`. Todos estão no mesmo suporte quadrado, mas têm pesos muito diferentes.

Dizer “três passes equivalem a uma média de 49 vizinhos” perde essa diferença essencial: a média uniforme daria um peso igual a `1/49` a cada amostra, enquanto o procedimento iterado pesa mais os deslocamentos que admitem mais caminhos. Isso generaliza a tabela de dois passes sem exigir que se escreva uma matriz enorme.

Quando o número de passes é trinta, o mesmo argumento dá alcance de trinta células em cada direção onde todos os passos intermediários são válidos. Os valores relevantes podem vir de um quadrado de lado 61.

Não é correto dizer que um pixel está então misturado com a imagem inteira, por exemplo de lado 2000. Há posições ainda demasiado distantes para que sua influência percorra a sequência de janelas. Também não é necessário transmitir trinta linhas de halo **nesta execução**: o vizinho transmite uma linha do estado mais recente antes de cada passe.

Essa linha já incorporou parte da influência que chegou ao vizinho no passe anterior. Quanto mais passes, mais longe a informação pode viajar mediante uma série de comunicações curtas. O tamanho do halo de uma troca mede uma dependência imediata; o suporte composto mede a cadeia de dependências ao longo do tempo.

Onde falha a interpretação como uma única máscara composta sobre a imagem inicial?

Imagine um caminho que deveria passar pela moldura como centro de uma saída intermediária. O programa nunca calculou aquele centro; a posição intermediária tem o valor que o buffer de destino conservou. Recortar a máscara composta perto do lado e dividir pela soma dos pesos que sobraram seria inventar uma regra de renormalização que o código não executa.

É por isso que o tutorial em papel mantém duas folhas e calcula um passe de cada vez. A fórmula de composição é excelente no interior; a recorrência sobre as folhas é a definição que vale para a imagem finita completa.

---

### 1.17 A recorrência completa: interior e moldura têm regras diferentes

**O interior vem da média; a moldura vem do buffer de destino.** Escreva `A₀` para a entrada e `Aₚ` para a imagem corrente depois de `p` trocas. Para prever `Aₚ₊₁`, localize a coordenada:

- **Interior `I`:** use a média dos nove valores de `Aₚ`.
- **Contorno `D`:** consulte a paridade do número de trocas já concluídas na saída:
  - `p+1` ímpar → zero;
  - `p+1` par → valor de `A₀` na mesma coordenada.

Essa segunda regra vem de [L23–25 e L28–37 do baseline](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L23-L37): cada buffer mantém a própria moldura. Juntas, as regras descrevem toda a matriz sem supor pixels fantasmas fora dela. A literatura discute várias extensões possíveis; a alternância específica é deduzida do artefato.[^8][^4]

Longe dos lados, nenhuma das nove parcelas vem de `D`. Para um centro `(1,x)` afastado das quinas, exatamente três parcelas vêm da moldura superior.

No primeiro passe essas três têm as intensidades iniciais; no segundo são zero; no terceiro voltam aos valores iniciais. Para o centro `(1,1)` as parcelas de moldura não são seis: a linha de cima inteira fornece três, a coluna da esquerda mais duas que ainda não foram contadas.

Restam quatro entradas internas. Uma forma rápida de responder a perguntas de borda é contar primeiro as entradas internas e depois completar até nove, sem somar duas vezes o canto que pertence simultaneamente a uma linha e a uma coluna externas.

Faça a seguinte previsão. Uma imagem `5×5` é inteiramente preenchida com 9. Ao fim do primeiro passe todos os nove centros internos continuam valendo 9, mas a moldura vale zero. No segundo, o centro `(2,2)` ainda vê nove noves e permanece 9.

O centro `(1,2)` vê seis noves e três zeros e passa a 6. O centro `(1,1)` vê quatro noves e cinco zeros e passa a 4. Ao mesmo tempo a moldura do novo destino volta a ser 9.

Não há contradição com o fato de que a média preserva uma janela constante. As janelas usadas por `(1,2)` e `(1,1)` **não eram constantes no começo do segundo passe**. Preservar um campo uniforme localmente não equivale a impor externamente esse campo como condição de fronteira para todos os passes.

Se insistirmos em perguntar “qual padding o programa usa?”, vamos atribuir à parte errada do algoritmo uma escolha que ela não faz. Padding zero é dar valores a coordenadas *fora* da imagem para calcular inclusive uma saída na própria borda; padding replicado é prolongar o valor de uma posição de borda; padding espelhado usa amostras refletidas.

Gonzalez & Woods comparam os efeitos visuais dessas escolhas.[^4] Nosso laço de centros nunca permite `x=0`. Portanto, não chega a pedir `x−1=−1` e não precisa decidir ali qual amostra retornaria. Em compensação, tem de decidir o que acontece com a **posição de destino não visitada**.

Essa decisão aparece implicitamente na inicialização e na troca. São duas perguntas diferentes: como estender a entrada para avaliar fora do domínio e que valor fica num destino que não se avalia.

O halo MPI é uma terceira coisa. Considere uma faixa que começa na linha global 100. Para seu primeiro centro próprio, a linha 99 falta **na memória local**, mas existe **na imagem global**. Seu conteúdo é copiado do vizinho com [MPI L89–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L94). Não foi inventado por padding.

Quando a faixa está na extremidade de toda a imagem, uma das chamadas usa `MPI_PROC_NULL`; receber desse parceiro não escreve zeros. O laço então pula a linha física extrema como faria o sequencial.

Assim, “borda” sem qualificativo é uma fonte de respostas ruins na banca: a moldura global obedece à recorrência dos buffers; a fronteira entre participantes exige uma cópia fiel de um valor real. Um pixel da moldura pode viajar como parte de um halo, mas não se torna uma extrapolação ao mudar de processo.[^9]

---

### 1.18 Um contraexemplo curto à atualização na própria imagem

Imagine que, em vez de escrever em `b`, alguém anotasse cada média por cima da posição antiga em `a`, percorrendo centros da esquerda para a direita e de cima para baixo. Para ver por que isso muda a matemática, não é preciso argumentar sobre uma execução paralela.

Tome uma imagem `4×4` com todos os valores zero salvo um 9 em `(1,1)`. Os centros válidos são `(1,1)`, `(1,2)`, `(2,1)` e `(2,2)`. Todos veem o 9 original em sua janela, portanto todos devem receber 1 depois de um passe. Faça primeiro essa previsão usando a fórmula, antes de imaginar como as contas são agendadas. Ela serve de referência para qualquer ordem de execução que alegue implementar a mesma transformação.

Agora faça a atualização sobre a mesma folha. A primeira janela dá 1 e esse 1 apaga o 9 de `(1,1)`. A segunda, centrada em `(1,2)`, já não vê o 9. Vê o 1 e mais oito zeros e produz `1/9`. Nem é necessário terminar as duas linhas para concluir que o operador mudou.

Se invertermos a ordem e começarmos por `(2,2)`, esse centro inicialmente recebe 1 vendo o 9; os números usados ao chegar a `(1,1)` voltarão a ser outros. A relação “cada centro depende dos nove valores **anteriores**” foi substituída pela relação “depende de uma mistura dos antigos com os que já tiveram sua vez nesta varredura”. Essa mistura depende do percurso, embora a máscara desenhada continue sendo exatamente a mesma.

Qual seria a resposta à observação “mas o programa sequencial já soma uma parcela depois da outra”?

É verdade que as adições de uma mesma média são feitas numa ordem; durante essas nove adições todos os operandos pertencem ao vetor de entrada estável do passe. O problema do contraexemplo está em alterar o estado que serve de entrada às *outras* médias.

Um acumulador local pode evoluir de zero à soma sem que `a` se altere. O valor novo só substitui o estado logicamente antigo no instante de [L37](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L29-L37), depois que aquele conjunto de leituras se encerra. Não se deve confundir a ordem interna das adições com a ordem entre as saídas da camada.

Isso esclarece a função do segundo vetor até para quem conhece o filtro de imagens mas não conhece OpenMP. Uma cópia imutável da entrada e uma imagem de saída em construção transformam a ideia de “mesmo instante” numa disciplina de acesso simples de enunciar. Em vez de pedir que todas as médias aconteçam fisicamente no mesmo nanossegundo, basta pedir que suas leituras sejam feitas na mesma versão.

Portanto o algoritmo é uma atualização *simultânea lógica*. Pode ser feito por uma pessoa, por várias que avancem a velocidades diferentes ou por processos que troquem cópias de fronteiras. A simultaneidade a preservar é a dos estados matemáticos, não a de todos os relógios físicos. Nos intensivos essa distinção explica tanto o encontro após o laço quanto o momento em que se renovam os halos.[^3]

---

### 1.19 Um grafo pequeno que explica o limite da aceleração

Escreva uma camada por passe e ponha um ponto por centro calculado em cada camada. Ligue cada saída do primeiro passe aos pontos da entrada inicial que ela consulta; para a segunda camada, ligue a saída aos valores da primeira camada de que ela depende. As posições de moldura podem ser representadas por dados conhecidos separadamente, de acordo com a paridade.

O que não aparece no desenho são setas de uma saída da segunda camada para **outra saída da mesma camada**. Cada saída tem várias predecessoras, mas essas predecessoras pertencem ao estado anterior. A independência que interessa ao paralelismo localiza-se numa direção do desenho; a dependência que limita a aceleração, em outra. Dizer apenas “é dependente” ou “é independente” deixa de fora a informação mais importante.[^3]

Se a entrada tem lado `N`, a camada de resultados internos tem largura `(N−2)²` para `N≥2`. Para calcular `P` passes completos, há `P` camadas. Cada ponto exige uma janela de tamanho fixo, portanto o trabalho do núcleo é proporcional a `P(N−2)²`. Em um modelo idealizado com um trabalhador disponível para cada centro de uma camada e comunicação gratuita, ainda seria necessário avançar de camada em camada.

No mínimo existe, por exemplo, a sequência que vai de um centro interno a ele mesmo no passe seguinte, pois a posição central faz parte da janela. Acrescentar trabalhadores pode reduzir o tempo necessário para completar uma camada; não autoriza responder de uma vez a todas as dependências de todas as camadas segundo o algoritmo escrito.

Uma comparação numérica torna isso palpável. Considere um interior de dezesseis centros e dois passes, com custo de um passo abstrato por centro. O trabalho é de 32 passos. Num modelo de camadas em que quatro trabalhadores dividem perfeitamente os centros, seriam quatro passos por camada, oito passos de duração. Com dezesseis trabalhadores seriam um passo por camada, dois de duração.

Pedir trinta e dois trabalhadores não faria as trinta e duas saídas ficarem prontas em um passo: as da segunda camada ainda precisam de dados da primeira. Esses números não são tempos do C++; omitem custos reais e permitem dividir centros individualmente. Servem para prever o tipo de limite que um pedido maior de recursos encontrará mesmo numa experiência ideal.

Leia agora a escolha real de granularidade. Na [versão de memória compartilhada, L24–28](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L24-L28), um trabalhador do `for` recebe linhas e executa as colunas que elas contêm. No exemplo de dezesseis centros formando um quadrado `4×4`, a lista de iterações de `y` contém quatro linhas.

Existe paralelismo por coluna no `simd`, mas não se deve transferir ao número de threads de `for` o limite abstrato de dezesseis centros atribuíveis de modo individual. Na [versão por processos, L63–75](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L63-L75), a unidade também está ligada a linhas e a organização inclui moldura e halos.

A mesma fórmula matemática sustenta escolhas diferentes sobre qual trabalho um participante consegue receber. É a ligação entre o modelo de dependências e a unidade que o código efetivamente distribui que permite defender uma escolha de paralelização.[^10][^11][^9]

---

### 1.20 Prova por indução: por que a posição `(y,x)` continua sendo o mesmo problema?

**O que se conserva de um passe para o outro é o valor associado a cada coordenada global.** O endereço local pode mudar. Para defender a prova, siga três passos:

1. Fixe um centro interno e enuncie o que precisa ser verdadeiro sobre suas nove entradas.
2. Estabeleça essa condição na distribuição inicial.
3. Mostre que calcular, trocar os buffers e renovar os halos restabelece a condição para o próximo passe.

**Hipótese de indução.**

Fixe uma posição arbitrária, inclusive uma que possa tocar um corte entre faixas. Seja `(Y,X)` um centro interno global. No começo de um passe, a afirmação que queremos manter é: todas as linhas próprias contêm o estado global correspondente, as linhas auxiliares usadas para calcular contêm cópias do **mesmo passe anterior** e as molduras dos dois buffers estão de acordo com o sequencial.

O vetor num processo pode ter outra altura, outro início e outro endereço físico, mas podemos mapear `(Y,X)` para a linha local que o contém. Fazer a prova consiste em mostrar que o mapeamento preserva os nove argumentos que entram na fórmula.

**Base.** A distribuição separa intervalos contíguos por linha; cada linha da imagem tem um único dono. Nas colunas externas também chegam os valores da entrada, já que as contagens iniciais são de linhas inteiras.

O segundo buffer local começa zerado. Antes da primeira varredura, o vizinho fornece a primeira ou a última linha própria conforme o lado da interface. Essas são as linhas adjacentes que uma janela centrada no limite da faixa necessitaria.

Assim, os pressupostos sobre o estado de entrada para o primeiro cálculo estão estabelecidos. Eles não exigem que a raiz mantenha cópias idênticas de todos os buffers locais, somente que a correspondência das coordenadas seja correta onde os valores serão usados.[^12][^9]

**Passo indutivo.**

Se o centro escolhido estiver no meio de uma faixa, suas três linhas de entrada são próprias; se estiver junto ao corte, uma pode ser halo; se a faixa tiver altura um e for interna, até duas podem ser halos. A coluna é globalmente a mesma nas três situações, pois a divisão não separa colunas.

Pela hipótese, cada amostra lida é o valor antigo da coordenada global que a fórmula indicaria. O laço soma os mesmos nove termos e grava a posição de destino associada a `(Y,X)`. A posição não é gravada de novo por outro dono.

As posições de moldura não são recalculadas, de modo que a troca dos papéis também preserva a regra de paridade. Renovando os halos para a camada seguinte, recuperamos as hipóteses de que partimos. Isso conclui a prova em aritmética exata para todos os centros e todos os passes, inclusive os que tocam cortes entre processos.

O argumento para threads é uma especialização, não uma fórmula diferente. O endereço lido pertence ao mesmo vetor compartilhado, portanto não há uma cópia de halo a justificar; em contrapartida, é preciso garantir que nenhuma troca de vetor altere a versão durante o cálculo.

A conclusão da região estabelece essa passagem de camada. Uma vez fornecidos os mesmos nove termos, a igualdade matemática de uma saída independe do número de pessoas que participaram das *outras* saídas.

Este é um uso da prova por indução que evita duas extrapolações: não transforma uma soma de verificação num certificado para todas as entradas e não exige testar cada possível distribuição de linhas para entender a correspondência estrutural. A medição é apropriada para responder quanto tempo uma execução levou; a prova explica por que o desenho pretende calcular o mesmo objeto.[^10][^13]

---

### 1.21 Escalabilidade: a conta do corte versus a conta da área

Na decomposição por faixas, imagine um corte entre duas linhas consecutivas e acompanhe tudo que precisa cruzá-lo em **um passe**. A faixa superior manda a última linha para baixo; a inferior manda a primeira para cima. Cada uma tem `N` intensidades.

Contar uma recepção além de seu envio como se fossem duas cargas diferentes duplicaria indevidamente os dados que atravessam o corte; contar só um sentido também seria insuficiente. Duas linhas, portanto `2N` floats por interface, é o volume lógico de **envios de halo**.

Se houver `q` ranks ativos alinhados, há `q−1` cortes, e o total lógico é `2N(q−1)` por passe. Esse número não inclui distribuição e reunião globais, não mede latência e não diz quantos pacotes de rede são usados para transportar uma linha.[^3][^9]

Enquanto isso a computação visita `(N−2)²` centros. Fixando o número de faixas e aumentando o lado, a área de trabalho cresce aproximadamente com o quadrado do lado, mas a largura de cada mensagem de halo só cresce linearmente.

Fixando o lado e aumentando o número de faixas, ocorre outra coisa: a área total não muda, enquanto surgem mais cortes internos e encolhe a altura média de uma faixa. Um rank interior com `L` linhas próprias trabalha em algo como `L(N−2)` centros e envia até duas linhas.

Assim, a proporção comunicação/cálculo é especialmente sensível a faixas muito baixas. Essa conta explica por que uma imagem grande e regular é interessante para o projeto: há muitas médias independentes para distribuir e um custo de fronteira previsível que impede classificá-la, em todos os regimes, como paralelismo gratuito.

Faça um exemplo pequeno para entender a palavra *aproximadamente*. Com lado 8 e quatro faixas ativas, há 36 centros e 48 floats enviados em halos. Com lado 16 e as mesmas quatro faixas, há 196 centros e 96 floats de halo.

A dimensão dobrou e o volume de halo dobrou; o número de centros cresceu por mais de um fator cinco. O motivo é o `−2` nos dois fatores da contagem interna: em matrizes pequenas o contorno ocupa uma porção importante do domínio. Para lados muito grandes o quociente entre as áreas se aproxima de quatro.

Esse é um caso em que fazer a conta exata em papel torna **mais** preciso o argumento assintótico e evita prometer uma variação exatamente quadrática para qualquer entrada pequena.

Agora mantenha o trabalho aproximado por trabalhador ao variar `q`: queremos que `N²/q` seja aproximadamente constante, com os mesmos passes. Se quadruplicarmos o número de participantes, basta dobrar `N`. A área global quadruplica e a parcela média permanece próxima da original.

Mas a largura da mensagem também dobrou! A finalidade de uma análise de escala fraca é perguntar se o relógio por problema assim escalado se mantém, não deduzir que ele necessariamente se mantém. Com faixas horizontais, manter uma área local aproximadamente fixa pode alterar a **forma** dessa área e o comprimento da fronteira a trocar.

No OpenMP não há mensagens explícitas de halo, mas continuam havendo leituras da memória compartilhada e um encontro entre passes. A matemática identifica as exigências de dados; cada modelo as realiza com custos diferentes.[^3][^10][^9]

---

### 1.22 Três perguntas para defender somente com a equação e o fonte

> Um filtro de nove termos apaga inteiramente um ponto?

Se o ponto for um impulso no interior e suficientemente distante da borda, a soma de suas nove influências no primeiro passe pode ser igual à intensidade inicial. Ele some como *pico naquela coordenada*, mas não desaparece como contribuição à imagem: cada janela que o contiver recebe um nono do valor.

Para distinguir as duas afirmações, mostre a figura em papel antes e depois. O segundo passe incorporará essas nove intensidades conforme as janelas que as enxergam. Perto da moldura, a quantidade de saídas internas que podem registrar uma influência é menor. Essa ressalva muda uma afirmação global de conservação, mas não a parcela de um nono em cada centro calculado.

> Se eu trocar o número de passes pelo número de processos, o que muda na fórmula?

O primeiro muda `Aₚ`, o estado que estamos pedindo como resposta. Alterar de um para dois passes muda os pesos efetivos sobre a entrada e pode trocar a moldura corrente; é uma nova instância matemática do problema.

O segundo altera quem calcula os centros, que valores são locais e quais precisam chegar do vizinho. Sob a correspondência de coordenadas da prova anterior, não altera o peso de nenhuma contribuição para nenhum centro do mesmo passe.

Assim, é legítimo comparar tempos com `q` diferente e `P` fixo para estudar uma mesma carga. Comparar tempos com `P` diferente e tratá-los como se fossem aceleração da mesma instância mistura mudança de algoritmo aplicado à entrada com mudança de recursos.

> Consigo prever a mudança visual sem calcular um quadro 1024×1024?

Sim. Um recorte que contenha as entradas necessárias para um centro já determina aquele centro no primeiro passe. Para o segundo, precisamos que os valores intermediários usados também estejam determinados; perto do contorno, devemos carregar a informação de qual buffer contém a borda. Um degrau de intensidade, uma faixa fina e um ponto isolado mostram, em poucas contas, três formas diferentes de suavização produzidas pela mesma máscara.

A matriz inteira é essencial para medir o tempo real da aplicação ou saber o checksum daquela entrada; não é necessária para demonstrar por que o operador é bidimensional, explicar a média, derivar uma dependência ou mostrar o efeito de um passe. O próximo bloco usa uma imagem que cabe numa folha para fazer exatamente isso.[^2][^4][^5]

---

### 1.23 Um tabuleiro de quadrados claros e escuros: por que sobra contraste?

**No tabuleiro, o contraste cai, mas não desaparece no primeiro passe.**

Imagine uma região grande, longe dos lados, como um tabuleiro em que as cores alternam **a cada pixel**, tanto de linha para linha como de coluna para coluna. Os valores possíveis são 0 e 90. Há tantos claros quanto escuros na cena inteira, mas quantos de cada há numa janela quadrada **ímpar**, de lado três?

Se o centro é claro, os quatro vizinhos imediatos, à esquerda, à direita, acima e abaixo, são escuros. Os quatro diagonais são claros. Logo há cinco claros e quatro escuros, e o resultado é 50.

Se o centro é escuro, há quatro claros e cinco escuros, resultando em 40. A diferença entre os dois tipos de centro caiu de 90 para 10; o filtro suavizou fortemente o tabuleiro, mas não o tornou uniforme em um passe.[^2][^4]

Repita a conta no segundo passe usando as novas intensidades. A janela que tinha centro claro passa a conter cinco valores 50 e quatro valores 40, total 410; o resultado é `410/9`. A janela vizinha contém cinco valores 40 e quatro valores 50, total 400, saída `400/9`. O contraste restante é `10/9`.

Isso não se deduz da contagem de nove pixels na janela isoladamente; vem da orientação específica do padrão e da relação entre pesos centrais, laterais e diagonais. Para continuar a conta sem listar todas as intensidades, escreva `u` para o valor atual de uma casa clara e `v` para o de uma escura. Depois de um passe, os novos são `(5u+4v)/9` e `(4u+5v)/9`.

A diferença entre eles é `(u−v)/9` e sua média continua `(u+v)/2`. O valor de fundo fica o mesmo enquanto a oscilação se reduz. A dedução vale onde toda a vizinhança necessária segue o padrão; próximo à moldura, use a recorrência finita.

Agora deixe a alternância apenas na direção horizontal: colunas inteiras de 0 e de 90, sem mudança entre linhas. Uma janela centrada em coluna clara tem três pixels claros na coluna central e seis escuros nas laterais, média 30. Uma centrada em coluna escura tem seis claros, média 60.

A diferença de intensidade caiu de 90 para 30 e **inverteu de sinal**: o que era mais claro ficou mais escuro que o vizinho imediato, sem que nenhum valor tenha saído do intervalo original.

Esse exemplo mostra que suavizar não é preservar a ordenação de cada par de pixels. A garantia é a de que cada **saída** está entre os extremos da sua **própria janela**. Duas saídas são médias de conjuntos que se sobrepõem, mas não são idênticos. Ambas podem respeitar o limite local mesmo que invertam a ordem relativa dos centros.

Por que trazer esses padrões para um seminário sobre paralelismo? Eles permitem formular uma previsão de saída antes de discutir como dividi-la. A versão paralela precisa manter as nove leituras no mesmo estado para que a conta `5u+4v` continue representando cinco casas de uma classe e quatro da outra **no mesmo passe**.

Se alguém misturar valores já suavizados com valores antigos, deixará de valer a recorrência simples para `u` e `v`, mesmo que todos os valores produzidos ainda pareçam visualmente plausíveis. O tabuleiro isola essa propriedade temporal; o exercício em papel que vem a seguir isola a dispersão espacial. São duas maneiras curtas de ligar uma previsão quantitativa à pergunta “o que este código faz com uma imagem?”.

---

## 2. Tutorial em papel — 30 min

**Objetivo:** calcular todas as nove saídas internas e indicar as bordas após um passe. A entrada é artificial para facilitar a conta. A política de borda é a dos dois buffers do baseline; o kernel é o de média normalizada. Não arredonde resultados intermediários.[^8][^2][^4]

### 2.1 Preparação: 0–5 min

- [ ] Desenhe duas grades `5×5` e numere as linhas e colunas de 0 a 4.
- [ ] Na primeira grade, copie `A`. Na segunda, coloque zeros em todas as posições: ela representa `b` antes do primeiro passe.
- [ ] Marque os nove centros válidos sem alterar os valores da entrada.

```text
Entrada A                Saída B inicial
0  0  0  0  0           0  0  0  0  0
0  0  0  0  0           0  0  0  0  0
0  0  9  0  0           0  0  0  0  0
0  0  0  0  0           0  0  0  0  0
0  0  0  0  0           0  0  0  0  0
```

O pixel brilhante central vale 9 e o resto é preto. A borda da saída não será calculada. Os centros válidos são o quadrado de linhas e colunas 1, 2 e 3.

---

### 2.2 Primeira conta: 5–10 min

Para `B(1,1)`, circule em `A` as linhas 0 a 2 e colunas 0 a 2:

```text
0 0 0
0 0 0
0 0 9   → soma 9 → 9/9 = 1
```

1. **Centro `(1,1)`:** escreva `1` em `B(1,1)`, sem tocar em `A`.
2. **Centro `(1,2)`:** mova a janela para as colunas 1 a 3, ainda nas linhas 0 a 2. O 9 continua dentro; a saída é 1.
3. **Centro `(1,3)`:** as colunas agora são 2 a 4. O 9 ainda está na janela; resultado 1.

---

### 2.3 Preencha tudo: 10–20 min

Repita para as linhas de centros 2 e 3. Confira a tabela antes de olhar a matriz final:

| Centro de B | Linhas da janela em A | Colunas da janela em A | Soma | Valor |
| --- | --- | --- | ---: | ---: |
| (1,1) | 0–2 | 0–2 | 9 | 1 |
| (1,2) | 0–2 | 1–3 | 9 | 1 |
| (1,3) | 0–2 | 2–4 | 9 | 1 |
| (2,1) | 1–3 | 0–2 | 9 | 1 |
| (2,2) | 1–3 | 1–3 | 9 | 1 |
| (2,3) | 1–3 | 2–4 | 9 | 1 |
| (3,1) | 2–4 | 0–2 | 9 | 1 |
| (3,2) | 2–4 | 1–3 | 9 | 1 |
| (3,3) | 2–4 | 2–4 | 9 | 1 |

Após a troca de buffers, a imagem corrente é:

```text
0  0  0  0  0
0  1  1  1  0
0  1  1  1  0
0  1  1  1  0
0  0  0  0  0
```

Em uma escala simbólica em que `█` é 9, `░` é 1 e `·` é 0:

```text
Antes        Depois de um passe
·····        ·····
·····        ·░░░·
··█··        ·░░░·
·····        ·░░░·
·····        ·····
```

O brilho deixou de estar concentrado em um único pixel. Neste exemplo específico a soma inicial e final é 9; **não** conclua que o programa sempre conserva a soma global: as bordas e o truncamento do domínio importam.

---

### 2.4 Verificação do segundo passe: 20–30 min

Faça o segundo passe lendo **apenas o resultado do primeiro**. A nova borda vem do buffer original, que neste exemplo também é zero. Para conferir o interior, compare três posições:

- **Centro `(2,2)`:** nove uns → `1`.
- **Canto interno `(1,1)`:** quatro uns e cinco zeros → `4/9`.
- **Meio da primeira linha interna `(1,2)`:** seis uns e três zeros → `6/9`.

A matriz exata após dois passes é:

```text
0    0    0    0    0
0   4/9  6/9  4/9   0
0   6/9   1   6/9   0
0   4/9  6/9  4/9   0
0    0    0    0    0
```

A soma agora é `49/9`, menor que 9: o exemplo demonstra por que não prometer conservação de soma. Em `float`, divisões e somas são aproximadas. Para visualizar a alternância de borda que esta entrada esconde, suponha borda inicial igual a 7: depois do primeiro passe a borda corrente é 0; depois do segundo é 7. Não é necessário recalcular o interior para responder essa pergunta.

---

## 3. Intensivão OpenMP — 90 min

> Se duas threads precisam de alguns dos mesmos pixels, por que o programa não usa um cadeado?

**Elas leem vizinhos em comum, mas escrevem em células distintas.** A palavra `shared` explica onde os dados estão; o encontro antes de `swap` explica quando esses dados podem virar a entrada seguinte.

Abra [o trecho entre o início da medição e a soma final](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L20-L53) e acompanhe dois passes. A aula introduz a comunicação por memória compartilhada; a especificação 4.5 dá as regras de execução e visibilidade para essa leitura.[^14][^10]

| Para entrar pelo problema | Leia primeiro | Evidência no C++ |
| --- | --- | --- |
| “Qual `for` as threads dividem?” | [Distribuição de linhas](#35-a-lista-de-iterações-que-static-realmente-distribui) | [L22–28](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L22-L28) |
| “`b` é compartilhado; por que não há corrida?” | [Escopo e propriedade de uma célula](#33-o-que-é-compartilhado-objeto-armazenamento-e-célula) | [L24–38](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L24-L38) |
| “Oito threads fazem as nove somas juntas?” | [SIMD por colunas](#36-simd-cada-lane-calcula-uma-saída-inteira) | [L27–38](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L27-L38) |
| “A mais rápida pode começar o passe seguinte?” | [Duas threads em dois passes](#37-crônica-de-duas-threads-em-dois-passes) | [L38–42](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L38-L42) |
| “O que o gráfico revela sobre as threads?” | [Leitura da curva](#316-ler-a-curva-mantendo-uma-grandeza-fixa-de-cada-vez) | [L20–24](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L20-L24) e [L41–53](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L41-L53) |

### 3.1 Leia a indentação como uma linha do tempo

#### Uma vez na execução

A execução entra em `main`, escolhe o tamanho da imagem e o número de passes e constrói dois vetores. A inicialização da imagem percorre o primeiro deles. Não há diretiva nesse percurso: o fato de o programa ter sido compilado com suporte a OpenMP não distribui automaticamente as inicializações escritas em C++.

A linha que toma a primeira marca de tempo também é executada antes da região paralela. Compare [a preparação em L9–20](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L9-L20) com a primeira diretiva em L24. Essa separação ajuda a responder em que momento aparece uma equipe capaz de trabalhar na imagem.[^10]

#### Uma vez por passe

O `for` cujo índice é `p` está fora da construção paralela. Uma execução dele encontra a diretiva, distribui o trabalho de um passe, volta ao fluxo externo e troca os vetores. Só então testa a condição para o próximo passe. Se a entrada pedir trinta passes, a construção paralela é encontrada trinta vezes.

Se pedir um, é encontrada uma vez. Isso não equivale a uma promessa de que o sistema operacional crie e destrua fisicamente todas as threads trinta vezes: o runtime pode reaproveitá-las. A distinção importante é semântica. Cada encontro organiza trabalho de uma equipe para aquele passe; o programa não mantém trinta cópias independentes da imagem em andamento.

#### Uma vez por centro

`s` começa em zero; entram nove parcelas; `b[y*N+x]` recebe uma média. A quantidade de centros não depende do número de threads pedido. Com uma equipe pequena, cada integrante fica responsável por mais linhas; com uma equipe maior, por menos.

Este é o significado concreto de decompor o domínio: a região geométrica é repartida, mas o contrato de uma saída permanece o mesmo. Se não se conseguir dizer quantas vezes uma instrução precisa ser executada, é cedo para responder quem deve executá-la em paralelo.

Uma boa leitura oral desse fluxo usa quatro verbos: **preparar, repartir, calcular, trocar**. Preparar acontece antes dos passes. Repartir acontece quando se encontra `parallel for`. Calcular acontece muitas vezes em cada passe. Trocar acontece uma vez depois que o trabalho daquele passe termina.

Essa sequência evita dois erros frequentes: supor que há um `swap` por thread e supor que cada thread executa todas as linhas. Nenhum desses erros muda apenas a velocidade: ambos mudariam a imagem que seria entregue ao passe seguinte.

> Onde termina o trabalho que pode avançar sem esperar por outra thread?

Não responda apenas “no fim do `for`”. Aponte para [a escrita L38, a chave L39 que fecha o corpo de `x`, a chave L40 que fecha o corpo de `y` e o `swap` L41](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L38-L41). A chave do laço interno encerra uma sequência de colunas; não é uma barreira de equipe.

A conclusão da construção paralela associada ao laço de linhas é que precede a troca. A hipótese de que cada linha termina com um encontro de toda a equipe faria prever muito mais sincronização do que o programa pede.[^11]

---

### 3.2 Como uma diretiva vira trabalho de várias threads

**`parallel` forma a equipe; `for` reparte as linhas.** Leia a diretiva com o laço que vem imediatamente depois:

```cpp
#pragma omp parallel for schedule(static) default(none) shared(a, b, N)
        for (int y = 1; y < N - 1; y++)
```

São [L24–25 do fonte](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L24-L25). A primeira linha não é uma chamada de função com os objetos `a` e `b` como argumentos copiados. É uma diretiva do compilador associada ao laço que vem imediatamente depois. A especificação descreve `parallel for` como uma construção combinada: `parallel` estabelece a região e a equipe; `for` reparte as iterações entre integrantes dessa equipe.[^10][^11]

Separar as duas ideias é especialmente útil quando alguém pergunta por que nem todas as threads começam em `y=1`. O limite inferior é 1 no domínio do laço; cada thread executa as iterações que lhe couberem desse domínio.

Imagine que se descrevesse apenas o primeiro verbo, “formar a equipe”, sem o segundo, “repartir as linhas”. Quem entra numa região paralela executa o bloco associado à região, não recebe por esse único fato um pedaço diferente de qualquer laço C++.

Seria necessário especificar como repartir as linhas. A presença de `for` é a informação que falta nessa descrição. Inversamente, um `omp for` isolado é um modo de dividir trabalho entre integrantes da equipe que o encontra; não é um pedido autônomo para criar outra equipe.

No fonte os dois mecanismos aparecem juntos porque queremos repartir um laço e devolver o controle ao código que faz o `swap` logo depois. A explicação cabe em duas frases sem inventar uma chamada a `omp_get_thread_num()`.

Uma imagem mental útil é a de um caderno com uma folha de resultados e uma lista de linhas a preencher. A equipe compartilha a folha, mas a lista indica quem preenche qual parte.

A analogia para aí: o programa não usa uma lista C++ de tarefas nem armazena o nome das threads em cada linha. A diretiva e os limites do laço definem as iterações lógicas; o runtime e o código gerado implementam a divisão.

O que vale como evidência é o trecho real: não há vetor de identificadores de threads, criação manual de threads, chamada a `join` nem troca de mensagens dentro do processo. Há, no entanto, uma garantia de término coletivo da região. Não escrever `join()` em C++ não elimina o *join* do modelo.

No [Makefile, L4–7 e L39–40](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/Makefile#L39-L40), a compilação da versão OpenMP recebe `$(OMPFLAGS)`, cujo padrão [é `-fopenmp`](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/Makefile#L4-L7). Com o GCC isso habilita o reconhecimento das diretivas e a ligação ao suporte de execução do compilador. O [cabeçalho `omp.h`, L5](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L5), torna declarações de funções de runtime disponíveis; ele sozinho não reparte trabalho.

Neste arquivo não há chamada a funções `omp_*`. A API que realmente aparece é constituída pelas diretivas e cláusulas, complementadas pelo pedido externo de tamanho de equipe. É por isso que citar `omp_get_wtime` como relógio do stencil seria incorreto: o relógio em [L20 e L44–45](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L44-L45) pertence a `std::chrono`.[^15]

**Caso oral: “Com uma thread ainda há OpenMP?”** Sim. Se a equipe formada tiver tamanho um, o laço de linhas continua associado à construção combinada e todos os centros internos continuam a ser calculados. O modelo não exige que uma equipe tenha duas ou mais integrantes para que a construção exista.

Não some uma thread principal extra ao pedido: a thread que encontra a região participa da equipe. Com uma integrante não há ganho em repartir as linhas, mas ainda é uma versão compilada de outro arquivo, com as suas diretivas, o seu código gerado e as suas fronteiras de medição. Isso será importante ao distinguir a mediana do baseline da mediana OpenMP com uma thread.[^10]

---

### 3.3 O que é compartilhado: objeto, armazenamento e célula

A cláusula [L24](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L24) enumera `a`, `b` e `N`. Para `N`, o caso é simples: todas as threads usam o mesmo valor para calcular limites e endereços. Durante a região ninguém modifica esse valor. Para os vetores é preciso ler em dois níveis. Há o objeto `std::vector<float>` que representa uma sequência, e há os elementos dessa sequência.

As threads se referem ao mesmo vetor `b`; isso não significa que cada escrita modifique o objeto inteiro. A expressão `b[y*N+x]` seleciona um elemento já existente. Nessa região não se redimensiona o vetor, não se adicionam elementos e não se faz `swap`. A única modificação por centro é a escrita do valor que cabe naquela posição.[^16]

Assim, “`b` é compartilhado” responde à pergunta **qual sequência é visível?**. “A iteração que calcula `(y,x)` escreve em `b[y*N+x]`” responde a outra pergunta, **quais endereços serão modificados por quem?**. É normal compartilhar a primeira resposta e separar as responsabilidades da segunda. De outro modo seria preciso copiar a imagem para cada thread e decidir posteriormente como juntar cópias, um trabalho que não aparece no programa.

Compare com `a`: é também compartilhado, mas aqui todas as referências a elementos dele, enquanto dura o cálculo, são leituras. A análise de corrida não pode ser feita olhando apenas quais nomes aparecem depois de `shared`.

Tome um centro concreto. Se `N=6`, a iteração `y=2, x=3` escreve no índice 15. Para outra iteração escrever também em 15, teria de ter o mesmo quociente e o mesmo resto na divisão do índice por 6: linha 2 e coluna 3.

Isso decorre de cada coluna válida estar entre zero e cinco, e os limites internos são ainda mais restritos. Logo dois pares distintos não coincidem na saída.

Como as iterações de linha são distribuídas e em cada linha cada `x` ocorre uma vez, dois participantes não recebem a responsabilidade de escrever o mesmo elemento. A prova não depende de imaginar que as threads avancem à mesma velocidade nem de escolher um tamanho específico de bloco.

Olhe agora para as leituras. O centro `(2,3)` consulta colunas 2, 3, 4 das linhas 1, 2, 3. O centro `(3,3)` consulta as mesmas colunas das linhas 2, 3, 4. Esses centros podem estar em threads diferentes e compartilhar seis leituras. Seis endereços coincidem, mas as duas operações em cada um desses endereços são leituras do estado antigo.

Onde precisaria haver uma escrita para existir conflito? Em `a`, durante as leituras, ou no mesmo índice de `b` que a outra iteração grava. Nenhuma dessas situações ocorre. Essa é uma justificativa mais forte que dizer “o OpenMP toma conta”, e serve também se o professor escolher dois centros que se encontram apenas numa diagonal.[^10][^16]

**A cláusula `default(none)` é parte da prova?** Ela disciplina o raciocínio, mas não prova a ausência de corrida. Variáveis referenciadas no código da região cujo atributo não é predeterminado precisam ter o atributo especificado. O compilador pode, assim, exigir que o programador diga o que desejava compartilhar.

Depois de declarar `b` compartilhado, todavia, ainda seria possível escrever um índice errado e criar conflito. A prova vem dos índices e das fases. A diretiva ajuda a localizar os objetos sobre os quais a prova deve ser feita. Responder que `default(none)` desabilita memória compartilhada seria contradizer a cláusula seguinte da mesma linha.[^16]

---

### 3.4 Privado de quem e por quanto tempo?

No [laço de `x`, L27–38](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L27-L38), `float s = 0.0f;` aparece **dentro** do corpo de uma iteração. Não há um único acumulador que a thread carregue de um pixel para o seguinte. Ainda que o compilador use repetidamente o mesmo registrador, o valor lógico de partida é zero para cada centro.

Isso permite que nove leituras entrem no cálculo de um pixel e nenhuma das nove do pixel anterior seja transportada por engano. O que é logicamente privado não é um endereço fixo que se possa adivinhar inspecionando o texto, mas um valor cuja instância e vida útil pertencem à execução pertinente do bloco.

Os deslocamentos `dy` e `dx` também estão declarados nos respectivos laços. O índice `y` é a variável de iteração do laço associado a `parallel for`. Tem atributo predeterminado nesse contexto, assim como `x` tem tratamento próprio no laço associado a `simd`.

Por isso esses nomes não precisam aparecer numa lista `private(...)` ao lado de `shared(a,b,N)`. O índice `p`, embora visível no texto envolvente, não é usado pelo corpo da região para calcular nenhum endereço nem nenhum valor. `P` determina quantas vezes o fluxo externo chega à construção.

Não se deve afirmar que `P` foi omitido por descuido de `default(none)`: o teste de término de `p` fica fora da região.[^11][^16][^17]

Separe duas inicializações que uma leitura apressada pode confundir. Uma especificação hipotética `private(s)` para uma variável externa não significaria “inicie meu escalar no mesmo valor da variável de fora”. Uma cláusula `firstprivate` é que traz um valor inicial da instância original.

Aqui não há necessidade de escolher entre essas cláusulas para o acumulador: é uma variável automática declarada e inicializada no ponto exato de uso. Para cada centro a própria instrução `= 0.0f` dá o valor inicial. A explicação precisa é importante porque “privado” descreve separação, não um valor inicial implícito igual a zero.[^16]

Faça um exercício de leitura sem modificar o arquivo. Considere um acumulador que sobrevivesse de um centro para o seguinte sem ser reinicializado. Mesmo com apenas uma thread, a soma do segundo centro incluiria a soma acumulada do primeiro. Nenhum bloqueio resolveria esse erro, porque não se trata de concorrência: trata-se do instante em que se define o início de uma nova soma.

Agora imagine um único acumulador no qual duas threads tentassem somar parcelas de dois centros diferentes. As parcelas perderiam a associação com seus centros mesmo que cada adição fosse indivisível. Para construir a saída correta, precisamos tanto da separação por centro quanto da inicialização por centro. O escopo e a posição da declaração garantem as duas propriedades no código real.

**Como responder em dez segundos:** “Os buffers e a dimensão são compartilhados. Os índices que percorrem o trabalho e o acumulador da vizinhança pertencem ao cálculo local. Um acumulador vale para um centro, não para toda a imagem. A sincronização necessária não é entre as nove adições; é antes de trocar o papel dos buffers.” Em seguida mostre a declaração de `s` e a linha de `swap`.

Se a pergunta for “por que não aparecem todos os nomes no pragma?”, aponte especificamente as declarações internas e o fato de `p` estar no laço envolvente. É um caso em que dizer **onde** uma variável nasce esclarece melhor do que listar termos da norma.

---

### 3.5 A lista de iterações que `static` realmente distribui

**O `static` distribui linhas internas, de `1` a `N−2`.** São elas que formam o espaço de iterações lógicas do `for`. Em [L25](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L25), a primeira iteração tem `y=1` e a última, quando existe, tem `y=N−2`. Cada incremento é de uma unidade, e a condição é `y < N−1`.

Portanto, para `N≥2`, há `N−2` linhas potencialmente distribuíveis, e não `N` linhas nem `N²` pixels nessa lista. Os pixels continuam sendo as saídas, mas a unidade que o escalonador de `for` reparte é **a linha**. A iteração lógica de número zero corresponde à linha global um. Erros de uma unidade aqui se propagam para qualquer tentativa de desenhar a divisão da imagem.[^11]

Sem tamanho explícito de bloco, `schedule(static)` reparte o espaço de iterações em blocos aproximadamente iguais, atribuindo no máximo um a cada integrante. A norma deixa detalhes dos tamanhos em aberto. Para raciocinar, podemos escolher uma divisão legal sem proclamá-la como única. Com seis linhas internas e três threads, o desenho simples atribui duas linhas a cada uma.

Com cinco linhas internas e duas threads, um desenho possível põe três na primeira e duas na segunda. Quem precisa de simetria perfeita deveria poder explicar o que fazer com meia linha. O algoritmo não exige simetria perfeita: exige que todas as linhas sejam cobertas exatamente uma vez e que, ao final, todas as saídas do passe estejam prontas.[^11]

Na mesma norma há outro caso, `static` **com** bloco explícito. Se houvesse `schedule(static,1)`, blocos de uma iteração seriam distribuídos de maneira circular por número de thread.

Não é o que está escrito na L24. Aplicar ao fonte as regras do caso com vírgula produziria um desenho diferente: em lugar de uma thread percorrer um conjunto contíguo de linhas, ela poderia voltar às linhas posteriores após as intervenientes terem sido atribuídas a outras threads.

A conta de pixels poderia continuar correta, porque a independência não depende de as linhas serem contíguas, mas os padrões de localidade e a localização das fronteiras entre escritoras poderiam mudar. Essa comparação explica por que vale ler a cláusula completa, inclusive a ausência de um segundo argumento.[^11][^18]

`dynamic` e `guided` organizariam a distribuição de outra maneira. No primeiro caso chegam novos blocos a quem termina os anteriores; no segundo, os blocos entregues tendem a encolher ao longo da execução, até um mínimo. A vantagem potencial é ajustar trabalho restante a diferenças de custo ou disponibilidade.

Qual seria a diferença de custo sistemática no laço do projeto? Toda linha atribuída tem os mesmos limites de coluna, e todo centro tem os mesmos limites de deslocamento. A intensidade de um pixel não controla nenhum desvio de fluxo dentro da vizinhança.

Assim, para o trabalho de fonte, uma linha que atravessa um objeto claro custa o mesmo que uma linha completamente escura. Não há aqui um conjunto de linhas cujo processamento termine precocemente quando um valor atinge certo limiar.

Essa regularidade justifica escolher uma distribuição estática; não equivale a dizer que todas as threads chegam exatamente no mesmo instante. O sistema operacional pode interromper uma delas, seus dados podem estar em diferentes níveis de cache, ou os blocos podem diferir por uma linha. Uma política que exige entregar novos blocos dinamicamente precisa pagar por essas entregas.

Antes de defendê-la seria necessário apontar qual desequilíbrio seria capaz de compensar o custo. Ao responder “por que `static`?”, uma justificativa baseada no laço é suficiente: **o volume de trabalho conhecido por linha é quase uniforme e não depende do conteúdo da imagem**. Uma afirmação sobre qual política foi mais rápida já precisaria de resultados comparativos.[^3][^11]

---

### 3.6 SIMD: cada lane calcula uma saída inteira

O segundo pragma não diz `parallel for`; diz [`#pragma omp simd` (L27)](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L27-L30). A diretiva se aplica ao laço sobre `x`, percorrido por quem já recebeu determinada linha `y`. Ela expressa que as iterações podem ser executadas concorrentemente em lanes de SIMD segundo as regras da construção.

A quantidade de lanes não aparece no arquivo. `OMP_NUM_THREADS=4` não fixa quatro lanes; um registrador vetorial não ganha largura porque há quatro threads. São duas decisões separadas, tomadas em níveis diferentes. A equipe distribui linhas; dentro de uma linha, a implementação pode organizar várias colunas lado a lado.[^17]

Imagine, só para visualizar, quatro lanes e quatro centros consecutivos numa linha suficientemente longa. Dê às lanes nomes pelas colunas que calculam: `x`, `x+1`, `x+2`, `x+3`. Para o mesmo deslocamento `(dy,dx)`, a primeira precisa do elemento na coluna `x+dx`, a segunda da coluna `x+1+dx`, e assim por diante, sempre na linha `y+dy`. São quatro endereços consecutivos.

Na próxima combinação de deslocamentos, os quatro acumuladores recebem outra contribuição cada um. Ao término das nove combinações, cada lane tem uma soma **de nove vizinhos de seu próprio centro**. Só então se divide e se escreve em quatro posições consecutivas de `b`. Esse desenho é uma interpretação de paralelismo de dados, não uma listagem das instruções emitidas pelo compilador.[^17]

Note a direção da dependência. A segunda adição de um mesmo acumulador depende da primeira; ao ler a soma parcial de uma lane, ela precisa do valor que a própria lane acabou de produzir. Essa dependência dentro de um centro não impede a execução conjunta de operações correspondentes para centros distintos.

Não estamos distribuindo as nove parcelas de um único centro entre quatro threads e pedindo uma soma final de parciais. Os valores intermediários que pertencem a `x+1` não devem ser somados aos valores intermediários que pertencem a `x`. É por isso que uma `reduction` horizontal entre os resultados das lanes confundiria nove-para-um com várias saídas independentes.

Há ainda as sobras. Suponha dez colunas internas e uma largura hipotética quatro. Duas sequências completas de quatro e duas posições restantes cobrem as dez. A especificação exige o resultado do laço para todas as iterações associadas, não que o tamanho da imagem seja múltiplo de quatro.

O tratamento de restos, alinhamento, instruções mascaradas ou laços escalares é assunto de implementação. A linha de código que impede leitura fora da imagem pela regra do stencil é o limite `x < N−1`, combinado com `dx ≤ 1`; não é a diretiva `simd` que inventa pixels de preenchimento para tornar a largura conveniente.[^11][^17]

**Duas evidências, duas conclusões.** Pela [expressão L35](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L33-L38), sabemos que duas colunas consecutivas fazem leituras deslocadas de uma posição e escrevem em destinos distintos. Pela diretiva, sabemos que o programador expressou paralelismo SIMD nesse laço. Nenhuma das duas evidências é um relatório de vetorização, uma contagem de instruções vetoriais ou uma medição de ganho isolado.

Se o professor perguntar pelo ganho de *threads*, empregar `T1/Tq` responde à comparação de tempos do programa; para isolar o efeito de vetorização seria necessário outro desenho de medição. Não atribua todo o ganho de uma curva de threads a SIMD nem multiplique o número pedido de threads pela largura suposta e chame o produto de speedup.

---

### 3.7 Crônica de duas threads em dois passes

Para seguir a ordem dos eventos sem confundir nomes com endereços, vamos dar nomes **físicos** aos dois blocos alocados: folha A e folha B. Os nomes das variáveis C++ continuam sendo `a` e `b`. No começo `a` designa A, `b` designa B. A cada `swap` os papéis se invertem, mas as células não migram de uma folha para outra.

O desenho a seguir usa a mesma média do arquivo e uma entrada pequena inventada para enxergarmos o encontro das threads. Use a entrada real apenas quando a pergunta for sobre a expressão de inicialização. Aqui a pergunta é sobre a ordem dos acessos em [L22–41](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L22-L41).[^10][^13]

Seja `N=6`. As linhas internas são 1, 2, 3 e 4. Suponha uma divisão estática em que T0 recebe 1 e 2 e T1 recebe 3 e 4. Na folha A, dê intensidade 81 ao centro `(2,2)` e zero a todas as outras posições.

B começa toda em zero. Para T0, a linha 1 está inteiramente sob sua responsabilidade **de escrita**; o que ela precisa **de ler** para essa linha são as linhas 0 a 2 de A.

Para T1, calcular a linha 3 requer ler as linhas 2 a 4, incluindo justamente a linha de A onde está o 81. T1 não pede autorização a T0 para ler a linha 2. Ser responsável pela linha 2 de B não faz de T0 a proprietária exclusiva da linha 2 de A.

**Passe 1 · A é a fonte; B é o destino.** As janelas que incluem `(2,2)` estão centradas nas linhas e colunas 1 a 3. São nove centros, com saída 9 em cada um. Os demais centros veem apenas zeros.

- **T0** escreve seis desses noves em B: três na linha 1 e três na linha 2.
- **T1** escreve os outros três na linha 3.

Ambas escrevem **também os zeros** das outras saídas de suas linhas. Os laços são os mesmos para intensidades zero e 81. Por isso as faixas têm custo parecido e a imagem não precisa de uma junção que some os resultados das duas threads.

| Momento | O que T0 produziu | O que T1 produziu | Estado que pode ser consumido |
| --- | --- | --- | --- |
| Antes do passe 1 | Nada em B | Nada em B | Toda A é entrada do passe 1 |
| T0 acabou, T1 ainda calcula | Linhas 1 e 2 de B completas | Linha 3 de B pode estar incompleta | A continua sendo entrada; B **não** está pronta para o passe 2 |
| Fim da região | Todas as suas linhas em B | Todas as suas linhas em B | B completa, com a moldura que já tinha |
| Depois do primeiro `swap` | A equipe do passe 1 já terminou | — | `a` designa B; o próximo destino é a folha A |
| Depois do segundo `swap` | Foram concluídas as saídas do passe 2 | — | `a` volta a designar A, agora com interior do passe 2 |

No segundo passe olhe para a saída `(2,2)` de T0. A vizinhança em B tem três linhas de noves, inclusive a linha 3, escrita por T1. O valor calculado é `81/9=9` e vai para A. Na posição `(3,2)` de T1, a vizinhança usa as linhas 2, 3 e 4 de B: três noves, três noves e uma linha de zeros, total 54, média 6.

Agora existe influência nos dois sentidos através do corte: uma thread depende do que a outra escreveu **na fase anterior**. Em `(4,4)` há apenas um nove na janela, vindo de `(3,3)`, e a saída é 1.

O ponto brilhante inicial já alcança um centro a duas linhas e duas colunas de distância. As threads conseguiram produzir essa influência sem mover o corte nem comunicar por mensagens: o `swap` torna acessível a folha inteira da fase anterior.

**O que aconteceria se T0 começasse cedo demais?**

Se ela usasse B para calcular `(2,2)` depois de escrever suas próprias seis saídas 9 mas antes das três da linha 3, poderia ler seis noves e três zeros e obter 6 em vez de 9.

Esse número não é uma previsão de comportamento de um programa com corrida; é um desenho das dependências que a antecipação violaria. Basta mostrar **um** valor necessário ainda indisponível para demonstrar que esse avanço não é autorizado. No fonte real, `swap` vem depois da construção combinada. T0 que chega antes não ganha permissão para alterar os buffers enquanto T1 ainda usa A e B no passe um.[^13]

Tente a pergunta inversa: “E a linha 1, que só precisa de valores já escritos por T0 ou da moldura, não poderia avançar?” Em um grafo matemático de dependências, algumas saídas podem ter seus predecessores disponíveis antes de outras.

Mas o programa não mantém versões independentes de cada linha. Ele **inverte os papéis dos dois vetores inteiros**: `a` deve designar a mesma imagem para todos os centros do passe. A existência de um centro que em tese poderia avançar não elimina a dependência da linha 2 nem muda a semântica de `parallel for`. Com o encontro entre fases, sabemos exatamente a que passe pertence cada leitura.

---

### 3.8 Barreiras, visibilidade e o que significa terminar

**O encontro autoriza a troca de buffers.** Não calcula valores nem faz média entre caches. Ela delimita um ponto em que todos os participantes necessários devem ter chegado para poder prosseguir e dá as garantias de sincronização de memória aplicáveis.

Para o cálculo da imagem, a propriedade relevante pode ser expressa sem vocabulário de implementação: quando o fluxo externo encontra `a.swap(b)`, nenhuma escrita de um pixel daquele passe pela equipe continua pendente no sentido do modelo de execução.

Depois da troca e do início da próxima região, leituras do novo `a` encontram os resultados da fase anterior. Isso permite que threads distintas escrevam e leiam o mesmo pixel em momentos diferentes, com a ordem entre esses momentos estabelecida.[^10][^13]

Qual é a diferença entre “terminar minha parte”, “terminar de distribuir iterações” e “terminar a região”?

Receber a última linha a executar não é terminar essa linha. Terminar a última linha de uma integrante não é terminar as linhas de todas as demais. O fim lógico da região combinada tem uma garantia que nenhum desses acontecimentos individuais fornece.

No exemplo anterior, “T0 terminou” é uma informação local; “a folha B representa o primeiro passe” é uma informação sobre a fase inteira. Confundir as duas é como registrar o tempo de uma corrida por equipes quando o primeiro participante cruza a linha de chegada, embora ainda falte o resultado de outro para completar a equipe.

É tentador procurar no texto um `#pragma omp barrier` explícito, não encontrá-lo e concluir que o programa não espera. A norma descreve tanto barreiras explícitas quanto as implícitas das construções. Para ler este arquivo, interessa o comportamento da construção combinada; não é necessário nem correto deduzir quantas instruções de espera física o compilador gerou.

Uma implementação pode evitar sincronizações redundantes e ainda obedecer ao encontro antes do código externo. Do mesmo modo, não há uma segunda barreira pelo simples fato de se fecharem duas chaves de laços aninhados. A linha divisória semanticamente significativa está entre o fim do trabalho distribuído e a troca dos vetores.[^11][^13]

`nowait` aparece na especificação como modo de suprimir a barreira implícita de certas construções de trabalho compartilhado. No `parallel for` combinado do seminário **não há essa cláusula**; em OpenMP 4.5 ela não é uma maneira válida de transformar `parallel for` combinado numa equipe que continue em execução depois do bloco.

E suprimir uma barreira de um `for` hipotético dentro de uma região maior também não daria visibilidade mágica de dados ainda não produzidos. Para defender o código basta dizer quem precisa ler a linha, de qual passe ela vem e qual encontro garante que está pronta. Isso evita apresentar como sugestão de otimização uma alteração que romperia justamente o contrato temporal da imagem.[^10][^11]

Pense nas próprias trocas de papel como modificações compartilhadas. Durante o stencil `a` e `b` são objetos cujos metadados permitem localizar os elementos. `swap` altera qual bloco pertence a cada objeto.

Não se trata apenas de proteger a última escrita de pixel da T1 contra a primeira leitura da T0: ninguém deve começar a trocar os objetos enquanto alguém ainda calcula endereços com base neles. No desenho real o fluxo que continua após a região faz **uma** troca.

Se cada integrante executasse a troca por ter acabado seu subconjunto, duas threads poderiam inclusive desfazer logicamente uma troca com outra, além de concorrer sobre os próprios objetos. Por isso a resposta “colocaria um `atomic` no pixel de fronteira” nem sequer descreve todo o conjunto de dependências em jogo.

Há dois sentidos diferentes da palavra coerência que merecem ser mantidos separados na fala. A coerência de cache é um mecanismo do hardware para cópias de linhas de memória; saber que existe não torna bem definida uma sequência de acessos concorrentes em C++ ou OpenMP. A consistência exigida pelo algoritmo é que uma janela inteira corresponda a um único instante discreto da filtragem.

Ela resulta da escolha de dois buffers e do fim de fase. A barreira não precisa mandar explicitamente toda a imagem à DRAM para garantir essa propriedade. A norma define o que as threads podem observar; as transferências concretas entre caches e memória são questão de implementação. Não derive o número de bytes transferidos de uma palavra como *flush*.[^10][^13][^18]

---

### 3.9 Quando uma soma é local e quando é uma redução?

**O destino da soma decide se há redução:** uma soma para cada pixel é diferente de uma soma para toda a imagem. [L35](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L30-L38) acumula valores da vizinhança em um `float`. [L50](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L47-L53) acumula a imagem pronta em um `double`. O símbolo `+=` não determina se precisamos de redução paralela.

A pergunta correta é: **quais iterações que poderiam correr simultaneamente têm de entregar parcelas a um mesmo destino?** Na primeira soma cada destino final é um pixel, e todas as suas nove parcelas são processadas na execução responsável por aquele centro.

Na segunda existe um único resumo da imagem inteira, mas o laço que o calcula é serial. Nenhuma das duas linhas é uma atualização concorrente de um contador global no programa apresentado.

A norma oferece `reduction(+:v)` quando valores privados devem ser combinados pela operação indicada em um valor final. Isso seria uma comparação pertinente se a pergunta fosse como distribuir a soma final por partes mantendo um único escalar agregado.

Não é assim que a imagem é formada. Se tentássemos representar o cálculo de todo o stencil por uma única soma global, perderíamos as coordenadas de saída. Ter uma soma total não permitiria reconstruir a imagem que será entrada do passe seguinte.

A pergunta sobre redução testa se o aluno reconhece o *formato do resultado*: um campo de saídas com um responsável por posição é diferente de um escalar que combina contribuições de todas as posições.[^19]

Um exemplo em papel torna isso visível. Considere dois centros internos, um com média 10 e o outro com média 20. O vetor de saídas contém dois dados: 10 em uma posição e 20 em outra.

A soma 30 não permite distinguir essa situação daquela em que os valores são 12 e 18, e muito menos da situação em que se trocaram as posições de 10 e 20. O próximo passe teria leituras diferentes nos três casos.

Portanto, substituir a organização “várias saídas distintas” por “todos contribuem para o mesmo total” não é uma simples escolha de sincronização. O `checksum` no final tem uma função deliberadamente mais modesta: dá um número para comparar execuções sem exibir milhões de intensidades.

O que aconteceria com uma redução de ponto flutuante concebida somente para o checksum?

Em aritmética real a ordem das adições de um conjunto finito de números não muda a soma. Em aritmética de precisão finita há arredondamento nas somas intermediárias; combinar duas somas parciais não é necessariamente o mesmo que visitar todos os pixels na ordem original.

Uma redução especifica como combinar valores de modo matematicamente apropriado, mas não garante a mesma árvore de adições de um `for` serial. O fonte aqui mantém o laço de checksum depois do cronômetro e no mesmo percurso linear. Por isso essa questão de ordem do checksum é uma comparação conceitual, não uma alegação de que a curva medida contém custo de uma redução OpenMP.[^19]

`critical` e `atomic` também respondem a problemas diferentes. `critical` limita o acesso concorrente a uma região crítica correspondente; `atomic` restringe uma operação de memória compatível sobre o local indicado. Proteger a atribuição de **cada** `b[index]` com exclusão mútua estabeleceria uma ordem desnecessária entre escritas cujo resultado não depende umas das outras. Permitir a escrita em endereços distintos sem cadeado é precisamente o benefício de decompor o domínio por destino.

Se um endereço fosse acidentalmente atribuído a duas iterações diferentes, tornar a última atribuição indivisível não provaria que todas as posições necessárias foram cobertas nem que se escolheu o valor correto. Exclusão não substitui a demonstração de propriedade de saída.[^13]

**Pergunta de aprofundamento.** Poderíamos dar a cada thread uma cópia completa do vetor `b` para evitar corridas? Isso introduziria múltiplas saídas parciais que depois teriam de ser reunidas; a quantidade de armazenamento dependeria do número de threads.

Como apenas certas linhas de cada cópia seriam válidas, reuni-las seria uma operação de seleção por coordenadas, não uma redução de todos os pixels por soma. No código real basta alocar dois vetores uma única vez e escrever nas parcelas disjuntas do vetor de saída.

É a geometria do problema que torna suficiente essa configuração. Num problema em que várias entradas depositassem simultaneamente contribuições na mesma posição de saída, a análise seria outra. Aqui cada iteração **busca** nove vizinhos para formar a sua própria saída.

---

### 3.10 Propriedade de saída versus dispersão de contribuições

Uma segunda forma de ver a ausência de corrida é inverter mentalmente a pergunta do algoritmo. Hoje a pergunta é “para *esta saída*, quais entradas devo buscar?”. A iteração fixa primeiro `(y,x)`, inicializa `s`, coleta valores vizinhos e grava uma vez.

Podemos representar uma saída por uma seta grossa que entra em `b` depois de nove setas finas vindas de `a`. Nenhuma outra seta grossa termina nessa mesma posição. Em matemática, porém, é igualmente possível dizer “*esta entrada* participa de quais saídas?”. Um valor interno pode participar de até nove posições filtradas.

Se o programa fosse organizado para empurrar essas nove contribuições a partir de cada entrada, as setas que chegam a uma saída viriam de iterações potencialmente atribuídas a threads distintas.[^2][^13]

Essas são duas maneiras de percorrer a mesma relação de vizinhança, não duas interpretações equivalentes para fins de sincronização. Na primeira forma, chamada aqui de **coleta por destino**, uma única iteração consegue concluir o pixel sem coordenação com outras iterações do passe.

Na segunda, a dispersão por origem exigiria alguma estratégia para combinar as parcelas que chegam ao mesmo destino. A fronteira entre pixels internos e moldura continuaria precisando de regras: nem toda entrada teria nove saídas internas.

Não há razão para implementar essa alternativa na defesa; ela serve para revelar por que a escolha do índice externo e de quem “é dono” de cada soma constitui uma decisão real de paralelização.

Faça a comparação para o centro brilhante do exemplo de duas threads. Se o 81 fosse lido uma vez e disperso por suas nove saídas, pareceria que só a thread dona da entrada 81 trabalha.

Mas a maioria das imagens tem diversos valores não nulos cujas vizinhanças se cruzam. Para construir uma saída regular seria preciso somar o que cada vizinho mandou. Na coleta de fato implementada, as duas threads executam exatamente a mesma conta para cada saída; uma delas pode ler o 81 repetidas vezes em janelas diferentes.

Como essas leituras não modificam o valor, não exigem uma atualização compartilhada por parcela. O custo muda de coordenação por escrita para acessos de leitura com potencial de reúso. Este argumento liga diretamente a matemática do kernel à primitiva de sincronização que não precisamos usar.

**Por que não paralelizar `dy` e `dx` primeiro?** Um centro tem nove termos; a imagem tem aproximadamente `N²` centros. Se a divisão principal incidisse sobre as nove parcelas, seria preciso combinar valores intermediários para obter cada pixel, potencialmente com pouco trabalho entre duas combinações seguidas.

Ao dividir as linhas, uma thread pode calcular milhares de somas completas sem comunicar resultados parciais do mesmo centro. A ordem de adição dentro do centro continua fácil de relacionar à do [baseline L31–35](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L31-L35).

Já a concorrência SIMD entre centros preserva a separação das somas. O ganho não vem de tentar paralelizar toda dependência que vemos, mas de escolher o nível que já oferece muitas iterações independentes e uma saída suficiente para cada uma.

Do ponto de vista da prova, escreva `W(y,x)={b[y*N+x]}` para o conjunto de escritas, e `R(y,x)` para as nove posições de `a`. Para centros distintos, `W₁` e `W₂` são disjuntos; `W₁` também não intersecta `R₂` durante um passe, porque os vetores são distintos.

Já `R₁` e `R₂` podem ter interseção grande. O único cruzamento relevante entre escrita e leitura aparece quando muda a fase: uma posição que estava em `W` vira parte de `R` após a troca.

Essa pequena notação fornece um roteiro para responder a perguntas que mudam o valor de `N` ou o número de threads. Não precisamos simular todas as atribuições de linhas para demonstrar independência dentro do passe; basta mostrar a disjunção dos conjuntos pertinentes.[^10][^16]

---

### 3.11 Localidade: contar endereços antes de falar de banda

**Duas janelas vizinhas fazem 18 leituras no código, mas consultam só 12 posições distintas.** Para chegar a esse número, separe *referências a elementos*, *endereços distintos* e *transferências físicas de memória*.

Percorra uma linha de saída em ordem crescente de `x`, como na [L28](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L25-L38). As três leituras relativas a uma mesma linha de vizinhos são contíguas porque o índice varia de uma unidade quando `dx` aumenta. Quando `dy` aumenta uma unidade mantendo `dx`, o salto é de `N` elementos, pois passamos para a linha seguinte.

Essa combinação de percursos é diferente de escolher posições aleatórias na imagem. O compilador e o hardware podem aproveitar regularidade; para discutir desempenho com rigor, entretanto, a primeira coisa que sabemos com certeza é a sequência lógica de índices expressa no C++, não o número de acessos que chegaram à DRAM.[^18]

Quantas leituras distintas podem satisfazer uma sequência de saídas próximas?

Para um centro, há nove posições. Para dois centros horizontalmente adjacentes, as janelas juntas cobrem um retângulo de três linhas por quatro colunas, ou doze posições, apesar de haver dezoito referências no cálculo de fonte. Para `k` centros consecutivos internos, a união tem três linhas por `k+2` colunas, total `3(k+2)` posições.

Quando `k=10`, são 36 endereços de entrada para 90 contribuições lógicas. Isso é um limite geométrico de reúso, não a garantia de que cada um dos 36 valores chegou à unidade de cálculo uma única vez. O que permanece em cache ou em registradores depende da máquina e da sequência de instruções.

Agora mova a janela de uma linha inteira de centros para a linha de centros seguinte. Duas das três linhas de entrada voltam a aparecer; a linha inferior que não participava entra pela primeira vez naquele percurso.

Se uma thread recebe um bloco contíguo de várias linhas, pode voltar a usar parte dos dados que acabou de ler: as vizinhanças se sobrepõem. Ao mesmo tempo, todos os blocos avançam sobre o mesmo espaço de endereços.

O fato de duas threads lerem uma mesma linha na vizinhança de um corte não exige comunicação explícita como acontece em MPI; pode, porém, influir no uso das caches. Dizer “não há mensagens no código OpenMP” é correto. Dizer “não há movimentação de dados” é incorreto.[^10][^18]

Um teste mental de unidade evita uma conclusão exagerada. Em uma máquina com `float` de quatro bytes, multiplicar nove leituras e uma escrita por quatro dá quarenta bytes de *referências de elementos por centro* se cada operação fosse contada isoladamente.

Não se trata de quarenta bytes de tráfego obrigatório na DRAM por pixel. Uma linha cacheada pode servir a várias dessas referências, e a granularidade de uma transferência física pode ser de uma linha de cache inteira. Contadores de hardware mediriam eventos físicos específicos; o programa mede tempo decorrido.

Quando associamos a queda de eficiência a um possível limite de banda, devemos indicar qual nível de evidência temos: conhecemos o padrão de acesso pela expressão de índice, mas não medimos o volume real de tráfego por esse cálculo.[^3][^18]

O `swap` merece atenção também sob o prisma do tráfego. Trocar os papéis de dois vetores já construídos não consiste em varrer `N²` elementos copiando cada pixel.

Se consistisse, haveria uma passagem serial completa extra entre todos os passes. O algoritmo preserva o estado anterior mantendo dois blocos alocados e alternando qual é a fonte; paga o espaço dos dois blocos e a necessidade de sincronizar, sem pagar uma cópia elemento a elemento para cada troca.

Para a memória de trabalho, `2N²` floats descrevem o armazenamento principal da imagem em OpenMP independentemente do tamanho da equipe. Isso não inclui toda a memória usada pelo processo e pelo runtime, mas é a parcela a que se chega lendo [L12–13](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L12-L13).

---

### 3.12 Falso compartilhamento sem corrida: um endereço concreto

Um sistema pode manter coerência de cache em unidades maiores do que um `float`. Chame essa unidade de linha de cache. Se duas threads modificam elementos diferentes que por acaso ficam na mesma linha de cache, é possível que o mecanismo de coerência provoque tráfego entre núcleos.

O nome *false sharing* expressa o contraste: o hardware percebe disputa sobre uma unidade física compartilhada, mas o algoritmo não usa o mesmo valor como destino de duas escritas. A figura conceitual não depende de supor que o hardware tenha uma linha de determinado tamanho; podemos escolher tamanhos hipotéticos e conferir onde estaria uma fronteira relevante.[^18]

Suponha, para uma conta, linhas de cache de 64 bytes, `float` de quatro bytes e o primeiro elemento de B alinhado ao início de uma linha desse tamanho. A linha de cache que contém o índice 0 também contém os índices 1 até 15.

Se `N=6` e uma divisão colocar a linha global 1 em T0 e a 2 em T1, as saídas internas da linha 1 têm índices 7–10; as da linha 2 têm índices 13–16. As posições 7 e 13 são distintas e pertencem a centros diferentes, portanto não há corrida entre suas escritas.

Sob as hipóteses do exemplo ficam na mesma linha de cache. Se as duas threads estiverem em núcleos com caches privadas e as escritas se intercalarem, podem provocar transferências de propriedade dessa linha. Nada no raciocínio prevê um pixel incorreto.

Mude uma hipótese. Com largura 16, nas mesmas condições de alinhamento, cada linha da imagem ocupa exatamente uma linha de cache. Se cada thread recebe linhas diferentes, as escritas em seus interiores ficam separadas também nesse nível particular.

Mude o alinhamento do vetor e as fronteiras físicas podem voltar a cortar linhas lógicas. Para imagens grandes e blocos contíguos de linhas, a maior parte das escritas de cada thread ocorre longe das junções entre blocos; o caso de possível interferência se concentra nas bordas entre regiões de escrita.

Por isso uma explicação de saturação que declare “necessariamente é false sharing” com base apenas na presença de `shared(b)` não segue das premissas. Ser compartilhado no programa e provocar falso compartilhamento numa execução física não são a mesma propriedade.

Compare com um caso de compartilhamento **verdadeiro de dados**. Ao calcular a saída no segundo passe, T0 pode ler um pixel escrito por T1 no primeiro. Trata-se do mesmo valor lógico, que precisa chegar a um consumidor. A ordem de fases garante que a leitura vem depois da escrita.

Essa comunicação através da memória compartilhada pode exigir movimentação real entre caches, mas não se chama falsa simplesmente porque tem custo. Há uso produtivo do valor de outra thread.

Já as duas escritas a elementos distintos e vizinhos da mesma linha física ilustram um custo possível **sem** que uma thread queira consumir o valor da outra. O código permite distinguir a dependência verdadeira por coordenadas e por passe; a ocorrência física e o custo do segundo fenômeno dependem de evidências adicionais.[^10][^18]

---

### 3.13 Do pedido de quatro threads à unidade que realmente trabalha

Considere `OMP_NUM_THREADS=4` diante do binário C++. A variável de ambiente fornece ao runtime um pedido de tamanho de equipe para as regiões pertinentes. A construção do seminário não tem cláusula `num_threads(...)`; a determinação do tamanho depende também do contexto de execução e dos limites da implementação.

Convém distinguir três números:

- **Pedido:** quantas threads foram solicitadas antes de iniciar o programa.
- **Equipe:** quantas participam daquela região paralela.
- **Núcleos físicos:** em quantos núcleos o sistema pode agendar o trabalho.

Mesmo quando todos coincidem numa demonstração usual de laboratório, nenhum deles é definido pelo tamanho da janela. Quatro threads trabalhando numa vizinhança de nove pontos não deixam cinco parcelas sem responsável. Cada saída continua recebendo as nove parcelas da iteração que lhe pertence.[^10][^15]

Veja [o cabeçalho e o corpo completo do programa](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L5-L53). Há uma só região paralela no texto e ela é encontrada a cada passe.

O nome `OMP_NUM_THREADS` não aparece numa expressão C++ desse arquivo, e isso é esperado: ele não precisa chamar uma rotina para obter o valor e fazer por conta própria os intervalos de `y`. Outra consequência é que a [impressão da L53](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L44-L53) informa `N`, passes, checksum e tempo, não o número de threads efetivamente observadas dentro da região.

Se o professor apontar para essa linha e perguntar onde está o quatro, mostre a forma de execução, não uma coluna inexistente do `printf`. Uma observação do tamanho da equipe, caso existisse, teria significado no contexto de uma região; este programa expressa trabalho distribuído sem precisar conhecer a identidade individual dos executores.

É fácil confundir duas coisas em inglês que se chamam *dynamic*. O ajuste dinâmico do tamanho de equipe trata de quantas threads irão trabalhar. O escalonamento dinâmico de um laço trata de como entregar blocos de iterações **à equipe que existe**. Permitir ou proibir o primeiro não converte `schedule(static)` em `schedule(dynamic)`.

Da mesma maneira, a configuração `OMP_SCHEDULE` é relevante para o tipo `runtime` de escalonamento de laço; não substitui o `static` escrito na [L24](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L24). Para explicar a forma da curva do seminário, convém usar o parâmetro realmente variado, a quantidade pedida de threads, e a política realmente constante, a distribuição estática de linhas.[^11][^15]

Um exemplo separa atribuição lógica e localização física. Digamos que T0 receba as linhas 1 e 2 e T1 receba 3 e 4. Esse desenho descreve quais instruções cada integrante executará no nível da região.

Ele não especifica por si só se T0 foi executada no núcleo de número zero ou se o sistema operacional a migrou. A designação lógica continua fazendo sentido enquanto política de programação mesmo se as duas threads acabarem disputando o mesmo núcleo.

O resultado algorítmico pode continuar o mesmo e o tempo mudar bastante. A diretiva não é um mecanismo que reserva recursos físicos suficientes para assegurar aceleração; é uma descrição do trabalho que pode ser feito em paralelo quando os recursos estão disponíveis.

Outro erro frequente é multiplicar o número de threads por `P` e interpretar o produto como número de processadores simultâneos. Com trinta passes e quatro integrantes por equipe há trinta encontros sucessivos com regiões de quatro integrantes no nosso exemplo, não uma equipe instantânea de cento e vinte.

A mesma posição de saída em passes consecutivos não pode ser calculada por uma sequência independente de equipes lançadas todas de uma vez. No primeiro passe ela precisa do estado inicial, no segundo precisa da primeira imagem filtrada.

Assim, criar mais espaço para trabalho simultâneo dentro de um passe e aumentar o número de passes têm efeitos fundamentalmente diferentes na linha do tempo, embora ambos aumentem a quantidade de atividade no programa.

---

### 3.14 Faça um balanço de trabalho por thread antes de prever speedup

**Dividir o trabalho muda quem calcula cada centro; o divisor da média continua sendo nove.** Tome `N=10`, `P=3` e quatro threads com divisão estática igualmente repartida:

1. **Por imagem:** oito linhas internas × oito centros × três passes = 192 resultados gravados.
2. **Por thread e por passe:** duas linhas × oito centros = 16 centros, ou 144 contribuições.
3. **Pela equipe, nos três passes:** `192×9 = 1728` contribuições.

O conjunto repartido é o dos centros, não o dos pesos da janela. Esse balanço distingue acelerar a execução de reduzir a quantidade de cálculo definida pelo problema.[^11]

Se houver três threads, oito linhas já não se dividem em três parcelas iguais. Considere o desenho possível `3,3,2` linhas. O mais demorado bloco, em um modelo de tempo exatamente proporcional ao número de linhas e sem outros custos, ocupa três tempos de linha até o encontro; a referência gastaria oito.

Isso dá speedup ideal **nesse desenho discreto** de `8/3`, cerca de 2,67, não de três. A eficiência resultante, aproximadamente 89%, pode ficar abaixo de um mesmo sem custo de criação, cache ou contenção: só a indivisibilidade da unidade atribuída já explica a diferença.

O exemplo não mede o laboratório; localiza uma hipótese a conferir quando o tamanho for pequeno. Para `N` grande e poucos participantes, o custo relativo de uma única linha desbalanceada tende a encolher.

Faça agora o caso extremo `N=5, q=8`. Há nove centros internos, mas só três iterações distribuíveis do laço de `y`. Mesmo que o runtime forme a equipe solicitada inteira, no máximo três integrantes diferentes podem receber linhas com trabalho útil nesse passe. Cada uma ainda pode explorar o `simd` de colunas, mas isso não entrega linhas às integrantes sem iteração.

A conclusão “há mais pixels que threads, logo todas executarão centros” seria válida somente se o objeto de escalonamento fossem centros individuais, o que exigiria outra organização dos laços. A associação sintática do `for` a `y` não é formalidade de compilador: ela determina concretamente a granularidade em que se pode aproveitar a equipe.[^10][^11][^17]

Em uma imagem grande o raciocínio muda de escala. Para `N=2048`, há 2046 linhas úteis; com quatro integrantes há centenas de linhas por integrante. Cada linha contém 2046 pixels e cada pixel acumula nove amostras. A fração de trabalho que pode depender da distribuição de uma linha adicional é pequena em comparação com os casos de lado cinco ou dez.

Se uma curva dessa imagem se afasta substancialmente da reta ideal, a explicação “2046 não divide por quatro” isoladamente é fraca. Isso não descarta desequilíbrio na duração real das execuções, mas indica qual ordem de grandeza a simples contagem de linhas pode ou não justificar. O cálculo de guardanapo restringe as hipóteses sem pretender substituir uma medição.

Por fim, as linhas externas não são tarefas de custo zero entregues a alguém no `parallel for`. Elas já foram excluídas pelos limites do laço antes de se formar a lista de iterações lógicas.

Isso importa ao comparar com MPI: lá a partição inclui as linhas físicas extremas e se usa `continue` dentro do processamento local. No OpenMP a equipe recebe apenas linhas internas.

Se tentarmos transferir mecanicamente a tabela de repartição por ranks para a equipe, chegaremos a conclusões erradas sobre quem “perde tempo com a primeira linha”. A comparação correta mantém o mesmo domínio de resultados, mas lê **em qual nível** cada arquivo remove a moldura do conjunto de saídas a atualizar.[^11]

---

### 3.15 Onde começa e termina o tempo de OpenMP?

**O relógio inclui o custo das regiões OpenMP dentro dos passes.** Siga [L9–24](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L9-L24) e [L38–53](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L38-L53) na ordem:

1. **Antes de `start`:** alocar os vetores e preencher a entrada.
2. **De `start` a `end`:** distribuir as linhas em cada região, calcular as médias, esperar o fim da equipe, voltar ao fluxo externo e trocar os buffers.
3. **Depois de `end`:** calcular o checksum e imprimir.

A diferença `end-start` é convertida para `std::chrono::duration<double>` e impressa em segundos. Iniciar o executável desde o shell e escrever a linha de saída ficam fora de `diff.count()`; não há leitura de arquivo nesse problema.[^10][^11]

É um erro de interpretação olhar para o tempo do OpenMP com uma thread e tratá-lo automaticamente como `T1` do projeto. O denominador de `S(q)` é o tempo da configuração paralela escolhida; o numerador usado no [CSV de métricas](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L1-L12) é a mediana do **baseline** para os mesmos `N` e passes.

A execução OpenMP com uma thread invoca o seu próprio binário, com o seu laço e diretivas. É uma comparação interessante de overhead e de diferenças de código gerado, mas não é o valor por definição idêntico ao numerador.

Para `N=2048`, o CSV dá cerca de 0,440 s no baseline e 0,448 s com uma thread OpenMP. O ponto de uma thread está próximo de um no gráfico de speedup, mas o cálculo não o força a ser exatamente um.[^20]

O número de passes multiplica tanto uma parcela de trabalho quanto certas parcelas de coordenação. Suponha que cada passe tenha um tempo de cálculo repartível e uma pequena despesa fixa para a equipe se encontrar e trocar os buffers. Repetir o mesmo passe trinta vezes repete as duas parcelas, não apenas a primeira.

Nesse modelo, aumentar o número de passes não dilui automaticamente a despesa **por passe**. Pode diluir um custo inicial que só acontece no começo da região cronometrada, se houver, mas isso é outra hipótese. A localização da diretiva dentro do laço em `p` permite argumentar sobre a frequência com que um mecanismo aparece. Não fornece por si só o custo desse mecanismo em milissegundos.

Suponha uma equipe com quatro threads em que os quatro blocos de um passe levassem, num desenho hipotético, 10, 11, 12 e 20 milissegundos. As três primeiras podem aguardar a última antes da troca.

Somar as durações, 53 milissegundos, descreveria trabalho acumulado dessas medições, não o tempo decorrido entre a entrada e a saída da fase se os blocos começaram juntos e se sobrepuseram. Uma aproximação desse intervalo seria o mais lento, vinte milissegundos, mais as despesas comuns.

Também não é adequado somar todos os tempos de espera como um custo serial adicional ao máximo se eles se passaram simultaneamente. O código OpenMP do seminário não mede cada bloco em separado; ele registra o intervalo externo, que já incorpora os efeitos de espera na duração observada.

Por que então usar medianas? Imagine duas medições válidas de uma mesma configuração em que uma sofre uma pausa do sistema. Tratar o menor tempo de uma versão como representativo e a média de outra pode distorcer a comparação.

Um protocolo comum fixa entrada, passes, ambiente e método de resumo e define previamente um aquecimento a descartar. No caso de duas medições válidas, a mediana numérica das duas é a média dos dois valores centrais, portanto ainda é sensível a uma amostra atípica; não se torna uma estimativa robusta só por chamar-se mediana.

Para sustentar uma explicação em sala, diga qual comparação foi feita e qual intervalo as marcas representam. O gráfico resume os tempos; não mede diretamente minutos de espera, número de falhas de cache ou trabalho por lane.[^20]

---

### 3.16 Ler a curva mantendo uma grandeza fixa de cada vez

**Fixe a entrada antes de ler a curva.** Para `N=2048` e 30 passes, o [baseline](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L3) de desenvolvimento fornece a mesma referência de 0,4403 s em cada divisão:

| Threads | Mediana (s) | Speedup aproximado |
| ---: | ---: | ---: |
| [2](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L9) | 0,2303 | `0,4403/0,2303 ≈ 1,91` |
| [4](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L12) | 0,1308 | `0,4403/0,1308 ≈ 3,37` |
| [8](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L15) | 0,0908 | `0,4403/0,0908 ≈ 4,85` |

A mesma quantidade de pixels foi atualizada e o tempo diminuiu a cada ponto. Essa conclusão não exige supor ganho linear nem conhecer uma latência específica do processador.[^20]

Agora troque a pergunta: quanto rendeu **duplicar** o pedido de quatro para oito? A resposta não é “4,85 vezes”. Esse valor compara oito com o baseline. A razão entre as duas configurações OpenMP é `0,1308/0,0908`, aproximadamente 1,44.

Em outras palavras, a duplicação reduziu o tempo em cerca de 31%, não pela metade. Cada razão responde a uma comparação bem definida; usar a que tem o número mais vistoso sem explicitar o denominador deixa a fala enganosa.

Para obter a eficiência do ponto de oito usa-se `4,85/8`, cerca de 61%; no ponto de quatro, `3,37/4`, cerca de 84%. Assim melhora o tempo **e** diminui a eficiência relativa. As duas frases são compatíveis porque uma pergunta pelo relógio e outra pelo ganho por recurso pedido.

Podemos inferir a fração de tempo efetivamente serial só desses dois pontos?

Se impusermos um modelo de Amdahl sem overhead que não esteja previsto na fórmula, obteremos uma fração aparente que absorve qualquer desvio do ideal. Esse desvio pode incluir, por exemplo, diferenças de custo por centro quando cresce a concorrência pelas caches e pela memória. Esperar pelo fim do bloco mais lento também aumenta o tempo observado sem converter todos os pixels em instruções seriais.

Portanto a curva é evidência de **quanto** acelerou naquelas configurações; a estrutura de [L22–41](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L22-L41) localiza mecanismos que podem explicar a diferença. Para transformar um deles na causa predominante seria necessário distinguir suas contribuições, algo que `diff.count()` sozinho não faz.[^3][^18]

Por que não comparar o menor tempo de `N=1024` com o menor de `N=4096` para extrair o ganho entre duas equipes?

Nesse quociente estariam variando o volume de trabalho por passe e a quantidade de recursos. Um tempo absoluto pode até aumentar quando o número de threads aumenta se a imagem crescer suficientemente; isso não diz que a versão paralela piorou para o mesmo problema. Na escala forte, mantenha uma curva de tamanho fixo.

Na fraca, explicite como cresce `N` com `q` e use a definição apropriada de tempo relativo. Para o stencil, a aproximação relevante é `N²/q`, não `N/q`, porque estamos distribuindo o trabalho de um domínio quadrado. Em nenhuma leitura o número de passes deve variar de modo implícito.

---

### 3.17 Defesa por contrafactuais: qual linha sustenta a resposta?

> Se `a` e `b` fossem o mesmo bloco, proteger cada escrita resolveria?

Não bastaria. Um centro posterior poderia ler uma intensidade do passe novo no lugar da antiga mesmo que a escrita inteira fosse indivisível. Para a imagem de impulso, isso permitiria que a influência alcançasse um segundo vizinho já durante a mesma varredura, em vez de só no próximo passe.

O requisito não é apenas que leituras vejam valores inteiros de `float` sem se partir; é que todas as nove leituras do centro venham do **mesmo estado temporal**. Mostre a criação de dois vetores em [L12–13](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L12-L13) e depois a escrita exclusiva em `b` em [L38](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L35-L41). A separação de estados tem papel algorítmico, além do papel de evitar conflito físico de acesso.[^10][^13]

> Se duas threads trocassem de conjunto de linhas entre passes, o pixel mudaria?

O argumento de correção não precisa de afinidade permanente entre uma linha e uma thread: precisa que cada célula seja calculada exatamente uma vez no passe e que o estado anterior inteiro esteja disponível antes de ser usado.

A distribuição estática descreve uma política para o laço encontrado, mas não se deve guardar um resultado necessário ao passe seguinte *apenas* em uma variável privada de uma integrante e presumir que a mesma integrante o recuperará. O programa efetivamente escreve no vetor compartilhado e conclui a região.

Assim uma leitora diferente pode consumir uma posição que outra escreveu, respeitando o encontro entre as fases. Desempenho de cache e correção do resultado têm exigências distintas.[^11][^16][^13]

> Se o professor escolher uma coluna de moldura, quem é sua thread responsável?

Durante a convolução nenhuma iteração escreve aquela coluna. O fato de a linha `y` ter sido atribuída a T0 não faz a thread gravar `x=0` ou `x=N−1`. Os limites da [L28](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L25-L31) continuam válidos em cada linha atribuída. Uma célula na coluna 0 pode, no entanto, ser lida para calcular a saída da coluna 1.

Para responder corretamente, especifique se “responsável” quer dizer autora da intensidade inicial, escritora de uma saída ou consumidora de uma leitura. A inicialização foi feita antes da equipe, a moldura não é sobrescrita dentro dos passes e os centros internos podem ler seus valores. Uma única posição tem esses três papéis em momentos distintos.

**Resposta completa para a abertura do intensivo.** Duas threads podem precisar dos mesmos valores porque suas janelas se cruzam, mas cruzam-se no vetor que está sendo lido. O conjunto de destinos é particionado pelo laço de linhas; cada iteração de coluna inicializa a própria soma e grava uma posição exclusiva.

Ao fim da região, a equipe completou a imagem interior e o fluxo externo pode trocar os buffers. Só a partir daí a posição escrita por uma thread se torna entrada de outra no próximo passe.

Isso localiza o custo necessário de ordenar fases sem introduzir exclusão mútua a cada acesso. Aponte as duas diretivas, a declaração do acumulador e o `swap`: as quatro juntas sustentam a explicação do paralelismo em memória compartilhada feito **neste** arquivo.[^10][^11][^17][^13]

---

### 3.18 O que se ganha com a próxima thread? Uma leitura marginal

Nem toda pergunta de desempenho começa no baseline. Um integrante pode ter de escolher, olhando as curvas, se passar de duas a quatro threads trouxe um benefício semelhante ao de passar de quatro a oito. Reserve duas colunas no papel: **tempo poupado** e **razão entre tempos**.

Para o exemplo de `N=2048`, passar de duas a quatro reduziu a mediana de aproximadamente 0,2303 s para 0,1308 s, economia de cerca de 0,0996 s e razão de 1,76. Passar de quatro a oito reduziu-a de 0,1308 s para 0,0908 s, economia de aproximadamente 0,0400 s e razão de 1,44.

Ambas as duplicações aceleraram, mas a economia absoluta e a relativa não são a mesma pergunta. É possível acrescentar outra coluna, `S/q`, se o professor perguntar quanto rendeu o conjunto de recursos em relação ao referencial serial.[^20]

Se usamos o tempo com uma única thread como referência **alternativa**, o numerador do quociente passa de 0,4403 s a cerca de 0,4476 s. Essa razão ajuda a estudar o escalonamento *dentro da mesma versão OpenMP*. Ela não deve ser colocada silenciosamente na coluna de speedup contra o baseline.

O custo do suporte de execução e as oportunidades de compilação já estavam presentes na configuração de uma thread. Dizer qual é a pergunta e qual é o numerador costuma ser mais instrutivo que apresentar um quociente com cinco casas decimais.

Isso vale também se em um tamanho uma versão paralela com uma thread for ligeiramente mais rápida que o sequencial: não foi obtida uma “fração extra de thread”; foram comparadas execuções de binários diferentes.

Outra questão é como ler um ponto que não chega exatamente à razão pedida. No [ponto OpenMP com duas threads e `N=4096`](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L10), a razão medida é cerca de 1,90 e a eficiência, 0,95. O valor não é 2 porque o quociente usa a mediana do baseline como referência, e não o tempo da própria versão com uma thread.

“As duas threads trabalharam 95% do tempo cada” não é uma interpretação dessa métrica. Um modelo ideal linear supõe um custo por unidade de trabalho que não muda com os recursos, além de uma referência sem diferenças de compilação e de condições de medição.

Os dados reais não são obrigados a satisfazer essas hipóteses exatamente. Variação entre amostras e efeitos de memória são explicações possíveis; esse único ponto não permite escolher qual ocorreu. O mais seguro é ler o valor registrado, indicar o referencial e comparar a tendência entre configurações da mesma entrada.[^3][^18][^20]

Por último, ligue o pedido à documentação: [o protocolo de perfilamento prepara `OMP_NUM_THREADS`, `OMP_DYNAMIC` e `OMP_SCHEDULE` em L273–277](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/script_medicao.py#L273-L277). `OMP_DYNAMIC=FALSE` responde ao ajuste de tamanho da equipe; não mede o tamanho efetivamente usado nem obriga o sistema a disponibilizar os núcleos correspondentes. `OMP_SCHEDULE` não revoga a cláusula `schedule(static)` na linha do C++.

Assim, o valor `static` que aparece na curva está coerente com o trecho estudado, mas a existência de uma coluna `escalonamento` não constitui uma comparação de três políticas.

A conclusão defensável vem do conjunto: o arquivo especifica como o domínio se divide, o protocolo determina o pedido que varia e as durações dão os pontos da curva. São três evidências para três perguntas distintas sobre a mesma execução.[^11][^15]

---

### 3.19 De onde vem `f = 0,992618` — e por que ele não está no CSV

**A pergunta não é “quanto tempo foi paralelo?”, é “que fração do trabalho o modelo trata como paralelizável?”** O `f` de Amdahl é uma fração **do tempo sequencial**. O `f` do relatório é uma fração **de contagens lógicas**. Para não trocar uma pela outra sem avisar, este roteiro chama a primeira de `f_A` e a segunda de `f_M`; o relatório escreve `f` para `f_M`. Usar `f_M` como se fosse `f_A` é uma hipótese, não uma medição.[^30]

**A conta, sem esconder o denominador.** Para `N=1024` e `P=30` passes:

- contribuições do stencil: `9 · 30 · (1024−2)² = 282.010.680`;
- inicialização e checksum: `2 · 1024² = 2.097.152`;
- `f_M = 282.010.680 / 284.107.832 = 0,992618464...`.

O numerador conta nove leituras de vizinhança por pixel interno por passe. O denominador acrescenta duas passagens lineares de `N²` elementos: a inicialização e o checksum. O modelo não conta a escrita em `b`, a divisão por `9.0f`, o laço nem o tráfego de memória; é uma contagem de trabalho lógico, não uma contagem de instruções.

**Por que o texto usa o menor valor.** A mesma fórmula dá:

| N | `9P(N−2)²` | `2N²` | `f_M` |
| ---: | ---: | ---: | ---: |
| 1024 | 282.010.680 | 2.097.152 | 0,992618 |
| 2048 | 1.130.251.320 | 8.388.608 | 0,992633 |
| 4096 | 4.525.425.720 | 33.554.432 | 0,992640 |

`f_M` cresce com `N` porque `(N−2)²` se aproxima de `N²`: a razão `2N²/[9P(N−2)²]` cai para `2/(9P)`, e `f_M` tende a `9P/(9P+2) ≈ 0,992647`. Usar `N=1024` é conservador **entre os três tamanhos**: produz a maior fração serial e, portanto, o menor speedup previsto. Isso não transforma o resultado em um limite rigoroso para o speedup medido: `f_M` é uma fração de contagens, não de tempo, e o modelo ignora comunicação, sincronização e hierarquia de memória.

**A lei de Amdahl, com o `f` no lugar certo.** Se `f_A` é a fração do tempo sequencial que pode ser paralelizada, o tempo com `q` unidades é `T(q) = (1−f_A)T1 + f_A T1/q`, e

$$
S(q)=\frac{1}{(1-f_A)+f_A/q}.
$$

Com `f_M` no lugar de `f_A`, `q=4` dá `3,91×`, `q=8` dá `7,61×` e o limite em `q` é `1/(1−f_M) ≈ 135,47×`. Esse limite é com `f` fixo; se `N` crescer, `f_M` muda e o limite muda junto. Não é uma previsão para a máquina da apresentação.

**O que está no CSV — e o que não está.** Os CSVs guardam `T1`, os tempos medidos, os checksums, os speedups e as eficiências. `f_M` não aparece porque não é uma medição: é uma conta de papel. Além disso, os escopos não coincidem:

| Grandeza | O que cobre | Onde está |
| --- | --- | --- |
| `T1` do baseline | os passes | `baseline_resumo.csv` |
| `f_M` | passes + inicialização + checksum, em contagens | [conta do §4.1](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/relatorio_teorico.v2.md#L120-L135) |
| speedup OpenMP | `T1` dos passes dividido pelos passes paralelos | `metricas.csv` |
| speedup MPI | `T1` dos passes dividido por `Scatterv` + passes + `Gatherv` | `metricas.csv` |
| `S(q)` de Amdahl | carga fixa ideal | [conta do §4.2](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/relatorio_teorico.v2.md#L137-L149) |

Por isso não se compara `135,47×` diretamente com um ponto medido sem dizer qual é a fronteira de cada relógio.

**A sensibilidade que o número esconde.** Para `N=1024`, mantendo as duas passagens lineares em `2N²`, se a convenção contar 9 leituras, 11 operações (9 leituras + escrita + divisão) ou 20 operações (9 leituras + 9 somas + divisão + escrita), o resultado vai de `0,992618` a `0,993952` e `0,996665`. O valor exato depende do que se decide contar; o modelo é didático, não é um perfil.

**A fração aparente.** Se impusermos Amdahl a um speedup medido, obtemos `f_ap = (1 − 1/S)/(1 − 1/q)`. Para os pontos OpenMP:

| Ponto | `S` | `f_ap` |
| --- | ---: | ---: |
| 4t/1024 | 3,7286 | 0,9757 |
| 8t/1024 | 6,1158 | 0,9560 |
| 4t/2048 | 3,3670 | 0,9373 |
| 8t/2048 | 4,8468 | 0,9071 |

Nos mesmos tamanhos, o MPI dá `f_ap` ainda menor: `0,8933` para 4p/2048 e `0,8295` para 8p/2048. Isso é coerente com o custo de `Scatterv`, das trocas de halo e de `Gatherv`, que a fórmula ideal não cobra.

Esses valores **não** são `f_M`: eles absorvem overhead, espera e qualquer desvio do modelo. O fato de caírem quando `q` cresce — e também quando `N` cresce — é uma leitura possível do custo que a fórmula ideal não cobra; não é uma medida da fração serial “verdadeira”.

**Resposta de trinta segundos.** “O `0,992618` não está no CSV porque não é medição. É a razão entre as nove contribuições por pixel e as duas passagens lineares de inicialização e checksum. Eu uso essa razão como proxy da fração paralelizável de Amdahl, e o próprio relatório diz que é uma hipótese didática. O CSV entra com `T1`; a comparação com o speedup medido tem escopos diferentes.”

---

## 4. Intensivão MPI — 90 min

> Quem tem o valor de que o meu pixel precisa neste passe?

**Em SPMD, o programa é comum; cada processo só enxerga seus vetores locais.** A aula apresenta o modelo; a norma identifica os processos por comunicador e rank.[^21][^22]

Siga primeiro a faixa do rank 1 nas §§4.1–4.7. Depois acompanhe a volta dos dados à raiz e veja quais esperas entram no relógio.

**Fio condutor em oito passos.** Se a banca pedir “explique a implementação”, esta é a ordem; cada passo aponta para a linha que o sustenta.

1. **SPMD:** o mesmo programa roda em todos os processos; [`MPI_Comm_rank` e `MPI_Comm_size`, L47–51](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L47-L51) dão identidade e tamanho do grupo no comunicador `MPI_COMM_WORLD`. Cada rank tem seus próprios vetores; o rank 0 não é o dono de toda a computação.
2. **Partição:** [`linhas = n/processos + (r < n%processos)`, L63–71](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L63-L71); `contagens[r] = linhas*n` e `deslocamentos[r] = inicio*n`. Todos os ranks calculam as mesmas contagens e deslocamentos; só o rank 0 tem a imagem global. As contagens estão em elementos `float`, não em bytes.
3. **Distribuição:** [`Scatterv`, L82–84](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L82-L84) — a raiz envia a faixa de cada rank para `a.data()+n`; a linha local 0 fica reservada ao halo superior, as linhas 1..L são próprias e a linha L+1 é o halo inferior.
4. **Vizinhos:** [`acima` e `abaixo`, L72–75](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L72-L75); `acima` é `rank−1` se existe, `abaixo` é `rank+1` se ainda há rank ativo. Nas extremidades, `MPI_PROC_NULL`; ranks com `linhas=0` não trocam nem calculam, mas participam das coletivas.
5. **Halos:** [duas `Sendrecv`, L89–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L94). A tag 0 envia a primeira linha própria para cima e recebe do vizinho de baixo no halo inferior; a tag 1 envia a última linha própria para baixo e recebe do vizinho de cima no halo superior.
6. **Cálculo:** [`y=1..linhas`, L97–109](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L109); `global_y=inicio+y−1`; as linhas globais 0 e `n−1` são puladas; o stencil usa a mesma ordem `dy,dx` do baseline e escreve em `b`; depois, `a.swap(b)`.
7. **Reunião:** [`Gatherv`, L113–115](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L113-L115) envia as linhas próprias a partir de `a.data()+n`; a raiz reconstrói `global` com contagens e deslocamentos; [o checksum, L127–129](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L127-L129), soma na mesma ordem sequencial do baseline.
8. **Relógios:** [`Barrier` e `Wtime`, L79–85](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L79-L85) abrem o relógio; [`Gatherv` e `Reduce`, L112–119](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L112-L119) fecham a comunicação e reduzem com `MPI_MAX` os três tempos por rank — total, comunicação e computação; [`Bcast` do código de sucesso, L132](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L132). A validação e o checksum ficam fora do tempo impresso.

**Prova de corretude em seis passos.** Não é uma prova formal de programa concorrente; é o encadeamento que explica por que o resultado coincide com o baseline.

1. **Partição:** a união das faixas é `0..n−1` e elas não se sobrepõem; quociente e resto distribuem as linhas que sobram.
2. **Halos:** em cada fronteira, a última linha própria do rank de cima é exatamente o halo superior do rank de baixo; a primeira linha própria do rank de baixo é o halo inferior do rank de cima. As tags e os destinos casam esses dois pares.
3. **Bordas globais:** as linhas 0 e `n−1` nunca recebem escrita do stencil; a entrada é distribuída para `a`, `b` começa zerado, e a alternância de molduras entre os dois buffers é a mesma do baseline, que também pula essas linhas.
4. **Stencil:** cada saída interna lê as nove posições da janela na mesma ordem `dy,dx`; como os halos são renovados antes de cada passe e `b` é escrito separado de `a`, todas as leituras vêm do estado temporal correto.
5. **Reunião:** o `Gatherv` envia somente linhas próprias, na ordem dos deslocamentos; os halos não entram na imagem final.
6. **Checksum:** a raiz soma o vetor completo na mesma ordem do baseline; o `memcmp` com a referência interna compara os bits, não só a soma.

**Decisões e alternativas.**

| Decisão | Alternativa | Por que esta |
| --- | --- | --- |
| Faixas horizontais | Blocos 2D | A matriz é contígua por linha; uma faixa é um único intervalo em `Scatterv`/`Gatherv`. |
| `Scatterv`/`Gatherv` | `Scatter`/`Gather` | `N` pode não ser divisível pelo número de processos; as contagens variam. |
| `Sendrecv` | `Send` + `Recv` | A operação combinada evita o padrão de deadlock de todos enviarem antes de receber. |
| Bloqueante | Não bloqueante | É a versão implementada; `Irecv`/`Isend` + `Waitall` é alternativa de projeto, não código atual. |
| `MPI_MAX` | `MPI_SUM` | Cada rank mede sua própria duração; o gargalo é o máximo, não a soma dos ranks. |
| Checksum na raiz | Redução paralela | Preserva a ordem sequencial e o mesmo resultado de ponto flutuante. |
| Validar depois do relógio | Validar dentro | A referência sequencial não contamina o `tempo` impresso. |

| Se o professor apontar para… | Abra esta explicação |
| --- | --- |
| [`contagens` e `deslocamentos`](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L63-L71) | [Reconstrução dos intervalos, incluindo o resto da divisão](#413-prova-de-que-ninguém-perde-a-última-linha) |
| [Os dois `Sendrecv`](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L94) | [Par de envelopes](#415-um-protocolo-ponto-a-ponto-lido-como-pares-de-envelopes) e [o pixel calculado no rank 1](#416-uma-faixa-inteira-do-rank-1-com-os-valores-do-gerador) |
| [`linhas` e `global_y`](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L105) | [Um rank, um por linha ou mais ranks que linhas](#419-os-três-casos-limite-que-esclarecem-o-papel-de-cada-rank) |
| [`MPI_MAX` nos tempos](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L117-L119) | [Por que os máximos não devem ser somados](#423-um-exemplo-real-por-que-os-máximos-podem-somar-mais-que-o-total) |

### 4.1 Modelo e ciclo de vida

**Aponte no C++:** [API C de MPI, L1–4](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L1-L4); [`Init`, `rank`, `size`, L47–51](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L47-L51); [`Finalize`, L132–134](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L132-L134). A linguagem do programa é C++; a interface de chamadas que ele usa está em `mpi.h`.[^22][^23]

MPI é uma especificação; OpenMPI é uma implementação. Com `mpirun -np 4`, quatro processos executam o mesmo programa, cada um com seu espaço de memória e seu rank em `MPI_COMM_WORLD`. Podem estar em um único computador ou em vários. Uma variável `a` em cada processo é um objeto local distinto, ainda que tenha o mesmo nome no fonte.

Um **comunicador** define o grupo e o contexto da comunicação. Siga as chamadas de uma instância, do início ao fim:

1. `MPI_Init(&argc,&argv)` inicia o ambiente MPI.
2. `MPI_Comm_rank(MPI_COMM_WORLD,&rank)` escreve a identidade local, de 0 a `processos-1`; `MPI_Comm_size(...,&processos)` informa quantos pertencem ao grupo.
3. O programa usa esses valores para distribuir, calcular e reunir as faixas.
4. `MPI_Finalize()` encerra o uso de MPI.

**Argumentos:** a função auxiliar `inteiro` valida a entrada; o teste `n*n <= INT_MAX` limita contagens em inteiros MPI. No caso de erro, os ranks recebem os mesmos argumentos e seguem o mesmo caminho de finalização neste modelo de execução.

[`entrada(n)`, L22–27](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L22-L27), cria a imagem sintética; só [o rank 0 a chama para preencher `global`, L75–77](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L75-L77). A [referência interna, L30–45](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L30-L45), refaz sequencialmente os passes quando a opção `--validate` é usada. Não é uma chamada ao executável baseline.

---

### 4.2 Decomposição: calcule `contagens` e `deslocamentos`

**Fonte da tabela abaixo:** [MPI L63–71, partição por quociente e resto](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L63-L71). Para associar a tabela ao armazenamento, leia em seguida [L72–77, vizinhos e buffers](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L72-L77), e [L97–100, índice global](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L100).

Para cada `r`, o número de linhas é `n/processos + (r < n%processos ? 1 : 0)`. Divisão e resto são inteiros. A contagem é linhas vezes `n` **elementos float**, não bytes. O deslocamento é a primeira linha multiplicada por `n`, novamente em elementos do tipo MPI usado.

Exemplo `n=5`, `processos=3`:

| Rank | Linhas globais | Quantidade | `contagens` | `deslocamentos` |
| ---: | --- | ---: | ---: | ---: |
| 0 | 0, 1 | 2 | 10 | 0 |
| 1 | 2, 3 | 2 | 10 | 10 |
| 2 | 4 | 1 | 5 | 20 |

Cada rank calcula `linhas=contagens[rank]/n` e `inicio=deslocamentos[rank]/n`. Cria `a` e `b` de `(linhas+2)*n` floats, inicializados em zero. A linha local 0 é halo superior; as linhas locais 1 até `linhas` são próprias; `linhas+1` é halo inferior. O índice global para uma linha local própria `y` é `inicio+y-1`.

Se há mais processos que linhas, os ranks finais têm `linhas=0`, não entram na troca e no cálculo, mas participam das coletivas com contagem zero. `ativos=min(n,processos)` identifica os ranks que realmente têm linhas. Mais processos não implicam mais trabalho útil.

---

### 4.3 `MPI_Scatterv`

**Leia os argumentos na chamada real:** [MPI L82–84](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L82-L84). Matloff §8.6.5 explica `Scatter` com partes uniformes; a variante de tamanhos variáveis neste projeto se lê com os vetores de [L65–68](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L65-L68) e o contrato de `MPI_Scatterv` no MPI 3.1 e no Open MPI 4.1.6.[^12][^24]

```cpp
MPI_Scatterv(rank == 0 ? global.data() : nullptr,
             contagens.data(), deslocamentos.data(), MPI_FLOAT,
             a.data() + n, contagens[rank], MPI_FLOAT, 0, MPI_COMM_WORLD);
```

**A raiz 0 distribui faixas de tamanhos possivelmente diferentes.** Todos entram na mesma coletiva. Leia a chamada por papéis:

- **Na raiz:** `contagens` diz *quanto* enviar a cada rank; `deslocamentos` diz *de onde* tirar cada trecho de `global`.
- **Em cada destinatário, inclusive na raiz:** chegam `contagens[rank]` elementos `MPI_FLOAT`, correspondentes aos `float` do vetor. O endereço `a.data()+n` é a primeira linha própria; a linha local 0 fica livre para o halo.
- **Nos ranks não raiz:** o ponteiro de envio é ignorado. O de recepção continua significativo.

O sufixo `v` importa: `Scatter` usaria uma quantidade uniforme por destino; `Scatterv` aceita a tabela que acabamos de construir.

---

### 4.4 Vizinhos e ponteiros

**Compare os endereços da tabela com** [as definições de `acima` e `abaixo`, MPI L72–75](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L72-L75), e [os quatro endereços nas trocas, L89–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L94).

`acima` é `rank-1` para um rank ativo que não seja 0; `abaixo` é `rank+1` se ainda estiver entre os ranks ativos. Caso contrário usa-se `MPI_PROC_NULL`, um processo especial: enviar a ele e receber dele não exige vizinho real; uma recepção de `MPI_PROC_NULL` não altera o buffer. Os halos exteriores começam em zero e não são usados para calcular uma linha global de borda, pois o código a pula.

Para `linhas=L`, com largura `n`:

| Expressão | Região |
| --- | --- |
| `a.data()` | halo superior, linha local 0 |
| `a.data()+n` | primeira linha própria, linha local 1 |
| `a.data()+L*n` | última linha própria, linha local L |
| `a.data()+(L+1)*n` | halo inferior, linha local L+1 |

---

### 4.5 A primeira `MPI_Sendrecv`: tag 0

**Trecho esquemático de [MPI L89–91](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L91).** No original, o índice da linha é convertido para `size_t` ao calcular o deslocamento inferior. Leia os cinco argumentos do envio e depois os cinco da recepção; a última dupla identifica comunicador e status.[^9]

```cpp
MPI_Sendrecv(a.data()+n, n, MPI_FLOAT, acima, 0,
             a.data()+(linhas+1)*n, n, MPI_FLOAT, abaixo, 0,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

**Tag 0 · preenche o halo inferior.** Na mesma chamada:

- **Envio:** primeira linha própria → vizinho de cima.
- **Recepção:** primeira linha própria do vizinho de baixo → meu halo inferior.

São `n` floats por linha, com a mesma tag no envio e na recepção. `MPI_STATUS_IGNORE` dispensa a inspeção do status. O retorno garante a conclusão local da operação combinada; não é uma barreira global.

Para rank 1 no exemplo de `n=5`, sua primeira linha global é 2: ele a envia ao rank 0 e recebe a linha global 4 do rank 2 no seu halo inferior. Para rank 0, não há envio real para cima, mas ele recebe do rank 1 a linha global 2. No rank 2, não há vizinho abaixo, então sua recepção correspondente é de `MPI_PROC_NULL`.

---

### 4.6 A segunda `MPI_Sendrecv`: tag 1

**Trecho esquemático de [MPI L92–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L92-L94).** Compare com [L89–91](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L91): a linha própria enviada agora é a última, e o endereço de chegada agora é o início de `a`.[^9]

```cpp
MPI_Sendrecv(a.data()+linhas*n, n, MPI_FLOAT, abaixo, 1,
             a.data(), n, MPI_FLOAT, acima, 1,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

**Tag 1 · preenche o halo superior.** Na mesma chamada:

- **Envio:** última linha própria → vizinho de baixo.
- **Recepção:** última linha própria do vizinho de cima → meu halo superior.

No exemplo, o rank 1 envia a linha global 3 ao rank 2 e recebe a linha global 1 do rank 0. Fica com a linha 1 no halo superior, as linhas próprias 2–3 e a linha 4 no halo inferior. As duas chamadas têm etiquetas diferentes; as mensagens precisam casar em comunicador, origem/destino e tag.

O envio e a recepção da mesma chamada podem envolver **vizinhos diferentes**. `MPI_Sendrecv` não é `MPI_Send` seguido ingenuamente de `MPI_Recv`; a operação combinada permite o padrão de troca sem depender de buffering de envios bloqueantes. Seu uso não torna qualquer combinação incorreta de origem, destino, tag ou ordem automaticamente segura.

---

### 4.7 Cálculo e bordas globais

**Onde o halo vira parcela da média:** [MPI L97–105](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L105); **onde o resultado vira a entrada seguinte:** [L108–109](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L108-L109) e [L86–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L86-L94). Compare com [baseline L29–37](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L29-L37).[^3]

Cada rank percorre `y=1..linhas`. `global_y=inicio+y-1` identifica a linha global; se ela é 0 ou `n-1`, o cálculo é pulado. As colunas também vão de 1 a `n-2`. As linhas de halo não são saídas e não são reunidas.

Dentro de cada passe, o cálculo lê as faixas e halos de `a`, escreve as posições próprias internas de `b` e troca `a` e `b`. Antes do próximo passe, a troca de halo atualiza os dados necessários do novo `a`.

Volte ao rank 1 do exemplo `5×5`. Para calcular a posição global `(2,2)`, o programa usa `y=1` local e `x=2`. Quando `dy=-1`, está lendo a linha local 0, que é o halo recebido do rank 0, nas colunas 1, 2 e 3. Com `dy=0`, lê a primeira linha própria, e com `dy=+1`, a segunda. A média vai para `b[1*5+2]`, não para o halo.

Essa conta explica por que uma linha inteira resolve também as duas dependências diagonais. Não há `MPI_Barrier` entre passes: quem precisa de uma linha espera pela mensagem correspondente do vizinho, não por todos os processos.[^9]

---

### 4.8 `MPI_Gatherv`, `MPI_Reduce`, `MPI_Bcast`

| Aponte na tela | Entrada → saída | Pergunta que a chamada responde |
| --- | --- | --- |
| [`Gatherv`, MPI L113–115](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L113-L115)[^25] | Linhas próprias de cada rank → imagem ordenada na raiz | Onde está cada pixel final? |
| [`Reduce`, L117–119](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L117-L119)[^26] | Três `double` por rank → três máximos na raiz | Qual foi o maior valor de **cada** relógio? |
| [`Bcast`, L121–132](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L121-L132)[^27] | Um `int` da raiz → mesmo estado em todos | Qual decisão a raiz comunica? |

Matloff separa broadcast, redução e reunião em §§8.6.2–8.6.4; o `v` da chamada do projeto está ligado à partição desigual da §4.2.[^24]

`MPI_Gatherv` envia `contagens[rank]` floats a partir da primeira linha própria de cada rank; a raiz os escreve em `global` segundo contagens e deslocamentos. É o inverso lógico da distribuição, sem reunir halos. Todos chamam a operação e somente a raiz usa o vetor de recepção.

Em seguida, cada rank prepara `locais={tempo_total, comunicacao, computacao}`. `MPI_Reduce(locais,maximos,3,MPI_DOUBLE,MPI_MAX,0,MPI_COMM_WORLD)` calcula, elemento a elemento, o maior valor entre os ranks e o entrega à raiz. O máximo de comunicação pode pertencer a um rank e o de computação a outro: **não some os máximos como se descrevessem um mesmo processo**.

O máximo de tempo total é uma aproximação do caminho mais lento medido no intervalo local, não inclui todos os custos de execução do programa.

Se `--validate` foi solicitado, o rank 0 gera `referencia` e compara `global` por `memcmp` em todos os bytes dos floats. Para essa execução e referência interna, igualdade significa igualdade de representação, não apenas de checksum.

É um teste mais forte que a soma impressa; ainda é preciso estabelecer equivalência da referência interna ao baseline e validar OpenMP. Finalmente, `MPI_Bcast(&sucesso,1,MPI_INT,0,MPI_COMM_WORLD)` distribui o estado de sucesso para todos, permitindo o mesmo código de saída. Sem `--validate`, sucesso começa como 1 e não houve comparação integral.

---

### 4.9 Medição e comparação

**Siga os relógios:** [barreira, início e distribuição, MPI L79–85](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L79-L85) → [trocas e início da computação, L88–96](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L88-L96) → [fim da computação, coleta e máximos, L108–119](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L108-L119).[^28]

`MPI_Barrier` antes de iniciar a contagem ajuda a alinhar o início, mas está fora do tempo total impresso. `MPI_Wtime()` retorna um relógio local em segundos, adequado para diferenças no mesmo processo. O intervalo total vai de logo antes de `Scatterv` até depois de `Gatherv`, antes da redução dos tempos.

A comunicação medida inclui o tempo gasto nas chamadas de distribuição, troca e coleta, incluindo espera; computação inclui laços e swap. A redução de tempos, a validação e o checksum não entram no tempo impresso. As três somas não devem ser tratadas como fases globais aditivas.

Leia `Tbaseline/Tmpi` sabendo que o [baseline L27–39](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L27-L39) e o [OpenMP L20–45](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L20-L45) medem os passes, enquanto o intervalo MPI inclui distribuição e coleta. Um exemplo numérico esclarece a redução: suponha que um rank leve 0,20 s em comunicação e 0,70 s em computação, e outro leve 0,45 s e 0,35 s.

Desconsiderando as demais despesas, os totais locais são 0,90 e 0,80 s. A redução retorna `[0,90; 0,45; 0,70]`: somar os dois últimos daria 1,15 s, que não é o tempo de nenhum dos dois. O exemplo é didático; para ler uma amostra de desenvolvimento com os mesmos campos, veja [o cabeçalho do CSV e a primeira repetição](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L1-L2).[^20]

---

### 4.10 Comunicação bloqueante, não bloqueante e deadlock

**Referência para a comparação:** [as duas trocas bloqueantes do projeto, MPI L89–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L94); Matloff §§8.7.1–8.7.4 para espera, progresso e troca segura.[^9]

Uma chamada de envio bloqueante retorna quando o buffer de envio pode ser reutilizado segundo suas regras, não necessariamente quando a aplicação remota terminou seu trabalho. `MPI_Recv` bloqueante retorna após receber os dados solicitados. Um programa em que todos esperam enviar grandes mensagens antes de receber pode bloquear: não presuma que haverá buffer suficiente. `MPI_Sendrecv` estrutura a troca do projeto para evitar esse padrão.

Uma alternativa conceitual é iniciar `MPI_Irecv` e `MPI_Isend` e depois chamar `MPI_Waitall` antes de usar os halos ou reutilizar os buffers envolvidos. Entre início e conclusão é possível haver trabalho independente, mas progresso real e ganho dependem da implementação e da máquina. Esse exemplo é conteúdo do plano, não funcionalidade já implementada no arquivo do seminário.

---

### 4.11 Perguntas para responder sem olhar

**Distribuição e halos**

1. Por que não usar `Scatter` simples? E se houver mais ranks que linhas?
2. O que é um halo, qual é o seu tamanho e por que renová-lo a cada passe?
3. Receber de `MPI_PROC_NULL` preenche a linha com zeros?

**Papéis e resultados**

4. O rank 0 só coordena? Usar ranks implica usar máquinas distintas?
5. Por que `MPI_MAX` nos tempos? É sempre o mesmo rank que fornece os três máximos?
6. Qual a diferença entre `memcmp` e checksum?

> [!note]- Gabarito · MPI
> 1. **Partes desiguais:** `Scatterv` aceita contagens e deslocamentos variáveis. Ranks sem linhas saltam as trocas e o cálculo; continuam nas coletivas, com contagem de pixels zero quando pertinente.
> 2. **Halo:** cópia de uma linha de `n` floats em cada lado da faixa, para este raio 1. É entrada auxiliar, não saída própria. O vizinho precisa do estado imediatamente anterior, que muda a cada passe.
> 3. **Não:** a recepção do parceiro nulo deixa o buffer intacto. A alocação é que o zerou; o stencil pula as bordas globais.
> 4. **A raiz também calcula sua faixa.** É a raiz de distribuição, coleta, redução e broadcast. Os processos podem executar na mesma máquina.
> 5. **Duração do mais lento:** o máximo é calculado separadamente para cada métrica. Os máximos podem vir de processos diferentes.
> 6. **Posição a posição versus resumo:** `memcmp` compara os bytes com os da referência interna; o checksum agrega valores e pode coincidir para imagens distintas.

---

### 4.12 Antes da primeira mensagem: desenhe três espaços de endereços

O trecho que melhor distingue esta versão da OpenMP aparece **antes do stencil**. Leia [MPI L63–77](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L63-L77) três vezes, imaginando a cada vez um rank diferente para `n=5` e `processos=3`. Há três execuções da declaração de `contagens`, três da construção de `a` e três de `b`. Em cada processo, esses nomes pertencem ao seu próprio espaço de endereços. Não estamos vendo três threads com três nomes para o mesmo vetor.

Se um dos processos escrever `b[7]`, outro processo com um índice local 7 não passa a observar o novo valor por compartilhar aquele índice. Ele precisará receber a informação, e seu próprio índice 7 pode até representar outro pixel global.[^21][^22][^23]

O fato de haver cópias locais não significa que todos os valores tenham de ser enviados. Observe que o `for (int r = 0, inicio = 0; r < processos; ++r)` é executado por todos, com todas as iterações em cada um.

O `r` desse laço lista **todos os destinatários possíveis**; `rank`, obtido de `MPI_Comm_rank`, é o identificador **de quem está calculando a lista**. Todos podem derivar a mesma tabela de partições conhecendo apenas `n` e o tamanho do comunicador.

Quando chegam à L70, cada um consulta a sua entrada na tabela. Isso não desperdiça a imagem em todas as memórias: a tabela tem uma quantidade por processo, não uma intensidade por pixel. É uma distinção entre metadados replicados e dados numéricos distribuídos.

Desenhe o rank 0 com uma caixa grande `global` de 25 posições e duas caixas de trabalho de 20 posições cada: duas linhas próprias mais duas de halo, vezes largura cinco. Desenhe o rank 1 com as mesmas caixas de 20 posições locais, mas sem os 25 valores de entrada em `global`.

Desenhe o rank 2 com duas caixas de 15 posições, pois só tem uma linha própria. O `if (rank == 0)` seleciona quem preenche a imagem inicial; não faz dos outros processos espectadores.

Quando chega a hora de distribuir, o rank 0 também participa como destinatário e coloca suas duas linhas em seu vetor de trabalho. O desenho evita uma confusão comum: `global` no fonte é um **nome local para um vetor contendo a imagem global quando se está na raiz**. O nome não cria uma variável acessível por endereçamento a todos os processos.

A identidade de um rank é relativa a um comunicador. Um número como 1 não é um endereço de rede nem um identificador permanente de máquina. Aqui o contexto é sempre `MPI_COMM_WORLD`: a lista de processos que esse programa trata como seu grupo inicial. É nesse mesmo contexto que se interpretam a raiz 0 das coletivas e os vizinhos das mensagens.

Se a pergunta for “onde o programa descobre em que computador roda o rank 1?”, a resposta baseada no código é: ele não precisa descobrir. Para sua lógica, basta saber o número no grupo e a faixa correspondente.

Uma execução em um só host ainda tem espaços de memória de processos distintos; uma execução em vários hosts pode preservar o mesmo desenho de faixas sem mudar a fórmula de um pixel.[^22][^23]

`MPI_Init` inicializa o ambiente de comunicação *da instância que o chama*; não é um laço C++ de criação de `processos` filhos. Na forma de execução usada no seminário, o lançador inicia as instâncias que entram no mesmo `main`. A chamada que escreve `processos` é `MPI_Comm_size`, não `MPI_Init` nem `MPI_Comm_rank`. A expressão `&processos` passa o endereço de uma variável **local** para que a biblioteca escreva ali o resultado da consulta.

Esse é um exemplo mínimo de como ler interfaces C dentro de C++: nem todo ponteiro passado a MPI representa uma mensagem; pode ser simplesmente um parâmetro de saída de uma consulta à biblioteca. Confira [L47–53](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L47-L53) e o *C Syntax* das três rotinas.[^22]

---

### 4.13 Prova de que ninguém perde a última linha

Para conferir a partição sem percorrer toda a imagem, bastam duas verificações:

- **Cobertura:** a soma das alturas das faixas deve dar `n`.
- **Continuidade:** o fim exclusivo de uma faixa deve coincidir com o início da seguinte.

Se `n=kq+t`, com `q=processos` e `0≤t<q`, a divisão inteira fornece `k` e o resto fornece `t`. Dar `k` linhas a todos distribui `kq`; sobram `t`. O teste `r < n % processos` concede uma linha suplementar exatamente aos ranks 0 até `t−1`. Assim a soma de todas as quantidades é `kq+t=n`, e a diferença entre duas quantidades de linhas não ultrapassa um.

Isso vale para **linhas próprias alocadas**; nem todas elas têm o mesmo trabalho de convolução, porque uma linha de borda global é pulada. Separar esses dois balanceamentos permite explicar um caso em que as contagens estão perfeitamente certas embora um processo calcule menos saídas que outro.[^3]

Qual é a primeira linha de um rank `r`? Some as linhas dos ranks anteriores. Cada um dos `r` anteriores contribui com `k`; entre eles, `min(r,t)` receberam linha extra. Portanto `inicio_r = r*k + min(r,t)`. O fonte não precisa escrever essa fórmula fechada: o `inicio += linhas` da [L68](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L63-L71) mantém a mesma soma enquanto percorre a tabela.

Como `deslocamentos[r]` é definido **antes** desse acréscimo, guarda o começo do segmento, não seu fim. O fim exclusivo de um segmento é o começo do segmento seguinte. Isso garante contiguidade e ausência de sobreposição para as faixas próprias. Os halos serão sobreposições intencionais de **conteúdo copiado**, não segmentos duplicados da partição que será reunida.

Por exemplo, com `n=10`, `q=4`, temos `k=2`, `t=2`. As quatro quantidades de linhas são `3,3,2,2`; as primeiras linhas são `0,3,6,8`. Na imagem linear, isso corresponde a contagens `30,30,20,20` e deslocamentos `0,30,60,80`. O último segmento começa no elemento 80 e tem vinte elementos, terminando em 99, o último índice de uma imagem `10×10`.

Esse teste mental é útil: se alguém confundir linhas com elementos e passar `0,3,6,8` como deslocamentos de `MPI_FLOAT`, a raiz começaria a pegar o segundo segmento no meio da primeira linha da imagem.

As quantidades de pixels enviadas poderiam somar corretamente cem e mesmo assim o conteúdo dos segmentos seria errado. A soma das contagens é uma condição necessária, mas é preciso verificar também a unidade e a origem dos deslocamentos.[^12]

O mesmo exemplo mostra o trabalho interno. O primeiro rank possui as linhas 0, 1 e 2 e calcula as duas últimas. O segundo possui 3, 4 e 5 e calcula as três. O terceiro calcula 6 e 7.

O último possui 8 e 9 e calcula apenas 8. Com oito colunas internas, isso dá `16,24,16,8` pixels por passe e um total de 64, exatamente `(10−2)²`. O rank com mais trabalho útil não é necessariamente o de maior número, nem todo rank com três linhas calcula três.

A partição do arquivo tem uma vantagem de simplicidade: a mesma tabela abrange todas as linhas da imagem que a raiz precisa distribuir e recolher, inclusive a moldura. O comentário sobre balanceamento deve levar isso em conta antes de atribuir toda espera exclusivamente ao custo da rede.

Por que faixas horizontais em vez de blocos quadrados? A representação é contígua por linha; uma faixa inteira ocupa um único intervalo da matriz linear. Para `Scatterv` e `Gatherv`, uma contagem e um deslocamento por rank descrevem esses intervalos exatamente, sem empacotar colunas separadas.

Cada rank ativo tem, no máximo, dois vizinhos de halo. Dividir em retângulos menores nos dois eixos mudaria o número de interfaces e o formato de algumas fronteiras. Poderia ter vantagens noutras configurações, mas já não seria descrito por “uma linha contígua para o vizinho de cima e outra para o de baixo”.

Dividir um domínio 2D não obriga a usar uma malha bidimensional de processos. A dimensão da imagem, a dimensão da máscara e o número de eixos da partição são três características distintas da implementação.

---

### 4.14 `Scatterv`: siga uma mensagem como se fosse o destinatário

Na assinatura C há uma parte de envio (`sendbuf`, `sendcounts`, `displs`, `sendtype`) e uma parte de recepção (`recvbuf`, `recvcount`, `recvtype`). Seguem a raiz e o comunicador. `sendcounts` é uma lista na raiz, enquanto `recvcount` é um escalar em cada destinatário. É exatamente a diferença entre a pergunta “quanto devo mandar a cada rank?” e a pergunta “quanto vou receber aqui?”.

No [fonte L82–84](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L82-L84) os dois lados usam a tabela `contagens` em papéis diferentes: `.data()` oferece o vetor de quantidades no lado de envio; `[rank]` escolhe uma única quantidade no lado de recepção. Eles não são dois modos de escrever o mesmo argumento.[^12]

Volte ao caso de cinco linhas. Escolha o rank 1. A raiz encontra `sendcounts[1]=10` e `displs[1]=10`. O endereço inicial de sua contribuição para o rank 1 é o endereço-base de `global` mais dez extensões de `MPI_FLOAT`. A formulação geral do manual fala em extensão do tipo de envio; como este tipo representa um único `float`, basta contar dez floats.

A partir dali entram as intensidades das linhas globais 2 e 3. A assinatura dos dados enviados, neste caso dez valores `MPI_FLOAT`, é compatível com a dos dez valores `MPI_FLOAT` recebidos. Não se converte uma largura em bytes multiplicando novamente por `sizeof(float)` ao preencher `deslocamentos`. Isso duplicaria um fator que a operação já leva em conta.[^12]

Agora coloque o dedo no endereço de recepção do rank 1. `a.data()` aponta para o começo do buffer local, isto é, o primeiro elemento da linha de halo superior. `a.data()+n` avança cinco floats, não cinco bytes, e cai no primeiro elemento da primeira linha própria.

Os dez valores recebidos ocupam índices locais 5 a 14 inclusive. Os índices 0 a 4 ficam reservados para o halo superior; os índices 15 a 19 para o inferior. A coletiva não recebe “um buffer de vinte” só porque o vetor tem vinte elementos.

A capacidade alocada é maior de propósito; `recvcount` e o ponteiro deslocado delimitam a porção que a chamada inicial deve preencher. A norma não conhece os nomes “linha própria” ou “halo”. Esses nomes são o significado que o programa dá às posições de armazenamento.

O rank 2 lê a mesma linha de fonte, mas obtém `contagens[2]=5`. Seu endereço de recepção também salta uma linha e começa no índice local 5; desta vez só os índices 5 a 9 são preenchidos pela coletiva. No desenho do rank 1 o índice local 7 representava a linha global 2, coluna 2. No desenho do rank 2 o índice local 7 representa a linha global 4, coluna 2.

Isso responde à pergunta “como os processos conseguem usar o mesmo `y*n+x` sem escrever todos na mesma posição?”. O índice linear é calculado **localmente**. Converter para a linha global é uma operação separada, usada para decidir sobre bordas; não é uma conversão de um ponteiro local em ponteiro remoto.

E o rank 0? Participa com dados de envio válidos e também recebe a sua própria parcela em um buffer diferente. O código não usa a opção `MPI_IN_PLACE`; `global` e `a` são objetos distintos. Nos ranks não raiz, a expressão condicional passa `nullptr` como `sendbuf` porque os argumentos de envio ali não são significativos nessa coletiva intracomunicador.

Não é uma instrução para “enviar mensagem nula”. Esses ranks continuam passando um verdadeiro buffer de recepção e entrando na mesma chamada coletiva. Para defender esse detalhe, leia a linha “significant only at root” na entrada correspondente do manual e associe-a à posição do argumento, não à chamada inteira.[^12]

Outra distinção: descrever `Scatterv` **como se** a raiz enviasse um segmento a cada participante é uma forma de definir o resultado, não de afirmar qual algoritmo a biblioteca usa por dentro. Não podemos contar, a partir dessa única linha de fonte, um número garantido de cópias internas ou de saltos físicos de rede. Podemos, sim, derivar quais valores devem estar em cada destino quando a operação local terminou.

A semântica é suficientemente precisa para construir a tabela de faixas e para conferir os limites de um trecho de C++; detalhes de transporte dependem da implementação. Em uma arguição que peça “o que essa chamada faz?”, comece pelo contrato observável e deixe a estratégia interna fora da resposta se não houver evidência para ela.

---

### 4.15 Um protocolo ponto a ponto lido como pares de envelopes

No caso `n=5, q=3`, **leia cada par de setas pelo lado de quem recebe**. `g1` a `g4` são números de linhas globais; cada seta representa uma linha inteira.

```mermaid
sequenceDiagram
    participant T as Rank 0
    participant M as Rank 1
    participant B as Rank 2
    Note over T,B: Tag 0 · a primeira linha própria sobe
    M->>T: g2 para o halo inferior
    B->>M: g4 para o halo inferior
    Note over T,B: Tag 1 · a última linha própria desce
    T->>M: g1 para o halo superior
    M->>B: g3 para o halo superior
```

O desenho agrupa as mensagens pela tag; a posição vertical das setas **não** impõe uma barreira entre todos os ranks.

Na [primeira chamada de L89–91](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L91), relacione sempre um envio de um rank com a recepção **de outro rank**. Na assinatura, `dest` responde a “para quem vai minha primeira linha?” e `source` a “de quem aceito a linha que preencherá meu halo?”.

Não é exigido que as respostas sejam iguais. Para o rank interior 1, a resposta da primeira pergunta é 0 e a da segunda é 2. Desenhar uma seta `1→0` e outra `2→1` evita a leitura equivocada de que o rank 1 estaria enviando sua linha para si mesmo ou esperando que o mesmo parceiro simplesmente devolva o que recebeu. Nas extremidades, uma das pontas pode ser `MPI_PROC_NULL`.[^9]

Para saber quais mensagens podem casar, a biblioteca usa a identidade de origem e destino, a tag e o contexto do comunicador. Tipo e contagem descrevem os dados e a capacidade, e precisam ser consistentes com a operação, mas não funcionam como uma tag que selecionaria automaticamente a “linha de cima” em meio às mensagens.

É possível escrever duas mensagens do mesmo tipo e mesmo tamanho com significados diferentes. Aqui o significado é dado pela ordem das duas chamadas, pelas direções, pelas etiquetas 0 e 1 e pelos endereços de depósito. Todos trabalham em `MPI_COMM_WORLD`; nenhum halo pode ser preenchido por uma mensagem de outro contexto apenas por conter o número certo de floats.[^9][^29]

No primeiro estágio, para cada par de vizinhos ativos consecutivos `(r,r+1)`, o envio com tag 0 parte de `r+1` e chega ao halo inferior de `r`. No segundo estágio, o envio com tag 1 parte de `r` e chega ao halo superior de `r+1`.

Por interface há, portanto, uma transferência em cada direção a cada passe. Descreva a interface entre 0 e 1 em termos globais no exemplo `n=5`: a linha 2 sobe ao rank 0 com tag 0; a linha 1 desce ao rank 1 com tag 1.

É a linha que toca o corte em cada lado, não a primeira ou a última linha da imagem inteira. Quem recebe sabe em que extremidade local pôr a cópia pelo ponteiro que passou como `recvbuf`.

Que significa ignorar o status? `MPI_STATUS_IGNORE` ocupa a posição do argumento que poderia receber informações sobre a recepção. A origem e a tag neste programa já estão estabelecidas; a lógica não analisa o conteúdo de um objeto de status em seguida. Ignorar o status **não** significa ignorar a mensagem ou tornar a operação não bloqueante.

O retorno ainda tem as garantias locais de conclusão da operação combinada. Do mesmo modo, a ausência de um objeto `MPI_Request` na interface distingue esta chamada das que apenas iniciam uma operação que deverá ser completada mais tarde. Uma boa defesa lê o último argumento junto com o nome `Sendrecv`, sem inferir que qualquer coisa com “ignore” permite continuar sem dados.[^9]

Os buffers das partes de envio e recepção de uma mesma `Sendrecv` são disjuntos neste programa. Pense em `linhas=1`: a primeira própria e a última própria são **a mesma** linha.

Isso não gera sobreposição perigosa na chamada. No primeiro estágio ela é enviada enquanto o halo inferior, uma linha diferente, é recebido; no segundo estágio é enviada de novo enquanto o halo superior é recebido. As operações são sucessivas e aguardam a conclusão local.

Ter uma faixa de uma única linha, portanto, pode aumentar bastante a proporção entre comunicação e computação, mas não exige uma definição especial de qual é a primeira ou a última linha. A mesma definição funciona justamente porque o código reservou halos fora da região própria.

---

### 4.16 Uma faixa inteira do rank 1, com os valores do gerador

Até aqui basta conhecer números de linha. Para responder “que números entram na média?”, use `n=5, q=3` e a [expressão de `entrada`, L22–26](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L22-L26). As cinco linhas globais, ordenadas de cima para baixo, são:

```text
g0:   0  131    6  137   12
g1: 143   18  149   24  155
g2:  30  161   36  167   42
g3: 173   48  179   54  185
g4:  60  191   66  197   72
```

O buffer do **rank 1** fica completo em três momentos:

1. `Scatterv` entrega `g2` e `g3`, suas linhas próprias. Ainda faltam `g1` e `g4` para calcular junto aos cortes.
2. A troca com **tag 0** traz `g4` para o halo inferior.
3. A troca com **tag 1** traz `g1` para o halo superior. A ordem local de endereços em `a` agora corresponde a `[g1 | g2 | g3 | g4]`.

O vizinho de baixo só tem a borda física `g4`, mas a linha global 3 **é interna** e precisa dela. Por isso o último rank participa do `if (linhas)` mesmo sem calcular um único centro: ter linha própria é diferente de ter saída interna.[^12][^9]

Calcule a saída global `(2,2)`, a primeira linha própria do rank 1 e a coluna central. A tripla de cima vem do halo: `18+149+24=191`. A tripla do meio vem da linha local 1: `161+36+167=364`. A tripla de baixo vem da linha local 2: `48+179+54=281`.

Total 836, média `836/9`. Em [L104](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L105), a ordem de leitura é por `dy` e depois por `dx`; separar por triplas aqui é um modo legível de conferir a aritmética com inteiros pequenos. Em [L105](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L104-L108) o resultado vai para o elemento de índice local `1*5+2=7` em `b`.

O índice global daquela posição em `global`, quando o resultado for reunido, será `2*5+2=12`. Uma mesma intensidade tem dois endereços lógicos conforme a etapa, e em nenhum deles aparece uma coordenada “halo” no resultado global.

Faça agora a saída global `(3,3)`, a segunda própria desse rank. A janela usa colunas 2, 3 e 4 das linhas `g2`, `g3`, `g4`. As somas das triplas são `36+167+42=245`, `179+54+185=418` e `66+197+72=335`. Total 998, média `998/9`. Agora quem forneceu uma tripla foi o vizinho **de baixo**; na saída anterior, o halo usado foi o **de cima**.

Ambas as contas executam exatamente a mesma expressão `a[(y+dy)*n+x+dx]`. A grande vantagem de colocar o halo ao lado da faixa no buffer local é dispensar no centro do stencil um condicional “se o vizinho for remoto, mande mensagem para obter este pixel”. A mensagem já trouxe a linha antes de percorrermos as colunas.

E na raiz, o que ocorre em paralelo? Ela calcula as saídas da linha 1 usando a linha 0, sua própria linha 1 e a cópia de `g2`. No centro `(1,2)`, as três triplas somam `131+6+137=274`, `18+149+24=191` e `161+36+167=364`. Resultado `829/9`.

O rank 1 e a raiz podem ter lido a tripla `161,36,167` ao mesmo tempo em seus espaços locais. No OpenMP teriam consultado posições de um vetor compartilhado; aqui uma das leituras é de uma cópia que cruzou uma interface. A aritmética local está preservada porque a cópia corresponde ao mesmo passe e às mesmas colunas.

Se o professor pedir uma justificativa concreta para a troca do halo, esse é um exemplo em que é possível nomear exatamente quais três parcelas faltariam a quem.

---

### 4.17 O segundo passe é o melhor teste mental da explicação

**Depois do `swap`, as linhas próprias já são do novo estado; os halos precisam ser renovados.**

Para ver quais valores faltam, conserve as frações da primeira imagem filtrada com um denominador comum. O **interior ao fim do passe 1** é:

$$
\frac{1}{9}
\begin{bmatrix}
674 & 829 & 728 \\
937 & 836 & 991 \\
944 & 1099 & 998
\end{bmatrix}
$$

A moldura corrente é zero. O rank 1 acaba de fazer `a.swap(b)`; os nomes `a` e `b` passaram a apontar para os blocos opostos.

Seus halos no bloco que agora é `a` **não** se tornaram válidos por mágica com a troca. São as linhas próprias internas que acabaram de ser produzidas. Para fazer o passe dois, os vizinhos devem renovar as cópias antes de qualquer leitura que dependesse delas.[^9]

O novo halo superior do rank 1 vem da linha global 1 produzida pela raiz: `0,674/9,829/9,728/9,0`. O novo halo inferior vem da linha global 4, que agora é uma moldura de zeros.

No primeiro passe `g4` tinha intensidades não nulas. Note o contraste: desta vez o envio de zeros é necessário porque o estado corrente do **verdadeiro vizinho** é zero; não se trata de receber de `MPI_PROC_NULL`. O rank 1 continua tendo um vizinho de baixo, e sua comunicação continua normal.

O que mudou foi o valor da linha própria que esse vizinho tem no buffer atual. Já a recepção de um rank de extremidade *do lado externo*, sem vizinho, não escreve zeros e não entrega linha de imagem alguma.[^9]

Agora some para o centro global `(2,2)` no segundo passe. Todos os nove valores internos da primeira saída entram na janela. A soma dos numeradores das três triplas é `2231+2764+3041=8036`. Como cada valor já representava nonos, a soma de intensidades é `8036/9`. Dividindo por nove para a nova média, resulta `8036/81`.

O que aconteceria se o rank 1 tivesse reutilizado o halo superior *do primeiro passe*? A tripla superior seria `18,149,24`, soma 191, em vez de `2231/9`. Mesmo que o programa continuasse lendo endereços dentro do buffer alocado, leria a **versão temporal errada** do dado. Eis por que verificar somente limites de índice não basta para responder sobre a correção matemática da decomposição.

A mesma observação explica por que os halos não são devolvidos por `Gatherv`. Depois do último cálculo, podem até descrever um estado anterior ou simplesmente conter valores não relevantes no bloco atual.

O resultado a ser reunido consiste nas linhas de que cada rank é dono, no estado posterior ao último `swap`; nelas, as colunas não calculadas têm a moldura correspondente ao buffer. Reunir halos trataria cópias auxiliares como saídas e perderia a correspondência uma posição global–um responsável.

É possível dizer em uma frase o que o exemplo demonstra: **uma linha física global tem um dono; sua versão lida por um vizinho precisa estar correta para aquele passe, mas essa cópia nunca vira uma segunda linha de saída**.

---

### 4.18 Onde uma execução pode esperar sem estar em deadlock?

**Esperar por um vizinho que ainda pode avançar não é deadlock.**

Suponha que o rank 1 entre na primeira `Sendrecv` antes do rank 2. A recepção especifica o vizinho de baixo e a tag 0; se a mensagem correspondente ainda não está disponível, o rank 1 pode passar algum tempo dentro da chamada. Isso, por si só, é uma espera normal: o rank 2 poderá avançar em suas instruções e oferecer justamente a mensagem esperada.

Para falar em deadlock, é preciso construir uma dependência circular ou uma espera sem parceiro capaz de progredir. “Demorou dentro de MPI” não basta como definição. O código não exige que os relógios dos vizinhos indiquem o mesmo instante ao entrarem nas chamadas. Exige que as operações correspondentes sejam alcançadas com informações compatíveis.[^9][^29]

Por que mencionar a distinção entre envio bloqueante e síncrono? Um envio padrão bloqueante, considerado separadamente, só precisa retornar quando seu buffer de envio puder ser reutilizado de acordo com as regras da chamada; uma implementação pode copiar a mensagem ou esperar por uma recepção.

Não se deve fazer uma prova de progresso que dependa de haver uma quantidade ilimitada de armazenamento interno para essas cópias. No desenho clássico errado de uma troca, cada lado começa um envio e só posta sua recepção *depois* que esse envio volta.

Se ambos os envios dependerem de recepções já postadas, a dependência é circular. A troca combinada permite oferecer a parte de recepção sem impor essa ordem local entre enviar primeiro e só depois estar pronto a receber.[^9][^29]

Desenhe as arestas para a tag 0 do projeto: todo rank ativo com vizinho acima oferece sua primeira linha a esse vizinho, e todo rank ativo com vizinho abaixo está disposto a receber a primeira linha desse vizinho.

O envio de `r+1` casa com a recepção de `r`. Onde não há vizinho, o parceiro nulo conclui a parte correspondente sem demandar um par real. Para a tag 1 os papéis se invertem: o envio de `r` casa com a recepção de `r+1`.

Esse pareamento e a construção combinada, juntos, explicam a organização; apenas citar o nome `MPI_Sendrecv` sem desenhar os pares seria insuficiente. Se duas pontas combinadas esperassem tags incompatíveis, o simples uso dessa função não forneceria as mensagens ausentes.[^9]

Há um detalhe sutil sobre os passes: as tags não mudam com `p`. Por que isso não faz o halo do passe seguinte chegar como se fosse do atual?

Para um par fixo de ranks, o comunicador, as origens especificadas e a sequência das chamadas determinam uma ordem das mensagens que poderiam casar entre si. Cada rank ativo executa as duas operações bloqueantes do passe, calcula, troca buffers e só então volta às chamadas com as mesmas tags.

Não há pedidos pendentes concebidos para buscar indiscriminadamente qualquer origem ou qualquer passe. Entre duas pontas sucessivas da mesma interface, a sequência é compatível e as mensagens correspondentes não podem simplesmente ultrapassar uma à outra sob estas condições. Isso não requer que um rank distante, sem aquela interface, tenha entrado na mesma fase no mesmo instante.[^9][^29]

Compare o desenho com uma alternativa **hipotética** não bloqueante. Receber e enviar poderiam ser iniciados, e as linhas estritamente internas de uma faixa alta poderiam em princípio ser calculadas antes de se completar a recepção das linhas de fora.

Seria preciso distinguir saídas que não dependem de nenhum halo e saídas que dependem deles, acompanhar os pedidos e garantir conclusão antes de ler buffers recebidos ou modificar buffers de envio. Com uma faixa de uma ou duas linhas pode não sobrar sequer uma linha de trabalho que esconda a espera.

A possibilidade conceitual de sobreposição não é uma medida de ganho e não é o que o [arquivo L88–109](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L88-L109) faz. A decisão implementada privilegia uma regra temporal clara: quando se entra na varredura de `y`, os halos necessários **daquele rank** já estão disponíveis.[^29]

---

### 4.19 Os três casos-limite que esclarecem o papel de cada rank

#### Um único rank

`linhas=n`, `inicio=0`, `ativos=1`. Os dois vizinhos são `MPI_PROC_NULL`. Mesmo assim existem inicialização do ambiente, vetores globais e locais, as chamadas a `Scatterv` e `Gatherv` com a raiz como participante, e as consultas ao relógio. Os dois `Sendrecv` podem ser chamados a cada passe pelo rank ativo, mas não transportam linhas para outro rank.

A raiz calcula todo o interior com a mesma regra local. Dizer que o tempo de comunicação instrumentado precisa ser exatamente zero porque não há outro processo seria confundir mensagens de halo que cruzam uma interface com tempo gasto dentro de chamadas classificadas como comunicação. A [primeira amostra do CSV](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L1-L2) registra as grandezas por esse segundo critério.[^12][^9][^25][^20]

#### Um rank por linha

Para `n=5` e cinco processos, `contagens` vale cinco em todas as posições: cinco elementos por faixa de uma linha. Os ranks 0 e 4 não escrevem nenhum pixel de stencil, pois suas únicas linhas próprias são as bordas globais. Ainda assim suas linhas são entregues a vizinhos que delas precisam.

Os ranks 1, 2 e 3 têm, cada um, uma linha interna; para cada passe, cada um depende das duas linhas que recebe em seus halos. Um rank de borda não pode simplesmente desaparecer da comunicação sob o argumento de que seu número de saídas internas é zero.

Observe a ordem dos testes: [L87](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L86-L94) pergunta se há **linhas próprias**; só em [L98–100](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L97-L100) se pergunta se uma delas é **borda física**. Esses predicados não selecionam o mesmo conjunto.

#### Mais ranks que linhas

Para `n=3` e cinco processos, a divisão inteira dá zero e o resto dá três. Os ranks 0, 1 e 2 ficam com uma linha cada; os ranks 3 e 4 ficam com zero.

Os dois últimos não são vizinhos de ninguém e saltam o bloco de troca/cálculo. Continuam, no entanto, pertencendo ao comunicador e participando das coletivas, com contagem de pixels zero onde for pertinente. Há apenas uma saída interna em toda a imagem, localizada no rank 1.

Não se obtêm cinco cálculos produtivos de pixel porque o lançador aceitou cinco processos. O ponto a ponto organiza os participantes com dependências de dados; a coletiva organiza todos os integrantes de um grupo previamente definido. O predicado `if (linhas)` não cria um novo comunicador nem diminui o grupo `MPI_COMM_WORLD`.[^22][^12][^25]

Há ainda uma forma limpa de conferir a entrada e a saída **sem filtro** no modelo: tome `passes=0`. A distribuição ainda tem de colocar as linhas iniciais em cada `a`.

O laço de passes não é percorrido; não há `swap` nem comunicação de halo nessa execução. A reunião devolve os segmentos próprios de `a` à raiz. Por composição das duas tabelas iguais de contagens e deslocamentos, a sequência reunida deve representar a imagem de entrada.

Conceitualmente, esse caso isola as coletivas: uma descrição que mande reunir `b`, ou que comece a reunião no início do halo superior, já não recuperaria a imagem inicial. A capacidade de explicar o caso zero mostra se o expositor seguiu os papéis dos buffers em vez de memorizar “sempre mande o vetor de saída chamado b”.

Os casos-limite não são uma recomendação de executar o experimento de velocidade com imagens minúsculas. Servem para distinguir condições lógicas que se parecem nas entradas grandes. Um rank pode ser participante de uma coletiva mesmo que não contribua com pixels; pode enviar um halo útil sem escrever saídas internas; pode calcular sozinho com tempo contabilizado como comunicação; e pode devolver um estado inicial sem nunca ter entrado num passe.

Em cada frase a distinção nasce de um par específico de linhas do fonte e da semântica da chamada, sem exigir hipóteses sobre posição no cluster ou estratégia interna da biblioteca.

---

### 4.20 `Gatherv`: por que reunir na raiz é uma reconstrução de coordenadas

Leia [L113–115](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L113-L115) na perspectiva do rank 1 da imagem cinco por cinco. O ponteiro enviado é a primeira posição da primeira linha própria, com dez floats a partir dali.

Se for depois do primeiro passe, o índice local 7 contém `836/9`, o centro da linha global dois. O segmento próprio começa no índice local 5; portanto esse valor está no deslocamento dois dentro do segmento. A raiz deposita o segmento no deslocamento global dez e, somando esses dois, obtém índice global doze.

Dividido pela largura cinco, isso corresponde à linha dois e à coluna dois, exatamente o centro que queríamos reencontrar. A operação não precisa transmitir um par `(y,x)` junto com cada pixel porque a tabela de deslocamentos e a ordem contígua dos elementos já codificam essas coordenadas.[^25]

O que mudou em relação a `Scatterv`? Na distribuição, os vetores de contagens e deslocamentos descreviam **de onde** tirar cada parte no buffer de envio da raiz, na unidade da extensão do tipo de envio.

Na reunião, agora descrevem **onde** escrever cada parte no buffer de recepção da raiz, na unidade da extensão do tipo de recepção. Em ambos os casos os tipos do projeto são `MPI_FLOAT`, por isso a mesma aritmética de elementos serve para os dois sentidos.

O `sendcount` de cada rank na reunião é um número; `recvcounts` na raiz contém a série de números esperados de todas as origens. A forma inversa entre os contratos não significa que a biblioteca se lembre automaticamente da chamada `Scatterv` anterior. Estes argumentos precisam ser informados explicitamente de novo.[^12][^25]

Suponha que um processo termine o cálculo cedo. Não precisamos designar às linhas dele “o próximo espaço livre” na raiz quando sua mensagem chegar.

Se o rank 2 de um caso com três ranks acabasse primeiro, as suas linhas ainda iriam para a posição reservada à parte 2, não para o início da imagem. A ordem lógica do resultado é dada pelos índices de rank nos vetores e pelos deslocamentos indicados.

Isso explica por que o checksum pode ser computado depois na mesma ordem linear do sequencial e por que reunir um vetor inteiro é útil para uma comparação posição a posição. O *tempo de chegada* não se torna uma terceira coordenada da imagem.[^25]

Para visualizar o que daria errado ao incluir halos, volte ao buffer `[g1 | g2 | g3 | g4]` do rank 1 **como mapa de endereços**, independentemente de quais valores de halo ainda estejam válidos no fim. O segmento que ele deve devolver é `[g2 | g3]`.

Enviar uma linha extra a partir da linha local zero faria a primeira posição destinada a `g2` receber conteúdo reservado a uma cópia de `g1`. Poderia haver contagens inconsistentes, duplicação de conteúdo ou pixels de um passe anterior.

A raiz não examina cada float para reconhecer “este parece halo”; apenas aplica o contrato tipado que seus argumentos descrevem. Excluir halos é responsabilidade da combinação de ponteiro inicial e quantidade, não um comportamento especial de `Gatherv` para imagens.

A palavra “reconstrução” aqui também não significa reconstruir a imagem original a partir de uma versão borrada. O filtro não está sendo invertido. Reconstrói-se a **disposição global** das saídas após `P` passes: cada pixel resultante encontra sua posição única no quadro.

`Gatherv` ignora o significado visual dos dados, assim como `Scatterv` não conhecia o significado de raio de filtro. A separação entre comunicação e matemática é produtiva para a fala: a norma define a movimentação de segmentos; o domínio, a escolha dos buffers e os índices mostram por que essa movimentação remonta precisamente o quadro que queremos apresentar.

---

### 4.21 Um resultado na raiz, uma decisão para todos

**Siga o destino de cada dado:**

1. **Imagem → raiz.** `Gatherv` reúne os segmentos sem combinar seus valores. A raiz precisa percorrer os pixels na ordem da imagem.
2. **Tempos → três máximos na raiz.** `Reduce` combina valores com um operador. A raiz quer o maior valor de cada contador, não uma tabela com uma linha por rank.
3. **Decisão da raiz → todos.** `Bcast` dissemina o estado de sucesso para que cada instância encerre com um código coerente.

As três coletivas, portanto, não são três nomes para “sincronizar o grupo”. Elas têm contratos diferentes.[^25][^26][^27]

Para ler `MPI_Reduce` em [L117–119](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L117-L119), numere as posições do vetor: zero é o tempo total local até aquele ponto; um é tempo local acumulado em comunicação; dois é tempo local acumulado em computação. `count=3` significa três elementos em cada contribuição e três elementos de resultado na raiz. Não significa que obrigatoriamente haja três processos.

Se houver oito processos, serão oito vetores da mesma forma, e para cada coluna se encontrará o máximo naquela coluna sobre os oito. `MPI_DOUBLE` corresponde ao tipo dos tempos; `MPI_MAX` é o operador.

Se a pergunta for “onde está o rank mais lento?”, a rotina devolve o **valor** do maior total, não o número de rank que o atingiu. Nenhum dos três doubles de `maximos` guarda um identificador.[^26]

Na raiz a [soma em L127–129](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L121-L130) percorre os dados reunidos, não os contadores de tempo. Seria concebível produzir um resumo escalar combinando somas locais, mas isso não atenderia à necessidade de possuir a imagem inteira para `memcmp`.

Também mudaria a árvore de adição de ponto flutuante em relação a percorrer os pixels na ordem armazenada. O fonte escolhe primeiro obter o quadro e só depois percorrê-lo. Se `--validate` estiver presente, a comparação é com a representação dos valores esperados produzidos por uma referência interna no rank 0.

Pode-se apontar o `sizeof(float)` e o número de elementos para explicar por que o tamanho passado a **essa função C++** é em bytes, enquanto os `counts` das coletivas são quantidades de elementos MPI. Misturar as duas unidades levaria a uma interpretação muito diferente para as linhas adjacentes do mesmo arquivo.[^25]

Agora leia `MPI_Bcast(&sucesso,1,MPI_INT,0,MPI_COMM_WORLD)`. Um único inteiro é suficiente para que cada rank saiba qual caminho de retorno tomar. Não há redução por máximo ou soma de sucessos locais: quem tem o vetor completo e a referência interna é a raiz, portanto é lá que se decide.

Antes de receber o valor transmitido, outro rank não teria como inferir a decisão olhando apenas sua faixa, ainda que tivesse feito toda a computação local sem nenhum aviso. Depois de participar, cada um tem uma cópia local do inteiro anunciado. A instrução seguinte não os transforma num processo único: cada instância chega a `MPI_Finalize` e retorna de seu próprio `main`.[^22][^27]

Observe a posição do `if (rank == 0)`. Ele contém a comparação e a impressão, não as coletivas de que os demais ranks são participantes. O broadcast vem **depois da chave** que fecha esse bloco.

Se a raiz fosse a única a chamar uma coletiva sobre `MPI_COMM_WORLD`, não bastaria usar 0 como argumento `root`: raiz designa quem tem o papel especial na operação, não quem deve chamar a operação.

Todos os participantes devem entrar em chamadas coletivas compatíveis, na ordem exigida no mesmo comunicador. Ao ler um exemplo SPMD, vale passar o dedo nas chaves e listar o caminho dos ranks não raiz. Para este código esse caminho também chega a `Gatherv`, `Reduce`, `Bcast` e `Finalize`.[^22][^29]

---

### 4.22 Como ler as quatro fronteiras do relógio sem misturar processos

**O intervalo total começa depois da barreira e termina depois da coleta, antes da redução.** Leia as marcas abaixo na ordem em que *um mesmo rank* as registra.

#### Primeira fronteira: o grupo está pronto para começar a parte medida

Cada rank chega à [barreira da L80](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L79-L85) depois de calcular suas tabelas e alocar os vetores. A raiz já construiu a entrada. `MPI_Barrier` pede que todos os membros do comunicador tenham entrado antes de um participante voltar dessa operação; isso não obriga todos a voltar no mesmo ciclo de relógio. O primeiro `MPI_Wtime()` do total está na linha seguinte.

Consequentemente, o tempo que um rank gastou na espera da barreira antes de registrar a marca inicial não está no total impresso. Inverter a ordem das duas linhas mudaria a interpretação. A ordem atual ajuda a aproximar os pontos de início dos intervalos sem pedir que relógios de máquinas diferentes indiquem exatamente a mesma hora.[^28]

#### Segunda fronteira: os pixels próprios estão distribuídos

Outra marca local é guardada em `t` logo antes do `Scatterv`, e uma diferença após a chamada é acrescentada a `comunicacao`. O que um rank consegue medir por esse par de leituras é o tempo que **ele** passou naquele trecho. Inclui a duração até ter os dados locais utilizáveis e pode incluir espera por progresso em outros participantes.

Não decompõe tempo de cópia, tempo de transporte e tempo ocioso. O fato de a biblioteca já ter retornado para um participante não lhe dá um carimbo universal de término da distribuição para todo o grupo. Ele pode continuar no caminho previsto; as próximas chamadas e as dependências de dados estabelecem as relações seguintes.[^12][^28][^29]

#### Terceira fronteira: em cada passe, primeiro comunicação, depois computação

Em [L88–96](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L88-L96) marca-se antes das duas trocas e acumula-se o intervalo depois de ambas. Não há dois campos separados que permitam ler “só o custo da tag 0” na saída. O novo valor de `t` marca o início dos laços locais e da troca de buffers; o tempo dessa parte é acrescentado a `computacao` em [L108–109](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L108-L109).

Um rank com linha física de borda ainda pode passar pelas mensagens e entrar no laço para descobrir que deve pular a conta. Um rank sem linha nenhuma não entra no bloco `if (linhas)`. Assim zero centros úteis não implica necessariamente zero tempo naquele contador; o contador mede a duração de um trecho de código, não um número exato de operações aritméticas.

#### Quarta fronteira: as linhas próprias foram reunidas

A marca antes do `Gatherv` e a diferença logo após são adicionadas a `comunicacao`. Forma-se então `locais[0]` com a diferença entre o relógio atual e `total_inicio`. Só depois acontece a redução. Portanto o tempo gasto em `Reduce` para escolher os máximos não entra no total local que ele está reduzindo; tampouco entra o cálculo da referência opcional.

É a diferença entre medir **produzir o resultado no intervalo escolhido** e medir todo o tempo percebido por quem lançou o comando no terminal. Um observador externo ainda vê a inicialização de MPI, a preparação, a opção de comparação se usada, a impressão e o encerramento, entre outros custos.[^25][^26][^28]

Para discutir relógios, escolha sempre o que está sendo subtraído. Um `MPI_Wtime()` de um rank menos um `MPI_Wtime()` anterior **do mesmo rank** dá um intervalo local em segundos. Subtrair diretamente um instante de um rank de outro instante de outro rank, sem garantias adicionais sobre relógios, seria uma operação de interpretação bem mais delicada.

Não é isso que o vetor `locais` faz. Cada processo primeiro transforma suas marcas em durações locais; a operação coletiva compara as durações. O prefixo “máximo” na explicação da saída é tão importante quanto a unidade segundos, porque o consumidor final não está vendo o relógio exclusivo da raiz nem a média dos relógios dos participantes.[^26][^28]

---

### 4.23 Um exemplo real: por que os máximos podem somar mais que o total

Abra a [linha de quatro processos, `N=2048`, repetição 2](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L17), nos dados de desenvolvimento. Os campos são aproximadamente `tempo_s=0,159896`, `comunicacao_s=0,042804` e `computacao_s=0,145752`. A soma dos dois últimos é `0,188556`, maior que o primeiro. Uma primeira hipótese natural seria “contaram o mesmo intervalo duas vezes”.

Antes de procurar qualquer defeito, volte à [assinatura da redução](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L117-L119): esse CSV não apresenta a decomposição de **um rank escolhido**. Ele apresenta o máximo do total, o máximo da comunicação e o máximo da computação, calculados **coluna por coluna**. A diferença não prova nem duplicação de contagem nem sobreposição explícita de comunicação e computação dentro de um processo.[^26][^20]

Podemos deduzir por que isso acontece apenas com uma desigualdade. Para cada rank `r`, escreva `c_r` e `k_r` para seus tempos de comunicação e computação. Para qualquer `r`, vale `c_r ≤ max(c)` e `k_r ≤ max(k)`. Somando, `c_r+k_r ≤ max(c)+max(k)`. Portanto o maior dos somatórios locais também não excede a soma dos máximos. A igualdade aparece, por exemplo, quando um mesmo processo atinge ambos os máximos.

Se um rank acumula muita computação enquanto outro passa mais tempo esperando dentro das mensagens, podem ser processos diferentes. Há ainda instruções e marcas de relógio que entram no intervalo total sem estarem classificadas exatamente como uma das duas parcelas. A prova é sobre a operação de máximo; não impõe uma igualdade exata entre os três campos impressos.

Quais perguntas podem ser respondidas por essa linha?

Podemos dizer que a maior duração local do trecho total foi cerca de 160 milissegundos e que o maior acúmulo de duração nas chamadas instrumentadas de comunicação foi cerca de 43 milissegundos. Não podemos apontar o rank de cada máximo, medir uma latência de rede por mensagem dividindo diretamente por trinta, nem concluir que 43 milissegundos são a parcela exata removível do caminho mais lento.

Esse último salto exigiria saber **em que rank e em qual passe** a espera ocorreu, se estava no caminho que limita a conclusão e o que mudaria para os outros participantes se a removêssemos. O arquivo mede precisamente certas durações; a interpretação ganha qualidade quando respeita a forma como foram agregadas.[^26][^28][^20]

Compare agora as [duas repetições com oito processos](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L22-L23) para a mesma imagem. Os totais são próximos, cerca de 120 e 121 milissegundos, e os máximos de comunicação também, cerca de 12,5 e 13,7 milissegundos.

Não há contradição: estamos comparando execuções diferentes, e em cada uma os máximos são calculados separadamente. Aqui as amostras concordam, o que é reconfortante, mas não transforma o máximo da comunicação e o máximo da computação em medidas do mesmo rank. Um gráfico que apresenta apenas a mediana do total esconde essa separação; o CSV de componentes dá mais contexto, mas ainda não identifica uma causa isolada.

Se o professor perguntar “por que escolheu mostrar ambos?”, a melhor resposta é que um dá a escala de duração percebida e o outro localiza variação em trechos de comunicação ou cálculo. Tratar os dois como intercambiáveis desperdiça parte da informação coletada.[^20]

Uma versão curta dessa prova, com os números de 8p/4096, está no [§4.27.5](#maximos).

---

### 4.24 Mensagens por passe, bytes por corte e trabalho útil

Considere dois níveis de contagem. Para um rank ativo o fonte possui duas invocações de `Sendrecv` por passe. Para o grupo de `a` ranks ativos há `2a` invocações locais por passe.

Isso **não** dá automaticamente `2a` mensagens de dados que cruzam interfaces. Desenhe os `a−1` cortes da cadeia: um envio real em cada sentido por corte, logo `2(a−1)` envios reais. As partes com parceiro `MPI_PROC_NULL` não transportam dados. Uma invocação local num rank interior pode ao mesmo tempo contribuir com um envio em um corte e uma recepção em outro.

Se `a=1`, permanecem as duas invocações locais, mas não há corte e o volume de halo trocado entre ranks é zero. `Scatterv` e `Gatherv` entram uma vez cada na execução, em outra classe de comunicação.[^12][^9][^25]

Faça uma escala numérica compatível com a demonstração: `N=2048`, `q=4`, `P=30`. Há três cortes e seis linhas enviadas por passe. São `6×2048=12.288` floats por passe e 368.640 floats nos trinta passes.

Se nesta conta adotarmos quatro bytes por float, isso equivale a 1.474.560 bytes de **carga útil lógica** de halos no grupo durante o laço. Não estamos contando cabeçalhos, duplicando as recepções, incluindo pixels da distribuição inicial ou medindo tráfego efetivo de DRAM ou de uma rede física.

Cada passe produz `2046²=4.186.116` saídas internas, cada qual com nove contribuições. Em uma frase: existe muito mais trabalho aritmético potencial do que linhas trocadas, mas o custo por operação de uma classe não é igual ao da outra. Contar pixels por si só não prevê o tempo.[^3][^9]

Mantendo o mesmo `N` e dobrando para oito processos, a faixa média tem aproximadamente metade da altura. O grupo agora tem sete cortes e catorze linhas enviadas por passe. Para um rank interior a largura da sua mensagem continua 2048 floats, e o número de chamadas por passe continua dois.

Seu trabalho local encolheu, mas a quantidade de dados que esse rank interior entrega a vizinhos por passe não caiu pela metade. É uma razão geométrica para a eficiência forte poder diminuir.

Não quer dizer que o tempo total necessariamente vá aumentar: a diminuição do trabalho por rank ainda pode superar o custo relativo adicional. Os [pontos de quatro e oito no CSV comparativo](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L23-L28) permitem distinguir “houve aceleração adicional” de “o ganho foi proporcional aos recursos”.[^3][^20]

O número de bytes não é a única característica de uma mensagem. Uma transferência curta ainda exige casar seus participantes e encaminhar os dados; uma transferência longa pode ser mais sensível à largura de banda disponível. Além disso, a comunicação bloqueante pode fazer um rank contabilizar espera causada por outro que ainda calculava.

Por isso um quociente de bytes de halo pelo `comunicacao_s` publicado não mede diretamente a largura de banda de uma conexão. O numerador seria o volume do **grupo em halos** e o denominador, o máximo local de durações que **também incluem as coletivas**.

Os dois já não têm o mesmo escopo. Um argumento dimensional evita esse erro antes de fazer a divisão. Para comparar a escalabilidade MPI com o modelo teórico, fale primeiro em dependências, volumes e tempos que tenham sujeitos bem definidos.[^3][^28]

---

### 4.25 Quatro leituras do mesmo protocolo, conforme a pergunta da banca

#### Leitura pelas unidades

A raiz distribui um vetor de floats, as contagens são quantidades de elementos do tipo MPI correspondente, os deslocamentos são múltiplos da extensão desse tipo e o próprio C++ usa aritmética de ponteiros em unidades do tipo apontado. Uma linha ocupa `n` elementos, por isso `a.data()+n` começa na primeira linha própria. Tempos são segundos em `double`, a redução recebe três desses valores, e a decisão final cabe em um `int`.

Se alguém falar em “três imagens reduzidas” por haver um três na L119, ou em “n bytes por vizinho” por haver um `n` na L89, basta confrontar a contagem com o datatype ao seu lado. É um modo de ler a API que se transfere de uma chamada para a seguinte sem perder a unidade concreta do exemplo.[^12][^9][^26]

#### Leitura pelas versões do dado

Antes do laço, a informação que viaja é o estado inicial sem filtrar. No início de cada passe, a informação que viaja entre vizinhos é a linha própria do estado imediatamente anterior.

No fim da reunião, a informação que viaja à raiz é a última versão **própria** de cada segmento, começando depois do halo. Os campos de desempenho que seguem não são intensidades de imagem. Finalmente, o bit lógico de sucesso representado por um inteiro não identifica pixels divergentes; transmite a decisão da raiz.

Essa leitura é a mais útil quando o professor pergunta “por que não se faz um único broadcast da imagem no começo e pronto?”. Mesmo que houvesse cópias completas inicialmente, os valores das linhas internas mudariam a cada passe e precisariam ser mantidos disponíveis no estado correto.[^12][^9][^25][^27]

#### Leitura pelos participantes

Uma troca ponto a ponto exige parceiros compatíveis naquela interface. Uma coletiva, mesmo quando recebe um parâmetro que só é significativo na raiz, exige a participação compatível do comunicador.

Um rank sem trabalho útil pode ser indispensável a uma das duas coisas: se tem uma linha própria de moldura, fornece dados ao vizinho; se não tem linha, ainda entra nas coletivas. Em [L113–134](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L113-L134) a raiz centraliza a reconstrução, o relato e a decisão, mas não centralizou a computação de todas as médias.

Isso distingue o programa de um mestre que despacha tarefas de pixel individualmente e fica esperando resultados avulsos. No caminho crítico local da varredura só há leituras de vetores locais, já abastecidos pelas trocas no início daquele passe.[^22][^9][^29]

#### Leitura por evidências

Se a pergunta for sobre garantias de uma rotina, use a seção correspondente da norma e a man page da versão 4.1.6; por exemplo, a unidade de `displs` em `Scatterv`. Se for sobre o significado geométrico de `displs`, use a construção de faixas em [L63–71](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L63-L71): a norma não exige que um deslocamento corresponda a uma linha de imagem.

Se for sobre um ponto de speedup, leia a linha de dados, o numerador e o escopo dos relógios. Essa separação permite defender uma conclusão concreta sem dar à documentação da biblioteca a autoria de uma decisão específica do grupo, nem tentar provar uma regra de MPI apenas porque uma execução particular teve determinado tempo.[^12][^28][^20]

---

### 4.26 Para onde vai a memória quando aumentamos `-np`?

**A raiz conserva a imagem global; cada rank aloca dois buffers para a sua faixa e os halos.** Para quantificar essas duas parcelas, é preciso contar as linhas alocadas. Leia a [alocação L75–77](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L72-L77).

Para o rank com `L` linhas próprias, cada vetor de trabalho contém `(L+2)N` floats, dos quais `2N` elementos, duas linhas inteiras, são reservados aos halos. Para os dois vetores, o total é `2(L+2)N`. A raiz também armazena a imagem global de `N²` floats, e todos os ranks guardam metadados inteiros de repartição.

Portanto, dizer “dividir em quatro divide toda a memória da raiz por quatro” é incorreto mesmo se as linhas forem perfeitamente divisíveis. A parte de trabalho local diminui, mas a raiz conserva o quadro global para distribuir e recolher.

Some apenas `a` e `b` de todos os ranks. Se `q` processos participam, a soma das alturas próprias é `N`, e há duas linhas auxiliares por vetor por processo. O total dos dois buffers de trabalho do grupo é, pois, `2N²+4qN` floats.

Essa contagem inclui também os vetores de um rank sem linha própria, pois a expressão soma duas linhas mesmo se `L=0`. Não representa a memória total dos processos, do runtime, dos metadados, das mensagens ou da referência opcional.

Serve para quantificar uma consequência específica da organização: a mesma quantidade de linhas próprias está espalhada pelo grupo, mas a reserva de espaço para guardar cópias de vizinhos cresce com o número de fronteiras potenciais.

Já o volume de **mensagens de halo** por passe depende do número de ranks *ativos* e não conta extremidades nulas. Contar armazenamento reservado e contar dados transmitidos são operações distintas.

Volte à imagem cinco por cinco, três ranks, e faça as somas sem aproximação. Os dois primeiros ranks têm duas linhas próprias e dois halos, vinte floats por vetor; o terceiro tem uma própria e dois halos, quinze por vetor.

Nos dois buffers por rank isso dá `40+40+30=110` floats no conjunto. Pela fórmula geral, `2×25+4×3×5=110`. A raiz detém ainda 25 floats em `global`, totalizando 135 nesses objetos junto ao grupo. No mesmo exemplo, cada passe precisa de quatro linhas de cinco floats efetivamente enviadas entre vizinhos, ou 20 floats, não sessenta.

A diferença vem em parte de reservar halos nos dois buffers para poder alterná-los e em parte de reservar também no lado de fora de ranks de extremidade, embora não exista um vizinho real nessa direção.

E na comparação opcional?

Em [L121–126](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L121-L126), somente a raiz obtém `esperado` chamando `referencia`; essa função [gera seus próprios vetores e executa os passes](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L29-L45). Isso aumenta temporariamente o armazenamento e o trabalho da execução em que a comparação foi solicitada. Não multiplica pelo número de ranks o custo de produzir uma referência completa, nem entra retroativamente no total local que já foi entregue a `MPI_Reduce`.

Essa observação responde tanto à pergunta sobre por que o rank zero pode consumir mais memória quanto à pergunta sobre por que o comando completo pode levar mais tempo de relógio externo que o `tempo=...` impresso.

Com isso é possível encerrar uma defesa pela mesma linha por onde se começou: `linhas+2` tem consequências locais, coletivas e temporais bem precisas. Localmente garante endereços para dois halos; para o grupo aumenta a reserva de armazenamento; no decorrer dos passes permite trocar papéis sem realocar as faixas.

Não determina sozinho quantos dados serão enviados, em qual relógio entrarão nem quanto speedup se obterá. Para responder a essas outras perguntas precisamos respectivamente do pareamento de `Sendrecv`, das marcas de `MPI_Wtime` e dos tempos observados. Localizar a expressão certa para cada conclusão é parte do domínio do algoritmo distribuído.[^9][^28][^20]

---

### 4.27 Sete perguntas de arguição que os dados já respondem

**Estas são as perguntas em que o número pode ser decorado ou entendido.** Em cada uma, comece pela linha que sustenta a resposta e termine no limite da conclusão. Os valores abaixo são da campanha `forte`; as linhas apontam para o CSV, não para uma memória do grupo.

#### 1. O baseline de 1024 é ruidoso. O que ainda se pode concluir?

As duas repetições válidas estão em [baseline_medicoes.csv L2–L3](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/dados/forte/baseline_medicoes.csv#L2-L3): `0,109611` e `0,125065` s. A [mediana](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/dados/forte/baseline_resumo.csv#L2) é `0,117338` s e o desvio-padrão é `0,010928` s; a diferença entre as duas amostras é cerca de 13% da mediana.

O protocolo descarta uma execução de aquecimento e grava as duas seguintes. O CSV não mostra o aquecimento; mostra duas medições reais. O CSV não registra afinidade de CPU nem frequência, então sozinho não autoriza atribuir a diferença a turbo, migração ou cache.

O que sobrevive: a ordem de grandeza e o fato de 1024 ser o ponto mais ruidoso do baseline. Não use 1024 para defender uma diferença de 2–3% em speedup ou eficiência; para essa comparação, prefira 2048 e 4096. Com duas amostras, a mediana é a média delas — não é uma estimativa robusta de cauda.

#### 2. Por que oito processos em 4096 ficaram mais lentos que quatro?

Os resumos estão em [mpi_resumo.csv L10](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_resumo.csv#L10) e [L13](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_resumo.csv#L13): `0,532609` s com quatro processos e `0,575562` s com oito. O oito é cerca de 8% mais lento; os speedups são `3,45×` e `3,19×`. As repetições brutas são `0,521875/0,543343` e `0,586687/0,564437`; as duas amostras de oito ficam acima das duas de quatro, então não é só a mediana de um par ruidoso.

Em escala forte, dobrar os ranks divide as linhas por rank, mas não divide o custo de fronteira: cada rank interior continua trocando `N` floats com cada vizinho por passe, e o número de cortes sobe de três para sete. O volume de halo do grupo sobe de cerca de 2,95 MB para 6,88 MB em 4096, enquanto o trabalho por rank cai. A comunicação máxima medida também sobe: `44,0/61,3 ms` com quatro e `203,3/219,5 ms` com oito, nas [linhas L18–L19](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L18-L19) e [L24–L25](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L24-L25).

O que não se pode concluir: que a causa seja uma só. Os dados sustentam “mais comunicação e coletivas com menos trabalho por rank”; não separam latência, largura de banda, espera nas coletivas e desbalanceamento. E o tempo MPI inclui `Scatterv` e `Gatherv`, então não é a mesma fronteira do tempo OpenMP.

#### 3. A comunicação medida é só halo? Por que as coletivas dominam?

[`comunicacao_s`](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L18-L19) é o máximo, entre os ranks, da soma de `Scatterv`, das duas `Sendrecv` por passe e de `Gatherv`, incluindo espera. Não é “bytes de halo divididos por uma taxa”.

Em `N=4096`, a imagem tem `4096² = 16.777.216` floats, ou `67,1 MB`. `Scatterv` envia esses `67,1 MB` da raiz e `Gatherv` recebe outros `67,1 MB`: cerca de `134,2 MB` em coletivas. Os halos de oito ranks, com 14 linhas por passe durante 30 passes, somam `14 × 4096 × 4 × 30 = 6,88 MB`. As coletivas movem quase vinte vezes mais bytes.

Por isso a frase “a comunicação é só a troca de halos” é falsa para este programa. O halo é a comunicação **recorrente**; a distribuição e a coleta são as maiores transferências. Não se divide `6,88 MB` por `203 ms` e se chama o resultado de largura de banda: numerador e denominador têm escopos diferentes, e o denominador é um máximo local de duração, não um volume de grupo.

#### 4. Por que a eficiência OpenMP cai quando `N` cresce?

As eficiências estão nas [linhas L11–L16 de metricas.csv](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L11-L16): com quatro threads, `93,2%`, `84,2%` e `83,6%` para 1024, 2048 e 4096; com oito, `76,4%`, `60,6%` e `59,5%`. A eficiência é `S(q)/q`. Há duas quedas distintas: com `N` fixo, `S` cresce menos que `q` ao passar de quatro para oito threads; com `q` fixo, `S` diminui quando `N` cresce, porque o tempo paralelo cresce mais que o sequencial. As duas aparecem na tabela.

O stencil lê nove vizinhos por saída e tem baixa intensidade aritmética. Quando `N` cresce, o conjunto de trabalho cresce e todas as threads disputam a mesma hierarquia de memória; esse efeito tende a piorar a eficiência. O custo fixo da região paralela por passe, ao contrário, fica relativamente menor com `N` maior e tenderia a melhorá-la. O sinal observado é a resultante dessas forças, não a prova de uma delas. Para atribuir a queda à banda de memória seria preciso medir tráfego ou contadores, o que a campanha não fez.

A colocação das threads também pode mudar o resultado: o script define `OMP_NUM_THREADS` e `OMP_DYNAMIC=FALSE`, mas não fixa `OMP_PROC_BIND` nem `OMP_PLACES`.[^31] Oito threads em oito núcleos físicos com 16 threads lógicas depende de SMT e do escalonador; sem esse controle, a curva é descritiva, não uma lei.

#### 5. Por que `max(comm) + max(comp)` pode ser maior que `max(total)`?

<a id="maximos"></a>

Em [8p/4096, L24–L25](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L24-L25), as duas repetições têm totais `0,586687` e `0,564437` s, comunicação máxima `0,203298` e `0,219457` s e computação máxima `0,538776` e `0,523612` s. As somas dos máximos são `0,742075` e `0,743069` s, maiores que os totais.

A redução da [L117–L119](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L117-L119) calcula **coluna por coluna**. Para cada rank `r`, `c_r ≤ max(c)` e `k_r ≤ max(k)`; logo `c_r+k_r ≤ max(c)+max(k)`. Portanto o maior dos somatórios locais não excede a soma dos máximos. O total impresso é esse somatório mais os trechos não classificados; a soma dos máximos pode, por isso, ficar acima do total medido. A igualdade não é uma consequência da redução: exigiria que o mesmo rank detivesse os dois máximos e que os trechos não classificados não pesassem.

Não há garantia de que o rank da comunicação máxima seja o da computação máxima, nem de que o total máximo seja de um deles. Há ainda instruções e marcas de relógio no total que não são classificadas como comunicação ou computação. A prova é sobre a operação de máximo; ela não autoriza dizer que os `203 ms` são exatamente a parcela removível do caminho crítico.

#### 6. Por que MPI e OpenMP têm tendências opostas ao dobrar de quatro para oito?

As razões entre os **speedups** de oito e de quatro estão nas [linhas L11–L16](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L11-L16) e [L23–L28](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv#L23-L28). No OpenMP, `S(8t)/S(4t)` dá `1,64`, `1,44` e `1,42` para 1024, 2048 e 4096. No MPI, `S(8p)/S(4p)` dá `1,40`, `1,20` e `0,93`.

O OpenMP ganha com threads porque compartilha a memória: não há cópia de halos entre processos, mas há disputa por cache e banda. O MPI ganha com ranks enquanto o trabalho por rank cai mais do que o custo de comunicação sobe; em 4096, o padrão se inverte, de forma consistente com o custo de halos e coletivas, e o tempo médio de oito fica acima do de quatro.

As duas curvas não têm a mesma fronteira: o tempo OpenMP cobre os passes; o MPI cobre `Scatterv + passes + Gatherv`. Comparar os speedups absolutos sem dizer isso é comparar relógios diferentes. A tendência oposta é evidência do custo de comunicação, não uma regra universal: em 1024 o MPI ainda ganha `1,40×` ao dobrar.

#### 7. A comunicação máxima de 4p/2048 varia de 12,7 a 42,8 ms. O que isso permite concluir?

As duas repetições estão em [mpi_overhead.csv L16–L17](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv#L16-L17): comunicação máxima `0,012660` e `0,042804` s; totais `0,130724` e `0,159896` s. A [mediana do resumo](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_resumo.csv#L9) é `0,145310` s.

A comunicação máxima varia por um fator de cerca de 3,4 entre duas execuções; o total varia menos. Isso mostra que o máximo de comunicação é sensível às condições da execução e que duas amostras não bastam para tratá-lo como constante. Não se infere largura de banda, latência por mensagem ou “custo fixo” de uma amostra isolada; e não se divide o volume de halo por esse máximo.

Para o seminário, a resposta honesta é: a variabilidade é parte do resultado. Se fosse necessário estimar o custo de comunicação com precisão, seria preciso aumentar o número de repetições e controlar colocação e frequência; a campanha atual não fez isso.

---

## 5. Arguição cruzada: mostre a linha e explique a escolha

<a id="arguicao"></a>

Cada integrante deve responder uma pergunta sobre outra frente. Treinem sem ler a resposta e expliquem o raciocínio, não só a definição.[^1]

| Pergunta | Onde apontar | O que defender em uma frase |
| --- | --- | --- |
| Por que o filtro é 2D se há cinco `for`? | [Baseline L28–35](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L28-L35) | `y,x` localizam a saída, `dy,dx` localizam vizinhos nos mesmos dois eixos e `p` conta passes. |
| A moldura é sempre zero? | [Baseline L23–25](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L23-L25) e [L29–37](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L29-L37) | Depois de um passe é a do segundo buffer, inicialmente zero; depois de dois, a original. |
| Quais linhas entram no tempo de referência? | [Baseline L27–43](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L27-L43) | O intervalo contém o stencil e o `swap`; a soma final está depois de `t1`. |
| O que `static` distribui? | [OpenMP L22–28](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L22-L28) | Linhas de um mesmo passe; cada thread percorre colunas nas linhas que recebeu. |
| Por que duas threads podem ler o mesmo vizinho? | [OpenMP L30–41](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L30-L41) | As leituras são de `a`, as escritas em posições distintas de `b`; a equipe termina antes do `swap`. |
| É preciso enviar as diagonais em mensagens extras? | [MPI L89–94](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L89-L94) e [L100–105](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L100-L105) | Não: para um centro em `x`, as colunas `x−1`, `x` e `x+1` já estão na linha completa recebida. |
| Qual coletiva devolve a imagem? | [MPI L113–119](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L113-L119) | `Gatherv` remonta os pixels; `Reduce` calcula três máximos de tempo. |
| O checksum e `--validate` verificam a mesma coisa? | [MPI L121–129](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L121-L129) | A soma pode coincidir para imagens distintas; `memcmp` compara a imagem reunida com a referência interna, byte a byte. |
| Por que a curva pode se afastar de Amdahl? | [OpenMP L22–41](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/openmp/04_convolucao_openmp.cpp#L22-L41) e [MPI L86–96](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/04_convolucao_mpi.cpp#L86-L96) | A cada passe há formação e encontro da equipe ou espera nas trocas de halo; esses custos não são a parcela ideal de trabalho dividida por `q`. |

### Treino de 15 minutos por pessoa

- [ ] **Sortear.** O colega escolhe uma frente que não é a sua e três perguntas.
- [ ] **Responder.** Para cada pergunta, aponte a linha pertinente do código e explique-a em até dois minutos.
- [ ] **Mudar uma hipótese.** O colega propõe, por exemplo, dois escritores na mesma célula, a ausência da troca de halo ou `nowait` antes de uma leitura dependente.
- [ ] **Conferir.** Registrem a dúvida e busquem evidência no fonte, no plano, nos slides e nas referências.
- [ ] **Trocar de papel.** Repitam o exercício. Na arguição real, a resposta é individual.

---

## Notas e referências

Nos livros, as páginas citadas são as **impressas**, não o contador do visualizador. Os dois livros de imagens estão em `/home/trsantos/Documents/CS/Computer Graphics/`; Matloff, Van Steen & Tanenbaum e os PDFs da disciplina estão em `/home/trsantos/Documents/CS/Parallel Programming/`. As normas são as das interfaces utilizadas no contêiner: OpenMP 4.5 e MPI 3.1. Para a implementação MPI, os links apontam ao manual mantido na tag **v4.1.6**, na seção de sintaxe C usada pelo arquivo C++. Uma regra da avaliação tem apenas a fonte institucional; uma medição ou escolha de índices tem como evidência o CSV ou o código do grupo.

[^1]: PINTO, Rodrigo Gonçalves. `Projeto_Academico_PP_20262.pdf`, §§7 e 9, pp. 4–5. Fonte institucional da regra de arguição; não é um requisito das bibliotecas.

[^2]: GONZALEZ, Rafael C.; WOODS, Richard E. *Digital Image Processing*, 4ª ed. global, Pearson, 2018, `DIGITAL_IMAGE_PROCESSING.pdf`, §3.4, pp. 153–162. Fig. 3.28 (janela); eqs. 3-34 e 3-35, pp. 158–159 (correlação e convolução); tabela 3.5 e fig. 3.31(a), p. 160 (composição e máscara); pp. 161–162 (separabilidade).

[^3]: MATLOFF, *Programming on Parallel Machines*, §§2.1–2.3.2, pp. 31–33 (comunicação, balanceamento e fases iterativas); §§2.4–2.6, pp. 34–40 (atribuição estática, latência e largura de banda).

[^4]: GONZALEZ; WOODS, mesma edição, §3.5, pp. 164–166, “Box Filter Kernels”, exemplo 3.11 (normalização e suavização). Fig. 3.39, p. 172, para comparar extensões da imagem na borda, não para descrever o `swap` do baseline.

[^5]: MARSCHNER, Steve; SHIRLEY, Peter. *Fundamentals of Computer Graphics*, 5ª ed., CRC Press, `FUNDAMENTALS_OF_COMPUTER_GRAPHICS_STEVE_MARCSHNER.pdf`, §10.2, p. 209 (domínio discreto e dimensão); §10.3, “Separable Filters”, pp. 227–230 (produto de filtros 1D); §10.4.1, p. 230 (blur com filtro discreto).

[^6]: MATLOFF, Norm. *Programming on Parallel Machines*, `ProgrammingOnParallelMachines_Matloff.pdf`, §13.5.1, p. 284 (média de vizinhos, suavização e paralelismo).

[^7]: MATLOFF, *Programming on Parallel Machines*, §10.7, p. 230, “Moving Average”. A janela 1D é o ponto de partida para a derivação 2D.

[^8]: PINTO, Rodrigo Gonçalves. Baseline 04, [entrada L20–25](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L20-L25) e [passes L28–37](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/baseline/04_convolucao.cpp#L28-L37). O exercício usa o mesmo operador, com intensidades escolhidas para o papel.

[^9]: MPI Forum. MPI 3.1, [§3.10, Send-Receive](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node74.htm), [§3.11, Null Processes](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node75.htm) e §3.2 (envelope e status); Open MPI 4.1.6, [`MPI_Sendrecv(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Sendrecv.3in).

[^10]: OpenMP ARB. [*OpenMP Application Programming Interface*, versão 4.5, nov. 2015](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§1.3–1.4, 2.5–2.5.1 e 2.11.1: execução, modelo de memória, equipe e `parallel for`.

[^11]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§2.6–2.7.1.1, pp. 53–65: forma canônica, iterações lógicas, blocos, políticas e barreira implícita de worksharing.

[^12]: MPI Forum. [MPI 3.1, §5.6, Scatter](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node105.htm); Open MPI 4.1.6, [`MPI_Scatterv(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Scatterv.3in), blocos *C Syntax*, *Input Parameters* e *Description*. Os deslocamentos são múltiplos da extensão de `sendtype`.

[^13]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§1.4, 2.5, 2.7, 2.13.2–3 e 2.13.6–7: visibilidade, fim de região, `critical`, barreira, `atomic` e sincronização de memória.

[^14]: PINTO, `aula_04_openMP.pdf`, pp. 4–6, 8–12 (memória compartilhada, comunicação e laços).

[^15]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§2.5.1 e 4.1–4.3 (`OMP_SCHEDULE`, `OMP_NUM_THREADS`, `OMP_DYNAMIC`); GCC, [*Enabling OpenMP*, GNU libgomp](https://gcc.gnu.org/onlinedocs/libgomp/Enabling-OpenMP.html), para `-fopenmp`.

[^16]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§2.15.1.1 e 2.15.3.1–4: atributos predeterminados e cláusulas `default`, `shared`, `private`, `firstprivate`.

[^17]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §2.8.1, a partir da p. 72, `simd`: iterações concorrentes em lanes e largura definida pela implementação.

[^18]: MATLOFF, *Programming on Parallel Machines*, §§3.5.1–3.5.3, pp. 58–64 (coerência e falso compartilhamento), §§4.2–4.3, pp. 81–94 (escopo, barreiras, escalonamento e redução) e §4.10 (desempenho).

[^19]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §2.15.3.6, a partir da p. 201: inicialização e combinação dos valores em `reduction`.

[^20]: Dados de desenvolvimento: [métricas](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/dados/forte/metricas.csv), [overhead MPI](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/mpi/dados/forte/mpi_overhead.csv) e [ambiente da campanha](https://github.com/trsaints/programacao_paralela_iesb/blob/feat/openmp/seminario/HARDWARE.md). Números dos exemplos chamados *didáticos* no texto são contas construídas para leitura.

[^21]: PINTO, `aula_05_MPI.pdf`, pp. 4–8 e 17–22: MPI, memória distribuída, SPMD e rank.

[^22]: MPI Forum. [*MPI: A Message-Passing Interface Standard*, versão 3.1](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf), §§6.2, 6.4.1 e 8.7; manual Open MPI 4.1.6: [`MPI_Init`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Init.3in), [`MPI_Comm_rank`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Comm_rank.3in), [`MPI_Comm_size`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Comm_size.3in) e [`MPI_Finalize`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Finalize.3in).

[^23]: VAN STEEN, Maarten; TANENBAUM, Andrew S. *Distributed Systems*, 4ª ed., v. 4.03, `Distributed_Systems_4.pdf`, §4.3.2, “The Message-Passing Interface (MPI)”: comunicação por mensagens em grupo conhecido.

[^24]: MATLOFF, *Programming on Parallel Machines*, §§8.3.3 e 8.6, pp. 193–195 e 198–208: chamadas básicas e coletivas. Detalhes das variantes `v` seguem as normas e manuais específicos.

[^25]: MPI Forum. [MPI 3.1, §5.5, Gather](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node103.htm); Open MPI 4.1.6, [`MPI_Gatherv(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Gatherv.3in). Na raiz, `displs` usa a extensão de `recvtype`.

[^26]: MPI Forum. [MPI 3.1, §5.9, Global Reduction Operations](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node110.htm), em especial §§5.9.1–2; Open MPI 4.1.6, [`MPI_Reduce(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Reduce.3in): resultado por elemento, operador, tipos permitidos e raiz.

[^27]: MPI Forum. [MPI 3.1, §5.4, Broadcast](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node101.htm); Open MPI 4.1.6, [`MPI_Bcast(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Bcast.3in).

[^28]: MPI Forum. [MPI 3.1](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf), §§5.3 e 8.6; Open MPI 4.1.6, [`MPI_Barrier(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Barrier.3in) e [`MPI_Wtime(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Wtime.3in): participantes da barreira, tempo local em segundos e diferença de leituras.

[^29]: MPI Forum. [MPI 3.1](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf), §§3.4–3.7 (ordem, modos e conclusão de comunicação) e §5.13 (ordem das coletivas e corretude); MATLOFF, cap. 8, §§8.7.1–4, pp. 209–211.

[^30]: AMDAHL, Gene M. [*Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities*](https://doi.org/10.1145/1465482.1465560), AFIPS, 1967, pp. 483–485; GUSTAFSON, John L. [*Reevaluating Amdahl's Law*](https://doi.org/10.1145/42411.42415), *Communications of the ACM*, 31(5), 1988, pp. 532–533. `relatorio_teorico.v2.md`, §4.1 (fração por contagens lógicas) e §4.2 (projeções).

[^31]: OpenMP Architecture Review Board. [*OpenMP Application Programming Interface*, versão 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§4.4–4.5 (`OMP_PROC_BIND` e `OMP_PLACES`); GNU libgomp, [`OMP_PROC_BIND`](https://gcc.gnu.org/onlinedocs/libgomp/OMP_005fPROC_005fBIND.html) e [`OMP_PLACES`](https://gcc.gnu.org/onlinedocs/libgomp/OMP_005fPLACES.html).
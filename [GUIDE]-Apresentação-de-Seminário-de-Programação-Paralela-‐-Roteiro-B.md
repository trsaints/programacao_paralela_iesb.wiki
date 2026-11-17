# Apresentação de Seminário de Programação Paralela - Roteiro B

Esta página contém o roteiro "B" para a apresentação do seminário. Ela foca na explicação não linear de conceitos intrínsecos na disciplina de Programação Paralela ministrada pelo IESB, na turma 2026/2 (Noturno), em relação ao projeto implementado.

# Roteiro B — suporte de estudos e arguição cruzada

Este material é não linear: comece pela pergunta que você não sabe responder e siga os links. O objetivo é conseguir defender qualquer uma das três frentes sem ajuda dos colegas. A seção 9 do projeto permite consultar o próprio repositório durante a defesa, mas proíbe apoio de colegas e IA na arguição.[^1]

> [!NOTE]
> Para responder **o que o C++ faz**, siga o link para as linhas. Para justificar **por que pode fazer isso**, consulte o livro ou a seção da norma na nota numérica. Cada intensivo pode ser lido separadamente. As contas e respostas desenvolvidas fazem parte do texto; os PDFs são fontes para conferência. Para a trilha de 30 minutos, bastam papel e lápis.

| Trilha | Duração sugerida | Resultado |
| --- | ---: | --- |
| [Matemática da convolução 2D](#1-matemática-da-convolução-2d--90-min) | 90 min | Derivar fórmula, justificar paralelismo e bordas |
| [Tutorial em papel](#2-tutorial-em-papel--30-min) | 30 min | Calcular uma imagem inteira e interpretar |
| [Intensivão OpenMP](#3-intensivão-openmp--90-min) | 90 min | Seguir duas threads por dois passes do blur |
| [Intensivão MPI](#4-intensivão-mpi--90-min) | 90 min | Rastrear faixas, mensagens e coletivas |
| [Arguição cruzada](#arguicao) | adicional | Localizar a linha antes de responder |

## 1. Matemática da convolução 2D — 90 min

**Leitura guiada (~90 min).** Use os blocos como pontos de entrada independentes:

| Min | Pergunta para orientar a leitura | Trechos a ler juntos |
| ---: | --- | --- |
| 0–15 | Como um índice vira uma coordenada? | §1.1 e [baseline L21–35](baseline/04_convolucao.cpp#L21-L35); acompanhe o mesmo pixel nas duas notações. |
| 15–35 | Por que dividir por nove suaviza a imagem? | §§1.2–1.4; definição, exemplo de impulso, degrau e kernel assimétrico.[^3][^4][^6] |
| 35–55 | O que muda ao aplicar a média duas vezes? | §§1.5–1.6; reconstrua os pesos de dois passes e depois leia o exemplo de borda. Matloff §2.3.2 para a dependência entre iterações.[^7] |
| 55–75 | Onde duas saídas podem ser simultâneas? | §1.7 e [as faixas MPI](mpi/04_convolucao_mpi.cpp#L63-L75); leia Matloff §§2.1–2.3 e 2.5 procurando trabalho, comunicação e latência.[^7] |
| 75–90 | Consigo defender a fórmula sem decorar o código? | §1.8. Faça primeiro a previsão para uma janela e para dois passes; consulte o gabarito só depois. |

### 1.1 Imagem como função discreta

Uma imagem em tons de cinza pode ser modelada por uma função discreta `A(y,x)`: para cada coordenada inteira, ela associa uma intensidade. No programa, é uma matriz quadrada `N×N` representada por vetor contíguo `a`. Um `float` é uma aproximação de número real; não estamos guardando necessariamente um inteiro entre 0 e 255 depois do filtro.

Para `N=5`, a linha `y=2` começa no índice `2*5=10`. A coluna `x=3` está em `a[13]`. Em geral `a[y*N+x]` representa a posição `(y,x)`. Essa convenção é ordem de linhas: primeiro todos os elementos da linha 0, depois os da linha 1. O código cria `a` e `b`, ambos com `N*N` floats. `a` é preenchido por `((i*131)%256)`; `b` começa com zeros por inicialização de `vector<float>(N*N)`.

O fato de haver valores entre 0 e 255 **na entrada** é uma convenção da imagem sintética, não prova de que ela seja um arquivo de 8 bits. O programa não carrega canais RGB, não lê uma imagem externa e não grava uma imagem filtrada. `checksum` é a soma final das posições, calculada como `double` e impressa com duas casas.

**Siga um endereço.** Fixe `(y,x)=(2,3)` em uma imagem `5×5`. Na [expressão de leitura do baseline, L34](baseline/04_convolucao.cpp#L34), `dy=-1, dx=-1` conduz ao índice 7; `dy=0, dx=0` conduz a 13. As três linhas da janela contêm os índices `7,8,9`; `12,13,14`; `17,18,19`. Nove endereços são lidos, mas [só `b[13]` recebe a média (L35)](baseline/04_convolucao.cpp#L35). O passo de cinco entre as linhas do vetor é justamente o que preserva a geometria da imagem no armazenamento linear.

### 1.2 Qual a operação?

Um kernel, ou máscara, associa pesos às posições de uma vizinhança. Neste caso:

```text
K = 1/9 × | 1  1  1 |
          | 1  1  1 |
          | 1  1  1 |
```

Para um pixel interno, o resultado é a média dada pelo *box kernel* da figura 3.31(a) de Gonzalez & Woods.[^3][^4] Aplicada a [L31–35 do baseline](baseline/04_convolucao.cpp#L31-L35), a fórmula se lê:

$$B(y,x)=\frac{1}{9}\sum_{dy=-1}^{1}\sum_{dx=-1}^{1} A(y+dy,x+dx).$$

Os índices `dy` e `dx` deslocam o centro em uma linha ou coluna para trás, mantêm a posição ou avançam uma. Há `3×3=9` pares. A soma dos pesos é 1; se os nove valores forem iguais a uma constante `c`, a saída interna será `c`. Se alguns forem maiores que os vizinhos, a média reduz o contraste local; se forem menores, a média os eleva. É isso que se chama suavização ou *blur*.

Exemplo local: janela `[[0,0,0],[0,9,0],[0,0,0]]`. A soma é 9 e a saída central é 1. Se a janela contiver nove valores 18, a saída será 18. A posição de saída corresponde ao centro da janela, não ao canto. Como é uma média com pesos positivos que somam 1, cada saída exata fica entre o menor e o maior valor da janela; o arredondamento de ponto flutuante é uma consideração adicional.

**Por que chama *blur*?** Matloff explica a suavização como a substituição de uma intensidade por um valor representativo da vizinhança; menciona tanto média quanto mediana.[^6] As duas operações não são intercambiáveis: na janela com oito zeros e um 9, a mediana é zero, mas a média é um. O [acumulador seguido de divisão (baseline L31–35)](baseline/04_convolucao.cpp#L31-L35) escolhe a segunda operação. O livro dá a ideia de suavização; o código determina quais vizinhos participam e qual é o peso.

Para ver o efeito em um contorno, imagine uma região distante das bordas, com todas as linhas iguais. À esquerda de um corte vertical todos os pixels valem 0; à direita, 90. Uma janela inteiramente à esquerda ainda dá zero. A última janela centrada do lado escuro contém duas colunas escuras e uma clara: sua soma é `3×90` e a saída é 30. No primeiro centro do lado claro há duas colunas claras e uma escura, logo a média é 60. Mais à direita a média volta a 90. O salto `0 → 90` virou a transição `0 → 30 → 60 → 90`. O número de pixels na imagem não mudou; mudou a distribuição das intensidades.

**Da média móvel em 1D à janela 2D.** Em uma linha, a média de três amostras tem pesos `h=[1,1,1]/3`.[^8] Tire mentalmente a média de três pixels em cada uma de três linhas e depois a média dos três resultados. Um pixel contribui primeiro com um fator `1/3` e depois com outro `1/3`: seu peso final é `1/9`. Em aritmética exata, obtemos $K(u,v)=h(u)h(v)$, um kernel **separável**. É uma derivação da fórmula, não uma descrição de duas varreduras do programa: [no fonte há uma única divisão após as nove acumulações](baseline/04_convolucao.cpp#L31-L35). “Separável” descreve os pesos; “paralelizável” descreve as dependências entre cálculos. Uma coisa não exige a outra.

### 1.3 Convolução ou correlação?

**As duas fórmulas lado a lado:** Gonzalez & Woods, equações (3-34) e (3-35), pp. 158–159.[^3] Compare o sinal dos deslocamentos com o sinal em [L34](baseline/04_convolucao.cpp#L34).

Uma definição comum de convolução discreta usa `K(dy,dx)*A(y-dy,x-dx)`; correlação usa a janela sem inverter o kernel. No código, a soma usa `A(y+dy,x+dx)` com todos os pesos iguais. O kernel é simétrico à rotação de 180 graus, então inversão ou não inversão dá o mesmo resultado. Para um kernel assimétrico, a distinção muda o valor e deve ser especificada. Chamar a operação do projeto de convolução 2D é correto neste caso simétrico; generalizar que toda correlação é convolução não é.

**Faça a troca de índices.** Defina `u=-dy` e `v=-dx`. Os novos índices ainda visitam o conjunto `{-1,0,1}` nos dois eixos. O somatório não perde nem duplica termos; o peso antes associado a `(dy,dx)` passa a ser `K(-u,-v)`. Neste filtro ele ainda vale `1/9`. Para sentir por que essa condição importa, imagine uma máscara que vale 1 apenas **à direita** do centro. Com amostras `2,5,8` na linha central, usar o deslocamento com sinal positivo seleciona 8; inverter o sinal seleciona 2. Com nossa máscara de média não existe essa preferência de direção.

### 1.4 Por que 2D, e não 3D?

**Base da distinção:** a dimensão é a do domínio da função, conforme Marschner & Shirley, §10.2, p. 209.[^5]

Porque o domínio do problema fornecido é uma imagem endereçada por **duas coordenadas espaciais**, linha e coluna. O kernel percorre dois deslocamentos espaciais, `dy` e `dx`. Os passes representam iterações dependentes, não uma terceira coordenada espacial. Uma convolução 3D pode operar sobre um volume, como uma sequência de fatias espaciais, com vizinhança `3×3×3` e 27 posições. Uma imagem colorida pode ter canais sem que necessariamente se faça uma convolução espacial 3D sobre eles: é preciso especificar como os canais são combinados. Não existe ganho em chamar nosso problema de 3D apenas porque há três laços ou várias passagens.

### 1.5 Domínio interno e bordas reais

Com índices de 0 a `N-1`, um centro precisa de `y-1`, `y+1`, `x-1`, `x+1`. Por isso o programa só calcula `1 ≤ y < N-1` e `1 ≤ x < N-1`. São `(N-2)²` posições para `N≥2`; para `N=1` não há interior. Não há leitura fora da matriz no laço do stencil válido.

Não confunda três políticas diferentes:

1. **Preservar a borda de entrada a cada passe:** copiar a borda correta para a saída em cada iteração. Não é o que o baseline faz.
2. **Padding zero para calcular também bordas:** definir valores fora da imagem como zero e computar toda a saída. Também não é o que faz.
3. **Comportamento real:** não escreve bordas em nenhum dos dois buffers. `a` começa com borda sintética, `b` com borda zero. Após um passe, `a` passa a apontar para o antigo `b`, cuja borda é zero; após dois, volta ao antigo `a`, cuja borda é original; e assim por diante. Para zero passes, a imagem inteira continua sendo a entrada.

Não são apenas detalhes visuais: no segundo passe, pixels internos próximos da borda leem a borda zero; no terceiro, leem a borda sintética. Isso integra a definição operacional do baseline. A versão MPI aloca os dois vetores locais com zeros, distribui a entrada para o primeiro e respeita esse mesmo mecanismo para as bordas globais. A saída das colunas extremas também nunca é escrita.

**Uma conta que distingue as políticas.** Em uma imagem didática `3×3`, escolha 9 em toda a moldura e 0 no centro. Há apenas uma saída interna. No primeiro passe a média é `(8×9+0)/9=8`; a moldura da imagem resultante é zero. No segundo passe, o centro vê oito zeros e um 8, então vale `8/9`. Só *depois* dessa conta a moldura original volta a ser a moldura corrente. Se alguém obtiver `(72+8)/9` no segundo passe, usou a moldura do destino para fazer leituras do passe atual. A [criação dos dois vetores, L23–25](baseline/04_convolucao.cpp#L23-L25), o [intervalo dos centros, L29–30](baseline/04_convolucao.cpp#L29-L30) e a [troca, L37](baseline/04_convolucao.cpp#L37) determinam juntos a resposta.

### 1.6 Por que dois buffers e vários passes?

Se fizéssemos a atualização diretamente em `a`, uma célula posterior poderia ler um vizinho já alterado no mesmo passe, misturando valores antigos e novos. O resultado dependeria da ordem de varredura ou de agendamento das threads. O uso de dois buffers é uma atualização simultânea lógica: todas as leituras do passe vêm do estado antigo e todas as saídas vão para o estado novo. `swap` troca os objetos/buffers ao final sem copiar todos os `N²` valores.

Mais passes repetem o filtro sobre a saída anterior. Em geral, suavizam estruturas ao espalhar influência local, mas com esta política particular de borda não se deve prometer conservação global de brilho nem limite uniforme. No espaço de dependências, uma saída de um passe depende dos nove pixels anteriores. Após dois passes, a região de entrada que **pode** influenciar um pixel chega até distância 2 em cada eixo, exceto por efeitos das bordas. Isso não significa que o código MPI use halo de duas linhas: ele troca um halo de uma linha **antes de cada passe**.

**Dois passes não equivalem a uma média uniforme `5×5`.** Longe da moldura, para um deslocamento horizontal final de −2, os dois movimentos de raio 1 só podem ser `(−1,−1)`. Para −1 podem ser `(−1,0)` e `(0,−1)`. Para zero há três caminhos: `(−1,+1)`, `(0,0)` e `(+1,−1)`. Por simetria as multiplicidades em uma dimensão são `1,2,3,2,1`. A escolha vertical é independente da horizontal. Multiplicando essas contagens, obtemos os pesos em duas dimensões:

```text
1/81 ×   1  2  3  2  1
         2  4  6  4  2
         3  6  9  6  3
         2  4  6  4  2
         1  2  3  2  1
```

O denominador é `9×9`: há nove escolhas no segundo passe para cada uma das nove do primeiro. A soma dos numeradores é 81, mas o peso central é `9/81` e o de um canto é `1/81`; portanto não cabe dividir todos os 25 pixels por 25. Esse raciocínio vale onde todos os centros intermediários são calculados; junto à moldura, volte às regras da §1.5. Ele também explica os halos: basta receber a linha que o vizinho **já calculou**, pois ela carrega a influência do passe anterior. Confira a ordem [trocar linhas (MPI L86–95)](mpi/04_convolucao_mpi.cpp#L86-L95), [calcular e trocar buffers (L97–109)](mpi/04_convolucao_mpi.cpp#L97-L109).[^7]

### 1.7 Por que paralelizar?

Para `N≥2`, há `(N-2)²` saídas internas por passe, cada qual com nove contribuições: `9P(N-2)²` contribuições em `P` passes. `N=2000`, `P=30` dá 119.760.120 saídas e 1.077.841.080 contribuições. É uma contagem de fonte, não uma contagem medida de instruções nem de acessos à DRAM.

As saídas do mesmo passe são independentes **para escrita**, embora suas janelas de leitura se sobreponham. Múltiplas leituras do mesmo dado não são uma corrida. A dependência importante é entre passes. As linhas têm trabalho semelhante; isso favorece divisão estática simples. O paralelismo não é gratuito: há barreiras por passe no OpenMP e comunicação de halos no MPI, além de possíveis limites de cache e memória. Em entradas pequenas, o custo de coordenação pode superar o trabalho economizado.

No MPI, uma faixa com `L` linhas próprias precisa de até duas linhas adicionais com `N` floats por passe. À medida que `L` diminui, a comunicação se torna mais relevante frente ao trabalho local proporcional a `L*N`. Processos nas extremidades têm um vizinho; se só houver um rank ativo não há troca com outro rank. Esta é uma análise de escala, não prova de que rede, banda ou latência domina os tempos medidos.

**Conte uma fronteira antes de contar todas.** Entre duas faixas adjacentes há uma linha enviada em cada sentido, cada qual com `N` floats. Com `q` ranks ativos existem `q−1` cortes, portanto os envios de halos somam `2N(q−1)` floats por passe, considerando somente mensagens com vizinho real. Não conte a recepção como outro envio. Para `N=8, q=2`, são 16 floats enviados para viabilizar 36 saídas internas; para `N=8, q=4`, são 48 floats para as mesmas 36 saídas. Não estamos dividindo floats por segundos aqui: a conta mostra por que o custo de comunicação ganha importância na escalabilidade forte. A [quantidade enviada em cada chamada, MPI L89–94](mpi/04_convolucao_mpi.cpp#L89-L94), e o [laço das saídas, L97–105](mpi/04_convolucao_mpi.cpp#L97-L105), são as duas metades desse argumento.[^7]

### 1.8 Autoteste de matemática

1. **Quantos pixels internos para N=5?** Nove, em linhas e colunas 1, 2 e 3.
2. **O centro é contado?** Sim; o par `(dy,dx)=(0,0)` está entre os nove.
3. **Uma janela com oito zeros e um 9 sempre dá 1?** Sim, para esse kernel; cada janela que contiver esse 9 produzirá 1, não apenas a centrada nele.
4. **Checksum igual implica imagens iguais?** Não. `[1,2]` e `[0,3]` têm a mesma soma. Duas casas decimais escondem ainda outras diferenças.
5. **Por que não dividir passes entre threads independentes?** O passe `p+1` depende da saída de `p`. Seria necessário preservar as dependências; apenas distribuí-los livremente muda o algoritmo.
6. **Qual a borda com P=3?** A de `b` original: zero. Com P=4, a borda original de `a`. P=0 mantém toda a entrada.

### 1.9 Do índice à intensidade: uma imagem do próprio gerador

Até aqui escolhemos janelas fáceis de imaginar. Agora é possível fazer a passagem completa da expressão do professor para uma função de duas variáveis sem usar uma imagem grande. Escolha `N=4` na [inicialização L21–25](baseline/04_convolucao.cpp#L21-L25). O índice zero recebe zero; o índice um recebe 131; o dois recebe o resto de 262 dividido por 256, ou seja, 6. Não há uma unidade de comprimento chamada “índice dois”: esse número identifica uma localização no vetor. Para saber sua posição na imagem, usamos quociente e resto na divisão por `N`. O índice dois identifica a linha zero e a coluna dois. O índice seis tem o **mesmo** resto, mas quociente um: está logo abaixo dele, na linha um. Essa é a geometria que os parênteses da [L34](baseline/04_convolucao.cpp#L34) reconstroem a cada leitura.

```text
A antes do passe (N=4; o número é intensidade, não índice)
           x=0  x=1  x=2  x=3
y=0          0  131    6  137
y=1         12  143   18  149
y=2         24  155   30  161
y=3         36  167   42  173
```

Considere o centro `(1,1)`. A primeira linha da sua janela soma `0+131+6=137`; a segunda, `12+143+18=173`; a terceira, `24+155+30=209`. A soma total é 519. Dividir por nove dá `173/3`, aproximadamente 57,67. A intensidade inicial do próprio centro era 143: esse valor aparece **uma única vez**, não tem um peso maior por estar no centro. O destino é `b[5]`. O fato de a imagem ter sido criada com intensidades inteiras não exige que uma intensidade filtrada seja inteira. No C++ a divisão é em ponto flutuante; no papel mantemos a fração para não introduzir um arredondamento diferente a cada etapa.[^3][^4]

Passe à janela vizinha, `(1,2)`, sem mudar de imagem de entrada. Na primeira linha retiramos o 0 e acrescentamos 137. Na segunda retiramos 12 e acrescentamos 149. Na terceira retiramos 24 e acrescentamos 161. A diferença total das somas é `137+137+137=411`. A janela anterior somava 519, portanto a nova soma é 930 e a saída vale `310/3`. Esse é um modo de **conferir** a conta por diferença de colunas, não a ordem de operações do fonte. Ele expõe a sobreposição que a notação de soma dupla pode esconder. Janelas vizinhas compartilham seis intensidades e diferem em duas colunas de três intensidades. Se alguém disser que compartilham seis *saídas*, peça para apontar os índices de `b`: as saídas são posições distintas; a interseção é entre suas entradas.

Os outros dois centros são `(2,1)` e `(2,2)`. Para o primeiro, a janela de `(1,1)` perde a linha de soma 137 e ganha a linha `36+167+42=245`. O novo total é 627, média `209/3`. Para o segundo, podemos mover a janela da direita para baixo: saem `131+6+137=274` e entram `167+42+173=382`. O total passa de 930 para 1038; a média é `346/3`. Veja o que foi preservado nos quatro cálculos. Cada soma tem nove parcelas; o peso de cada parcela é sempre um nono; não há leitura de `b` nas contas seguintes. A forma de conferir somando diferenças é legítima em aritmética exata, mas não transforma a conta de `(1,2)` em **dependente**, no algoritmo fornecido, do resultado de `(1,1)`.

Após a primeira troca, o interior é o bloco com numeradores `173,310,209,346`, todos divididos por 3. A soma desses quatro valores é 346. A moldura corrente é zero. Neste tamanho particular, **todo centro interno vê os quatro centros internos** em sua janela do segundo passe: experimente traçar as janelas de `(1,1)` e de `(2,2)`. O restante de cada janela é parte da moldura zero. Logo os quatro próximos resultados valem a mesma coisa, `346/9`. A moldura do destino do segundo passe, porém, não é essa moldura zero; a folha de destino ainda tem os valores externos do gerador. Não conclua que a imagem toda ficou constante: a conclusão exata é sobre o bloco interno `2×2`. Nenhuma propriedade geral do filtro obriga centros diferentes de uma imagem maior a se tornarem iguais após dois passes. Foi o encontro entre o raio da máscara e o tamanho do domínio interno que produziu a coincidência.

### 1.10 Que multiplicação existe numa convolução?

A palavra *matriz* às vezes induz a procurar uma multiplicação de matrizes como aquela em que uma linha inteira encontra uma coluna inteira. Olhe o [corpo de L31–35](baseline/04_convolucao.cpp#L31-L35). A cada saída não estão sendo combinadas uma linha inteira da imagem e uma coluna inteira do kernel. Pense numa janela de nove entradas dispostas num quadrado e num quadrado de nove pesos. Sobreponha os dois quadrados, multiplique **cada** entrada por **seu** peso e some os nove produtos para produzir **um** número. Depois desloque a janela. É o somatório de produtos em torno de um centro que caracteriza essa filtragem. Os sinais dos deslocamentos e a orientação dos pesos distinguem correlação de convolução. O número de linhas da imagem não muda o número de coeficientes da máscara.[^3]

Então por que não vemos um `*` por peso no laço? Veja separadamente o papel do `* N` e o da divisão. O produto por `N` participa do cálculo do **endereço**, não do valor filtrado. O peso numérico de cada vizinho é `1/9`. Como os nove pesos são iguais, em aritmética exata é possível fatorar o mesmo `1/9` para fora do somatório. Em vez de fazer nove produtos explícitos, calcula-se a soma de `a[...]` e divide-se uma vez. A figura 3.31(a) do livro escreve a matriz de uns com um fator comum na frente. O código é quase uma tradução literal dessa escolha de escrita: os uns não precisam ser armazenados e o fator comum só aparece quando `s` está completo.[^3][^4]

Para testar a distinção, imagine um kernel cujo centro tivesse peso 2 e cujos oito vizinhos tivessem peso 1. Dividiria por 10 se a intenção continuasse sendo uma média normalizada, mas mudar apenas o divisor no código não bastaria. Seria preciso contar o centro duas vezes ou multiplicar sua contribuição por 2. Agora suponha que só o peso à direita fosse diferente. Rotacionar o kernel poderia mudar a resposta mesmo mantendo a soma dos pesos. Portanto, conhecer o divisor não basta para conhecer um filtro; precisamos tanto dos pesos individuais quanto das posições em que atuam. No projeto as duas informações ficam condensadas em “janela quadrada completa, todos com o mesmo peso”.

Há uma maneira mais abstrata de responder se isto **poderia** ser representado como multiplicação matricial. Numere todos os pixels de entrada e numere as saídas internas. Construa mentalmente uma matriz enorme `H`: uma linha por saída e uma coluna por entrada. Na linha correspondente a `(y,x)`, apenas nove coeficientes são não nulos; coloque `1/9` nas colunas das nove entradas daquela janela e zero nas demais. O produto de `H` pelo vetor de entrada produz as médias internas. Essa matriz seria muito esparsa e regular. Não está declarada no programa, pois os dois deslocamentos permitem reconstruir seus nove coeficientes úteis a custo constante. A interpretação é útil para a defesa porque distingue a **linearidade matemática** da **estrutura de dados efetivamente alocada**. Dizer que o programa faz um produto denso `N²×N²` seria confundir a representação conceitual com o trabalho realizado.

Com essa matriz mental fica mais simples responder “de onde vem a independência?”. Cada linha de `H` corresponde a uma saída e pode ser aplicada ao vetor antigo sem conhecer o resultado das outras linhas. Há colunas com não zeros em várias linhas, pois um pixel de entrada participa de várias janelas. Ter uma coluna usada várias vezes significa *reutilizar uma entrada*, não esperar por uma saída. A dependência entre saídas só surgiria se passássemos a usar o vetor de resultados, ainda incompleto, como operando. O segundo buffer funciona como o lado esquerdo que separa os resultados em construção do vetor no lado direito da operação.

### 1.11 Média ponderada, limite de intensidade e conservação

Um kernel de média é uma combinação convexa: todos os pesos são não negativos e sua soma é um. Isso dá uma prova curta de um limite útil. Escolha o menor valor `m` e o maior `M` da janela. Substituir todos os nove valores por `m` só pode diminuir ou manter a soma; o resultado dividido por nove será `m`. Substituí-los todos por `M` só pode aumentar ou manter essa soma; o resultado será `M`. Logo a média exata de qualquer janela interna está em `[m,M]`. O limite é **local**. Não se pode inferir que todos os pixels da imagem se tornaram menores só porque um pico ficou menos intenso. Um vizinho que era escuro pode ficar mais intenso ao receber a influência do pico.[^4]

Uma segunda propriedade, igualmente local, é a resposta a um campo constante. Se a janela contém nove cópias de `c`, o somatório vale `9c` e a média vale `c`. Não há viés aditivo. O divisor não é um ajuste cosmético para que o resultado “pareça” intensidade: sem ele, um interior uniformemente claro seria multiplicado por nove num único passe. Isso seria uma operação linear diferente, com ganho nove sobre uma região constante. A normalização escolhida fixa esse ganho em um. Também explica por que a fórmula não precisa recortar explicitamente valores acima do máximo de uma janela neste tipo de média matemática.[^4]

Surge agora uma pergunta mais difícil: se o ganho sobre uma região constante é um, a soma de **toda** a imagem tem de ser conservada? O teste do campo constante soma pesos **por saída**: para cada célula perguntamos quanto dão seus nove pesos. A soma global de saídas é uma pergunta **por entrada**: quantas vezes a intensidade de uma entrada entra em todas as saídas que de fato calculamos? Perto da moldura há menos centros válidos que podem lê-la. Portanto, as duas perguntas são diferentes. Num domínio infinito ou periódico com filtragem em todos os centros, cada entrada participa de todas as posições relativas e a normalização se traduz em conservação do total sob condições apropriadas. Isso não descreve a janela deslizante limitada ao interior do baseline.[^3][^4]

Tome uma imagem de lado pelo menos cinco, toda zero exceto por um único 9 na quina superior esquerda. Qual centro interno pode vê-lo? Em `y`, apenas 1: zero não é centro válido, e a linha 2 já está a distância maior que o raio. Em `x`, também apenas 1. O único resultado não nulo do primeiro passe é, pois, `b[1*N+1]=1`. A moldura do primeiro resultado é zero. A soma global passou de 9 para 1. Mova o mesmo 9 para o meio de uma imagem com margem de pelo menos duas células em todos os lados. Agora nove centros internos o enxergam e cada um vale 1. Neste outro caso, a soma do primeiro resultado é 9. O filtro foi o mesmo, mas as condições de contorno alteraram o número de cópias da influência que puderam ser registradas.

Podemos generalizar essa conta sem enumerar janelas. Para uma entrada de linha `u`, conte os inteiros na interseção de `[u−1,u+1]` com `[1,N−2]`. Chame esse número de `c(u)` e adote zero se a interseção for vazia. A quantidade de centros que leem `(u,v)` será `c(u)c(v)` porque a escolha de linha e coluna é independente. No primeiro passe, o peso desse pixel na soma de **todas as saídas internas** é `c(u)c(v)/9`. Para `N=5`, os fatores por coordenada são `1,2,3,2,1`. Na quina o peso é `1/9`, no centro é 1 e numa entrada lateral da linha do meio é `3/9`. Essa expressão explica por que o exercício do impulso central pode conservar a soma depois de um passe e deixar de conservá-la depois do segundo: os novos valores passam a ocupar posições com multiplicidades diferentes. Não é preciso atribuir a diferença ao arredondamento de `float`.

Ao final do segundo passe some ainda as bordas do buffer que passou a ser atual. Elas não foram produzidas pelo somatório das janelas. O [checksum em L41–43](baseline/04_convolucao.cpp#L41-L43) percorre `N*N` índices, portanto inclui moldura e interior. Se a pergunta for sobre conservação, declare de qual total está falando: soma sobre uma janela, sobre todos os centros calculados ou sobre todo o vetor depois da troca? Sem distinguir os conjuntos, é possível demonstrar corretamente um fato sobre a janela e usá-lo para chegar a uma conclusão falsa sobre o checksum.

### 1.12 Três imagens que permitem prever o efeito do blur

**Uma rampa.** Longe das bordas, considere intensidades que aumentam três unidades por coluna e seis por linha. Se o centro vale 100, em `(dy,dx)` a intensidade vale `100+6dy+3dx`. Na soma das nove amostras, para cada contribuição `+6` de uma linha inferior há um `−6` correspondente da linha superior; para `+3` da direita há `−3` da esquerda. Os deslocamentos médios são zero em cada eixo. O único termo que sobrevive é nove vezes 100, e a saída é 100. A janela não era constante, mas sua média permaneceu igual ao valor do centro. Assim, “suavizar” não significa necessariamente modificar todo pixel não uniforme: uma variação linear centrada é compatível com a simetria da máscara.[^3][^4]

Generalize escrevendo `f(y,x)=a+by+cx`. Para os nove vizinhos, o valor é `f(y,x)+b·dy+c·dx`. Depois da divisão, os termos de deslocamento se cancelam porque `−1+0+1=0`. A propriedade vale no interior em que todos os nove valores seguem a rampa. Não a aplique à moldura do buffer de destino, nem à linha imediatamente interna de um passe que lê uma moldura artificialmente zero: nessa janela a hipótese de rampa pode já não ser verdadeira. No código, é o [domínio de L29–30](baseline/04_convolucao.cpp#L29-L30) que precisa ser examinado junto com os dados lidos. Um experimento em papel sem nenhuma mudança visual num pedaço de rampa, portanto, seria perfeitamente compatível com a convolução correta.

**Uma faixa fina.** Pense numa linha vertical brilhante de intensidade 90 com fundo zero, distante dos lados da imagem. A mesma coluna brilhante se estende por muitas linhas. Uma janela centrada na faixa contém exatamente três valores 90; uma janela imediatamente à esquerda ou à direita também contém três; a duas colunas de distância não contém nenhum. O perfil horizontal após um passe é `0,30,30,30,0`. A faixa ficou menos intensa no centro, mais larga e visível em mais posições. Compare com um ponto brilhante isolado de 90: onde entra, contribui só uma vez e dá 10 por centro. A diferença entre 10 e 30 não vem de pesos maiores para linhas verticais; vem da quantidade de intensidades brilhantes que a vizinhança incluiu. O mesmo argumento vale para uma faixa horizontal porque o kernel permanece igual quando trocamos os dois eixos.

**Uma quina brilhante.** Imagine agora um quadrante cujo interior vale 90 e o resto vale zero; a quina está longe da moldura externa da imagem. No primeiro pixel brilhante junto à quina a janela cobre duas linhas e duas colunas desse quadrante, quatro amostras brilhantes. A média é `4×90/9=40`. Num ponto imediatamente fora, na diagonal escura, a janela alcança apenas uma amostra, a média é 10. Afastando-se para dentro por uma linha e uma coluna, chega-se a um centro cujos nove vizinhos pertencem ao quadrante, e a média volta a 90. Ao atravessar um lado reto, haveria três ou seis vizinhos brilhantes; ao atravessar a quina, esse produto de contagens muda. O contorno se suaviza de modo que depende da geometria da vizinhança, mesmo com pesos iguais nas nove direções relativas.

Essas três imagens usam o mesmo operador para responder a perguntas diferentes sobre preservação de estrutura. Para a rampa, a simetria dos deslocamentos cancela mudanças lineares. Para a faixa, as intensidades brilhantes são diluídas na direção perpendicular à faixa. Para a quina, a janela vê uma fração menor da área brilhante do que veria junto a uma borda reta. Todos os resultados podem ser obtidos com uma contagem de amostras ou uma soma de termos, sem adivinhar o efeito de uma foto borrada. São bons contraexemplos à afirmação de que o blur simplesmente “deixa tudo mais escuro”. Ele substitui cada valor interno pela média local; o sentido da mudança depende dos vizinhos. Para relacionar a interpretação visual com a bibliografia, compare o exemplo de filtro de caixa de Gonzalez & Woods com a descrição de filtragem discreta de Marschner & Shirley.[^4][^5]

### 1.13 Linearidade, impulso e superposição sem confundir o resultado com o kernel

Seja `F` a operação que calcula **o interior de um passe** em aritmética exata. Tome duas imagens quaisquer `A` e `C` da mesma forma e dois escalares `α` e `β`. Para cada um dos nove pares de deslocamento, a entrada combinada fornece `αA+βC`. Somar todos esses termos e dividir por nove dá `αF(A)+βF(C)` no mesmo centro. A demonstração usa distributividade e o fato de que os pesos não dependem dos valores de entrada. Se o filtro escolhesse pesos após observar qual dos vizinhos é maior, a prova já não seria automática. Se escolhesse a mediana, a soma não representaria a operação. Para o blur real é possível separar contribuições, raciocinar sobre cada uma e depois recombiná-las.[^3][^6]

O impulso é uma imagem que vale zero em quase toda parte e tem um único pixel não nulo. Uma janela só pode produzir algo não nulo se incluir esse pixel. Longe da borda, o resultado para um impulso de valor 1 tem nove intensidades iguais a `1/9` em torno dele. Isso faz a imagem de saída *lembrar* a máscara de coeficientes colocada sobre o fundo zero. Ainda são objetos diferentes. O kernel tem nove posições relativas e vale para qualquer centro; a resposta ao impulso é uma imagem inteira cujas nove posições não nulas estão em coordenadas absolutas que dependem de onde foi colocado o impulso. Mover o impulso move o quadradinho no interior. Aproximar o impulso da moldura pode truncar esse quadradinho, justamente porque alguns dos centros correspondentes não são calculados.[^3]

Acrescente um segundo impulso, agora em um vizinho horizontal. Suponha que o primeiro valha 9 e o segundo 18 e que ambos estejam suficientemente afastados da moldura. Uma janela que contém apenas o primeiro produz 1. Uma que contém apenas o segundo produz 2. Onde as duas vizinhanças de influência se cruzam, o resultado é 3. Quantas posições recebem cada um desses valores? São dois quadrados `3×3` deslocados de uma coluna: a interseção tem três linhas por duas colunas, seis posições; há três posições exclusivas em cada lado. O perfil de cada linha dessa faixa é `1,3,3,2`. Somando os valores nas três linhas temos `3×(1+3+3+2)=27`, o valor combinado dos impulsos. Isso confirma a superposição e ao mesmo tempo as unidades do divisor, sem recorrer a uma matriz grande.

Mova o segundo impulso para uma posição diagonalmente adjacente ao primeiro. Agora os dois quadrados de influência se sobrepõem em duas linhas e duas colunas, quatro posições; cada quadrado tem cinco posições exclusivas. Nas quatro compartilhadas o valor continua sendo 3, mas o formato da região mudou. Na soma das saídas teremos `5×1+4×3+5×2=27`. Uma soma igual esconde perfeitamente a diferença entre a distribuição horizontal e a diagonal. Aqui a comparação entre soma e imagem tem um exemplo construtivo: não estamos dizendo só que uma colisão *poderia* ocorrer. Produzimos duas saídas distintas com o mesmo total, usando exatamente a regra de média que está sendo apresentada.

Há um detalhe na palavra “linear”. Para o domínio interno em um passe, a prova por soma é direta. Para a imagem inteira em múltiplos passes precisamos especificar como a borda acompanha a entrada; não podemos aplicar uma propriedade de convolução de domínio infinito ignorando essa especificação. E para a execução em `float`, operações algébricas equivalentes em números reais podem sofrer arredondamentos diferentes. Ao usar superposição no papel, deixe claro que se trata de calcular a contribuição **matemática** de cada impulso. Isso ajuda a explicar o filtro e prever o padrão, sem fazer promessas de identidade binária para toda reordenação de operações.

### 1.14 O que uma máscara simétrica preserva, e o que ela não preserva

Há mais de uma simetria possível num kernel de duas dimensões. A igualdade entre convolução e correlação, para pesos reais, exige que cada coeficiente coincida com o da posição oposta ao centro, `K(u,v)=K(−u,−v)`. Essa é a simetria central, a rotação de 180 graus. Não exige que todos os nove pesos sejam iguais. Por exemplo, um centro de peso dois e oito vizinhos de peso um ainda satisfariam essa condição. Não exige sequer que uma vizinhança inteira seja constante no tempo: é o arranjo espacial dos **coeficientes**, não o conteúdo da imagem, que está sendo comparado. No caso do projeto todas as nove posições têm o mesmo peso, então a condição se verifica imediatamente.[^3]

Imagine que o professor rotacione a própria **imagem** em 180 graus e pergunte se a saída também gira. No interior, em aritmética exata, sim: cada par `(dy,dx)` antes da rotação corresponde a `(−dy,−dx)` depois dela e tem o mesmo peso. É preciso girar também a posição que estamos chamando de centro. Se tratamos a moldura conforme o baseline, uma moldura inicial girada continua girada nos passes pares e zeros continuam zeros nos ímpares. Logo, ao comparar as duas imagens sob a mesma rotação, a geometria da regra é compatível. Isso é diferente de dizer que uma rotação de uma imagem arbitrária produz uma imagem idêntica a si mesma sem reordenar coordenadas. A propriedade é acompanhar a transformação, não apagar orientações da cena.

Uma translação merece mais cuidado. Desloque um ponto brilhante três colunas para a direita, mantendo-o no interior e ainda com margem suficiente. Todas as janelas relevantes podem ser deslocadas da mesma forma, e a mancha resultante acompanha a nova posição. Mas se o deslocamento aproximar o ponto da borda, alguns centros que antes o viam deixam de ser calculados. Com essa regra finita, o operador não se comporta em toda parte como uma convolução invariante a translações no plano infinito. O que se mantém sempre é a mesma fórmula para os centros visitados; o conjunto de centros visitados limita onde uma equivalência por deslocamento pode ser aplicada. É por isso que inferir as regras da moldura olhando apenas o desenho de um ponto no centro seria insuficiente.

Finalmente, simetria central não significa simetria perfeita em **todos os ângulos**. A janela é um quadrado alinhado à grade, com nove posições discretas. Um deslocamento de uma linha e uma coluna tem distância euclidiana maior que um deslocamento de apenas uma coluna, embora os dois recebam `1/9`. Um filtro que atribuísse peso estritamente em função de uma distância contínua poderia tomar decisões diferentes sobre os cantos. Aqui entram os quatro cantos porque `dy` e `dx` podem assumir independentemente os valores −1, 0 e 1. A noção de raio relevante é uma célula por eixo: o maior dos módulos dos dois deslocamentos vale, no máximo, um. Essa observação será útil no MPI: para cobrir os cantos da janela basta incluir as colunas vizinhas na linha recebida, não inventar uma mensagem para cada distância euclidiana.[^3][^5]

## 2. Tutorial em papel — 30 min

**Objetivo:** calcular todas as nove saídas internas e indicar as bordas após um passe. A entrada é artificial para facilitar a conta. A política de borda é a dos dois buffers do baseline; o kernel é o de média normalizada. Não arredonde resultados intermediários.[^2][^3][^4]

### 2.1 Preparação: 0–5 min

Desenhe duas grades `5×5`. Numeramos linhas e colunas de 0 a 4. Na primeira, copie `A`; na segunda, coloque zeros em todas as posições, pois ela representa `b` antes do primeiro passe:

```text
Entrada A                Saída B inicial
0  0  0  0  0           0  0  0  0  0
0  0  0  0  0           0  0  0  0  0
0  0  9  0  0           0  0  0  0  0
0  0  0  0  0           0  0  0  0  0
0  0  0  0  0           0  0  0  0  0
```

O pixel brilhante central vale 9 e o resto é preto. A borda da saída não será calculada. Os centros válidos são o quadrado de linhas e colunas 1, 2 e 3.

### 2.2 Primeira conta: 5–10 min

Para `B(1,1)`, circule em `A` as linhas 0 a 2 e colunas 0 a 2:

```text
0 0 0
0 0 0
0 0 9   → soma 9 → 9/9 = 1
```

Escreva `1` em `B(1,1)`, **não** em `A`. Agora mova a janela para `B(1,2)`: linhas 0 a 2, colunas 1 a 3. Ela também contém o 9, logo a saída é 1. Para `B(1,3)`, a janela vai das colunas 2 a 4 e ainda contém o 9: resultado 1.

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

### 2.4 Verificação do segundo passe: 20–30 min

Faça uma segunda passagem mental sem sobrescrever a imagem anterior. A nova borda vem do buffer original, que neste exemplo também é zero. O centro vê nove uns e permanece 1; o canto interno `(1,1)` vê quatro uns e cinco zeros, então vale `4/9`; o meio da primeira linha interna `(1,2)` vê seis uns e vale `6/9`. A matriz exata após dois passes é:

```text
0    0    0    0    0
0   4/9  6/9  4/9   0
0   6/9   1   6/9   0
0   4/9  6/9  4/9   0
0    0    0    0    0
```

A soma agora é `49/9`, menor que 9: o exemplo demonstra por que não prometer conservação de soma. Em `float`, divisões e somas são aproximadas. Para visualizar a alternância de borda que esta entrada esconde, suponha borda inicial igual a 7: depois do primeiro passe a borda corrente é 0; depois do segundo é 7. Não é necessário recalcular o interior para responder essa pergunta.

## 3. Intensivão OpenMP — 90 min

**A pergunta que guia a leitura:** se duas threads precisam de alguns dos mesmos pixels, por que o programa não usa um cadeado? A resposta começa na palavra `shared`, mas só se completa quando se chega ao `swap`. Abra [o trecho entre o início da medição e a soma final](openmp/04_convolucao_openmp.cpp#L20-L53). Vamos acompanhá-lo por dois passes. A aula introduz a comunicação por memória compartilhada; a especificação 4.5 determina as regras de execução e visibilidade que usaremos para ler esse trecho.[^9][^10]

| Para entrar pelo problema | Leia primeiro | Evidência no C++ |
| --- | --- | --- |
| “Qual `for` as threads dividem?” | Região, equipe e escalonamento | [L22–28](openmp/04_convolucao_openmp.cpp#L22-L28) |
| “`b` é compartilhado; por que não há corrida?” | Escopo e propriedade de uma célula | [L24–38](openmp/04_convolucao_openmp.cpp#L24-L38) |
| “Oito threads fazem as nove somas juntas?” | SIMD por colunas e dependências do acumulador | [L27–38](openmp/04_convolucao_openmp.cpp#L27-L38) |
| “A mais rápida pode começar o passe seguinte?” | Crônica de duas threads em dois passes | [L38–42](openmp/04_convolucao_openmp.cpp#L38-L42) |
| “O que o gráfico revela sobre as threads?” | Intervalo medido e leitura da curva | [L20–24](openmp/04_convolucao_openmp.cpp#L20-L24) e [L41–53](openmp/04_convolucao_openmp.cpp#L41-L53) |

### 3.1 Leia a indentação como uma linha do tempo

Comece pelas operações que ocorrem **uma vez**. A execução entra em `main`, escolhe o tamanho da imagem e o número de passes e constrói dois vetores. A inicialização da imagem percorre o primeiro deles. Não há diretiva nesse percurso: o fato de o programa ter sido compilado com suporte a OpenMP não distribui automaticamente as inicializações escritas em C++. A linha que toma a primeira marca de tempo também é executada antes da região paralela. Compare [a preparação em L9–20](openmp/04_convolucao_openmp.cpp#L9-L20) com a primeira diretiva em L24. Essa separação ajuda a responder em que momento aparece uma equipe capaz de trabalhar na imagem.[^10]

Depois vêm as operações que ocorrem **uma vez por passe**. O `for` cujo índice é `p` está fora da construção paralela. Uma execução dele encontra a diretiva, distribui o trabalho de um passe, volta ao fluxo externo e troca os vetores. Só então testa a condição para o próximo passe. Se a entrada pedir trinta passes, a construção paralela é encontrada trinta vezes. Se pedir um, é encontrada uma vez. Isso não equivale a uma promessa de que o sistema operacional crie e destrua fisicamente todas as threads trinta vezes: o runtime pode reaproveitá-las. A distinção importante é semântica. Cada encontro organiza trabalho de uma equipe para aquele passe; o programa não mantém trinta cópias independentes da imagem em andamento.

Finalmente há operações que ocorrem **uma vez por centro**. `s` começa em zero; entram nove parcelas; `b[y*N+x]` recebe uma média. A quantidade de centros não depende do número de threads pedido. Com uma equipe pequena, cada integrante fica responsável por mais linhas; com uma equipe maior, por menos. Este é o significado concreto de decompor o domínio: a região geométrica é repartida, mas o contrato de uma saída permanece o mesmo. Se não se conseguir dizer quantas vezes uma instrução precisa ser executada, é cedo para responder quem deve executá-la em paralelo.

Uma boa leitura oral desse fluxo usa quatro verbos: **preparar, repartir, calcular, trocar**. Preparar acontece antes dos passes. Repartir acontece quando se encontra `parallel for`. Calcular acontece muitas vezes em cada passe. Trocar acontece uma vez depois que o trabalho daquele passe termina. Essa sequência evita dois erros frequentes: supor que há um `swap` por thread e supor que cada thread executa todas as linhas. Nenhum desses erros muda apenas a velocidade: ambos mudariam a imagem que seria entregue ao passe seguinte.

**Pergunta de localização.** Onde termina o trabalho que pode avançar sem esperar por outra thread? Não responda apenas “no fim do `for`”. Aponte para [a escrita L38, a chave L39 que fecha o corpo de `x`, a chave L40 que fecha o corpo de `y` e o `swap` L41](openmp/04_convolucao_openmp.cpp#L38-L41). A chave do laço interno encerra uma sequência de colunas; não é uma barreira de equipe. A conclusão da construção paralela associada ao laço de linhas é que precede a troca. A hipótese de que cada linha termina com um encontro de toda a equipe faria prever muito mais sincronização do que o programa pede.[^11]

### 3.2 Como uma diretiva vira trabalho de várias threads

Leia literalmente as duas linhas:

```cpp
#pragma omp parallel for schedule(static) default(none) shared(a, b, N)
        for (int y = 1; y < N - 1; y++)
```

São [L24–25 do fonte](openmp/04_convolucao_openmp.cpp#L24-L25). A primeira linha não é uma chamada de função com os objetos `a` e `b` como argumentos copiados. É uma diretiva do compilador associada ao laço que vem imediatamente depois. A especificação descreve `parallel for` como uma construção combinada: `parallel` estabelece a região e a equipe; `for` reparte as iterações entre integrantes dessa equipe.[^10][^11] Separar as duas ideias é especialmente útil quando alguém pergunta por que nem todas as threads começam em `y=1`. O limite inferior é 1 no domínio do laço; cada thread executa as iterações que lhe couberem desse domínio.

Imagine que se descrevesse apenas o primeiro verbo, “formar a equipe”, sem o segundo, “repartir as linhas”. Quem entra numa região paralela executa o bloco associado à região, não recebe por esse único fato um pedaço diferente de qualquer laço C++. Seria necessário especificar como repartir as linhas. A presença de `for` é a informação que falta nessa descrição. Inversamente, um `omp for` isolado é um modo de dividir trabalho entre integrantes da equipe que o encontra; não é um pedido autônomo para criar outra equipe. No fonte os dois mecanismos aparecem juntos porque queremos repartir um laço e devolver o controle ao código que faz o `swap` logo depois. A explicação cabe em duas frases sem inventar uma chamada a `omp_get_thread_num()`.

Uma imagem mental útil é a de um caderno com uma folha de resultados e uma lista de linhas a preencher. A equipe compartilha a folha, mas a lista indica quem preenche qual parte. A analogia para aí: o programa não usa uma lista C++ de tarefas nem armazena o nome das threads em cada linha. A diretiva e os limites do laço definem as iterações lógicas; o runtime e o código gerado implementam a divisão. O que vale como evidência é o trecho real: não há vetor de identificadores de threads, criação manual de threads, chamada a `join` nem troca de mensagens dentro do processo. Há, no entanto, uma garantia de término coletivo da região. Não escrever `join()` em C++ não elimina o *join* do modelo.

No [Makefile, L4–7 e L39–40](Makefile#L39-L40), a compilação da versão OpenMP recebe `$(OMPFLAGS)`, cujo padrão [é `-fopenmp`](Makefile#L4-L7). Com o GCC isso habilita o reconhecimento das diretivas e a ligação ao suporte de execução do compilador. O [cabeçalho `omp.h`, L5](openmp/04_convolucao_openmp.cpp#L5), torna declarações de funções de runtime disponíveis; ele sozinho não reparte trabalho. Neste arquivo não há chamada a funções `omp_*`. A API que realmente aparece é constituída pelas diretivas e cláusulas, complementadas pelo pedido externo de tamanho de equipe. É por isso que citar `omp_get_wtime` como relógio do stencil seria incorreto: o relógio em [L20 e L44–45](openmp/04_convolucao_openmp.cpp#L44-L45) pertence a `std::chrono`.[^28]

**Caso oral: “Com uma thread ainda há OpenMP?”** Sim. Se a equipe formada tiver tamanho um, o laço de linhas continua associado à construção combinada e todos os centros internos continuam a ser calculados. O modelo não exige que uma equipe tenha duas ou mais integrantes para que a construção exista. Não some uma thread principal extra ao pedido: a thread que encontra a região participa da equipe. Com uma integrante não há ganho em repartir as linhas, mas ainda é uma versão compilada de outro arquivo, com as suas diretivas, o seu código gerado e as suas fronteiras de medição. Isso será importante ao distinguir a mediana do baseline da mediana OpenMP com uma thread.[^10]

### 3.3 O que é compartilhado: objeto, armazenamento e célula

A cláusula [L24](openmp/04_convolucao_openmp.cpp#L24) enumera `a`, `b` e `N`. Para `N`, o caso é simples: todas as threads usam o mesmo valor para calcular limites e endereços. Durante a região ninguém modifica esse valor. Para os vetores é preciso ler em dois níveis. Há o objeto `std::vector<float>` que representa uma sequência, e há os elementos dessa sequência. As threads se referem ao mesmo vetor `b`; isso não significa que cada escrita modifique o objeto inteiro. A expressão `b[y*N+x]` seleciona um elemento já existente. Nessa região não se redimensiona o vetor, não se adicionam elementos e não se faz `swap`. A única modificação por centro é a escrita do valor que cabe naquela posição.[^12]

Assim, “`b` é compartilhado” responde à pergunta **qual sequência é visível?**. “A iteração que calcula `(y,x)` escreve em `b[y*N+x]`” responde a outra pergunta, **quais endereços serão modificados por quem?**. É normal compartilhar a primeira resposta e separar as responsabilidades da segunda. De outro modo seria preciso copiar a imagem para cada thread e decidir posteriormente como juntar cópias, um trabalho que não aparece no programa. Compare com `a`: é também compartilhado, mas aqui todas as referências a elementos dele, enquanto dura o cálculo, são leituras. A análise de corrida não pode ser feita olhando apenas quais nomes aparecem depois de `shared`.

Tome um centro concreto. Se `N=6`, a iteração `y=2, x=3` escreve no índice 15. Para outra iteração escrever também em 15, teria de ter o mesmo quociente e o mesmo resto na divisão do índice por 6: linha 2 e coluna 3. Isso decorre de cada coluna válida estar entre zero e cinco, e os limites internos são ainda mais restritos. Logo dois pares distintos não coincidem na saída. Como as iterações de linha são distribuídas e em cada linha cada `x` ocorre uma vez, dois participantes não recebem a responsabilidade de escrever o mesmo elemento. A prova não depende de imaginar que as threads avancem à mesma velocidade nem de escolher um tamanho específico de bloco.

Olhe agora para as leituras. O centro `(2,3)` consulta colunas 2, 3, 4 das linhas 1, 2, 3. O centro `(3,3)` consulta as mesmas colunas das linhas 2, 3, 4. Esses centros podem estar em threads diferentes e compartilhar seis leituras. Seis endereços coincidem, mas as duas operações em cada um desses endereços são leituras do estado antigo. Onde precisaria haver uma escrita para existir conflito? Em `a`, durante as leituras, ou no mesmo índice de `b` que a outra iteração grava. Nenhuma dessas situações ocorre. Essa é uma justificativa mais forte que dizer “o OpenMP toma conta”, e serve também se o professor escolher dois centros que se encontram apenas numa diagonal.[^10][^12]

**A cláusula `default(none)` é parte da prova?** Ela disciplina o raciocínio, mas não prova a ausência de corrida. Variáveis referenciadas no código da região cujo atributo não é predeterminado precisam ter o atributo especificado. O compilador pode, assim, exigir que o programador diga o que desejava compartilhar. Depois de declarar `b` compartilhado, todavia, ainda seria possível escrever um índice errado e criar conflito. A prova vem dos índices e das fases. A diretiva ajuda a localizar os objetos sobre os quais a prova deve ser feita. Responder que `default(none)` desabilita memória compartilhada seria contradizer a cláusula seguinte da mesma linha.[^12]

### 3.4 Privado de quem e por quanto tempo?

No [laço de `x`, L27–38](openmp/04_convolucao_openmp.cpp#L27-L38), `float s = 0.0f;` aparece **dentro** do corpo de uma iteração. Não há um único acumulador que a thread carregue de um pixel para o seguinte. Ainda que o compilador use repetidamente o mesmo registrador, o valor lógico de partida é zero para cada centro. Isso permite que nove leituras entrem no cálculo de um pixel e nenhuma das nove do pixel anterior seja transportada por engano. O que é logicamente privado não é um endereço fixo que se possa adivinhar inspecionando o texto, mas um valor cuja instância e vida útil pertencem à execução pertinente do bloco.

Os deslocamentos `dy` e `dx` também estão declarados nos respectivos laços. O índice `y` é a variável de iteração do laço associado a `parallel for`. Tem atributo predeterminado nesse contexto, assim como `x` tem tratamento próprio no laço associado a `simd`. Por isso esses nomes não precisam aparecer numa lista `private(...)` ao lado de `shared(a,b,N)`. O índice `p`, embora visível no texto envolvente, não é usado pelo corpo da região para calcular nenhum endereço nem nenhum valor. `P` determina quantas vezes o fluxo externo chega à construção. Não se deve afirmar que `P` foi omitido por descuido de `default(none)`: o teste de término de `p` fica fora da região.[^11][^12][^13]

Separe duas inicializações que uma leitura apressada pode confundir. Uma especificação hipotética `private(s)` para uma variável externa não significaria “inicie meu escalar no mesmo valor da variável de fora”. Uma cláusula `firstprivate` é que traz um valor inicial da instância original. Aqui não há necessidade de escolher entre essas cláusulas para o acumulador: é uma variável automática declarada e inicializada no ponto exato de uso. Para cada centro a própria instrução `= 0.0f` dá o valor inicial. A explicação precisa é importante porque “privado” descreve separação, não um valor inicial implícito igual a zero.[^12]

Faça um exercício de leitura sem modificar o arquivo. Considere um acumulador que sobrevivesse de um centro para o seguinte sem ser reinicializado. Mesmo com apenas uma thread, a soma do segundo centro incluiria a soma acumulada do primeiro. Nenhum bloqueio resolveria esse erro, porque não se trata de concorrência: trata-se do instante em que se define o início de uma nova soma. Agora imagine um único acumulador no qual duas threads tentassem somar parcelas de dois centros diferentes. As parcelas perderiam a associação com seus centros mesmo que cada adição fosse indivisível. Para construir a saída correta, precisamos tanto da separação por centro quanto da inicialização por centro. O escopo e a posição da declaração garantem as duas propriedades no código real.

**Como responder em dez segundos:** “Os buffers e a dimensão são compartilhados. Os índices que percorrem o trabalho e o acumulador da vizinhança pertencem ao cálculo local. Um acumulador vale para um centro, não para toda a imagem. A sincronização necessária não é entre as nove adições; é antes de trocar o papel dos buffers.” Em seguida mostre a declaração de `s` e a linha de `swap`. Se a pergunta for “por que não aparecem todos os nomes no pragma?”, aponte especificamente as declarações internas e o fato de `p` estar no laço envolvente. É um caso em que dizer **onde** uma variável nasce esclarece melhor do que listar termos da norma.

### 3.5 A lista de iterações que `static` realmente distribui

Para distribuir um `for`, é preciso ter uma noção de iteração lógica. Em [L25](openmp/04_convolucao_openmp.cpp#L25), a primeira iteração tem `y=1` e a última, quando existe, tem `y=N−2`. Cada incremento é de uma unidade, e a condição é `y < N−1`. Portanto, para `N≥2`, há `N−2` linhas potencialmente distribuíveis, e não `N` linhas nem `N²` pixels nessa lista. Os pixels continuam sendo as saídas, mas a unidade que o escalonador de `for` reparte é **a linha**. A iteração lógica de número zero corresponde à linha global um. Erros de uma unidade aqui se propagam para qualquer tentativa de desenhar a divisão da imagem.[^11]

Sem tamanho explícito de bloco, `schedule(static)` reparte o espaço de iterações em blocos aproximadamente iguais, atribuindo no máximo um a cada integrante. A norma deixa detalhes dos tamanhos em aberto. Para raciocinar, podemos escolher uma divisão legal sem proclamá-la como única. Com seis linhas internas e três threads, o desenho simples atribui duas linhas a cada uma. Com cinco linhas internas e duas threads, um desenho possível põe três na primeira e duas na segunda. Quem precisa de simetria perfeita deveria poder explicar o que fazer com meia linha. O algoritmo não exige simetria perfeita: exige que todas as linhas sejam cobertas exatamente uma vez e que, ao final, todas as saídas do passe estejam prontas.[^11]

Na mesma norma há outro caso, `static` **com** bloco explícito. Se houvesse `schedule(static,1)`, blocos de uma iteração seriam distribuídos de maneira circular por número de thread. Não é o que está escrito na L24. Aplicar ao fonte as regras do caso com vírgula produziria um desenho diferente: em lugar de uma thread percorrer um conjunto contíguo de linhas, ela poderia voltar às linhas posteriores após as intervenientes terem sido atribuídas a outras threads. A conta de pixels poderia continuar correta, porque a independência não depende de as linhas serem contíguas, mas os padrões de localidade e a localização das fronteiras entre escritoras poderiam mudar. Essa comparação explica por que vale ler a cláusula completa, inclusive a ausência de um segundo argumento.[^11][^16]

`dynamic` e `guided` organizariam a distribuição de outra maneira. No primeiro caso chegam novos blocos a quem termina os anteriores; no segundo, os blocos entregues tendem a encolher ao longo da execução, até um mínimo. A vantagem potencial é ajustar trabalho restante a diferenças de custo ou disponibilidade. Qual seria a diferença de custo sistemática no laço do projeto? Toda linha atribuída tem os mesmos limites de coluna, e todo centro tem os mesmos limites de deslocamento. A intensidade de um pixel não controla nenhum desvio de fluxo dentro da vizinhança. Assim, para o trabalho de fonte, uma linha que atravessa um objeto claro custa o mesmo que uma linha completamente escura. Não há aqui um conjunto de linhas cujo processamento termine precocemente quando um valor atinge certo limiar.

Essa regularidade justifica escolher uma distribuição estática; não equivale a dizer que todas as threads chegam exatamente no mesmo instante. O sistema operacional pode interromper uma delas, seus dados podem estar em diferentes níveis de cache, ou os blocos podem diferir por uma linha. Uma política que exige entregar novos blocos dinamicamente precisa pagar por essas entregas. Antes de defendê-la seria necessário apontar qual desequilíbrio seria capaz de compensar o custo. Ao responder “por que `static`?”, uma justificativa baseada no laço é suficiente: **o volume de trabalho conhecido por linha é quase uniforme e não depende do conteúdo da imagem**. Uma afirmação sobre qual política foi mais rápida já precisaria de resultados comparativos.[^7][^11]

### 3.6 SIMD: cada lane calcula uma saída inteira

O segundo pragma não diz `parallel for`; diz [`#pragma omp simd` (L27)](openmp/04_convolucao_openmp.cpp#L27-L30). A diretiva se aplica ao laço sobre `x`, percorrido por quem já recebeu determinada linha `y`. Ela expressa que as iterações podem ser executadas concorrentemente em lanes de SIMD segundo as regras da construção. A quantidade de lanes não aparece no arquivo. `OMP_NUM_THREADS=4` não fixa quatro lanes; um registrador vetorial não ganha largura porque há quatro threads. São duas decisões separadas, tomadas em níveis diferentes. A equipe distribui linhas; dentro de uma linha, a implementação pode organizar várias colunas lado a lado.[^13]

Imagine, só para visualizar, quatro lanes e quatro centros consecutivos numa linha suficientemente longa. Dê às lanes nomes pelas colunas que calculam: `x`, `x+1`, `x+2`, `x+3`. Para o mesmo deslocamento `(dy,dx)`, a primeira precisa do elemento na coluna `x+dx`, a segunda da coluna `x+1+dx`, e assim por diante, sempre na linha `y+dy`. São quatro endereços consecutivos. Na próxima combinação de deslocamentos, os quatro acumuladores recebem outra contribuição cada um. Ao término das nove combinações, cada lane tem uma soma **de nove vizinhos de seu próprio centro**. Só então se divide e se escreve em quatro posições consecutivas de `b`. Esse desenho é uma interpretação de paralelismo de dados, não uma listagem das instruções emitidas pelo compilador.[^13]

Note a direção da dependência. A segunda adição de um mesmo acumulador depende da primeira; ao ler a soma parcial de uma lane, ela precisa do valor que a própria lane acabou de produzir. Essa dependência dentro de um centro não impede a execução conjunta de operações correspondentes para centros distintos. Não estamos distribuindo as nove parcelas de um único centro entre quatro threads e pedindo uma soma final de parciais. Os valores intermediários que pertencem a `x+1` não devem ser somados aos valores intermediários que pertencem a `x`. É por isso que uma `reduction` horizontal entre os resultados das lanes confundiria nove-para-um com várias saídas independentes.

Há ainda as sobras. Suponha dez colunas internas e uma largura hipotética quatro. Duas sequências completas de quatro e duas posições restantes cobrem as dez. A especificação exige o resultado do laço para todas as iterações associadas, não que o tamanho da imagem seja múltiplo de quatro. O tratamento de restos, alinhamento, instruções mascaradas ou laços escalares é assunto de implementação. A linha de código que impede leitura fora da imagem pela regra do stencil é o limite `x < N−1`, combinado com `dx ≤ 1`; não é a diretiva `simd` que inventa pixels de preenchimento para tornar a largura conveniente.[^11][^13]

**Duas evidências, duas conclusões.** Pela [expressão L35](openmp/04_convolucao_openmp.cpp#L33-L38), sabemos que duas colunas consecutivas fazem leituras deslocadas de uma posição e escrevem em destinos distintos. Pela diretiva, sabemos que o programador expressou paralelismo SIMD nesse laço. Nenhuma das duas evidências é um relatório de vetorização, uma contagem de instruções vetoriais ou uma medição de ganho isolado. Se o professor perguntar pelo ganho de *threads*, empregar `T1/Tq` responde à comparação de tempos do programa; para isolar o efeito de vetorização seria necessário outro desenho de medição. Não atribua todo o ganho de uma curva de threads a SIMD nem multiplique o número pedido de threads pela largura suposta e chame o produto de speedup.

### 3.7 Crônica de duas threads em dois passes

Para seguir a ordem dos eventos sem confundir nomes com endereços, vamos dar nomes **físicos** aos dois blocos alocados: folha A e folha B. Os nomes das variáveis C++ continuam sendo `a` e `b`. No começo `a` designa A, `b` designa B. A cada `swap` os papéis se invertem, mas as células não migram de uma folha para outra. O desenho a seguir usa a mesma média do arquivo e uma entrada pequena inventada para enxergarmos o encontro das threads. Use a entrada real apenas quando a pergunta for sobre a expressão de inicialização. Aqui a pergunta é sobre a ordem dos acessos em [L22–41](openmp/04_convolucao_openmp.cpp#L22-L41).[^10][^14]

Seja `N=6`. As linhas internas são 1, 2, 3 e 4. Suponha uma divisão estática em que T0 recebe 1 e 2 e T1 recebe 3 e 4. Na folha A, dê intensidade 81 ao centro `(2,2)` e zero a todas as outras posições. B começa toda em zero. Para T0, a linha 1 está inteiramente sob sua responsabilidade **de escrita**; o que ela precisa **de ler** para essa linha são as linhas 0 a 2 de A. Para T1, calcular a linha 3 requer ler as linhas 2 a 4, incluindo justamente a linha de A onde está o 81. T1 não pede autorização a T0 para ler a linha 2. Ser responsável pela linha 2 de B não faz de T0 a proprietária exclusiva da linha 2 de A.

No passe um, as janelas que incluem `(2,2)` estão centradas nas linhas 1 a 3 e nas colunas 1 a 3. São nove centros internos; a saída de cada um é 9. Os demais centros veem apenas zeros. T0 escreve seis desses noves em B, três na linha 1 e três na linha 2; T1 escreve os três da linha 3. Ambas também escrevem zeros nas outras saídas de suas linhas. É importante incluir esses zeros na descrição: uma thread não pula um pixel pela intensidade de sua vizinhança. Os laços são os mesmos para intensidades zero e 81. Assim se vê ao mesmo tempo por que as duas faixas são de custo parecido e por que o resultado não precisa de uma junção que some imagens da T0 e da T1.

| Momento | O que T0 produziu | O que T1 produziu | Estado que pode ser consumido |
| --- | --- | --- | --- |
| Antes do passe 1 | Nada em B | Nada em B | Toda A é entrada do passe 1 |
| T0 acabou, T1 ainda calcula | Linhas 1 e 2 de B completas | Linha 3 de B pode estar incompleta | A continua sendo entrada; B **não** está pronta para o passe 2 |
| Fim da região | Todas as suas linhas em B | Todas as suas linhas em B | B completa, com a moldura que já tinha |
| Depois do primeiro `swap` | A equipe do passe 1 já terminou | — | `a` designa B; o próximo destino é a folha A |
| Depois do segundo `swap` | Foram concluídas as saídas do passe 2 | — | `a` volta a designar A, agora com interior do passe 2 |

No segundo passe olhe para a saída `(2,2)` de T0. A vizinhança em B tem três linhas de noves, inclusive a linha 3, escrita por T1. O valor calculado é `81/9=9` e vai para A. Na posição `(3,2)` de T1, a vizinhança usa as linhas 2, 3 e 4 de B: três noves, três noves e uma linha de zeros, total 54, média 6. Agora existe influência nos dois sentidos através do corte: uma thread depende do que a outra escreveu **na fase anterior**. Em `(4,4)` há apenas um nove na janela, vindo de `(3,3)`, e a saída é 1. O ponto brilhante inicial já alcança um centro a duas linhas e duas colunas de distância. As threads conseguiram produzir essa influência sem mover o corte nem comunicar por mensagens: o `swap` torna acessível a folha inteira da fase anterior.

**O que aconteceria se T0 começasse cedo demais?** Se ela usasse B para calcular `(2,2)` depois de escrever suas próprias seis saídas 9 mas antes das três da linha 3, poderia ler seis noves e três zeros e obter 6 em vez de 9. Esse número não é uma previsão de comportamento de um programa com corrida; é um desenho das dependências que a antecipação violaria. Basta mostrar **um** valor necessário ainda indisponível para demonstrar que esse avanço não é autorizado. No fonte real, `swap` vem depois da construção combinada. T0 que chega antes não ganha permissão para alterar os buffers enquanto T1 ainda usa A e B no passe um.[^14]

Tente a pergunta inversa: “E a linha 1, que só precisa de valores já escritos por T0 ou da moldura, não poderia avançar?” Em um grafo matemático de dependências, algumas saídas podem ter seus predecessores disponíveis antes de outras. Mas o programa não implementa uma agenda por pixel com versões independentes das linhas. Ele troca **dois vetores inteiros de papel**, isto é, de função: o mesmo objeto `a` deve designar a mesma imagem para todos os centros do passe. A estrutura escolhida é uma sequência de fases com um encontro entre elas. A existência de um subproblema que em tese poderia avançar não elimina a dependência da linha 2 nem muda a semântica de `parallel for`. Aqui o desenho simples torna fácil saber exatamente a que passe pertence cada leitura.

### 3.8 Barreiras, visibilidade e o que significa terminar

Uma barreira não calcula valores nem faz média entre caches. Ela delimita um ponto em que todos os participantes necessários devem ter chegado para poder prosseguir e dá as garantias de sincronização de memória aplicáveis. Para o cálculo da imagem, a propriedade relevante pode ser expressa sem vocabulário de implementação: quando o fluxo externo encontra `a.swap(b)`, nenhuma escrita de um pixel daquele passe pela equipe continua pendente no sentido do modelo de execução. Depois da troca e do início da próxima região, leituras do novo `a` encontram os resultados da fase anterior. Isso permite que threads distintas escrevam e leiam o mesmo pixel em momentos diferentes, com a ordem entre esses momentos estabelecida.[^10][^14]

Qual é a diferença entre “terminar minha parte”, “terminar de distribuir iterações” e “terminar a região”? Receber a última linha a executar não é terminar essa linha. Terminar a última linha de uma integrante não é terminar as linhas de todas as demais. O fim lógico da região combinada tem uma garantia que nenhum desses acontecimentos individuais fornece. No exemplo anterior, “T0 terminou” é uma informação local; “a folha B representa o primeiro passe” é uma informação sobre a fase inteira. Confundir as duas é como registrar o tempo de uma corrida por equipes quando o primeiro participante cruza a linha de chegada, embora ainda falte o resultado de outro para completar a equipe.

É tentador procurar no texto um `#pragma omp barrier` explícito, não encontrá-lo e concluir que o programa não espera. A norma descreve tanto barreiras explícitas quanto as implícitas das construções. Para ler este arquivo, interessa o comportamento da construção combinada; não é necessário nem correto deduzir quantas instruções de espera física o compilador gerou. Uma implementação pode evitar sincronizações redundantes e ainda obedecer ao encontro antes do código externo. Do mesmo modo, não há uma segunda barreira pelo simples fato de se fecharem duas chaves de laços aninhados. A linha divisória semanticamente significativa está entre o fim do trabalho distribuído e a troca dos vetores.[^11][^14]

`nowait` aparece na especificação como modo de suprimir a barreira implícita de certas construções de trabalho compartilhado. No `parallel for` combinado do seminário **não há essa cláusula**; em OpenMP 4.5 ela não é uma maneira válida de transformar `parallel for` combinado numa equipe que continue em execução depois do bloco. E suprimir uma barreira de um `for` hipotético dentro de uma região maior também não daria visibilidade mágica de dados ainda não produzidos. Para defender o código basta dizer quem precisa ler a linha, de qual passe ela vem e qual encontro garante que está pronta. Isso evita apresentar como sugestão de otimização uma alteração que romperia justamente o contrato temporal da imagem.[^10][^11]

Pense nas próprias trocas de papel como modificações compartilhadas. Durante o stencil `a` e `b` são objetos cujos metadados permitem localizar os elementos. `swap` altera qual bloco pertence a cada objeto. Não se trata apenas de proteger a última escrita de pixel da T1 contra a primeira leitura da T0: ninguém deve começar a trocar os objetos enquanto alguém ainda calcula endereços com base neles. No desenho real o fluxo que continua após a região faz **uma** troca. Se cada integrante executasse a troca por ter acabado seu subconjunto, duas threads poderiam inclusive desfazer logicamente uma troca com outra, além de concorrer sobre os próprios objetos. Por isso a resposta “colocaria um `atomic` no pixel de fronteira” nem sequer descreve todo o conjunto de dependências em jogo.

Há dois sentidos diferentes da palavra coerência que merecem ser mantidos separados na fala. A coerência de cache é um mecanismo do hardware para cópias de linhas de memória; saber que existe não torna bem definida uma sequência de acessos concorrentes em C++ ou OpenMP. A consistência exigida pelo algoritmo é que uma janela inteira corresponda a um único instante discreto da filtragem. Ela resulta da escolha de dois buffers e do fim de fase. A barreira não precisa mandar explicitamente toda a imagem à DRAM para garantir essa propriedade. A norma define o que as threads podem observar; as transferências concretas entre caches e memória são questão de implementação. Não derive o número de bytes transferidos de uma palavra como *flush*.[^10][^14][^16]

### 3.9 Quando uma soma é local e quando é uma redução?

Há duas instruções de adição que se parecem quando vistas isoladamente. [L35](openmp/04_convolucao_openmp.cpp#L30-L38) acumula valores da vizinhança em um `float`. [L50](openmp/04_convolucao_openmp.cpp#L47-L53) acumula a imagem pronta em um `double`. O símbolo `+=` não determina se precisamos de redução paralela. A pergunta correta é: **quais iterações que poderiam correr simultaneamente têm de entregar parcelas a um mesmo destino?** Na primeira soma cada destino final é um pixel, e todas as suas nove parcelas são processadas na execução responsável por aquele centro. Na segunda existe um único resumo da imagem inteira, mas o laço que o calcula é serial. Nenhuma das duas linhas é uma atualização concorrente de um contador global no programa apresentado.

A norma oferece `reduction(+:v)` quando valores privados devem ser combinados pela operação indicada em um valor final. Isso seria uma comparação pertinente se a pergunta fosse como distribuir a soma final por partes mantendo um único escalar agregado. Não é assim que a imagem é formada. Se tentássemos representar o cálculo de todo o stencil por uma única soma global, perderíamos as coordenadas de saída. Ter uma soma total não permitiria reconstruir a imagem que será entrada do passe seguinte. A pergunta sobre redução testa se o aluno reconhece o *formato do resultado*: um campo de saídas com um responsável por posição é diferente de um escalar que combina contribuições de todas as posições.[^15]

Um exemplo em papel torna isso visível. Considere dois centros internos, um com média 10 e o outro com média 20. O vetor de saídas contém dois dados: 10 em uma posição e 20 em outra. A soma 30 não permite distinguir essa situação daquela em que os valores são 12 e 18, e muito menos da situação em que se trocaram as posições de 10 e 20. O próximo passe teria leituras diferentes nos três casos. Portanto, substituir a organização “várias saídas distintas” por “todos contribuem para o mesmo total” não é uma simples escolha de sincronização. O `checksum` no final tem uma função deliberadamente mais modesta: dá um número para comparar execuções sem exibir milhões de intensidades.

O que aconteceria com uma redução de ponto flutuante concebida somente para o checksum? Em aritmética real a ordem das adições de um conjunto finito de números não muda a soma. Em aritmética de precisão finita há arredondamento nas somas intermediárias; combinar duas somas parciais não é necessariamente o mesmo que visitar todos os pixels na ordem original. Uma redução especifica como combinar valores de modo matematicamente apropriado, mas não garante a mesma árvore de adições de um `for` serial. O fonte aqui mantém o laço de checksum depois do cronômetro e no mesmo percurso linear. Por isso essa questão de ordem do checksum é uma comparação conceitual, não uma alegação de que a curva medida contém custo de uma redução OpenMP.[^15]

`critical` e `atomic` também respondem a problemas diferentes. `critical` limita o acesso concorrente a uma região crítica correspondente; `atomic` restringe uma operação de memória compatível sobre o local indicado. Proteger a atribuição de **cada** `b[index]` com exclusão mútua estabeleceria uma ordem desnecessária entre escritas cujo resultado não depende umas das outras. Permitir a escrita em endereços distintos sem cadeado é precisamente o benefício de decompor o domínio por destino. Se um endereço fosse acidentalmente atribuído a duas iterações diferentes, tornar a última atribuição indivisível não provaria que todas as posições necessárias foram cobertas nem que se escolheu o valor correto. Exclusão não substitui a demonstração de propriedade de saída.[^14]

**Pergunta de aprofundamento.** Poderíamos dar a cada thread uma cópia completa do vetor `b` para evitar corridas? Isso introduziria múltiplas saídas parciais que depois teriam de ser reunidas; a quantidade de armazenamento dependeria do número de threads. Como apenas certas linhas de cada cópia seriam válidas, reuni-las seria uma operação de seleção por coordenadas, não uma redução de todos os pixels por soma. No código real basta alocar dois vetores uma única vez e escrever nas parcelas disjuntas do vetor de saída. É a geometria do problema que torna suficiente essa configuração. Num problema em que várias entradas depositassem simultaneamente contribuições na mesma posição de saída, a análise seria outra. Aqui cada iteração **busca** nove vizinhos para formar a sua própria saída.

### 3.10 Propriedade de saída versus dispersão de contribuições

Uma segunda forma de ver a ausência de corrida é inverter mentalmente a pergunta do algoritmo. Hoje a pergunta é “para *esta saída*, quais entradas devo buscar?”. A iteração fixa primeiro `(y,x)`, inicializa `s`, coleta valores vizinhos e grava uma vez. Podemos representar uma saída por uma seta grossa que entra em `b` depois de nove setas finas vindas de `a`. Nenhuma outra seta grossa termina nessa mesma posição. Em matemática, porém, é igualmente possível dizer “*esta entrada* participa de quais saídas?”. Um valor interno pode participar de até nove posições filtradas. Se o programa fosse organizado para empurrar essas nove contribuições a partir de cada entrada, as setas que chegam a uma saída viriam de iterações potencialmente atribuídas a threads distintas.[^3][^14]

Essas são duas maneiras de percorrer a mesma relação de vizinhança, não duas interpretações equivalentes para fins de sincronização. Na primeira forma, chamada aqui de **coleta por destino**, uma única iteração consegue concluir o pixel sem coordenação com outras iterações do passe. Na segunda, a dispersão por origem exigiria alguma estratégia para combinar as parcelas que chegam ao mesmo destino. A fronteira entre pixels internos e moldura continuaria precisando de regras: nem toda entrada teria nove saídas internas. Não há razão para implementar essa alternativa na defesa; ela serve para revelar por que a escolha do índice externo e de quem “é dono” de cada soma constitui uma decisão real de paralelização.

Faça a comparação para o centro brilhante do exemplo de duas threads. Se o 81 fosse lido uma vez e disperso por suas nove saídas, pareceria que só a thread dona da entrada 81 trabalha. Mas a maioria das imagens tem diversos valores não nulos cujas vizinhanças se cruzam. Para construir uma saída regular seria preciso somar o que cada vizinho mandou. Na coleta de fato implementada, as duas threads executam exatamente a mesma conta para cada saída; uma delas pode ler o 81 repetidas vezes em janelas diferentes. Como essas leituras não modificam o valor, não exigem uma atualização compartilhada por parcela. O custo muda de coordenação por escrita para acessos de leitura com potencial de reúso. Este argumento liga diretamente a matemática do kernel à primitiva de sincronização que não precisamos usar.

**Por que não paralelizar `dy` e `dx` primeiro?** Um centro tem nove termos; a imagem tem aproximadamente `N²` centros. Se a divisão principal incidisse sobre as nove parcelas, seria preciso combinar valores intermediários para obter cada pixel, potencialmente com pouco trabalho entre duas combinações seguidas. Ao dividir as linhas, uma thread pode calcular milhares de somas completas sem comunicar resultados parciais do mesmo centro. A ordem de adição dentro do centro continua fácil de relacionar à do [baseline L31–35](baseline/04_convolucao.cpp#L31-L35). Já a concorrência SIMD entre centros preserva a separação das somas. O ganho não vem de tentar paralelizar toda dependência que vemos, mas de escolher o nível que já oferece muitas iterações independentes e uma saída suficiente para cada uma.

Do ponto de vista da prova, escreva `W(y,x)={b[y*N+x]}` para o conjunto de escritas, e `R(y,x)` para as nove posições de `a`. Para centros distintos, `W₁` e `W₂` são disjuntos; `W₁` também não intersecta `R₂` durante um passe, porque os vetores são distintos. Já `R₁` e `R₂` podem ter interseção grande. O único cruzamento relevante entre escrita e leitura aparece quando muda a fase: uma posição que estava em `W` vira parte de `R` após a troca. Essa pequena notação fornece um roteiro para responder a perguntas que mudam o valor de `N` ou o número de threads. Não precisamos simular todas as atribuições de linhas para demonstrar independência dentro do passe; basta mostrar a disjunção dos conjuntos pertinentes.[^10][^12]

### 3.11 Localidade: contar endereços antes de falar de banda

Percorra uma linha de saída em ordem crescente de `x`, como na [L28](openmp/04_convolucao_openmp.cpp#L25-L38). As três leituras relativas a uma mesma linha de vizinhos são contíguas porque o índice varia de uma unidade quando `dx` aumenta. Quando `dy` aumenta uma unidade mantendo `dx`, o salto é de `N` elementos, pois passamos para a linha seguinte. Essa combinação de percursos é diferente de escolher posições aleatórias na imagem. O compilador e o hardware podem aproveitar regularidade; para discutir desempenho com rigor, entretanto, a primeira coisa que sabemos com certeza é a sequência lógica de índices expressa no C++, não o número de acessos que chegaram à DRAM.[^16]

Quantas leituras distintas podem satisfazer uma sequência de saídas próximas? Para um centro, há nove posições. Para dois centros horizontalmente adjacentes, as janelas juntas cobrem um retângulo de três linhas por quatro colunas, ou doze posições, apesar de haver dezoito referências no cálculo de fonte. Para `k` centros consecutivos internos, a união tem três linhas por `k+2` colunas, total `3(k+2)` posições. Quando `k=10`, são 36 endereços de entrada para 90 contribuições lógicas. Isso é um limite geométrico de reúso, não a garantia de que cada um dos 36 valores chegou à unidade de cálculo uma única vez. O que permanece em cache ou em registradores depende da máquina e da sequência de instruções.

Agora mova a janela de uma linha inteira de centros para a linha de centros seguinte. Duas das três linhas de entrada voltam a aparecer; a linha inferior que não participava entra pela primeira vez naquele percurso. Se uma thread recebe um bloco contíguo de várias linhas, pode recusar a imagem mental de “um problema totalmente novo a cada linha”: há vizinhanças com grande sobreposição. Ao mesmo tempo, todos os blocos avançam sobre o mesmo espaço de endereços. O fato de duas threads lerem uma mesma linha na vizinhança de um corte não exige comunicação explícita como acontece em MPI; pode, porém, influir no uso das caches. Dizer “não há mensagens no código OpenMP” é correto. Dizer “não há movimentação de dados” é incorreto.[^10][^16]

Um teste mental de unidade evita uma conclusão exagerada. Em uma máquina com `float` de quatro bytes, multiplicar nove leituras e uma escrita por quatro dá quarenta bytes de *referências de elementos por centro* se cada operação fosse contada isoladamente. Não se trata de quarenta bytes de tráfego obrigatório na DRAM por pixel. Uma linha cacheada pode servir a várias dessas referências, e a granularidade de uma transferência física pode ser de uma linha de cache inteira. Contadores de hardware mediriam eventos físicos específicos; o programa mede tempo decorrido. Quando associamos a queda de eficiência a um possível limite de banda, devemos indicar qual nível de evidência temos: conhecemos o padrão de acesso pela expressão de índice, mas não medimos o volume real de tráfego por esse cálculo.[^7][^16]

O `swap` merece atenção também sob o prisma do tráfego. Trocar os papéis de dois vetores já construídos não consiste em varrer `N²` elementos copiando cada pixel. Se consistisse, haveria uma passagem serial completa extra entre todos os passes. O algoritmo preserva o estado anterior mantendo dois blocos alocados e alternando qual é a fonte; paga o espaço dos dois blocos e a necessidade de sincronizar, sem pagar uma cópia elemento a elemento para cada troca. Para a memória de trabalho, `2N²` floats descrevem o armazenamento principal da imagem em OpenMP independentemente do tamanho da equipe. Isso não inclui toda a memória usada pelo processo e pelo runtime, mas é a parcela a que se chega lendo [L12–13](openmp/04_convolucao_openmp.cpp#L12-L13).

### 3.12 Falso compartilhamento sem corrida: um endereço concreto

Um sistema pode manter coerência de cache em unidades maiores do que um `float`. Chame essa unidade de linha de cache. Se duas threads modificam elementos diferentes que por acaso ficam na mesma linha de cache, é possível que o mecanismo de coerência provoque tráfego entre núcleos. O nome *false sharing* expressa o contraste: o hardware percebe disputa sobre uma unidade física compartilhada, mas o algoritmo não usa o mesmo valor como destino de duas escritas. A figura conceitual não depende de supor que o hardware tenha uma linha de determinado tamanho; podemos escolher tamanhos hipotéticos e conferir onde estaria uma fronteira relevante.[^16]

Suponha, para uma conta, linhas de cache de 64 bytes, `float` de quatro bytes e o primeiro elemento de B alinhado ao início de uma linha desse tamanho. A linha de cache que contém o índice 0 também contém os índices 1 até 15. Se `N=6` e uma divisão colocar a linha global 1 em T0 e a 2 em T1, as saídas internas da linha 1 têm índices 7–10; as da linha 2 têm índices 13–16. As posições 7 e 13 são distintas e pertencem a centros diferentes, portanto não há corrida entre suas escritas. Sob as hipóteses do exemplo ficam na mesma linha de cache. Se as duas threads estiverem em núcleos com caches privadas e as escritas se intercalarem, podem provocar transferências de propriedade dessa linha. Nada no raciocínio prevê um pixel incorreto.

Mude uma hipótese. Com largura 16, nas mesmas condições de alinhamento, cada linha da imagem ocupa exatamente uma linha de cache. Se cada thread recebe linhas diferentes, as escritas em seus interiores ficam separadas também nesse nível particular. Mude o alinhamento do vetor e as fronteiras físicas podem voltar a cortar linhas lógicas. Para imagens grandes e blocos contíguos de linhas, a maior parte das escritas de cada thread ocorre longe das junções entre blocos; o caso de possível interferência se concentra nas bordas entre regiões de escrita. Por isso uma explicação de saturação que declare “necessariamente é false sharing” com base apenas na presença de `shared(b)` não segue das premissas. Ser compartilhado no programa e provocar falso compartilhamento numa execução física não são a mesma propriedade.

Compare com um caso de compartilhamento **verdadeiro de dados**. Ao calcular a saída no segundo passe, T0 pode ler um pixel escrito por T1 no primeiro. Trata-se do mesmo valor lógico, que precisa chegar a um consumidor. A ordem de fases garante que a leitura vem depois da escrita. Essa comunicação através da memória compartilhada pode exigir movimentação real entre caches, mas não se chama falsa simplesmente porque tem custo. Há uso produtivo do valor de outra thread. Já as duas escritas a elementos distintos e vizinhos da mesma linha física ilustram um custo possível **sem** que uma thread queira consumir o valor da outra. O código permite distinguir a dependência verdadeira por coordenadas e por passe; a ocorrência física e o custo do segundo fenômeno dependem de evidências adicionais.[^10][^16]

## 4. Intensivão MPI — 90 min

**Pergunta central:** quem tem o valor de que o meu pixel precisa neste passe? Em SPMD, o programa é comum, mas cada processo só enxerga seus vetores locais. A aula apresenta o modelo; a norma identifica os processos por comunicador e rank.[^17][^18] Siga primeiro a faixa do rank 1 nas §§4.1–4.7. As demais seções explicam como os dados voltam à raiz, quais esperas entram no relógio e como defender o protocolo inteiro.

### 4.1 Modelo e ciclo de vida

**Aponte no C++:** [API C de MPI, L1–4](mpi/04_convolucao_mpi.cpp#L1-L4); [`Init`, `rank`, `size`, L47–51](mpi/04_convolucao_mpi.cpp#L47-L51); [`Finalize`, L132–134](mpi/04_convolucao_mpi.cpp#L132-L134). A linguagem do programa é C++; a interface de chamadas que ele usa está em `mpi.h`.[^18][^29]

MPI é uma especificação; OpenMPI é uma implementação. Com `mpirun -np 4`, quatro processos executam o mesmo programa, cada um com seu espaço de memória e seu rank em `MPI_COMM_WORLD`. Podem estar em um único computador ou em vários. Uma variável `a` em cada processo é um objeto local distinto, ainda que tenha o mesmo nome no fonte.

`MPI_Init(&argc,&argv)` inicia MPI. `MPI_Comm_rank(MPI_COMM_WORLD,&rank)` escreve o identificador local de 0 a `processos-1`; `MPI_Comm_size(...,&processos)` informa a quantidade. `MPI_Finalize()` encerra o ambiente MPI. Um comunicador define grupo e contexto de comunicação. A função auxiliar `inteiro` valida argumentos; o teste `n*n <= INT_MAX` limita contagens em inteiros MPI. No erro todos os ranks recebem os mesmos argumentos e seguem o mesmo caminho de finalização neste modelo de execução.

[`entrada(n)`, L22–27](mpi/04_convolucao_mpi.cpp#L22-L27), cria a imagem sintética; só [o rank 0 a chama para preencher `global`, L75–77](mpi/04_convolucao_mpi.cpp#L75-L77). A [referência interna, L30–45](mpi/04_convolucao_mpi.cpp#L30-L45), refaz sequencialmente os passes quando a opção `--validate` é usada. Não é uma chamada ao executável baseline.

### 4.2 Decomposição: calcule `contagens` e `deslocamentos`

**Fonte da tabela abaixo:** [MPI L63–71, partição por quociente e resto](mpi/04_convolucao_mpi.cpp#L63-L71). Para associar a tabela ao armazenamento, leia em seguida [L72–77, vizinhos e buffers](mpi/04_convolucao_mpi.cpp#L72-L77), e [L97–100, índice global](mpi/04_convolucao_mpi.cpp#L97-L100).

Para cada `r`, o número de linhas é `n/processos + (r < n%processos ? 1 : 0)`. Divisão e resto são inteiros. A contagem é linhas vezes `n` **elementos float**, não bytes. O deslocamento é a primeira linha multiplicada por `n`, novamente em elementos do tipo MPI usado.

Exemplo `n=5`, `processos=3`:

| Rank | Linhas globais | Quantidade | `contagens` | `deslocamentos` |
| ---: | --- | ---: | ---: | ---: |
| 0 | 0, 1 | 2 | 10 | 0 |
| 1 | 2, 3 | 2 | 10 | 10 |
| 2 | 4 | 1 | 5 | 20 |

Cada rank calcula `linhas=contagens[rank]/n` e `inicio=deslocamentos[rank]/n`. Cria `a` e `b` de `(linhas+2)*n` floats, inicializados em zero. A linha local 0 é halo superior; as linhas locais 1 até `linhas` são próprias; `linhas+1` é halo inferior. O índice global para uma linha local própria `y` é `inicio+y-1`.

Se há mais processos que linhas, os ranks finais têm `linhas=0`, não entram na troca e no cálculo, mas participam das coletivas com contagem zero. `ativos=min(n,processos)` identifica os ranks que realmente têm linhas. Mais processos não implicam mais trabalho útil.

### 4.3 `MPI_Scatterv`

**Leia os argumentos na chamada real:** [MPI L82–84](mpi/04_convolucao_mpi.cpp#L82-L84). Matloff §8.6.5 explica `Scatter` com partes uniformes; a variante de tamanhos variáveis neste projeto se lê com os vetores de [L65–68](mpi/04_convolucao_mpi.cpp#L65-L68) e o contrato de `MPI_Scatterv` no MPI 3.1 e no Open MPI 4.1.6.[^19][^26]

```cpp
MPI_Scatterv(rank == 0 ? global.data() : nullptr,
             contagens.data(), deslocamentos.data(), MPI_FLOAT,
             a.data() + n, contagens[rank], MPI_FLOAT, 0, MPI_COMM_WORLD);
```

A raiz 0 distribui pedaços do vetor global. Os vetores de contagens e deslocamentos especificam quanto enviar a cada rank e de onde no vetor global. Todos os processos chamam a coletiva; nos não raiz o ponteiro de envio é ignorado. `MPI_FLOAT` corresponde aos elementos `float`; o recebimento começa em `a.data()+n`, isto é, na linha local 1, preservando a linha 0 como halo. Cada rank recebe `contagens[rank]` floats. `Scatterv` é apropriado porque os tamanhos podem ser diferentes; `Scatter` usa uma quantidade uniforme por destino.

### 4.4 Vizinhos e ponteiros

**Compare os endereços da tabela com** [as definições de `acima` e `abaixo`, MPI L72–75](mpi/04_convolucao_mpi.cpp#L72-L75), e [os quatro endereços nas trocas, L89–94](mpi/04_convolucao_mpi.cpp#L89-L94).

`acima` é `rank-1` para um rank ativo que não seja 0; `abaixo` é `rank+1` se ainda estiver entre os ranks ativos. Caso contrário usa-se `MPI_PROC_NULL`, um processo especial: enviar a ele e receber dele não exige vizinho real; uma recepção de `MPI_PROC_NULL` não altera o buffer. Os halos exteriores começam em zero e não são usados para calcular uma linha global de borda, pois o código a pula.

Para `linhas=L`, com largura `n`:

| Expressão | Região |
| --- | --- |
| `a.data()` | halo superior, linha local 0 |
| `a.data()+n` | primeira linha própria, linha local 1 |
| `a.data()+L*n` | última linha própria, linha local L |
| `a.data()+(L+1)*n` | halo inferior, linha local L+1 |

### 4.5 A primeira `MPI_Sendrecv`: tag 0

**Trecho esquemático de [MPI L89–91](mpi/04_convolucao_mpi.cpp#L89-L91).** No original, o índice da linha é convertido para `size_t` ao calcular o deslocamento inferior. Leia os cinco argumentos do envio e depois os cinco da recepção; a última dupla identifica comunicador e status.[^20]

```cpp
MPI_Sendrecv(a.data()+n, n, MPI_FLOAT, acima, 0,
             a.data()+(linhas+1)*n, n, MPI_FLOAT, abaixo, 0,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

Envie a primeira linha própria **para cima** com tag 0; receba a primeira linha própria do vizinho **de baixo** no seu halo inferior, também tag 0. São `n` floats em cada direção. `MPI_STATUS_IGNORE` diz que o programa não precisa inspecionar o status recebido. A chamada combina um envio e uma recepção e retorna quando as condições de conclusão locais da operação permitem prosseguir; isso não é uma barreira global.

Para rank 1 no exemplo de `n=5`, sua primeira linha global é 2: ele a envia ao rank 0 e recebe a linha global 4 do rank 2 no seu halo inferior. Para rank 0, não há envio real para cima, mas ele recebe do rank 1 a linha global 2. No rank 2, não há vizinho abaixo, então sua recepção correspondente é de `MPI_PROC_NULL`.

### 4.6 A segunda `MPI_Sendrecv`: tag 1

**Trecho esquemático de [MPI L92–94](mpi/04_convolucao_mpi.cpp#L92-L94).** Compare com [L89–91](mpi/04_convolucao_mpi.cpp#L89-L91): a linha própria enviada agora é a última, e o endereço de chegada agora é o início de `a`.[^20]

```cpp
MPI_Sendrecv(a.data()+linhas*n, n, MPI_FLOAT, abaixo, 1,
             a.data(), n, MPI_FLOAT, acima, 1,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

Agora envie a última linha própria **para baixo** com tag 1; receba do vizinho **de cima** no halo superior. O rank 1 envia a linha global 3 ao rank 2 e recebe a linha global 1 do rank 0. Assim, antes do cálculo, o rank 1 possui linha 1 no halo superior, linhas 2–3 próprias e linha 4 no halo inferior. A primeira e a segunda chamada têm etiquetas diferentes; as mensagens precisam casar em comunicador, origem/destino e tag.

O envio e a recepção da mesma chamada podem envolver **vizinhos diferentes**. `MPI_Sendrecv` não é `MPI_Send` seguido ingenuamente de `MPI_Recv`; a operação combinada permite o padrão de troca sem depender de buffering de envios bloqueantes. Seu uso não torna qualquer combinação incorreta de origem, destino, tag ou ordem automaticamente segura.

### 4.7 Cálculo e bordas globais

**Onde o halo vira parcela da média:** [MPI L97–105](mpi/04_convolucao_mpi.cpp#L97-L105); **onde o resultado vira a entrada seguinte:** [L108–109](mpi/04_convolucao_mpi.cpp#L108-L109) e [L86–94](mpi/04_convolucao_mpi.cpp#L86-L94). Compare com [baseline L29–37](baseline/04_convolucao.cpp#L29-L37).[^7]

Cada rank percorre `y=1..linhas`. `global_y=inicio+y-1` identifica a linha global; se ela é 0 ou `n-1`, o cálculo é pulado. As colunas também vão de 1 a `n-2`. As linhas de halo não são saídas e não são reunidas. Dentro de cada passe, o cálculo lê as faixas e halos de `a`, escreve as posições próprias internas de `b` e troca `a` e `b`. Antes do próximo passe, a troca de halo atualiza os dados necessários do novo `a`.

Volte ao rank 1 do exemplo `5×5`. Para calcular a posição global `(2,2)`, o programa usa `y=1` local e `x=2`. Quando `dy=-1`, está lendo a linha local 0, que é o halo recebido do rank 0, nas colunas 1, 2 e 3. Com `dy=0`, lê a primeira linha própria, e com `dy=+1`, a segunda. A média vai para `b[1*5+2]`, não para o halo. Essa conta explica por que uma linha inteira resolve também as duas dependências diagonais. Não há `MPI_Barrier` entre passes: quem precisa de uma linha espera pela mensagem correspondente do vizinho, não por todos os processos.[^20]

### 4.8 `MPI_Gatherv`, `MPI_Reduce`, `MPI_Bcast`

| Aponte na tela | Entrada → saída | Pergunta que a chamada responde |
| --- | --- | --- |
| [`Gatherv`, MPI L113–115](mpi/04_convolucao_mpi.cpp#L113-L115)[^21] | Linhas próprias de cada rank → imagem ordenada na raiz | Onde está cada pixel final? |
| [`Reduce`, L117–119](mpi/04_convolucao_mpi.cpp#L117-L119)[^22] | Três `double` por rank → três máximos na raiz | Qual foi o maior valor de **cada** relógio? |
| [`Bcast`, L121–132](mpi/04_convolucao_mpi.cpp#L121-L132)[^23] | Um `int` da raiz → mesmo estado em todos | Qual decisão a raiz comunica? |

Matloff separa broadcast, redução e reunião em §§8.6.2–8.6.4; o `v` da chamada do projeto está ligado à partição desigual da §4.2.[^26]

`MPI_Gatherv` envia `contagens[rank]` floats a partir da primeira linha própria de cada rank; a raiz os escreve em `global` segundo contagens e deslocamentos. É o inverso lógico da distribuição, sem reunir halos. Todos chamam a operação e somente a raiz usa o vetor de recepção.

Em seguida, cada rank prepara `locais={tempo_total, comunicacao, computacao}`. `MPI_Reduce(locais,maximos,3,MPI_DOUBLE,MPI_MAX,0,MPI_COMM_WORLD)` calcula, elemento a elemento, o maior valor entre os ranks e o entrega à raiz. O máximo de comunicação pode pertencer a um rank e o de computação a outro: **não some os máximos como se descrevessem um mesmo processo**. O máximo de tempo total é uma aproximação do caminho mais lento medido no intervalo local, não inclui todos os custos de execução do programa.

Se `--validate` foi solicitado, o rank 0 gera `referencia` e compara `global` por `memcmp` em todos os bytes dos floats. Para essa execução e referência interna, igualdade significa igualdade de representação, não apenas de checksum. É um teste mais forte que a soma impressa; ainda é preciso estabelecer equivalência da referência interna ao baseline e validar OpenMP. Finalmente, `MPI_Bcast(&sucesso,1,MPI_INT,0,MPI_COMM_WORLD)` distribui o estado de sucesso para todos, permitindo o mesmo código de saída. Sem `--validate`, sucesso começa como 1 e não houve comparação integral.

### 4.9 Medição e comparação

**Siga os relógios:** [barreira, início e distribuição, MPI L79–85](mpi/04_convolucao_mpi.cpp#L79-L85) → [trocas e início da computação, L88–96](mpi/04_convolucao_mpi.cpp#L88-L96) → [fim da computação, coleta e máximos, L108–119](mpi/04_convolucao_mpi.cpp#L108-L119).[^24]

`MPI_Barrier` antes de iniciar a contagem ajuda a alinhar o início, mas está fora do tempo total impresso. `MPI_Wtime()` retorna um relógio local em segundos, adequado para diferenças no mesmo processo. O intervalo total vai de logo antes de `Scatterv` até depois de `Gatherv`, antes da redução dos tempos. A comunicação medida inclui o tempo gasto nas chamadas de distribuição, troca e coleta, incluindo espera; computação inclui laços e swap. A redução de tempos, a validação e o checksum não entram no tempo impresso. As três somas não devem ser tratadas como fases globais aditivas.

Leia `Tbaseline/Tmpi` sabendo que o [baseline L27–39](baseline/04_convolucao.cpp#L27-L39) e o [OpenMP L20–45](openmp/04_convolucao_openmp.cpp#L20-L45) medem os passes, enquanto o intervalo MPI inclui distribuição e coleta. Um exemplo numérico esclarece a redução: suponha que um rank leve 0,20 s em comunicação e 0,70 s em computação, e outro leve 0,45 s e 0,35 s. Desconsiderando as demais despesas, os totais locais são 0,90 e 0,80 s. A redução retorna `[0,90; 0,45; 0,70]`: somar os dois últimos daria 1,15 s, que não é o tempo de nenhum dos dois. O exemplo é didático; para ler uma amostra de desenvolvimento com os mesmos campos, veja [o cabeçalho do CSV e a primeira repetição](mpi/dados/mpi_overhead.csv#L1-L2).[^27]

### 4.10 Comunicação bloqueante, não bloqueante e deadlock

**Referência para a comparação:** [as duas trocas bloqueantes do projeto, MPI L89–94](mpi/04_convolucao_mpi.cpp#L89-L94); Matloff §§8.7.1–8.7.4 para espera, progresso e troca segura.[^20]

Uma chamada de envio bloqueante retorna quando o buffer de envio pode ser reutilizado segundo suas regras, não necessariamente quando a aplicação remota terminou seu trabalho. `MPI_Recv` bloqueante retorna após receber os dados solicitados. Um programa em que todos esperam enviar grandes mensagens antes de receber pode bloquear: não presuma que haverá buffer suficiente. `MPI_Sendrecv` estrutura a troca do projeto para evitar esse padrão.

Uma alternativa conceitual é iniciar `MPI_Irecv` e `MPI_Isend` e depois chamar `MPI_Waitall` antes de usar os halos ou reutilizar os buffers envolvidos. Entre início e conclusão é possível haver trabalho independente, mas progresso real e ganho dependem da implementação e da máquina. Esse exemplo é conteúdo do plano, não funcionalidade já implementada no arquivo do seminário.

### 4.11 Perguntas para responder sem olhar

1. **Por que não `Scatter` simples?** Quando `n` não é divisível por processos, ranks recebem quantidades diferentes; `Scatterv` aceita contagens e deslocamentos variáveis.
2. **O que são halos?** Cópias de fronteiras de vizinhos usadas como entrada; não são linhas próprias a reunir como saída.
3. **Por que trocar a cada passe?** As linhas próprias mudam a cada passe, e vizinhos precisam do estado imediatamente anterior.
4. **O que acontece com mais ranks que linhas?** Ranks sem linhas não fazem troca nem cálculo, mas participam das coletivas com contagem zero.
5. **Onde está o rank 0?** É raiz de distribuição, coleta, redução e broadcast e também calcula sua faixa quando tem linhas; não é obrigatoriamente um processo apenas coordenador.
6. **`MPI_PROC_NULL` preenche halo com zero?** Não: uma recepção dele não altera o buffer. O buffer foi inicialmente zerado; além disso as bordas globais são puladas no cálculo.
7. **Por que `MPI_MAX` no tempo?** O andamento total depende do processo mais lento; o máximo é calculado separadamente para cada métrica.
8. **`memcmp` e checksum fazem a mesma coisa?** Não. `memcmp` compara bytes dos vetores nesta validação; checksum agrega valores e pode colidir.
9. **Usar MPI prova uso de cluster?** Não; processos podem executar na mesma máquina.
10. **Qual o tamanho do halo?** Uma linha de `n` floats em cada lado, para este stencil de raio 1 e decomposição em faixas.

### 4.12 Antes da primeira mensagem: desenhe três espaços de endereços

O trecho que melhor distingue esta versão da OpenMP aparece **antes do stencil**. Leia [MPI L63–77](mpi/04_convolucao_mpi.cpp#L63-L77) três vezes, imaginando a cada vez um rank diferente para `n=5` e `processos=3`. Há três execuções da declaração de `contagens`, três da construção de `a` e três de `b`. Em cada processo, esses nomes pertencem ao seu próprio espaço de endereços. Não estamos vendo três threads com três nomes para o mesmo vetor. Se um dos processos escrever `b[7]`, outro processo com um índice local 7 não passa a observar o novo valor por compartilhar aquele índice. Ele precisará receber a informação, e seu próprio índice 7 pode até representar outro pixel global.[^17][^18][^29]

O fato de haver cópias locais não significa que todos os valores tenham de ser enviados. Observe que o `for (int r = 0, inicio = 0; r < processos; ++r)` é executado por todos, com todas as iterações em cada um. O `r` desse laço lista **todos os destinatários possíveis**; `rank`, obtido de `MPI_Comm_rank`, é o identificador **de quem está calculando a lista**. Todos podem derivar a mesma tabela de partições conhecendo apenas `n` e o tamanho do comunicador. Quando chegam à L70, cada um consulta a sua entrada na tabela. Isso não desperdiça a imagem em todas as memórias: a tabela tem uma quantidade por processo, não uma intensidade por pixel. É uma distinção entre metadados replicados e dados numéricos distribuídos.

Desenhe o rank 0 com uma caixa grande `global` de 25 posições e duas caixas de trabalho de 20 posições cada: duas linhas próprias mais duas de halo, vezes largura cinco. Desenhe o rank 1 com as mesmas caixas de 20 posições locais, mas sem os 25 valores de entrada em `global`. Desenhe o rank 2 com duas caixas de 15 posições, pois só tem uma linha própria. O `if (rank == 0)` seleciona quem preenche a imagem inicial; não faz dos outros processos espectadores. Quando chega a hora de distribuir, o rank 0 também participa como destinatário e coloca suas duas linhas em seu vetor de trabalho. O desenho evita uma confusão comum: `global` no fonte é um **nome local para um vetor contendo a imagem global quando se está na raiz**. O nome não cria uma variável acessível por endereçamento a todos os processos.

A identidade de um rank é relativa a um comunicador. Um número como 1 não é um endereço de rede nem um identificador permanente de máquina. Aqui o contexto é sempre `MPI_COMM_WORLD`: a lista de processos que esse programa trata como seu grupo inicial. É nesse mesmo contexto que se interpretam a raiz 0 das coletivas e os vizinhos das mensagens. Se a pergunta for “onde o programa descobre em que computador roda o rank 1?”, a resposta baseada no código é: ele não precisa descobrir. Para sua lógica, basta saber o número no grupo e a faixa correspondente. Uma execução em um só host ainda tem espaços de memória de processos distintos; uma execução em vários hosts pode preservar o mesmo desenho de faixas sem mudar a fórmula de um pixel.[^18][^29]

`MPI_Init` inicializa o ambiente de comunicação *da instância que o chama*; não é um laço C++ de criação de `processos` filhos. Na forma de execução usada no seminário, o lançador inicia as instâncias que entram no mesmo `main`. A chamada que escreve `processos` é `MPI_Comm_size`, não `MPI_Init` nem `MPI_Comm_rank`. A expressão `&processos` passa o endereço de uma variável **local** para que a biblioteca escreva ali o resultado da consulta. Esse é um exemplo mínimo de como ler interfaces C dentro de C++: nem todo ponteiro passado a MPI representa uma mensagem; pode ser simplesmente um parâmetro de saída de uma consulta à biblioteca. Confira [L47–53](mpi/04_convolucao_mpi.cpp#L47-L53) e o *C Syntax* das três rotinas.[^18]

### 4.13 Prova de que ninguém perde a última linha

Se `n=kq+t`, com `q=processos` e `0≤t<q`, a divisão inteira fornece `k` e o resto fornece `t`. Dar `k` linhas a todos distribui `kq`; sobram `t`. O teste `r < n % processos` concede uma linha suplementar exatamente aos ranks 0 até `t−1`. Assim a soma de todas as quantidades é `kq+t=n`, e a diferença entre duas quantidades de linhas não ultrapassa um. Isso vale para **linhas próprias alocadas**; nem todas elas têm o mesmo trabalho de convolução, porque uma linha de borda global é pulada. Separar esses dois balanceamentos permite explicar um caso em que as contagens estão perfeitamente certas embora um processo calcule menos saídas que outro.[^7]

Qual é a primeira linha de um rank `r`? Some as linhas dos ranks anteriores. Cada um dos `r` anteriores contribui com `k`; entre eles, `min(r,t)` receberam linha extra. Portanto `inicio_r = r*k + min(r,t)`. O fonte não precisa escrever essa fórmula fechada: o `inicio += linhas` da [L68](mpi/04_convolucao_mpi.cpp#L63-L71) mantém a mesma soma enquanto percorre a tabela. Como `deslocamentos[r]` é definido **antes** desse acréscimo, guarda o começo do segmento, não seu fim. O fim exclusivo de um segmento é o começo do segmento seguinte. Isso garante contiguidade e ausência de sobreposição para as faixas próprias. Os halos serão sobreposições intencionais de **conteúdo copiado**, não segmentos duplicados da partição que será reunida.

Por exemplo, com `n=10`, `q=4`, temos `k=2`, `t=2`. As quatro quantidades de linhas são `3,3,2,2`; as primeiras linhas são `0,3,6,8`. Na imagem linear, isso corresponde a contagens `30,30,20,20` e deslocamentos `0,30,60,80`. O último segmento começa no elemento 80 e tem vinte elementos, terminando em 99, o último índice de uma imagem `10×10`. Esse teste mental é útil: se alguém confundir linhas com elementos e passar `0,3,6,8` como deslocamentos de `MPI_FLOAT`, a raiz começaria a pegar o segundo segmento no meio da primeira linha da imagem. As quantidades de pixels enviadas poderiam somar corretamente cem e mesmo assim o conteúdo dos segmentos seria errado. A soma das contagens é uma condição necessária, mas é preciso verificar também a unidade e a origem dos deslocamentos.[^19]

O mesmo exemplo mostra o trabalho interno. O primeiro rank possui as linhas 0, 1 e 2 e calcula as duas últimas. O segundo possui 3, 4 e 5 e calcula as três. O terceiro calcula 6 e 7. O último possui 8 e 9 e calcula apenas 8. Com oito colunas internas, isso dá `16,24,16,8` pixels por passe e um total de 64, exatamente `(10−2)²`. O rank com mais trabalho útil não é necessariamente o de maior número, nem todo rank com três linhas calcula três. A partição do arquivo tem uma vantagem de simplicidade: a mesma tabela abrange todas as linhas da imagem que a raiz precisa distribuir e recolher, inclusive a moldura. O comentário sobre balanceamento deve levar isso em conta antes de atribuir toda espera exclusivamente ao custo da rede.

Por que faixas horizontais em vez de blocos quadrados? A representação é contígua por linha; uma faixa inteira ocupa um único intervalo da matriz linear. Para `Scatterv` e `Gatherv`, uma contagem e um deslocamento por rank descrevem esses intervalos exatamente, sem empacotar colunas separadas. Cada rank ativo tem, no máximo, dois vizinhos de halo. Dividir em retângulos menores nos dois eixos mudaria o número de interfaces e o formato de algumas fronteiras. Poderia ter vantagens noutras configurações, mas já não seria descrito por “uma linha contígua para o vizinho de cima e outra para o de baixo”. Dividir um domínio 2D não obriga a usar uma malha bidimensional de processos. A dimensão da imagem, a dimensão da máscara e o número de eixos da partição são três características distintas da implementação.

### 4.14 `Scatterv`: siga uma mensagem como se fosse o destinatário

Na assinatura C há uma parte de envio (`sendbuf`, `sendcounts`, `displs`, `sendtype`) e uma parte de recepção (`recvbuf`, `recvcount`, `recvtype`). Seguem a raiz e o comunicador. `sendcounts` é uma lista na raiz, enquanto `recvcount` é um escalar em cada destinatário. É exatamente a diferença entre a pergunta “quanto devo mandar a cada rank?” e a pergunta “quanto vou receber aqui?”. No [fonte L82–84](mpi/04_convolucao_mpi.cpp#L82-L84) os dois lados usam a tabela `contagens` em papéis diferentes: `.data()` oferece o vetor de quantidades no lado de envio; `[rank]` escolhe uma única quantidade no lado de recepção. Eles não são dois modos de escrever o mesmo argumento.[^19]

Volte ao caso de cinco linhas. Escolha o rank 1. A raiz encontra `sendcounts[1]=10` e `displs[1]=10`. O endereço inicial de sua contribuição para o rank 1 é o endereço-base de `global` mais dez extensões de `MPI_FLOAT`. A formulação geral do manual fala em extensão do tipo de envio; como este tipo representa um único `float`, basta contar dez floats. A partir dali entram as intensidades das linhas globais 2 e 3. A assinatura dos dados enviados, neste caso dez valores `MPI_FLOAT`, é compatível com a dos dez valores `MPI_FLOAT` recebidos. Não se converte uma largura em bytes multiplicando novamente por `sizeof(float)` ao preencher `deslocamentos`. Isso duplicaria um fator que a operação já leva em conta.[^19]

Agora coloque o dedo no endereço de recepção do rank 1. `a.data()` aponta para o começo do buffer local, isto é, o primeiro elemento da linha de halo superior. `a.data()+n` avança cinco floats, não cinco bytes, e cai no primeiro elemento da primeira linha própria. Os dez valores recebidos ocupam índices locais 5 a 14 inclusive. Os índices 0 a 4 ficam reservados para o halo superior; os índices 15 a 19 para o inferior. A coletiva não recebe “um buffer de vinte” só porque o vetor tem vinte elementos. A capacidade alocada é maior de propósito; `recvcount` e o ponteiro deslocado delimitam a porção que a chamada inicial deve preencher. A norma não conhece os nomes “linha própria” ou “halo”. Esses nomes são o significado que o programa dá às posições de armazenamento.

O rank 2 lê a mesma linha de fonte, mas obtém `contagens[2]=5`. Seu endereço de recepção também salta uma linha e começa no índice local 5; desta vez só os índices 5 a 9 são preenchidos pela coletiva. No desenho do rank 1 o índice local 7 representava a linha global 2, coluna 2. No desenho do rank 2 o índice local 7 representa a linha global 4, coluna 2. Isso responde à pergunta “como os processos conseguem usar o mesmo `y*n+x` sem escrever todos na mesma posição?”. O índice linear é calculado **localmente**. Converter para a linha global é uma operação separada, usada para decidir sobre bordas; não é uma conversão de um ponteiro local em ponteiro remoto.

E o rank 0? Participa com dados de envio válidos e também recebe a sua própria parcela em um buffer diferente. O código não usa a opção `MPI_IN_PLACE`; `global` e `a` são objetos distintos. Nos ranks não raiz, a expressão condicional passa `nullptr` como `sendbuf` porque os argumentos de envio ali não são significativos nessa coletiva intracomunicador. Não é uma instrução para “enviar mensagem nula”. Esses ranks continuam passando um verdadeiro buffer de recepção e entrando na mesma chamada coletiva. Para defender esse detalhe, leia a linha “significant only at root” na entrada correspondente do manual e associe-a à posição do argumento, não à chamada inteira.[^19]

Outra distinção: descrever `Scatterv` **como se** a raiz enviasse um segmento a cada participante é uma forma de definir o resultado, não de afirmar qual algoritmo a biblioteca usa por dentro. Não podemos contar, a partir dessa única linha de fonte, um número garantido de cópias internas ou de saltos físicos de rede. Podemos, sim, derivar quais valores devem estar em cada destino quando a operação local terminou. A semântica é suficientemente precisa para construir a tabela de faixas e para conferir os limites de um trecho de C++; detalhes de transporte dependem da implementação. Em uma arguição que peça “o que essa chamada faz?”, comece pelo contrato observável e deixe a estratégia interna fora da resposta se não houver evidência para ela.

### 4.15 Um protocolo ponto a ponto lido como pares de envelopes

Na [primeira chamada de L89–91](mpi/04_convolucao_mpi.cpp#L89-L91), relacione sempre um envio de um rank com a recepção **de outro rank**. Na assinatura, `dest` responde a “para quem vai minha primeira linha?” e `source` a “de quem aceito a linha que preencherá meu halo?”. Não é exigido que as respostas sejam iguais. Para o rank interior 1, a resposta da primeira pergunta é 0 e a da segunda é 2. Desenhar uma seta `1→0` e outra `2→1` evita a leitura equivocada de que o rank 1 estaria enviando sua linha para si mesmo ou esperando que o mesmo parceiro simplesmente devolva o que recebeu. Nas extremidades, uma das pontas pode ser `MPI_PROC_NULL`.[^20]

Para saber quais mensagens podem casar, a biblioteca usa a identidade de origem e destino, a tag e o contexto do comunicador. Tipo e contagem descrevem os dados e a capacidade, e precisam ser consistentes com a operação, mas não funcionam como uma tag que selecionaria automaticamente a “linha de cima” em meio às mensagens. É possível escrever duas mensagens do mesmo tipo e mesmo tamanho com significados diferentes. Aqui o significado é dado pela ordem das duas chamadas, pelas direções, pelas etiquetas 0 e 1 e pelos endereços de depósito. Todos trabalham em `MPI_COMM_WORLD`; nenhum halo pode ser preenchido por uma mensagem de outro contexto apenas por conter o número certo de floats.[^20][^25]

No primeiro estágio, para cada par de vizinhos ativos consecutivos `(r,r+1)`, o envio com tag 0 parte de `r+1` e chega ao halo inferior de `r`. No segundo estágio, o envio com tag 1 parte de `r` e chega ao halo superior de `r+1`. Por interface há, portanto, uma transferência em cada direção a cada passe. Descreva a interface entre 0 e 1 em termos globais no exemplo `n=5`: a linha 2 sobe ao rank 0 com tag 0; a linha 1 desce ao rank 1 com tag 1. É a linha que toca o corte em cada lado, não a primeira ou a última linha da imagem inteira. Quem recebe sabe em que extremidade local pôr a cópia pelo ponteiro que passou como `recvbuf`.

Que significa ignorar o status? `MPI_STATUS_IGNORE` ocupa a posição do argumento que poderia receber informações sobre a recepção. A origem e a tag neste programa já estão estabelecidas; a lógica não analisa o conteúdo de um objeto de status em seguida. Ignorar o status **não** significa ignorar a mensagem ou tornar a operação não bloqueante. O retorno ainda tem as garantias locais de conclusão da operação combinada. Do mesmo modo, a ausência de um objeto `MPI_Request` na interface distingue esta chamada das que apenas iniciam uma operação que deverá ser completada mais tarde. Uma boa defesa lê o último argumento junto com o nome `Sendrecv`, sem inferir que qualquer coisa com “ignore” permite continuar sem dados.[^20]

Os buffers das partes de envio e recepção de uma mesma `Sendrecv` são disjuntos neste programa. Pense em `linhas=1`: a primeira própria e a última própria são **a mesma** linha. Isso não gera sobreposição perigosa na chamada. No primeiro estágio ela é enviada enquanto o halo inferior, uma linha diferente, é recebido; no segundo estágio é enviada de novo enquanto o halo superior é recebido. As operações são sucessivas e aguardam a conclusão local. Ter uma faixa de uma única linha, portanto, pode aumentar bastante a proporção entre comunicação e computação, mas não exige uma definição especial de qual é a primeira ou a última linha. A mesma definição funciona justamente porque o código reservou halos fora da região própria.

### 4.16 Uma faixa inteira do rank 1, com os valores do gerador

Até aqui basta conhecer números de linha. Para responder “que números entram na média?”, use `n=5, q=3` e a [expressão de `entrada`, L22–26](mpi/04_convolucao_mpi.cpp#L22-L26). As cinco linhas globais, ordenadas de cima para baixo, são:

```text
g0:   0  131    6  137   12
g1: 143   18  149   24  155
g2:  30  161   36  167   42
g3: 173   48  179   54  185
g4:  60  191   66  197   72
```

Depois de `Scatterv`, o rank 1 tem `g2` e `g3` como linhas próprias, mas ainda não tem `g1` nem `g4` para as janelas junto aos dois cortes. Depois da troca tag 0, o halo inferior guarda `g4`; depois da troca tag 1, o superior guarda `g1`. Seu `a` local passa a representar, na ordem dos endereços, `[g1 | g2 | g3 | g4]`. O fato de o vizinho de baixo só ter a borda física `g4` não dispensa a mensagem deste passe. A linha global 3 **é interna** e precisa daqueles valores para calcular sua vizinhança, embora o rank dono da linha 4 não calcule nela nenhuma saída de stencil. Não confunda “rank que não tem saída interna” com “rank que não tem linha própria”. O `if (linhas)` inclui o último nesse exemplo.[^19][^20]

Calcule a saída global `(2,2)`, a primeira linha própria do rank 1 e a coluna central. A tripla de cima vem do halo: `18+149+24=191`. A tripla do meio vem da linha local 1: `161+36+167=364`. A tripla de baixo vem da linha local 2: `48+179+54=281`. Total 836, média `836/9`. Em [L104](mpi/04_convolucao_mpi.cpp#L97-L105), a ordem de leitura é por `dy` e depois por `dx`; separar por triplas aqui é um modo legível de conferir a aritmética com inteiros pequenos. Em [L105](mpi/04_convolucao_mpi.cpp#L104-L108) o resultado vai para o elemento de índice local `1*5+2=7` em `b`. O índice global daquela posição em `global`, quando o resultado for reunido, será `2*5+2=12`. Uma mesma intensidade tem dois endereços lógicos conforme a etapa, e em nenhum deles aparece uma coordenada “halo” no resultado global.

Faça agora a saída global `(3,3)`, a segunda própria desse rank. A janela usa colunas 2, 3 e 4 das linhas `g2`, `g3`, `g4`. As somas das triplas são `36+167+42=245`, `179+54+185=418` e `66+197+72=335`. Total 998, média `998/9`. Agora quem forneceu uma tripla foi o vizinho **de baixo**; na saída anterior, o halo usado foi o **de cima**. Ambas as contas executam exatamente a mesma expressão `a[(y+dy)*n+x+dx]`. A grande vantagem de colocar o halo ao lado da faixa no buffer local é dispensar no centro do stencil um condicional “se o vizinho for remoto, mande mensagem para obter este pixel”. A mensagem já trouxe a linha antes de percorrermos as colunas.

E na raiz, o que ocorre em paralelo? Ela calcula as saídas da linha 1 usando a linha 0, sua própria linha 1 e a cópia de `g2`. No centro `(1,2)`, as três triplas somam `131+6+137=274`, `18+149+24=191` e `161+36+167=364`. Resultado `829/9`. O rank 1 e a raiz podem ter lido a tripla `161,36,167` ao mesmo tempo em seus espaços locais. No OpenMP teriam consultado posições de um vetor compartilhado; aqui uma das leituras é de uma cópia que cruzou uma interface. A aritmética local está preservada porque a cópia corresponde ao mesmo passe e às mesmas colunas. Se o professor pedir uma justificativa concreta para a troca do halo, esse é um exemplo em que é possível nomear exatamente quais três parcelas faltariam a quem.

### 4.17 O segundo passe é o melhor teste mental da explicação

Escreva o interior da primeira imagem filtrada com um denominador comum, conservando as frações apenas no papel. As três linhas internas possuem, da esquerda para a direita, numeradores `674,829,728`; `937,836,991`; `944,1099,998`, todos divididos por nove. A moldura agora corrente é zero. O rank 1 acaba de fazer `a.swap(b)`; os nomes `a` e `b` passaram a apontar para os blocos opostos. Seus halos no bloco que agora é `a` **não** se tornaram válidos por mágica com a troca. São as linhas próprias internas que acabaram de ser produzidas. Para fazer o passe dois, os vizinhos devem renovar as cópias antes de qualquer leitura que dependesse delas.[^20]

O novo halo superior do rank 1 vem da linha global 1 produzida pela raiz: `0,674/9,829/9,728/9,0`. O novo halo inferior vem da linha global 4, que agora é uma moldura de zeros. No primeiro passe `g4` tinha intensidades não nulas. Note o contraste: desta vez o envio de zeros é necessário porque o estado corrente do **verdadeiro vizinho** é zero; não se trata de receber de `MPI_PROC_NULL`. O rank 1 continua tendo um vizinho de baixo, e sua comunicação continua normal. O que mudou foi o valor da linha própria que esse vizinho tem no buffer atual. Já a recepção de um rank de extremidade *do lado externo*, sem vizinho, não escreve zeros e não entrega linha de imagem alguma.[^20]

Agora some para o centro global `(2,2)` no segundo passe. Todos os nove valores internos da primeira saída entram na janela. A soma dos numeradores das três primeiras triplas é `2231+2764+3041=8036`. Como cada valor já representava nonos, a soma de intensidades é `8036/9`. Dividindo por nove para a nova média, resulta `8036/81`. O que aconteceria se o rank 1 tivesse reutilizado o halo superior *do primeiro passe*? A tripla superior seria `18,149,24`, soma 191, em vez de `2231/9`. Mesmo que o programa continuasse lendo endereços dentro do buffer alocado, leria a **versão temporal errada** do dado. Eis por que verificar somente limites de índice não basta para responder sobre a correção matemática da decomposição.

A mesma observação explica por que os halos não são devolvidos por `Gatherv`. Depois do último cálculo, podem até descrever um estado anterior ou simplesmente conter valores não relevantes no bloco atual. O resultado a ser reunido consiste nas linhas de que cada rank é dono, no estado posterior ao último `swap`; nelas, as colunas não calculadas têm a moldura correspondente ao buffer. Reunir halos trataria cópias auxiliares como saídas e perderia a correspondência uma posição global–um responsável. É possível dizer em uma frase o que o exemplo demonstra: **uma linha física global tem um dono; sua versão lida por um vizinho precisa estar correta para aquele passe, mas essa cópia nunca vira uma segunda linha de saída**.

<a id="arguicao"></a>

## 5. Arguição cruzada: mostre a linha e explique a escolha

Cada integrante deve responder uma pergunta sobre outra frente. Treinem sem ler a resposta e expliquem o raciocínio, não só a definição.[^1]

| Pergunta | Onde apontar | O que defender em uma frase |
| --- | --- | --- |
| Por que o filtro é 2D se há cinco `for`? | [Baseline L28–35](baseline/04_convolucao.cpp#L28-L35) | `y,x` localizam a saída, `dy,dx` localizam vizinhos nos mesmos dois eixos e `p` conta passes. |
| A moldura é sempre zero? | [Baseline L23–25](baseline/04_convolucao.cpp#L23-L25) e [L29–37](baseline/04_convolucao.cpp#L29-L37) | Depois de um passe é a do segundo buffer, inicialmente zero; depois de dois, a original. |
| Quais linhas entram no tempo de referência? | [Baseline L27–43](baseline/04_convolucao.cpp#L27-L43) | O intervalo contém o stencil e o `swap`; a soma final está depois de `t1`. |
| O que `static` distribui? | [OpenMP L22–28](openmp/04_convolucao_openmp.cpp#L22-L28) | Linhas de um mesmo passe; cada thread percorre colunas nas linhas que recebeu. |
| Por que duas threads podem ler o mesmo vizinho? | [OpenMP L30–41](openmp/04_convolucao_openmp.cpp#L30-L41) | As leituras são de `a`, as escritas em posições distintas de `b`; a equipe termina antes do `swap`. |
| É preciso enviar as diagonais em mensagens extras? | [MPI L89–94](mpi/04_convolucao_mpi.cpp#L89-L94) e [L100–105](mpi/04_convolucao_mpi.cpp#L100-L105) | Não: para um centro em `x`, as colunas `x−1`, `x` e `x+1` já estão na linha completa recebida. |
| Qual coletiva devolve a imagem? | [MPI L113–119](mpi/04_convolucao_mpi.cpp#L113-L119) | `Gatherv` remonta os pixels; `Reduce` calcula três máximos de tempo. |
| O checksum e `--validate` verificam a mesma coisa? | [MPI L121–129](mpi/04_convolucao_mpi.cpp#L121-L129) | A soma pode coincidir para imagens distintas; `memcmp` compara a imagem reunida com a referência interna, byte a byte. |
| Por que a curva pode se afastar de Amdahl? | [OpenMP L22–41](openmp/04_convolucao_openmp.cpp#L22-L41) e [MPI L86–96](mpi/04_convolucao_mpi.cpp#L86-L96) | A cada passe há formação e encontro da equipe ou espera nas trocas de halo; esses custos não são a parcela ideal de trabalho dividida por `q`. |

### Treino de 15 minutos por pessoa

1. O colega sorteia uma frente que não é a sua e escolhe três perguntas.
2. Responda em até dois minutos cada, apontando a linha pertinente do código.
3. O colega pergunta o que aconteceria se a hipótese principal fosse violada: por exemplo, dois escritores na mesma célula, troca de halo ausente ou `nowait` antes de uma leitura dependente.
4. Registrem a dúvida e busquem evidência no fonte, no plano, nos slides e nas referências; não preencham lacunas com suposições.
5. Repitam trocando os papéis. Na arguição real, respeitem as regras individuais do professor.

## Notas e referências

Nos livros, as páginas citadas são as **impressas**, não o contador do visualizador. Os dois livros de imagens estão em `/home/trsantos/Documents/CS/Computer Graphics/`; Matloff, Van Steen & Tanenbaum e os PDFs da disciplina estão em `/home/trsantos/Documents/CS/Parallel Programming/`. As normas são as das interfaces utilizadas no contêiner: OpenMP 4.5 e MPI 3.1. Para a implementação MPI, os links apontam ao manual mantido na tag **v4.1.6**, na seção de sintaxe C usada pelo arquivo C++. Uma regra da avaliação tem apenas a fonte institucional; uma medição ou escolha de índices tem como evidência o CSV ou o código do grupo.

[^1]: PINTO, Rodrigo Gonçalves. `Projeto_Academico_PP_20262.pdf`, §§7 e 9, pp. 4–5. Fonte institucional da regra de arguição; não é um requisito das bibliotecas.
[^2]: PINTO, Rodrigo Gonçalves. Baseline 04, [entrada L20–25](baseline/04_convolucao.cpp#L20-L25) e [passes L28–37](baseline/04_convolucao.cpp#L28-L37). O exercício usa o mesmo operador, com intensidades escolhidas para o papel.
[^3]: GONZALEZ, Rafael C.; WOODS, Richard E. *Digital Image Processing*, 4ª ed. global, Pearson, 2018, `DIGITAL_IMAGE_PROCESSING.pdf`, §3.4, pp. 153–162. Fig. 3.28 (janela); eqs. 3-34 e 3-35, pp. 158–159 (correlação e convolução); tabela 3.5 e fig. 3.31(a), p. 160 (composição e máscara); pp. 161–162 (separabilidade).
[^4]: GONZALEZ; WOODS, mesma edição, §3.5, pp. 164–166, “Box Filter Kernels”, exemplo 3.11 (normalização e suavização). Fig. 3.39, p. 172, para comparar extensões da imagem na borda, não para descrever o `swap` do baseline.
[^5]: MARSCHNER, Steve; SHIRLEY, Peter. *Fundamentals of Computer Graphics*, 5ª ed., CRC Press, `FUNDAMENTALS_OF_COMPUTER_GRAPHICS_STEVE_MARCSHNER.pdf`, §10.2, p. 209 (domínio discreto e dimensão); §10.3, “Separable Filters”, pp. 227–230 (produto de filtros 1D); §10.4.1, p. 230 (blur com filtro discreto).
[^6]: MATLOFF, Norm. *Programming on Parallel Machines*, `ProgrammingOnParallelMachines_Matloff.pdf`, §13.5.1, p. 284 (média de vizinhos, suavização e paralelismo).
[^7]: MATLOFF, mesma obra, §§2.1–2.3.2, pp. 31–33 (comunicação, balanceamento e fases iterativas); §§2.4–2.6, pp. 34–40 (atribuição estática, latência e largura de banda).
[^8]: MATLOFF, mesma obra, §10.7, p. 230, “Moving Average”. A janela 1D é o ponto de partida para a derivação 2D.
[^9]: PINTO, `aula_04_openMP.pdf`, pp. 4–6, 8–12 (memória compartilhada, comunicação e laços).
[^10]: OpenMP ARB. [*OpenMP Application Programming Interface*, versão 4.5, nov. 2015](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§1.3–1.4, 2.5–2.5.1 e 2.11.1: execução, modelo de memória, equipe e `parallel for`.
[^11]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§2.6–2.7.1.1, pp. 53–65: forma canônica, iterações lógicas, blocos, políticas e barreira implícita de worksharing.
[^12]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§2.15.1.1 e 2.15.3.1–4: atributos predeterminados e cláusulas `default`, `shared`, `private`, `firstprivate`.
[^13]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §2.8.1, a partir da p. 72, `simd`: iterações concorrentes em lanes e largura definida pela implementação.
[^14]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§1.4, 2.5, 2.7, 2.13.2–3 e 2.13.6–7: visibilidade, fim de região, `critical`, barreira, `atomic` e sincronização de memória.
[^15]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §2.15.3.6, a partir da p. 201: inicialização e combinação dos valores em `reduction`.
[^16]: MATLOFF, *Programming on Parallel Machines*, §§3.5.1–3.5.3, pp. 58–64 (coerência e falso compartilhamento), §§4.2–4.3, pp. 81–94 (escopo, barreiras, escalonamento e redução) e §4.10 (desempenho).
[^17]: PINTO, `aula_05_MPI.pdf`, pp. 4–8 e 17–22: MPI, memória distribuída, SPMD e rank.
[^18]: MPI Forum. [*MPI: A Message-Passing Interface Standard*, versão 3.1](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf), §§6.2, 6.4.1 e 8.7; manual Open MPI 4.1.6: [`MPI_Init`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Init.3in), [`MPI_Comm_rank`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Comm_rank.3in), [`MPI_Comm_size`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Comm_size.3in) e [`MPI_Finalize`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Finalize.3in).
[^19]: MPI Forum. [MPI 3.1, §5.6, Scatter](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node105.htm); Open MPI 4.1.6, [`MPI_Scatterv(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Scatterv.3in), blocos *C Syntax*, *Input Parameters* e *Description*. Os deslocamentos são múltiplos da extensão de `sendtype`.
[^20]: MPI Forum. MPI 3.1, [§3.10, Send-Receive](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node74.htm), [§3.11, Null Processes](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node75.htm) e §3.2 (envelope e status); Open MPI 4.1.6, [`MPI_Sendrecv(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Sendrecv.3in).
[^21]: MPI Forum. [MPI 3.1, §5.5, Gather](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node103.htm); Open MPI 4.1.6, [`MPI_Gatherv(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Gatherv.3in). Na raiz, `displs` usa a extensão de `recvtype`.
[^22]: MPI Forum. [MPI 3.1, §5.9, Global Reduction Operations](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node110.htm), em especial §§5.9.1–2; Open MPI 4.1.6, [`MPI_Reduce(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Reduce.3in): resultado por elemento, operador, tipos permitidos e raiz.
[^23]: MPI Forum. [MPI 3.1, §5.4, Broadcast](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report/node101.htm); Open MPI 4.1.6, [`MPI_Bcast(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Bcast.3in).
[^24]: MPI Forum. [MPI 3.1](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf), §§5.3 e 8.6; Open MPI 4.1.6, [`MPI_Barrier(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Barrier.3in) e [`MPI_Wtime(3)`](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Wtime.3in): participantes da barreira, tempo local em segundos e diferença de leituras.
[^25]: MPI Forum. [MPI 3.1](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf), §§3.4–3.7 (ordem, modos e conclusão de comunicação) e §5.13 (ordem das coletivas e corretude); MATLOFF, cap. 8, §§8.7.1–4, pp. 209–211.
[^26]: MATLOFF, *Programming on Parallel Machines*, §§8.3.3 e 8.6, pp. 193–195 e 198–208: chamadas básicas e coletivas. Detalhes das variantes `v` seguem as normas e manuais específicos.
[^27]: Dados de desenvolvimento: [métricas](dados/metricas.csv), [overhead MPI](mpi/dados/mpi_overhead.csv) e [ambiente da campanha](HARDWARE.md). Números dos exemplos chamados *didáticos* no texto são contas construídas para leitura.
[^28]: OpenMP ARB. [OpenMP 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§2.5.1 e 4.1–4.3 (`OMP_SCHEDULE`, `OMP_NUM_THREADS`, `OMP_DYNAMIC`); GCC, [*Enabling OpenMP*, GNU libgomp](https://gcc.gnu.org/onlinedocs/libgomp/Enabling-OpenMP.html), para `-fopenmp`.
[^29]: VAN STEEN, Maarten; TANENBAUM, Andrew S. *Distributed Systems*, 4ª ed., v. 4.03, `Distributed_Systems_4.pdf`, §4.3.2, “The Message-Passing Interface (MPI)”: comunicação por mensagens em grupo conhecido.

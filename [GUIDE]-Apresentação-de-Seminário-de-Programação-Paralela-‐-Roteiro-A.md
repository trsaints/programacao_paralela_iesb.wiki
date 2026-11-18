# Apresentação de Seminário de Programação Paralela - Roteiro A

Esta página contém o roteiro "A" para a apresentação do seminário. Ela foca na explicação linear de conceitos formalmente cobrados na disciplina de Programação Paralela ministrada pelo IESB, na turma 2026/2 (Noturno), em relação ao projeto implementado.

# Roteiro A — apresentação formal e linear

**Para ensaiar:** leiam em sequência as Unidades I a III. O texto corrido é a fala; os blocos «Na tela» indicam o que apontar. Reservem **37 minutos**, incluindo as pausas.

> **No dia do seminário:** usem a ficha ao final. A seção 7 do projeto reserva ~9 min à demonstração do trio e ~9 min à arguição cruzada.[^1]

---

## Mapa e cronômetro

A ordem é a da seção **Conteúdos** do plano: fundamentos e métricas → memória compartilhada → memória distribuída. O recorte é a convolução implementada nas três versões C++.[^2]

| Tempo acumulado | Unidade e tópicos na ordem do plano                          | Ação                                                       |
| --------------- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| 0–4 min         | I. Pensamento paralelo, domínio, dependências                | Mostrar baseline                                           |
| 4–6 min         | I. Arquitetura e Flynn                                       | Apontar os laços                                           |
| 6–9 min         | I. Hierarquia de memória                                     | Mostrar indexação                                          |
| 9–16 min        | I. Métricas, Amdahl e Gustafson                              | Ler fórmulas e gráfico                                     |
| 16–20 min       | II. Fork-join, escopo, laços e escalonamento                 | Mostrar diretivas OpenMP                                   |
| 20–24 min       | II. Redução, seções, tasks, corrida, sincronização e modelos | Explicar escolhas                                          |
| 24–27 min       | III. SPMD e comunicação ponto a ponto                        | Seguir um rank nas duas mensagens                          |
| 27–30 min       | III. Operações coletivas                                     | Seguir a imagem da raiz às faixas e de volta               |
| 30–37 min       | III. Decomposição, halos e custo de comunicação              | Explicar um corte entre faixas e fechar com a curva medida |

**Ritmo de ensaio:** são cerca de 3.300 palavras de fala. A 100 palavras por minuto, restam aproximadamente quatro minutos, distribuídos ao longo da exposição, para apontar linhas, ler eixos e passar a palavra.

**Notação para falar:**

- `N` — lado da imagem.
- `P` — número de passes do filtro.
- `q` — número de threads ou processos. Dobrar `q` nunca significa aplicar o filtro mais vezes.

---

## Unidade I — Fundamentos, arquitetura e métricas

### 1. Pensamento paralelo: decomposição e dependências

> **Na tela:** [baseline L20–25: entrada](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L20-L25) → [L28–37: um passe](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L28-L37) → [L39–43: saída](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L39-L43).

Nosso problema é um filtro de convolução bidimensional do tipo média, ou *blur*. O professor forneceu o programa sequencial e ele é nossa referência. A imagem é sintética: cada posição recebe um valor gerado pela expressão do próprio baseline.

Os argumentos `N` e `P` definem, respectivamente, o lado de uma imagem quadrada e o número de passes. O padrão é `N=2000` e `P=30`. Não é carregada uma fotografia, e o resultado impresso é um checksum, não um arquivo de imagem.

**As saídas de um passe são independentes entre si; o passe seguinte depende delas.** Para ver por quê, acompanhem um pixel. O programa guarda a imagem em um vetor linear: a posição da linha `y` e da coluna `x` é `y*N+x`.

1. Em `a`, lemos o valor central e os oito vizinhos do pixel interno.
2. Somamos os nove valores, dividimos por nove e escrevemos a média em `b`.
3. Terminadas as saídas, `a.swap(b)` troca os vetores. O próximo passe lê o resultado anterior.

Podemos, portanto, dividir a imagem espacialmente. O que não podemos fazer é começar o próximo cálculo sem os dados de que ele precisa.

O trabalho do núcleo é proporcional a `P*(N-2)²`, pois o tamanho da janela é fixo; o armazenamento dos dois vetores é proporcional a `N²`. Para `N` suficientemente grande, resumimos por `O(PN²)` no tempo e `O(N²)` no espaço.

O baseline cronometra os passes e as trocas, não a inicialização nem o checksum. O laço do stencil é o candidato natural ao hotspot por contagem de operações, mas a instrumentação existente não mede separadamente todos os trechos. Portanto, não vamos inventar percentuais de perfilamento.[^3]

**A borda alterna porque nenhum passe escreve nela.** No início, `a` tem a borda sintética e `b` tem zeros.

- Depois da **primeira troca**, a borda corrente é a do segundo buffer: zero.
- Depois da **segunda**, volta a ser a borda sintética do primeiro buffer.

Essa alternância faz parte do resultado do baseline. Dizer que a borda fica sempre zerada ou permanentemente preservada levaria a uma previsão errada para o passe seguinte.

A decomposição de domínio distribui regiões da imagem, enquanto a decomposição de tarefas distribui atividades. Aqui preferimos domínio: as linhas internas têm carga regular e cada célula de saída tem uma única responsável. Entretanto, uma região precisa ler dados adjacentes de outras regiões. Em memória compartilhada essas leituras acessam o mesmo vetor; em MPI os valores de fronteira precisam ser comunicados. Esse contraste será retomado nas unidades seguintes.[^4]

---

### 2. Arquitetura: pipeline, superescalar, multicore e Flynn

> **Na tela:** [baseline L31–35: nove contribuições para um `s`](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L31-L35); [OpenMP L24–30: linhas para a equipe, colunas para SIMD](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L24-L30).

Pipeline de processador sobrepõe etapas de diferentes instruções; não é a mesma coisa que decompor o programa em um pipeline de tarefas. Um núcleo superescalar pode despachar múltiplas instruções independentes, sujeito às dependências e aos recursos. Em multicore, vários núcleos executam fluxos em paralelo; o laço de linhas fornece trabalho independente aos núcleos e o laço de colunas expõe paralelismo de dados dentro da linha.[^5][^4][^6]

Na classificação de Flynn, a distinção está na relação entre instruções e dados:

- **SISD:** um fluxo de instruções sobre um fluxo de dados.
- **SIMD:** uma instrução sobre múltiplos dados, como pretendemos no laço de colunas com `omp simd`.
- **MIMD:** múltiplos fluxos de instruções sobre múltiplos dados, como no trabalho de várias threads ou processos.

A classificação descreve modos de execução, não um selo exclusivo para todo o programa. A diretiva indica uma oportunidade; sozinha não prova que o compilador gerou instruções vetoriais nem quantifica o ganho.

---

### 3. Hierarquia de memória

> **Na tela:** [baseline L29–35: quais endereços mudam quando `x` aumenta em um?](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L29-L35)

Registradores são recursos próximos da execução; caches mantêm cópias de dados para reduzir o custo médio de acesso; DRAM oferece maior capacidade. Ao avançar `x`, o programa percorre elementos contíguos em cada linha. Janelas adjacentes reutilizam valores de entrada: há oportunidade de localidade espacial e temporal. A quantidade de acessos escritos no código não é necessariamente igual à quantidade de acessos à DRAM, pois o cache e o compilador interferem.

Tomemos duas saídas lado a lado, nas colunas dois e três de uma mesma linha. Para a primeira, precisamos das colunas um, dois e três em três linhas. Para a segunda, precisamos das colunas dois, três e quatro nas mesmas linhas. Seis valores de entrada aparecem nas duas janelas.

Aqui há duas razões diferentes para o cache ajudar: o endereço seguinte está perto do anterior, e parte dos endereços acabará de ser usada. Ao mesmo tempo, as duas médias escrevem em posições diferentes. Reutilizar dados de entrada, portanto, não nos obriga a calcular as saídas em série.

Em uma máquina multicore, coerência de cache ajuda a manter uma visão consistente de dados compartilhados, mas não substitui a sincronização exigida pelo programa. Escritas em elementos diferentes da mesma linha de cache podem causar *false sharing*: não há necessariamente corrida lógica, mas há tráfego de coerência.

Ele é uma hipótese a investigar, não uma causa demonstrada das medições deste projeto. Também não afirmamos saturação de banda sem contadores ou outro experimento apropriado.[^7][^8]

---

### 4. Métricas: speedup, eficiência, escalabilidade e leis

> **Na tela:** [relógio do baseline L15–17](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L15-L17) e [intervalo L27–43](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L27-L43); no OpenMP, [início L20–24](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L20-L24) e [fim L41–53](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L41-L53). Abra o [gráfico comparativo de speedup](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/graficos/speedup_comparativo.svg) ao lado.

Para uma entrada fixa fazemos duas perguntas:

1. **Quanto acelerou?** O speedup é $S(q)=T_1/T_q$.
2. **Quanto ganho obtivemos por recurso?** A eficiência é $E(q)=S(q)/q$, onde `q` é o número de threads ou processos.

O ideal simplificado é speedup `q` e eficiência 1. Um tempo menor indica aceleração, mas não basta para concluir que os recursos foram usados eficientemente. Valores acima do ideal podem ocorrer em medições reais por diferenças de cache, compilação e ruído; não provam desempenho impossível nem devem ser simplesmente descartados.

Na escalabilidade forte, a entrada é mantida fixa enquanto `q` cresce. Na fraca, o trabalho por unidade fica aproximadamente constante enquanto entrada e número de unidades crescem. Com uma imagem quadrada, dobrar unidades sugere aumentar `N` por aproximadamente `√2`, não dobrá-lo.

Para interpretar o ganho, é preciso saber o que se mantém fixo e o que cresce quando se acrescenta um recurso.[^7][^9] No protocolo de desenvolvimento, a primeira execução é aquecimento e a mediana usa as duas execuções seguintes.[^10]

As duas leis respondem a perguntas diferentes.[^9]

- **Amdahl — carga fixa.** $S(q)=1/((1-f)+f/q)$, com `f` como fração **do tempo sequencial** paralelizável no escopo considerado. É um modelo idealizado; comunicação, sincronização e outros custos podem reduzir o ganho.
- **Gustafson — trabalho escalado.** Se `s` é a fração serial no tempo da execução paralela escalada, $S_G(q)=s+q(1-s)$.

O relatório apresenta `f≈0,992618` por uma razão de contagens lógicas para o algoritmo completo, não por medição de tempo. Inserir essa razão em Amdahl é uma hipótese didática, não uma estimativa experimental robusta. Além disso, o baseline mede só os passes, enquanto a fórmula inclui inicialização e checksum.

Por isso não se pode comparar diretamente aquele limite calculado com os tempos medidos sem harmonizar os escopos. No MPI, o tempo impresso inclui distribuição, passes e coleta; no sequencial e no OpenMP, os tempos impressos cobrem os passes. A comparação é útil como está registrada, mas não é uma comparação de fronteiras de medição idênticas.[^3]

Como exemplo **de desenvolvimento, não de laboratório**, em `dados/metricas.csv`, `N=2048`, 30 passes, o baseline tem mediana de 1,0878015 s; OpenMP com quatro threads, 0,3235245 s; MPI com quatro processos, 0,285993209 s. As razões registradas são aproximadamente 3,36 e 3,80; os checksums impressos são 532566143,87. São duas amostras válidas na campanha descrita, não uma garantia de repetição.

Uma soma igual com duas casas decimais não prova igualdade elemento a elemento. O modo de validação MPI compara o vetor com uma referência interna, mas isso não valida integralmente OpenMP nem, sozinho, a referência interna contra o binário original. Não atribuímos causas específicas aos números sem medições adicionais.[^11]

Podemos ler o ponto de quatro threads em voz alta: um vírgula zero oito oito segundos de referência, divididos por zero vírgula três dois quatro segundos, dão aproximadamente três vírgula trinta e seis vezes de aceleração. Dividindo por quatro, a eficiência é cerca de oitenta e quatro por cento.

Não quer dizer que um monitor de CPU registrou oitenta e quatro por cento de utilização. Quer dizer que o ganho medido foi oitenta e quatro por cento do ganho linear de referência. Para quatro processos, a mesma conta dá eficiência de cerca de noventa e cinco por cento. A leitura começa pelo mesmo tamanho e número de passes em cada curva.[^10]

E onde entra Amdahl nessa leitura? No [modelo do relatório](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/relatorio_teorico.v2.md#L120-L149), se quatro unidades dividissem igualmente só a parte paralelizável, o tempo relativo seria a parte serial inteira mais um quarto da parte paralelizável. Com a fração estimada, isso dá um ganho ideal de cerca de 3,91 vezes para quatro unidades, e de 7,61 para oito.

O limite de cerca de 135 vezes é o inverso da fração serial estimada; ele não é uma previsão para a máquina da apresentação. O modelo não cobra por formar a equipe nem por entregar a um processo os dados do vizinho. É nesses dois mecanismos que vamos localizar custos reais no código.

---

## Unidade II — Paralelismo em memória compartilhada

### 5. Fork-join, regiões e escopo

> **Na tela:** [OpenMP L22–28: onde começa a região](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L22-L28) e [L30–42: acumulador, gravação e saída da região](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L30-L42).

No modelo fork-join, a execução inicial encontra uma região paralela, forma uma equipe e depois retorna ao fluxo que a encontrou. As threads do mesmo processo compartilham o espaço de endereçamento. No programa, a diretiva `parallel for` está dentro do laço de passes, logo há uma região paralela por passe. A implementação pode reutilizar recursos internos, mas existe overhead de entrada e saída em cada região.

Na cláusula `default(none)`, variáveis cujo escopo exige declaração explícita precisam ter o compartilhamento especificado. O programa marca `a`, `b` e `N` como `shared`: todos leem o mesmo `a` e o mesmo `N`, mas cada iteração grava sua célula de `b`.

O índice associado ao laço paralelo tem tratamento privado predeterminado; `s`, `x`, `dy` e `dx`, declarados no corpo, pertencem à execução correspondente. `private` cria cópias privadas sem copiar automaticamente o valor inicial; `firstprivate` inicializa a cópia a partir do valor original. Estas duas cláusulas são conceitos do plano, não aparecem explicitamente nessa diretiva.[^12][^13]

---

### 6. Laços e escalonamento

> **Na tela:** [`schedule(static)` pertence a `y` (OpenMP L24–26)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L24-L26); [`simd` pertence a `x` (L27–38)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L27-L38).[^6]

**A unidade repartida é a linha `y`.** Comparem três maneiras de distribuir essas iterações:

- `static`, usado aqui, distribui o trabalho de maneira previsível; as linhas têm custos parecidos.
- `dynamic` entrega blocos sob demanda, à medida que as threads ficam disponíveis.
- `guided` também entrega trabalho dinamicamente, em geral com blocos decrescentes.

As duas últimas políticas podem ajudar quando as cargas são desiguais, mas cobram pela distribuição. A regularidade do laço justifica nossa escolha; essa justificativa não é uma medição comparativa das três políticas.

O `omp simd` está no laço de `x`: é uma indicação de execução vetorial das iterações independentes, diferente de criar uma thread por pixel. Os laços `dy` e `dx` acumulam os nove valores em `s` para cada saída. Como `s` é local a cada iteração de coluna, não é uma soma compartilhada entre threads.

Consideremos agora uma linha clara e uma linha escura da imagem. A primeira não custa mais pelo fato de os valores serem maiores: em ambos os casos a thread faz o mesmo percurso de nove posições por saída.

Isso justifica repartir o conjunto de linhas de antemão. Há duas escalas de paralelismo: uma thread recebe várias linhas; ao percorrer cada linha, pode trabalhar com várias colunas em uma operação vetorial. Se dobrarmos o número de threads, estamos pedindo mais participantes na primeira divisão. Isso não altera o número de vizinhos nem determina a largura vetorial de cada núcleo.

---

### 7. Redução, seções e tarefas

> **Na tela:** compare no mesmo arquivo: [uma soma particular de nove termos (OpenMP L30–38)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L30-L38) e [a soma de toda a imagem, depois do cronômetro (L44–53)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L44-L53).

Uma redução combina contribuições privadas por uma operação, como soma. Ela seria apropriada para uma soma global paralelizada, considerando que a ordem de ponto flutuante pode mudar o resultado. No nosso código o checksum é sequencial, e cada pixel possui acumulador próprio: não há `reduction` nessa convolução.

`sections` divide blocos de trabalho distintos; `task` cria unidades de trabalho que podem ser executadas pela equipe. Nenhuma dessas construções aparece na implementação do seminário. O laço regular é uma opção mais direta que apresentar essas alternativas como se fossem utilizadas.[^13]

---

### 8. Corridas, sincronização e false sharing

> **Na tela:** aponte a chave que fecha o `for` e só depois o `swap`: [OpenMP L35–42](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L35-L42).[^8][^13]

Uma condição de corrida ocorre quando acessos concorrentes conflitantes à mesma posição não são adequadamente ordenados e pelo menos um é escrita. No stencil de um passe, cada célula de `b` recebe uma única escrita, enquanto `a` é apenas lido; por isso não precisamos de `atomic`, `critical` ou redução para esse trecho. Essa conclusão depende da divisão sem sobreposição de saídas e da manutenção dos dois buffers.

`atomic` protege uma operação compatível sobre uma posição de memória; `critical` protege uma região, permitindo expressar operações mais gerais ao custo de exclusão mútua. A barreira implícita ao final do trabalho distribuído, seguida pelo fim da região paralela, impede que `a.swap(b)` ocorra antes da conclusão das escritas.

Sem a ordenação necessária, o passe seguinte poderia ler resultados incompletos. False sharing é diferente de corrida: elementos distintos podem competir pela mesma linha de cache, mesmo com resultado correto.

---

### 9. Modelos e mecanismos

> **Na tela:** localize os limites do passe: [um passe abre na L22](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L22-L25) e [o estado seguinte fica disponível na L41](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L38-L42).

Mestre-escravo designa uma organização em que um coordenador distribui trabalho a executores; não é sinônimo de toda aplicação paralela. Pipeline organiza etapas sucessivas, possivelmente sobre itens diferentes. Fases paralelas alternam trabalho concorrente com pontos de dependência; os passes deste stencil são um exemplo de fases.

Divisão e conquista divide recursivamente um problema e combina resultados; não descreve o laço regular aqui usado. No MPI deste projeto, o rank zero distribui e coleta, mas todos os ranks ativos também calculam: não é um mestre exclusivamente ocioso.

---

## Unidade III — Paralelismo em memória distribuída

### 10. SPMD, comunicador, rank, size e ciclo de vida

> **Na tela:** [MPI L47–52: identidade e tamanho](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L47-L52), [L75–77: papel da raiz](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L75-L77) e [L132–134: encerramento](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L132-L134).

MPI é um padrão de passagem de mensagens; OpenMPI é uma implementação. SPMD significa que os processos executam o mesmo programa sobre dados potencialmente diferentes. `MPI_Init` inicia o ambiente; `MPI_Comm_rank` obtém a identidade no comunicador `MPI_COMM_WORLD`; `MPI_Comm_size` obtém o número de processos; `MPI_Finalize` encerra o uso.

O rank zero constrói a entrada e reúne a saída, mas todos os processos participam das coletivas correspondentes. Processos MPI podem estar na mesma máquina: usar MPI não prova que houve rede ou cluster.[^14][^15]

---

### 11. Ponto a ponto, bloqueio e deadlock

> **Na tela:** [MPI L89–91: envio para cima e recepção de baixo](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L89-L91); [L92–94: envio para baixo e recepção de cima](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L92-L94).[^16][^17]

Comunicação ponto a ponto liga remetente e destinatário por um comunicador, um tipo, uma quantidade e uma etiqueta. Operações bloqueantes só retornam quando suas condições de conclusão permitem reutilizar os buffers conforme a operação; isso não significa que todos os processos terminaram. Chamadas não bloqueantes, como `MPI_Isend` e `MPI_Irecv`, iniciam operações cuja conclusão deve ser verificada, por exemplo com `MPI_Waitall`. Este projeto não usa essas chamadas não bloqueantes.

Deadlock é uma espera circular que impede progresso. Se processos fizerem envios bloqueantes em uma ordem incompatível, depender de buffering é perigoso. O código usa `MPI_Sendrecv` para combinar envio e recepção em cada troca, com vizinhos e etiquetas correspondentes. Isso evita o padrão ingênuo de todos esperarem por envios bloqueantes antes de postar recepções, desde que os pares e chamadas estejam corretamente organizados.[^15]

---

### 12. Coletivas

> **Na tela:** siga os dados de cada chamada: [pixels saem da raiz (MPI L82–85)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L82-L85) → [pixels voltam à raiz (L113–116)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L113-L116); [máximos dos tempos (L117–119)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L117-L119); [resultado da comparação e anúncio de sucesso (L121–132)](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L121-L132).[^15]

Numa coletiva, os participantes do comunicador fazem chamadas compatíveis e na ordem adequada. Neste programa, o que muda de uma chamada para outra é **o destino dos dados**:

1. **Distribuir.** `Scatter` repartiria partes iguais. Usamos `Scatterv` porque as faixas podem ter quantidades diferentes de linhas.
2. **Reunir.** `Gather` recolhe partes na raiz; `Gatherv` reconstrói a imagem respeitando essas quantidades variáveis.
3. **Combinar.** `Reduce` com `MPI_MAX` entrega à raiz os máximos dos tempos. `Allreduce` os entregaria a todos; é conteúdo do plano, mas não aparece no código.
4. **Anunciar.** `Bcast` comunica a todos um único valor, o estado da validação decidido na raiz.

Vale ler as duas primeiras chamadas como um percurso de ida e volta. Na ida, o rank zero possui uma imagem completa; a coletiva entrega a cada rank apenas suas linhas. O endereço de chegada é `a.data() + n`: saltar `n` posições de um vetor de floats significa saltar uma linha inteira.

Essa primeira linha reservada não desapareceu; vai receber uma cópia do vizinho. Na volta, começamos a ler exatamente no mesmo deslocamento e devolvemos só os pixels próprios. Por isso a imagem reunida tem uma única cópia de cada linha, ainda que posições na fronteira tenham sido lidas por dois ranks.

Já na redução não circula nenhuma linha da imagem. A chamada recebe três doubles por rank, usa máximo como operador e guarda três doubles na raiz. Se usássemos soma, dois processos que trabalham durante o mesmo segundo contribuiriam com dois segundos de trabalho. O observador, porém, espera aproximadamente um segundo de tempo decorrido, não dois.

É por isso que usamos o mais lento para representar a duração. No broadcast final a pergunta é outra: todos devem conhecer a decisão da raiz, por isso basta transmitir um único inteiro. Distribuir partes, reunir partes, combinar valores e anunciar uma decisão são quatro intenções distintas.

---

### 13. Faixas, halos e overhead

> **Na tela:** [MPI L63–75: de quem é cada linha?](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L63-L75) → [L86–95: o que chega antes de cada passe?](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L86-L95) → [L97–109: onde os vizinhos entram na média?](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L97-L109)

A imagem é 2D, mas a decomposição MPI é **em faixas horizontais**, não uma grade de blocos 2D. Para `n` linhas e `q` processos, cada rank recebe `n/q` linhas e os primeiros `n%q` recebem uma adicional. Existem duas linhas extras locais: halos superior e inferior.

Antes de cada passe, cada rank ativo envia a primeira linha própria para cima e recebe do vizinho de baixo no halo inferior; depois envia a última para baixo e recebe do vizinho de cima no halo superior. `MPI_PROC_NULL` representa ausência de vizinho; nas bordas globais o cálculo é pulado.

O tempo de comunicação acumulado inclui distribuição, trocas e coleta, e também espera dentro dessas chamadas. O de computação inclui os laços e a troca dos buffers. O programa reduz o máximo de cada uma das três grandezas separadamente; esses máximos podem vir de ranks diferentes e não precisam somar o máximo total.

A barreira inicial e a própria redução dos tempos ficam fora do intervalo total impresso. Quanto mais processos para um tamanho fixo, menor a faixa local e mais relevantes podem ser latência, espera e comunicação. Isso é explicação plausível a testar, não diagnóstico conclusivo sem mais evidência.[^11]

Tomemos cinco linhas numeradas de zero a quatro, repartidas por três processos. A divisão inteira dá uma linha a cada um; sobram duas, que vão para os dois primeiros ranks. O rank zero fica com as linhas zero e um, o rank um com dois e três, e o último com a linha quatro.

Para calcular um pixel na linha dois, o rank um precisa de três linhas: um, dois e três. A linha um pertence ao rank zero. Quem envia essa informação não está transferindo a responsabilidade de calcular a linha um: manda somente uma cópia para leitura. Essa diferença entre **linha própria** e **halo** explica tanto o endereço de recepção quanto o que será reunido no final.

O que muda quando repetimos o passe?

Os donos das faixas continuam os mesmos, mas os valores enviados mudam. A linha um do segundo passe não pode usar a cópia que chegou no primeiro como se ela ainda fosse atual. Observe que as duas chamadas de comunicação estão dentro do laço de passes, enquanto a distribuição e a reunião estão fora.

Por isso aumentar o número de passes repete o custo dos halos, mas não multiplica no mesmo ritmo o custo da distribuição inicial. E por que não trocar também com um vizinho à direita? A faixa contém todas as colunas. Os três valores da linha vizinha, inclusive os dois diagonais usados por um pixel, já vêm na mesma mensagem.

> **Na tela:** mostre no [gráfico](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/graficos/speedup_comparativo.svg) os pontos de quatro e oito processos para `N=2048`.

**Dobrar os processos reduziu o tempo, mas não dobrou a aceleração.** A curva de desenvolvimento passa de 3,80 para 4,14 vezes. Em uma faixa interior, a quantidade de linhas que podemos calcular cai aproximadamente pela metade, enquanto a largura de cada linha enviada é a mesma. Temos, portanto, uma razão concreta para examinar a comunicação.

- Com [quatro processos](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/dados/mpi_overhead.csv#L16-L17), o maior tempo de comunicação ficou perto de 21 milissegundos nas duas amostras.
- Com [oito processos](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/dados/mpi_overhead.csv#L22-L23), uma amostra ficou perto de 106 milissegundos e a outra, de 22.

A dispersão faz parte da leitura do gráfico. A medida inclui espera nas chamadas; não é uma medida isolada de velocidade de transmissão.

Para encerrar, voltemos à mesma pergunta nas três versões: **de onde vêm os nove valores que determinam este pixel?** No sequencial, do vetor do passe anterior. No OpenMP, desse mesmo vetor, acessível por toda a equipe; o encontro antes da troca de buffers encerra a fase.

No MPI, da faixa própria e, no corte entre processos, também da cópia recebida do vizinho. A conta continua sendo uma média de nove valores. O que o projeto compara é o custo de disponibilizar esses valores a quem calcula cada saída. É assim que passamos de uma linha de C++ a uma explicação para a forma de uma curva de speedup.

---

## Roteiro operacional para a demonstração oficial (~9 min)

Cada integrante mostra a própria frente na máquina do laboratório. Os comandos abaixo partem de `seminario/`.[^1]

**0:00–2:30 · Baseline**

```sh
./baseline/convolucao.out 2048 30
```

- [ ] Mostrar [L27–43](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/baseline/04_convolucao.cpp#L27-L43) e anotar o tempo e o checksum.

> Este tempo cobre 30 passes. O checksum que acabamos de obter é a referência para a mesma entrada nas próximas duas versões.

**2:30–5:00 · OpenMP**

```sh
OMP_NUM_THREADS=4 ./openmp/convolucao_openmp.out 2048 30
```

- [ ] Comparar os tempos e os checksums. Apontar [a distribuição das linhas](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L22-L28) e [o `swap` após a região](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/openmp/04_convolucao_openmp.cpp#L38-L42).

> Cada thread escreve em suas linhas; todas terminam antes de mudarmos a imagem de entrada.

**5:00–7:15 · MPI**

```sh
mpirun -np 4 ./mpi/convolucao_mpi.out 2048 30 --validate
```

- [ ] Mostrar o checksum e a mensagem da [comparação na raiz](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L121-L129). Apontar as duas trocas em [L89–94](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/mpi/04_convolucao_mpi.cpp#L89-L94).

> Estas duas chamadas entregam as linhas que um rank não pode ler diretamente na memória dos vizinhos.

**7:15–9:00 · Gráfico e conclusão**

- [ ] Abrir a curva da campanha do laboratório, fixar uma entrada na legenda e ler um ponto.
- [ ] Comparar com o ponto seguinte e apontar um custo do código que poderia explicar a diferença. Para o ensaio, usar o [gráfico de desenvolvimento](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/graficos/speedup_comparativo.svg).

> Com `[q]` threads/processos, o speedup foi `[T1/Tq]` e a eficiência foi `[S/q]`.

**Transição para a arguição:** fechem o gráfico com uma frase sobre o custo observado. Para ensaiar a troca de frentes, usem as [perguntas com linhas de apoio no roteiro B](roteiro_B_estudos.md#arguicao).

---

## Notas e referências

Os PDFs da disciplina estão em `/home/trsantos/Documents/CS/Parallel Programming/`. Para os slides, use as páginas do PDF; para livros e normas, a numeração impressa. Duração, ordem do plano e regras de defesa têm fonte institucional exclusiva. As afirmações técnicas apoiadas em slides vêm acompanhadas de livro ou norma. Para as duas leis de desempenho, a referência formal complementar está online.

[^1]: PINTO, Rodrigo Gonçalves. *Orientações do Projeto Acadêmico*, `Projeto_Academico_PP_20262.pdf`, pp. 1–5, especialmente seções 3, 5, 7 e 10.

[^2]: PINTO, Rodrigo Gonçalves. *Plano de Ensino — Programação Paralela*, 2026/2, `Plano_de_Ensino_PP_20262.pdf`, pp. 1–2, seção Conteúdos.

[^3]: `relatorio_teorico.v2.md`, seções 1–5; contrastar as afirmações com o código e com os limites explicitados neste roteiro.

[^4]: MATLOFF, Norm. *Programming on Parallel Machines: GPU, Multicore, Clusters and More*, `ProgrammingOnParallelMachines_Matloff.pdf`, cap. 1, seções 1.3–1.6 e cap. 2.

[^5]: PINTO, Rodrigo Gonçalves. `aula_02_a_modern_multicore_processor.pdf`, pp. 12–19 (dependência, multicore e threads) e 26–28 (SIMD).

[^6]: OpenMP ARB. [*OpenMP Application Programming Interface*, v. 4.5](https://www.openmp.org/wp-content/uploads/openmp-4.5.pdf), §§2.5, 2.7.1, 2.8.1 e 2.11.1 (equipe, laço, SIMD e construção combinada); §2.15 (ambiente de dados).

[^7]: PINTO, Rodrigo Gonçalves. `aula_01_paralelismo.pdf`, pp. 21–23 (speedup), 26–32 (balanceamento, comunicação e eficiência), 90–96 (latência, cache e localidade). Numeração do PDF.

[^8]: MATLOFF, *Programming on Parallel Machines*, cap. 3, seções 3.5 e 3.8, pp. 58–67 da numeração impressa.

[^9]: AMDAHL, Gene M. [*Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities*](https://doi.org/10.1145/1465482.1465560), AFIPS, 1967, pp. 483–485; GUSTAFSON, John L. [*Reevaluating Amdahl's Law*](https://doi.org/10.1145/42411.42415), *Communications of the ACM*, 31(5), 1988, pp. 532–533. Distinção entre carga fixa e escalada; a fração estimada no relatório é um modelo do grupo.

[^10]: Leituras da mesma campanha e entrada: [`T1`, L3](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/dados/metricas.csv#L3), [OpenMP a quatro, L12](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/dados/metricas.csv#L12), [MPI a quatro, L24](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/dados/metricas.csv#L24) e [a oito, L27](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/dados/metricas.csv#L27). Protocolo de perfilamento: [aquecimento e repetições](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/script_medicao.py#L26-L31), [configurações forte e fraca](https://github.com/trsaints/programacao_paralela_iesb/blob/4cbf987322f32b6a149e1d99822c9c2643284b98/seminario/script_medicao.py#L142-L150).

[^11]: `dados/metricas.csv`, `mpi/dados/mpi_overhead.csv` e `HARDWARE.md`; dados locais de desenvolvimento, sujeitos a confirmação e sem atribuição automática de causalidade.

[^12]: PINTO, Rodrigo Gonçalves. `aula_04_openMP.pdf`, pp. 4–6 (API e escopo), 8–12 (comunicação por memória, sincronização e laços).

[^13]: MATLOFF, *Programming on Parallel Machines*, cap. 4, seções 4.2–4.6, pp. 81–100 da numeração impressa.

[^14]: PINTO, Rodrigo Gonçalves. `aula_05_MPI.pdf`, pp. 4–8 (modelos de memória), 17–22 (SPMD, ranks e papéis).

[^15]: MATLOFF, *Programming on Parallel Machines*, cap. 8, seções 8.3, 8.6–8.7, pp. 189–211 da numeração impressa.

[^16]: VAN STEEN, Maarten; TANENBAUM, Andrew S. *Distributed Systems*, 4. ed., v. 4.03, `Distributed_Systems_4.pdf`, §4.3.2, trecho “The Message-Passing Interface (MPI)”: grupos e mensagens entre processos.

[^17]: MPI Forum. [*MPI: A Message-Passing Interface Standard*, v. 3.1](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf), §§3.10–3.11 e 5.3–5.6; Open MPI 4.1.6, [`MPI_Sendrecv(3)`, descrição e parâmetros](https://github.com/open-mpi/ompi/blob/v4.1.6/ompi/mpi/man/man3/MPI_Sendrecv.3in).

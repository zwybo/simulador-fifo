# Simulador de Escalonamento de Processos --- FIFO/FCFS

**Instituto Federal do Acre (IFAC) --- Campus Rio Branco**\
**Curso:** Tecnologia em Sistemas para Internet\
**Disciplina:** Estrutura de Dados --- 2º período\
**Professor:** Jonas Pontes\
**Aluno:** \[Seu nome\]

------------------------------------------------------------------------

## 1. Introdução

Este projeto implementa um simulador de escalonamento de processos
utilizando o algoritmo **FIFO/FCFS** (*First In, First Out / First Come,
First Served*), na linguagem C. O programa recebe processos informados
pelo usuário, considerando o tempo de chegada e a duração de cada um. Em
seguida, organiza os processos pela ordem de chegada, simula sua
execução na CPU e apresenta a ordem de execução, as métricas individuais
e gerais e um diagrama de Gantt textual.

## 2. Objetivos

### 2.1 Objetivo geral

Desenvolver um simulador que represente o funcionamento do algoritmo
FIFO/FCFS e permita observar a ordem de execução dos processos e
analisar seu desempenho por meio de métricas de escalonamento.

### 2.2 Objetivos específicos

-   Implementar o algoritmo FIFO/FCFS em linguagem C;
-   Receber os dados dos processos informados pelo usuário;
-   Organizar os processos de acordo com o tempo de chegada;
-   Utilizar uma fila para controlar a ordem de atendimento;
-   Calcular as métricas individuais e gerais;
-   Exibir a ordem de execução, uma tabela de resultados e o diagrama de
    Gantt.

## 3. Algoritmo FIFO/FCFS

FIFO/FCFS significa *First In, First Out* ou *First Come, First Served*.
Nesse algoritmo, o processo que chega primeiro é o primeiro a ser
atendido. Os processos aguardam em uma fila e são selecionados conforme
a ordem de chegada.

A implementação é **não preemptiva**: depois que um processo começa a
utilizar a CPU, ele continua em execução até terminar. A chegada de
outro processo não interrompe o processo atual.

### 3.1 Etapas da simulação

1.  O programa solicita a quantidade de processos.
2.  Para cada processo, o usuário informa o tempo de chegada e a
    duração.
3.  Os processos são ordenados pelo tempo de chegada.
4.  Os processos que já chegaram no instante atual são inseridos na
    fila.
5.  O primeiro processo da fila é removido e executado até sua
    conclusão.
6.  O relógio da simulação é atualizado e as métricas do processo são
    calculadas.
7.  O procedimento continua até que todos os processos sejam concluídos.
8.  Ao final, são apresentados os resultados da simulação.

## 4. Organização dos arquivos

  -----------------------------------------------------------------------
  Arquivo                             Responsabilidade
  ----------------------------------- -----------------------------------
  `main.c`                            Contém a função `main`, solicita os
                                      dados de entrada, aloca o vetor de
                                      processos, inicializa os campos
                                      básicos, chama `simularFIFO()` e
                                      libera a memória do vetor.

  `processo.h`                        Declara as estruturas `Processo`,
                                      `No` e `Fila`, além dos protótipos
                                      das funções.

  `simulador.c`                       Implementa as operações da fila, a
                                      ordenação por chegada, a simulação
                                      FIFO/FCFS, o cálculo das métricas e
                                      a apresentação dos resultados.
  -----------------------------------------------------------------------

## 5. Estruturas de dados utilizadas

### 5.1 Estrutura `Processo`

A estrutura `Processo`, declarada em `processo.h`, reúne os dados de
cada processo e os resultados calculados durante a simulação.

  -----------------------------------------------------------------------
  Campo                               Descrição
  ----------------------------------- -----------------------------------
  `id`                                Identificador do processo.

  `tempoChegada`                      Instante em que o processo chega ao
                                      sistema.

  `duracao`                           Tempo total de CPU necessário para
                                      concluir o processo (*burst time*).

  `prioridade`                        Campo declarado na estrutura, mas
                                      não utilizado pelo algoritmo
                                      FIFO/FCFS.

  `tempoRestante`                     Campo inicializado com a duração e
                                      definido como zero ao final da
                                      execução.

  `inicio`                            Instante em que o processo começa a
                                      utilizar a CPU.

  `termino`                           Instante em que o processo conclui
                                      sua execução.

  `turnaround`                        Tempo entre a chegada e a
                                      conclusão.

  `espera`                            Tempo total aguardando para
                                      utilizar a CPU.

  `resposta`                          Tempo entre a chegada e o primeiro
                                      início de execução.
  -----------------------------------------------------------------------

### 5.2 Lista simplesmente encadeada

Cada elemento da fila é representado pela estrutura `No`. Ela contém
`dado`, que armazena uma cópia de um processo, e `prox`, um ponteiro
para o próximo nó. O último nó aponta para `NULL`.

### 5.3 Fila

A estrutura `Fila` possui dois ponteiros: `inicio`, que aponta para o
primeiro nó, e `fim`, que aponta para o último nó. Essa organização
permite inserir processos no final e removê-los do início, respeitando a
política FIFO.

### 5.4 Justificativa da escolha

A fila é adequada ao FCFS porque preserva a ordem de atendimento: o
primeiro processo inserido é o primeiro a ser removido para execução. A
implementação encadeada permite criar os nós dinamicamente, sem definir
previamente um tamanho fixo para a fila. Os ponteiros `inicio` e `fim`
permitem realizar inserções e remoções sem percorrer toda a lista.

## 6. Funcionamento das funções

### 6.1 `enfileirar()`

Recebe a fila e um processo, aloca memória para um novo nó, copia o
processo para o campo `dado` e adiciona o nó ao final da fila. Se a fila
estiver vazia, o novo nó passa a ser tanto o início quanto o fim.

### 6.2 `desenfileirar()`

Verifica se a fila está vazia. Se houver um elemento, copia o processo
do primeiro nó para a variável de saída, avança o ponteiro `inicio` e
libera a memória do nó removido. Se a fila ficar vazia, também define
`fim` como `NULL`.

### 6.3 `ordenarChegada()`

Organiza o vetor de processos utilizando o método **Bubble Sort**. O
critério principal é o menor tempo de chegada. Quando dois processos
possuem o mesmo tempo de chegada, o processo com menor identificador
(`id`) fica primeiro.

### 6.4 `simularFIFO()`

Coordena a simulação. Primeiro, ordena os processos e inicializa uma
fila vazia. Depois, verifica quais processos já chegaram no instante
atual e os insere na fila. Se a fila estiver vazia, o relógio avança até
a chegada do próximo processo. Caso contrário, o primeiro processo é
removido e executado até terminar.

Após a execução, a função calcula as métricas, acumula os valores para
obter as médias e apresenta a ordem de execução, a tabela de resultados
e o diagrama de Gantt.

## 7. Critérios de ordenação e desempate

O critério principal é o menor tempo de chegada. Quando dois ou mais
processos possuem o mesmo tempo de chegada, o programa utiliza o
identificador como critério secundário: o processo com menor `id` fica
primeiro. Como os identificadores são atribuídos na ordem de entrada,
esse critério mantém a ordem de entrada entre processos que chegam
simultaneamente.

## 8. Métricas de desempenho

  ------------------------------------------------------------------------------------------------
  Métrica                 Fórmula                                          Significado
  ----------------------- ------------------------------------------------ -----------------------
  **Completion Time       Instante em que o processo termina               Momento em que a
  (tempo de término)**                                                     execução é concluída.

  **Turnaround Time       `Completion Time - Arrival Time`                 Tempo entre a chegada e
  (tempo de retorno)**                                                     a conclusão.

  **Waiting Time (tempo   `Turnaround Time - Burst Time`                   Tempo total aguardando
  de espera)**                                                             para utilizar a CPU.

  **Response Time (tempo  `Primeiro instante de execução - Arrival Time`   Tempo entre a chegada e
  de resposta)**                                                           o primeiro atendimento
                                                                           pela CPU.
  ------------------------------------------------------------------------------------------------

### 8.1 Médias

As médias são calculadas somando os valores individuais e dividindo pela
quantidade de processos:

-   **Média de espera:** soma dos tempos de espera ÷ quantidade de
    processos;
-   **Média de retorno:** soma dos tempos de retorno ÷ quantidade de
    processos;
-   **Média de resposta:** soma dos tempos de resposta ÷ quantidade de
    processos.

### 8.2 Vazão (*Throughput*)

A vazão representa a quantidade de processos concluídos por unidade de
tempo. No código, é calculada pela divisão da quantidade de processos
pelo intervalo entre o término do último processo e a chegada do
primeiro processo:

``` text
Vazão = quantidade de processos / (término do último processo - chegada do primeiro processo)
```

Se o intervalo calculado for zero, o programa atribui vazão igual a zero
para evitar uma divisão por zero.

## 9. Compilação e execução

É necessário ter um compilador C, como o GCC, instalado. Os arquivos
`main.c`, `simulador.c` e `processo.h` devem estar na mesma pasta.

### 9.1 Compilar

``` bash
gcc main.c simulador.c -o simulador
```

### 9.2 Executar no Linux

``` bash
./simulador
```

### 9.3 Executar no Windows

``` bash
simulador.exe
```

O programa solicita primeiro a quantidade de processos. Depois, solicita
o tempo de chegada e a duração de cada processo, nessa ordem.

## 10. Exemplo de execução

O exemplo abaixo utiliza três processos:

  Processo     Tempo de chegada   Duração
  ---------- ------------------ ---------
  P1                          0         5
  P2                          2         3
  P3                          4         2

### 10.1 Entrada

``` text
Quantidade de processos: 3
P1 - chegada e duracao: 0 5
P2 - chegada e duracao: 2 3
P3 - chegada e duracao: 4 2
```

### 10.2 Resultado esperado

P1 chega no instante 0 e executa de 0 a 5. P2 e P3 chegam enquanto P1
está em execução e aguardam na fila. Como o algoritmo é não preemptivo,
P2 executa de 5 a 8 e P3 de 8 a 10.

  --------------------------------------------------------------------------------
  PID      Chegada   Duração    Início   Término   Turnaround    Espera   Resposta
  ------ --------- --------- --------- --------- ------------ --------- ----------
  P1             0         5         0         5            5         0          0

  P2             2         3         5         8            6         3          3

  P3             4         2         8        10            6         4          4
  --------------------------------------------------------------------------------

### 10.3 Diagrama de Gantt

``` text
0          5       8     10
|    P1    |  P2   | P3  |
```

### 10.4 Indicadores gerais

  Indicador           Cálculo             Resultado
  ------------------- ----------------- -----------
  Média de espera     (0 + 3 + 4) / 3          2,33
  Média de retorno    (5 + 6 + 6) / 3          5,67
  Média de resposta   (0 + 3 + 4) / 3          2,33
  Vazão               3 / (10 - 0)           0,3000

> **Observação:** este é um exemplo calculado a partir das entradas
> apresentadas. Recomenda-se adicionar ao repositório uma captura de
> tela da execução real do programa.

## 11. Gerenciamento de memória

O vetor de processos é alocado dinamicamente em `main.c` por meio de
`malloc()`. O programa verifica se a alocação foi bem-sucedida e, ao
final da simulação, libera o vetor com `free()`.

Na fila, cada novo nó também é alocado dinamicamente. A função
`desenfileirar()` libera o nó removido depois de copiar seu conteúdo
para a variável de saída.

## 12. Considerações finais

O desenvolvimento do simulador permitiu aplicar conceitos de estruturas
de dados, especialmente filas e listas simplesmente encadeadas, em uma
situação relacionada ao funcionamento de sistemas operacionais. A
implementação demonstra como o algoritmo FIFO/FCFS organiza o
atendimento dos processos pela ordem de chegada e como as métricas podem
ser utilizadas para analisar o desempenho do escalonamento.

A separação do projeto em arquivos também contribui para a organização
do código, distinguindo a função principal, as declarações das
estruturas e a implementação das operações do simulador.

## 13. Referência

PONTES, Jonas. **Trabalho teórico-prático: simulador de escalonamento de
processos.** Instituto Federal do Acre, Campus Rio Branco, disciplina
Estrutura de Dados, 2026. Material disponibilizado pelo professor.

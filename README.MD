# Relatório da NOME DA ATIVIDADE

**Disciplina:** PROGRAMAÇÃO CONCORRENTE E DISTRIBUÍDA
**Aluno(s):** João Gabriel Lucas Pinheiro de Lima
**Turma:** ADS Noturno
**Professor:** Rafael 
**Data:** 25/03/2026

---

# 1. Descrição do Problema

* O projeto consiste na implementação de uma solução paralela para processar grandes volumes de arquivos de log operacionais. O objetivo é reduzir o tempo de execução comparado à versão serial, utilizando o modelo Produtor-Consumidor com buffer limitado.

* Problema implementado: Leitura, contagem de linhas, palavras, caracteres e busca por palavras-chave (erro, warning, info) em múltiplos arquivos de texto.

* Algoritmo:Produtor-Consumidor com multiprocessing.JoinableQueue e multiprocessing.Process.

* Tamanho da entrada: 1.000 arquivos na pasta log2, totalizando 10.000.000 de linhas.

* Objetivo da paralelização: Distribuir a carga de processamento e leitura entre os múltiplos núcleos do processador i7 para reduzir o tempo total de resposta.

* Complexidade aproximada: $O(N \times M)$, onde $N$ é o número de arquivos e $M$ o número médio de linhas, com uma carga sintética de $O(1000)$ iterações por linha para simular processamento pesado.


# 2. Ambiente Experimental

Descreva o ambiente em que os experimentos foram realizados.

## Orientações

Informar as características do hardware e software utilizados na execução dos testes.

| Item                        | Descrição                    |
| --------------------------- | -----------------------------|
| Processador                 |   Intel core i7-12700        |
| Número de núcleos           |   12 Nucleos 20Threads       |
| Memória RAM                 |   16 GB de ram               | 
| Sistema Operacional         |   Windows 11                 |
| Linguagem utilizada         |   Python                     |
| Biblioteca de paralelização |   multiprocessing            |
| Compilador / Versão         |   Python 3.13                |

---

# 3. Metodologia de Testes

Explique como os experimentos foram conduzidos.

## Orientações

Descrever:

* Medição de tempo: Utilizada a biblioteca time para capturar o timestamp inicial e final de cada bateria de testes.

* Execuções: Foram realizadas execuções para cada uma das 5 configurações de concorrência.

* Procedimento experimental: A máquina foi mantida com o mínimo de processos em segundo plano para evitar interferências. Os tempos foram registrados diretamente da saída do console.

* Tamanho da entrada: Pasta log2 com 1.000 arquivos gerados.

### Configurações testadas

Os experimentos devem ser realizados nas seguintes configurações:

|Nº Threads/Processos               | Tempo de Execução (s)      |
|-----------------------------------|----------------------------|
| 1 thread/processo (versão serial) |  91.7991 segundos          |
| 2 threads/processos               |  43.1337 segundos          |
| 4 threads/processos               |  33.1436 segundos          |
| 8 threads/processos               |  13.0945 segundos          |
| 12 threads/processos              |  11.9702 segundos          |



# 4. Resultados Experimentais

| Nº Threads/Processos | Tempo de Execução (s) |
| -------------------- | --------------------- |
| 1                    |    91.7991 segundos                    |
| 2                    |    43.1337 segundos                    |
| 4                    |    33.1436 segundos                    |
| 8                    |    13.0945 segundos                    |
| 12                   |    11.9702 segundos                    |

---

# 5. Cálculo de Speedup e Eficiência

## Fórmulas Utilizadas

### Speedup

```
Speedup(p) = T(1) / T(p)
```

Onde:

* **T(1)** = tempo da execução serial
* **T(p)** = tempo com p threads/processos

### Eficiência

```
Eficiência(p) = Speedup(p) / p
```

Onde:

* **p** = número de threads ou processos

---

# 6. Tabela de Resultados

Preencha a tabela abaixo utilizando os tempos medidos.

| Threads/Processos | Tempo (s) | Speedup | Eficiência |
| ----------------- | --------- | ------- | ---------- |
| 1                 |  91.7991  | 1.0     | 1.0        |
| 2                 |  43.1337  | 2.1282  | 1.0641     |
| 4                 |  33.1436  | 2.7697  | 0.6924     |
| 8                 |  13.0945  | 7.0105  | 0.8763     |
| 12                |  11.9702  | 7.6690  | 0.6391     |

---

# 7. Gráfico de Tempo de Execução


* Eixo X: número de threads/processos
* Eixo Y: tempo de execução (segundos)

Inserir o gráfico abaixo:

![Gráfico Tempo Execução](tempo_execucao.png)

---

# 8. Gráfico de Speedup

Construa um gráfico mostrando o **speedup obtido**.

## Orientações

* Eixo X: número de threads/processos
* Eixo Y: speedup
* Incluir também a **linha de speedup ideal (linear)** para comparação

Inserir o gráfico abaixo:

![Gráfico Speedup](speedup.png)

---

# 9. Gráfico de Eficiência




* Eixo X: número de threads/processos
* Eixo Y: eficiência
* Valores entre 0 e 1

Inserir o gráfico abaixo:

![Gráfico Eficiência](eficiencia.png)

---

# 10. Análise dos Resultados


* O speedup obtido não foi próximo do ideal em nenhuma configuração. Com 12 processos, o speedup real foi de 7.67, enquanto o ideal seria 12. Isso é esperado e pode ser explicado pela Lei de Amdahl: nem toda a execução é paralelizável — há partes seriais como leitura de disco, criação de processos e consolidação dos resultados.

* A aplicação demonstrou boa escalabilidade até 8 processos, com um ganho significativo nessa transição (de 33.14s para 13.09s). Entre 8 e 12 processos, o ganho foi marginal (13.09s para 11.97s), indicando que o programa começa a atingir o limite de paralelismo útil para este workload.

* A eficiência começou a cair já com 4 processos (0.6924), teve uma recuperação com 8 (0.8763) e voltou a cair com 12 (0.6391). A queda com 4 processos pode indicar uma fase em que o overhead de comunicação e sincronização ainda supera os ganhos, enquanto a recuperação com 8 processos sugere que a carga de trabalho passou a ser bem distribuída.

* Os principais gargalos identificados foram: (a) I/O de disco compartilhado entre processos, que pode saturar o barramento de leitura; (b) overhead de criação e gerenciamento de processos com multiprocessing; (c) contenção na JoinableQueue, que serializa o acesso entre produtor e consumidores; (d) consolidação dos resultados feita de forma serial ao final da execução.

* HO speedup de 2.1282 com apenas 2 processos — ligeiramente acima do ideal — pode ser explicado por efeitos de cache: com 2 processos, os dados processados podem caber melhor na cache L3 do i7-12700, reduzindo o tempo de acesso à memória. Variação estatística na medição do tempo serial também pode contribuir.

Discutir possíveis causas para:

* A paralelização trouxe ganho significativo de desempenho. O tempo serial de 91.80 segundos foi reduzido para 11.97 segundos com 12 processos, representando um speedup de 7.67× — uma redução de aproximadamente 87% no tempo total de execução.

* O melhor custo-benefício foi observado com 8 processos (speedup de 7.01, eficiência de 0.8763), onde o ganho ainda é expressivo sem desperdício excessivo de recursos computacionais

* O programa escala bem até 8 processos. A partir daí, o overhead de sincronização e os gargalos de I/O limitam os ganhos adicionais. Para melhorias futuras, recomenda-se: (a) implementar buffering de leitura por chunks para reduzir contention no disco; (b) adotar um pool de processos (multiprocessing.Pool) com map para simplificar e potencialmente melhorar a distribuição de carga; (c) testar configurações com 16 e 20 threads para explorar o hyperthreading do i7-12700; (d) realizar múltiplas execuções por configuração para obter média e desvio padrão, tornando os resultados estatisticamente mais robustos.
---

# 11. Conclusão

Apresente as conclusões do experimento.

* O programa escala bem até 8 processos. A partir daí, o overhead de sincronização e os gargalos de I/O limitam os ganhos adicionais. Para melhorias futuras, recomenda-se: (a) implementar buffering de leitura por chunks para reduzir contention no disco; (b) adotar um pool de processos (multiprocessing.Pool) com map para simplificar e potencialmente melhorar a distribuição de carga; (c) testar configurações com 16 e 20 threads para explorar o hyperthreading do i7-12700; (d) realizar múltiplas execuções por configuração para obter média e desvio padrão, tornando os resultados estatisticamente mais robustos.
---

## 1. Sobre

### *O que é uma base?*

Existem quatro bases comuns na sequência de DNA: Adenina, Guanina, Citosina e Timina. O uracila é encontrado no RNA no lugar da tiamina.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Nucleotides_1.svg/1320px-Nucleotides_1.svg.png)
Imagem retirada da Wikipedia onde mais informações sobre nucleotídeos também podem ser encontradas.


### O que é uma read?

Uma read é uma sequência de bases nitrogenadas. Aqui está um exemplo de uma leitura com 50 bases de comprimento. 
```
TTAACCTTGGTTTTGAACTTGAACACTTAGGGGATTGAAGATTCAACAACCCTAAAGCTTGGGGTAAAAC
```

### O que é um contig?

Um contig é a sequência consenso gerada pelo alinhamento das leituras.

```
Read    TTTCATCTAG
Read       CATCTAGCGG
Read            AGCGGTTACG
Read               GGTTACGAAATCG
Contig  TTTCATCTAGCGGTTACGAAATCG
```

A última linha é o consenso das reads alinhadas. Chamamos essa sequência de contig consenso.

### O que é um scaffold?

Um scaffold é um conjunto de contigs que foram ordenados e orientados com base no mate pair ou informações de longas. 

contigNNNNNNNNNNNNNgitnocNNNNNNNNcontigNNNNNNNNcontigNNNNgitnoc

Na linha acima

* contig é uma sequência de bases (ATC ou G)
* N é uma base desconhecida
* gitnoc é a palavra contig escrita ao contrário para representar o complemento reverso de um contig

### O que é um cromossomo?

Os cromossomos são as maiores moléculas de DNA em uma célula. Os scaffolds podem ser ordenados e orientados usando um mapa genético ou dados Hi-C em grupos de ligação ou cromossomos. O objetivo final de um projeto de montagem de genoma é reunir leituras em cromossomos em fases que representam um indivíduo real. A maioria dos conjuntos cromossômicos produzidos hoje não possuem fases ou podem representar vários indivíduos.


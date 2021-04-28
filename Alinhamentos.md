## 1. Sobre

O sequenciamento de DNA é obviamente primordial entre essas técnicas, mas o sequenciamento tem uma grande limitação: mesmo com a tecnologia mais sofisticada, raramente é possível obter uma sequência de mais de cerca de 750 bp em um único experimento. Isso significa que a sequência de uma longa molécula de DNA deve ser construída a partir de uma série de sequências mais curtas. Isso é feito quebrando a molécula em fragmentos, determinando a sequência de cada um e usando um computador para pesquisar sobreposições e construir a sequência consenso. Este método shotgun é a abordagem padrão para sequenciar pequenos genomas procarióticos, mas é muito mais difícil com genomas maiores porque a análise de dados necessária torna-se desproporcionalmente mais complexa à medida que o número de fragmentos aumenta (para n fragmentos, o número de sobreposições possíveis é dado por 2n^2 - 2n). Um segundo problema com o método shotgun é que ele pode levar a erros quando regiões repetitivas de um genoma são analisadas. Quando uma sequência repetitiva é quebrada em fragmentos, muitas das peças resultantes contêm os mesmos motivos de sequência ou muito semelhantes. Seria muito fácil remontar essas sequências de modo que uma parte de uma região repetitiva fosse deixada de fora, ou mesmo conectar duas peças bem separadas do mesmo cromossomo ou de cromossomos diferentes.

Para verificar as posições dos fragmentos (reads) sequenciados em relação a um genoma de interesse executamos um MAPEAMENTO. 
Por exemplo, abaixo está um mapeamento executado sobre um genoma. Note que os reads das duas strains abaixo (em laranja e azul) mapeiam em lugares diferentes. No final, caso esteja executando um projeto de RNA-Seq, pode-se extrair os counts (quantificação) de cada gene. Mas isso é outro assunto, mas deixo a dica de que você pode estar [mapeando errado seus reads](https://www.rna-seqblog.com/youve-been-aligning-your-rna-seq-reads-all-wrong/).

<img src="https://www.rna-seqblog.com/wp-content/uploads/2017/07/processing.png" width="700" height="500">

Acesse aqui a lista com mais de 50 programas de alinhamento: [AQUI](https://en.wikipedia.org/wiki/List_of_sequence_alignment_software#Short-Read_Sequence_Alignment).




## 5. Citação

Brown TA. Genomes. 2nd edition. Oxford: Wiley-Liss; 2002. Available from: https://www.ncbi.nlm.nih.gov/books/NBK21128/

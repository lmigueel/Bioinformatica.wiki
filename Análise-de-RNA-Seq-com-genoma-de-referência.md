## 1. Sobre

O sequenciamento de alto rendimento de mRNA (RNA-Seq) tornou-se o método padrão para medir e comparar os níveis de expressão gênica em uma ampla variedade de espécies e condições. Os experimentos de RNA-Seq geram conjuntos de dados muito grandes e complexos que exigem software rápido, preciso e flexível para reduzir os dados lidos brutos a resultados compreensíveis. **HISAT2** e **StringTie** são ferramentas para análises de experimentos de RNA-Seq. Juntos, eles permitem que os cientistas alinhem os reads a um genoma e reconstroem os transcritos, incluindo novas variantes (sequências não contidas na referência) e calculem a abundância desses transcritos em cada amostra. As análises de expressão diferencial podem ser realizadas pelo Sleuth ou DESeq2, além de outras ferramentas. Acesse os manuais desta WIKI para as análises posteriores. 

##  2. Instalação

A maneira mais simples de instalar o HISAT2 e StringTie é através do conda:

```bash
 conda install -c bioconda hisat2 
```

```bash
 conda install -c bioconda stringtie 
```

O manual de cada um destes softwares podem ser encontrados aqui: [HISAT2](http://daehwankimlab.github.io/hisat2/manual/) e [StringTie](http://ccb.jhu.edu/software/stringtie/index.shtml?t=manual).

Você pode acessar o help dos programas via conda através da flag _--help_.

Os códigos fonte para uso interno, caso o conda não esteja funcionando, podem ser encontrados aqui: [StringTie](http://ccb.jhu.edu/software/stringtie/index.shtml) e [HISAT2](http://daehwankimlab.github.io/hisat2/download/).


## Parte 1. HISAT2

Primeira parte para a reconstrução dos transcritos a partir de um genoma de referência é criar um índice eficiente do genoma. Assim, as buscas dos  reads no [MAPEAMENTO](https://github.com/lmigueel/Bioinformatica/wiki/Mapeamento-de-reads) fica mais precisa e eficiente. 

Você precisa de dois arquivos:

1. ARQUIVO FASTA DO GENOMA
2. GFF DO GENOMA

Para fins apenas didáticos, supomos que o nome dos arquivos são **genome.fasta** e **genome.gff**.

Primeiro passo é utilizar os scripts Python para extrair informações dos sítios de splicing e exons do arquivo de anotação de genes (GFF). Estes arquivos já serão instalados pelo conda, e estão na pasta do source code (sem o prefixo hisat2_). 

Depois utilizamos o _hisat2-build_ para criar o índice chamado _reference\_genome_.

```bash
hisat2_extract_splice_sites.py genome.gff > genome.ss
hisat2_extract_exons.py genome.gff > genome.exon
hisat2-build --ss genome.ss --exon genome.exon genome.fasta reference_genome
```

Agora podemos executar o mapeamento. Para fins didáticos nós teremos duas condições (tratado e controle) com três réplicas biológicas paired-end cada uma. No fim, teremos doze arquivos: 

```
controle_rep1_1.fastq
controle_rep1_2.fastq

controle_rep2_1.fastq
controle_rep2_2.fastq

controle_rep3_1.fastq
controle_rep3_2.fastq

tratado_rep1_1.fastq
tratado_rep1_2.fastq

tratado_rep2_1.fastq
tratado_rep2_2.fastq

tratado_rep3_1.fastq
tratado_rep3_2.fastq
```

Executamos o mapeamento, com 5 processadores (_-p 5_) e com a saída de um arquivo .sam (_-S_). A opção _--dta_ é super importante, pois ela gera um relatório feito sob medida para os programas de reconstrução, incluindo StringTie. Com esta opção, o HISAT2 requer comprimentos de âncora mais longos para a descoberta de novos transcritos. Isso leva a menos alinhamentos com short-anchors, o que ajuda os montadores a melhorar significativamente o uso de computação e memória. Caso você tenha arquivos single-end use a flag _-U_.

**CUIDADO**, antes de rodar todos de uma vez verifique o total de processadores disponíveis no servidor.

```bash
hisat2 --dta -p 5 -x reference_genome -1 controle_rep1_1.fastq -2 controle_rep1_2.fastq -S controle_rep1.sam
hisat2 --dta -p 5 -x reference_genome -1 controle_rep2_1.fastq -2 controle_rep2_2.fastq -S controle_rep2.sam
hisat2 --dta -p 5 -x reference_genome -1 controle_rep3_1.fastq -2 controle_rep3_2.fastq -S controle_rep3.sam
hisat2 --dta -p 5 -x reference_genome -1 tratado_rep1_1.fastq -2 tratado_rep1_2.fastq -S tratado_rep1.sam
hisat2 --dta -p 5 -x reference_genome -1 tratado_rep2_1.fastq -2 tratado_rep2_2.fastq -S tratado_rep2.sam
hisat2 --dta -p 5 -x reference_genome -1 tratado_rep3_1.fastq -2 tratado_rep3_2.fastq -S tratado_rep3.sam
```

Antes de executarmos o StringTie, necessitamos converter os arquivos para .bam. Caso deseje verificar algumas métricas essenciais para análises de .bam, acesse [AQUI](https://github.com/lmigueel/Bioinformatica/wiki/Mapeamento-de-reads). Utilizaremos o samtools.

```bash
samtools sort -o controle_rep1.bam controle_rep1.sam
samtools sort -o controle_rep2.bam controle_rep2.sam
samtools sort -o controle_rep3.bam controle_rep3.sam
samtools sort -o tratado_rep1.bam tratado_rep1.sam
samtools sort -o tratado_rep2.bam tratado_rep2.sam
samtools sort -o tratado_rep3.bam tratado_rep3.sam
```

Com os arquivos .bam em mãos, vou executar a reconstrução dos transcritos.

## Parte 2 - StringTie

Antes de começar necessitamos criar um arquivo contendo o nome de todos os arquivos que serão utilizados na função merge, que junta todas as coordenadas dos genes encontrados em uma única referência através dos overlaps observados. 

```
echo -e 'controle_rep1_stringtie.gtf\ncontrole_rep2_stringtie.gtf\ncontrole_rep3_stringtie.gtf\ntratado_rep1_stringtie.gtf\ntempo5_stringtie.gtf\ntempo6_stringtie.gtf ' > mergelist.txt 
```

## Citação

Pertea, Mihaela, et al. "Transcript-level expression analysis of RNA-seq experiments with HISAT, StringTie and Ballgown." Nature protocols 11.9 (2016): 1650.
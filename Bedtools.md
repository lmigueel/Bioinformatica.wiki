## 1. Sobre

O formato BED é uma maneira concisa e flexível de representar características e anotações genômicas. A descrição do formato BED suporta até 12 colunas, mas apenas as 3 primeiras são necessárias.  

**bedtools** permite usar o formato “BED12” (ou seja, todos os 12 campos listados abaixo). No entanto, apenas intersectBed, coberturaBed, genomeCoverageBed e bamToBed obedecerão aos “blocos” BED12 ao computar sobreposições, etc., por meio da opção “-split”. Para todas as outras ferramentas, as últimas seis colunas não são usadas para nenhuma comparação pelas ferramenta. Em vez disso, eles usarão toda a extensão (do início ao fim) da entrada BED12 para realizar quaisquer comparações de recursos relevantes. As últimas seis colunas serão relatadas na saída de todas as comparações.

```
chrom - The name of the chromosome on which the genome feature exists. 
	For example, “chr1”, “contig1112.23”. This column is required.
start - The zero-based starting position of the feature in the chromosome. 
	The first base in a chromosome is numbered 0. This column is required.
end - The one-based ending position of the feature in the chromosome.
	This column is required.
name - Defines the name of the BED feature. This column is optional.
	For example, “LINE”, “Exon3”.
score - The UCSC definition requires that a BED score range from 0 to 1000, inclusive. 
	This column is optional.
strand - Defines the strand - either ‘+’ or ‘-‘. This column is optional.
thickStart - The starting position at which the feature is drawn thickly.
	Allowed yet ignored by bedtools.
thickEnd - The ending position at which the feature is drawn thickly.
	Allowed yet ignored by bedtools.
itemRgb - An RGB value of the form R,G,B (e.g. 255,0,0).
	Allowed yet ignored by bedtools.
blockCount - The number of blocks (exons) in the BED line.
	Allowed yet ignored by bedtools.
blockSizes - A comma-separated list of the block sizes.
	Allowed yet ignored by bedtools.
blockStarts - A comma-separated list of block starts.
	Allowed yet ignored by bedtools.
```

Eu particularmente utilizo apenas as três primeiras colunas para realizar interseções, junções e afins entre resultados de posições genômicas.

[AQUI](https://bedtools.readthedocs.io/en/latest/content/example-usage.html) você acessa a o manual de uso do **bedtools**. Existem muitos exemplos, mas vamos citar alguns. 

**bedtools** ainda permite cruzar, mesclar, contar, complementar e embaralhar intervalos genômicos de vários arquivos em formatos de arquivo genômico amplamente usados, como BAM, BED, GFF/GTF e VCF. 

## 2. Instalação 

Via conda:

```bash
 conda install -c bioconda bedtools 
```

## 3. Exemplos de uso 

#### BEDTools sort

Classifica um arquivo por cromossomo e/ou outros critérios do bedtools sort. Por padrão, classifica um arquivo BED por cromossomo e, em seguida, pela posição inicial em ordem crescente. 

```
cat A.bed
chr1 800 1000
chr1 80  180
chr1 1   10
chr1 750 10000

sortBed -i A.bed
chr1 1   10
chr1 80  180
chr1 750 10000
chr1 800 1000
```
Linha de comando:  ```bedtools sort -i <file.bed> > <output_file.sort.bed>```, onde a flag _-i_ significada a entrada no formato BED.

#### BEDTools getfasta
Extrai sequências de um arquivo FASTA para cada um dos intervalos definidos em um arquivo BED/GFF/VCF. Por padrão, o cabeçalho FASTA para cada sequência extraída será formatado da seguinte maneira: “<crom>: <início> - <end>”.

Vamos ao exemplo:
```bash
$ cat test.fa
>chr1
AAAAAAAACCCCCCCCCCCCCGCTACTGGGGGGGGGGGGGGGGGG

$ cat test.bed
chr1 5 10

$ bedtools getfasta -fi test.fa -bed test.bed
>chr1:5-10
AAACC

# optionally write to an output file
$ bedtools getfasta -fi test.fa -bed test.bed -fo test.fa.out

$ cat test.fa.out
>chr1:5-10
AAACC
```




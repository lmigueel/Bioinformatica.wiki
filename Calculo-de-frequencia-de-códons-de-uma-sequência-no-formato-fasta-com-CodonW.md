# 1. Sobre

Dos 20 aminoácidos padrão, 18 podem ser codificados por dois a seis códons sinônimos. O uso preferencial de certos códons sinônimos, um fenômeno denominado viés de uso de códons, foi encontrado em todos os genomas avaliados. Como códons sinônimos codificam o mesmo aminoácido, eles eram anteriormente considerados funcionalmente redundantes, e mutações de códons sinônimos que não alteram as sequências de proteínas eram consideradas mutações silenciosas. No entanto, um grande corpo de evidências agora demonstra que o uso de códons desempenha vários papéis regulando a expressão gênica e a estrutura da proteína por meio de mecanismos dependentes e independentes da tradução. 

Códons sinônimos são reconhecidos com diferentes eficiências por tRNAs cognatos. Em diferentes organismos eucarióticos e procarióticos, o viés de uso de códons se correlaciona com os níveis de tRNAs cognatos ou com os números de cópias do gene tRNA. Códons com forte viés são encontrados para serem fortemente enriquecidos em genes que codificam proteínas altamente expressos, e a otimização de códons aumenta a expressão de genes endógenos e heterólogos em diversos eucariotos e procariotos.. Além disso, foram observadas correlações em todo o genoma entre o viés de uso de códons e os níveis de proteína [1]. 

# 2. Programas

CodonW é um programa projetado para simplificar a análise multivariada (análise de correspondência) do uso de códons e aminoácidos. Ele também calcula índices padrão de uso de códons. Possui interfaces de menu e de linha de comando.

# 3. Instalação

Pra instalar no linux wsl windows:
```bash
sudo apt-get install codonw
```

Via conda:

```bash
 conda install -c bioconda codonw 
```

# 4. Usage


Para calcular a frequência de códons de uma sequência fasta é necessário seguir alguns passos:


1. Depois que instalar digita:
```bash   
codonw
```
Isso vai abrir o programa que vai te mostrar uma lista de opções..

2. Digite: 1 - pra escolher o Load sequence file
3. Em seguida, insira o nome do arquivo fasta que deseja analisar e pressione [Enter] 
4. Depois insira um nome para o arquivo de saída. Aperte [Enter]
5. Depois disso,  você digita um nome para a  tabela de saÃída. Aperte [Enter]
6. Em seguida, digite R para selecionar a opção de execuçãoo ou Run
7. Basicamente pressione [Enter] para continuar (isso caso tenha várias sequências fasta nele)
8. Pode pressionar e segurar [enter] até retornar ao menu. 
9. Ao retornar ao menu. Digite Q para sair.

**Arquivos de saída:**
São nove arquivos de saída, mas irei descrever alguns apenas. Cada um deles pode ser visto [AQUI](http://codonw.sourceforge.net/culong.html#Input%20files) na seção "Description of output files created during a correspondence analysis".

```
amino.coa ou codon.coa

Cada códon ou aminoácido incluído na análise de correspondência é representado por uma linha. A primeira coluna contém uma descrição da variável enquanto as colunas subsequentes contêm a coordenada do códon ou aminoácido em cada eixo, o número de eixos pode ser definido pelo usuário.
```
```
genes.coa
 
Cada linha representa um gene. A primeira coluna contém uma descrição única para cada gene, as colunas subsequentes contêm a coordenada do gene em cada um dos eixos registrados. 
```

```
cusort.coa

Contém o uso \do códon de cada gene, classificado pela coordenada do gene no eixo principal. Essas informações são usadas para gerar a tabela em hilo.coa.
```

# 5. Referências 

[1] Liu, Y. (2020). A code within the genetic code: codon usage regulates co-translational protein folding. Cell Communication and Signaling, 18(1), 1-9.

[2] http://codonw.sourceforge.net/

# 6. Agradecimentos

Gostaria de agradecer a Larisse e Larissa Depa pelo envio do texto. 

Linkedin:

https://br.linkedin.com/in/larissedepa

https://br.linkedin.com/in/larissadepa



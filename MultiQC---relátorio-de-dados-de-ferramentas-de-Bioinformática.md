## 1. Sobre

![logo](https://raw.githubusercontent.com/ewels/MultiQC/master/docs/images/MultiQC_logo.png)

MultiQC agrega resultados de diferentes análises em várias amostras em um relatório interativo. Atualmente, ele oferece suporte a 111 ferramentas de bioinformática.

Se você fornecer um caminho, o multiqc irá procurar por arquivos de log nas 111 ferramentas que ele suporta e produzir relatórios usando qualquer um que encontrar.

Acesse eu github [AQUI](https://github.com/ewels/MultiQC).

Acesse o site oficial [AQUI](https://multiqc.info/).

## 2. Instalação

Pip:
```bash
pip install multiqc  
```

Conda:
```bash
conda install -c bioconda -c conda-forge multiqc
```

## 3. Modo de usar

Depois de instalado, você pode usar o MultiQC navegando até o diretório de análise (ou um diretório raiz) e executando a ferramenta:

```bash
multiqc .
```
É isso! MultiQC varrerá o diretório especificado (. é o diretório atual) e produzirá um relatório detalhando tudo o que encontrar.

O relatório é criado em multiqc_report.html por padrão. Arquivos de dados delimitados por tabulação também são criados em multiqc_data/, contendo informações extras. Eles podem ser facilmente inspecionados usando o Excel (use - formato de dados para obter yaml ou json).

Para obter instruções mais detalhadas, execute _multiqc -h_ ou consulte a documentação [AQUI](https://multiqc.info/docs/#running-multiqc)

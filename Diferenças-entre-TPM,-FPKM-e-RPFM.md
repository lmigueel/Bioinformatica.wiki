## 1. Sobre

Em análises de RNA-Seq, você relatava seus resultados em RPKM (reads por milhões de base) ou FPKM (fragmentos por milhões de base). No entanto, o TPM (Transcripts Per Kilobase Million) está se tornando bastante popular.

Essas três métricas tentam normalizar a profundidade do sequenciamento e o comprimento do gene. Veja como você faz isso para RPKM:

1. Conte o total de reads em uma amostra e divida esse número por 1.000.000 - este é o nosso fator de escala “por milhão”.
2. Divida as contagens de reads pelo fator de escala “por milhão”. Isso normaliza a profundidade de sequenciamento, fornecendo leituras por milhão (RPM)
3. Divida os valores de RPM pelo comprimento do gene, em quilobases. Isso dá a você RPKM.

=======================================================

FPKM é muito semelhante ao RPKM. **RPKM foi feito para reads single-end RNA-Seq**, onde cada  read correspondia a um único fragmento que foi sequenciado. **FPKM foi feito para reads paied-end de RNA-Seq**. Com os reads paired-end de RNA-Seq, dois reads podem corresponder a um único fragmento ou, se um dos reads do par não mapear, um read pode corresponder a um único fragmento. A única diferença entre RPKM e FPKM é que o FPKM leva em consideração que dois reads podem ser mapeadas para um fragmento (e, portanto, não conta este fragmento duas vezes).

===================================================

TPM é muito semelhante a RPKM e FPKM. A única diferença é a ordem das operações. Veja como você calcula o TPM:

1.Divida as contagens de reads pelo comprimento de cada gene em quilobases. Isso fornece reads por quilobase (RPK).

2.Conte todos os valores RPK em uma amostra e divida esse número por 1.000.000. Este é o seu fator de escala “por milhão”.

3.Divida os valores RPK pelo fator de escala “por milhão”. Isso dá a você o TPM.

Então você vê, ao calcular o TPM, a única diferença é que você normaliza primeiro para o comprimento do gene e depois normaliza para a profundidade de sequenciamento. No entanto, os efeitos dessa diferença são bastante profundos.

Quando você usa o TPM, a soma de todos os TPMs em cada amostra é a mesma. Isso torna mais fácil comparar a proporção de reads mapeadas para um gene em cada amostra. Em contraste, com RPKM e FPKM, a soma dos reads normalizados em cada amostra pode ser diferente, e isso torna mais difícil comparar as amostras diretamente. **NÃO COMPARE GENES EM FPKM/RPKM**.


Acesse esse [ótimo video explicativo](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) da diferença causada na comparação entre FPKM, RPKM e TPM.

## Citação

https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/


# Paired IoU Test — Somente Amostras com Sal

Este diretório contém os artefatos da execução de teste **A** da avaliação por pares de IoU, restrita a amostras que incluem presença de sal.

O objetivo é verificar o desempenho dos resultados avaliados em pares neste subconjunto, excluindo amostras sem sal. Os resultados gerados aqui podem ser utilizados para comparação com outras execuções da mesma especificação ou com configurações que incluam o conjunto completo de amostras.

## Avaliação do Teste A segundo a seção 3.5 do PDF

- **Número de amostras avaliadas:** 487
Os números abaixo vêm da saída do notebook (n = 487, só imagens com sal).

1. Significância (α = 0,05)
O Wilcoxon unilateral deu p = 4,4e-13, então H0 é rejeitada.
Há evidência estatística de que M_aug supera M_base nas imagens reais de teste com sal.
2. Tamanho de efeito
A correlação bisserial por postos foi r = 0,389, que o PDF classifica como efeito moderado (0,30 ≤ |r| < 0,50), ou seja, ganho consistente.
Calculei r pela fórmula do PDF, (W+ − W−)/(W+ + W−) = (70464 − 31011)/(70464 + 31011).
3. Relevância prática

| Critério | Resultado | Status |
|---|---|---|
| Mediana(d) > 0 | +0,57 p.p. (IC95% [+0,24; +0,91]) | Atende, mas é pequena |
| Ganho de +3 a +8 p.p. | Mediana +0,57 p.p.; média +4,81 p.p.; Hodges-Lehmann +1,76 p.p. | Não atende na mediana |
| Pares favoráveis | 298/487 = 61,2% (152 desfavoráveis, 37 empates) | Atende |

A média de +4,8 p.p. está acima da faixa do PDF, mas vem de poucas imagens com ganhos grandes. O critério do PDF usa a mediana, e nela o ganho é de +0,57 p.p.

Checklist de premissas (3.4)

| Premissa | Resultado |
|---|---|
| Pares independentes (mesma imagem) | Atende, por construção |
| IoU contínuo em [0, 1] | Atende (mín. 0, máx. 0,999) |
| Não normalidade (Shapiro) | Atende (p = 5,5e-25), o que justifica o Wilcoxon em vez do t |
| Simetria de d | Não atende (skewness = +1,94) |

Sem simetria, o Wilcoxon testa postos e não a mediana. O suporte para a mediana vem do IC bootstrap, que exclui 0, e do Hodges-Lehmann.

## Veredito
H0 é rejeitada, com efeito moderado e 61% de pares favoráveis. O ganho é estatisticamente consistente, mas pequeno em escala prática.

* Pode afirmar: o enriquecimento sintético melhora o IoU de forma consistente nas imagens com sal (p < 0,05, r moderado).
* Não pode afirmar: que o ganho mediano atinge a meta de +3 a +8 p.p. nem que o resultado é confirmação operacional plena segundo o PDF.
* Desvio de escopo:
    * O PDF pede n = 800, incluindo as 313 imagens sem sal. Esta análise usa só as 487 com sal.
    * O resultado não vale como Teste A completo do protocolo.
    * O PDF define IoU = 1 para máscara e predição vazias, e 0 para falso positivo. Essas imagens podem mudar a mediana e o IQR.
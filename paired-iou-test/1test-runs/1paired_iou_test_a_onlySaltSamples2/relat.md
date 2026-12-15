
A célula selecionada (boxplot, linhas pareadas e histograma) não testa H0. Ela só mostra visualmente o que os testes das seções 4 e 5.1 avaliam.

## H0 principal (Teste A, seção 5.1)

Para cada imagem, `d = IoU(B) − IoU(A)`, com A = `iou_base` e B = `iou_augmented`.

- **H0:** Mediana(d) ≤ 0. O treino com dados sintéticos não melhora o IoU nas imagens reais de teste.
- **H1:** Mediana(d) > 0. O Cenário B tem IoU maior que o A.
- O teste é **unilateral** (`alternative="greater"`), com α = 0,05.

**Como o Wilcoxon decide:** ele ordena `|d|` dos pares com `d ≠ 0` e soma os postos dos positivos (W+ = 70464) e dos negativos (W− = 31011). Se W+ for muito maior que W−, o resultado dificilmente seria acaso sob H0.

**Resultado:** p = 4,4e-13, então H0 é rejeitada. A conclusão é que B supera A (r = 0,39, efeito moderado).

## Ressalva

O Wilcoxon só testa a mediana se `d` for aproximadamente simétrica. Aqui a assimetria é 1,94, então ele testa mais os postos do que a mediana. Por isso o notebook também mostra o IC95% da mediana, [+0,24; +0,91] p.p., que exclui 0. O ganho mediano é de só +0,57 p.p., abaixo dos 3 p.p. de referência do PDF.

## Outros H0 na seção 4

Os outros testes da seção 4 são bilaterais. Eles não são o teste principal; apoiam a escolha do método.

| Teste | H0 |
|---|---|
| t pareado | média(B−A) = 0 |
| Teste dos sinais | positivos e negativos são igualmente frequentes |
| Shapiro-Wilk | `d` é normal. Foi rejeitada (p = 5,5e-25), o que justifica usar Wilcoxon em vez do t |

## O que a célula selecionada mostra

- **Boxplot:** compara as distribuições de A e B (mediana 0,83 contra 0,87).
- **Linhas pareadas:** cada linha liga o IoU de A ao de B na mesma imagem. Subidas favorecem H1.
- **Histograma de `d`:** quanto mais massa à direita do zero (linha tracejada), mais evidência contra H0. A cauda longa à direita é a assimetria citada acima.


## Avaliação do Teste A segundo a seção 3.5 do PDF

Os números abaixo vêm da saída do notebook (n = 487, só imagens com sal).

### 1. Significância (α = 0,05)

- O Wilcoxon unilateral deu **p = 4,4e-13**, então **H0 é rejeitada**.
- Há evidência estatística de que M_aug supera M_base nas imagens reais de teste com sal.

### 2. Tamanho de efeito

- A correlação bisserial por postos foi **r = 0,389**, que o PDF classifica como **efeito moderado** (0,30 ≤ |r| < 0,50), ou seja, ganho consistente.
- Calculei r pela fórmula do PDF, (W+ − W−)/(W+ + W−) = (70464 − 31011)/(70464 + 31011).

### 3. Relevância prática

| Critério | Resultado | Status |
|---|---|---|
| Mediana(d) > 0 | +0,57 p.p. (IC95% [+0,24; +0,91]) | Atende, mas é pequena |
| Ganho de +3 a +8 p.p. | Mediana +0,57 p.p.; média +4,81 p.p.; Hodges-Lehmann +1,76 p.p. | **Não atende na mediana** |
| Pares favoráveis | 298/487 = **61,2%** (152 desfavoráveis, 37 empates) | Atende |

A média de +4,8 p.p. está acima da faixa do PDF, mas vem de poucas imagens com ganhos grandes. O critério do PDF usa a mediana, e nela o ganho é de +0,57 p.p.

### Checklist de premissas (3.4)

| Premissa | Resultado |
|---|---|
| Pares independentes (mesma imagem) | Atende, por construção |
| IoU contínuo em [0, 1] | Atende (mín. 0, máx. 0,999) |
| Não normalidade (Shapiro) | Atende (p = 5,5e-25), o que justifica o Wilcoxon em vez do t |
| Simetria de d | **Não atende** (skewness = +1,94) |

Sem simetria, o Wilcoxon testa postos e não a mediana. O suporte para a mediana vem do IC bootstrap, que exclui 0, e do Hodges-Lehmann.

### Veredito

**H0 é rejeitada, com efeito moderado e 61% de pares favoráveis. O ganho é estatisticamente consistente, mas pequeno em escala prática.**

- **Pode afirmar:** o enriquecimento sintético melhora o IoU de forma consistente nas imagens com sal (p < 0,05, r moderado).
- **Não pode afirmar:** que o ganho mediano atinge a meta de +3 a +8 p.p. nem que o resultado é confirmação operacional plena segundo o PDF.
- **Desvio de escopo:** o PDF pede n = 800, incluindo as 313 imagens sem sal. Esta análise usa só as 487 com sal.
  - O resultado não vale como Teste A completo do protocolo.
  - O PDF define IoU = 1 para máscara e predição vazias, e 0 para falso positivo. Essas imagens podem mudar a mediana e o IQR.

**Para fechar o Teste A:** refazer com as 800 imagens e a convenção de IoU do PDF. Isso exige as predições dos dois modelos, não só o CSV atual. Se quiser, posso preparar o código para isso.
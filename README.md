# Desafio.02

**Equipe:** Mariana Cristine Sousa da Silva (solo)

## Perguntas
1. Alunos com baixa pontuação final faltaram mais?
2. Quais bairros tem maior participação noc curso?
3. Quanto mais horas de estudo maior a nota?

## Principais conclusões
1 - Há mostrar que alunos com baixa pontuação realmenete faltam mais.
2 - Bairro do Vinhais tem maior numero de alunos no cusinho
3 - Quem estuda mais tira nota maior. A nota média é 61,7 para quem estuda mais e 51,7 para quem estuda menos, cerca de 10 pontos de diferença. O teste confirma (valor-p < 0

## Arquivos
- `Desafio_2.ipynb`: notebook com a análise completa
- `cursinho_notas - cursinho_notas.csv`: base original, sem alterações
- `base_limpa.csv`: base depois da limpeza
- `requirements.txt`: bibliotecas necessárias para rodar o notebook
  
### Interpretação: o valor-p ficou muito abaixo de 0,05 (menor que 0,0001). Se estudar mais não fizesse diferença, seria muito improvável ver uma diferença desse tamanho só por acaso. Por isso rejeitamos H0: nos dados, quem estuda mais tem nota média cerca de 10 pontos maior (61,7 contra 51,7).

### Resultado inesperado? : As faltas pesam pouco. Cada falta a mais tira só cerca de 1 ponto, e o gráfico de faltas engana: a barra de 0 faltas, que parece muito alta, tem só 3 alunos.

### Limite: os dados mostram associação, não causa. Pode haver outros fatores ligados a estudar mais, como ter mais base ou mais motivação, que não estão na base. Além disso, alguns alunos ficaram de fora por falta de horas ou de nota.

### Reflexão
### O que ficou mais fácil em Python do que em uma planilha?: O que ficou mais fácil em Python: padronizar categorias e datas de uma vez só, explorar a base de dados com filtros além da validação de dados do google colab.


# CallMeMaybe: quais operadores são ineficientes?

Análise de registros de chamadas de um serviço de telefonia virtual para ajudar supervisores a identificar operadores que precisam de acompanhamento. Projeto do bootcamp de Análise de Dados da TripleTen.

**Dashboard:** [abrir no Tableau Public](https://public.tableau.com/views/DashboardCallMeMaybe_17965911984630/Dashboard) · **Apresentação:** [PDF](apresentacao/apresentacao_callmemaybe.pdf)

## Principais resultados
- **291** dos **707** operadores avaliados (**41%**) atendem pelo menos um critério de ineficiência.
- **76** operadores atendem dois ou três critérios e são a prioridade.
- **53%** das chamadas recebidas foram perdidas, e **99%** das perdidas não têm operador registrado.
- A taxa de perdidas é de **59,7%** nos fins de semana, contra **51,9%** nos dias úteis.

## Arquivos
- `callmemaybe_operadores_ineficientes.ipynb`: análise completa.
- `decomposicao_do_problema.ipynb`: planejamento da análise.
- `apresentacao/`: apresentação em PDF.

## Dados
| Arquivo | Conteúdo |
|---|---|
| `telecom_dataset_new.csv` | 53.902 linhas de estatísticas diárias de chamadas, de 02/08 a 28/11/2019 |
| `telecom_clients.csv` | 732 clientes, com plano tarifário e data de registro |

## Metodologia
1. **Tratamento:** remoção de 4.900 duplicatas e de 362 linhas com nulos problemáticos, além de ajuste de tipos.
2. **KPIs por operador:** taxa de recebidas perdidas, espera média, chamadas ativas por dia e proporção de saídas internas.
3. **Classificação:** é ineficiente quem tem taxa de perdidas ou espera acima do percentil 75, ou chamadas ativas por dia abaixo do percentil 25. Volume mínimo de 10 chamadas recebidas para perdidas e espera, ou 7 dias de registro para chamadas ativas.
4. **Testes:** teste z de proporções, correlação de Spearman e qui-quadrado, com α = 5%.

## Resultados
![Operadores por número de critérios atendidos](images/operadores_por_criterios.png)

| Critério | Limite | Operadores marcados |
|---|---|---|
| Taxa de perdidas | acima de 1,65% | 112 |
| Espera média | acima de 20,5 s | 112 |
| Chamadas ativas por dia | abaixo de 3,02 | 150 |

Um operador pode atender mais de um critério.

| Hipótese | Resultado | Leitura |
|---|---|---|
| Perde-se mais nos fins de semana | z = 23,6; p < 0,001 | Confirmada |
| Mais chamadas recebidas, maior espera | ρ = -0,22; p < 0,001 | Não confirmada |
| Mais saídas internas, menos externas | ρ = -0,36; p < 0,001 | Confirmada |
| Maior espera, menos chamadas ativas | ρ = -0,22; p < 0,001 | Confirmada, mas fraca |
| Ineficiência associada ao plano tarifário | qui² = 5,31; p = 0,07 | Sem evidência |

## Conclusão
- Ordenar os operadores pelo número de critérios atendidos e acompanhar primeiro os 76 com dois ou três.
- Revisar o dimensionamento e a escala, sobretudo nos fins de semana.
- Considerar se o operador atua em chamadas internas ou externas ao avaliar o volume.

## Limitações
- Os limites são relativos (percentis) e a regra de "um critério basta" gera uma lista ampla.
- A taxa de perdidas por operador não alcança as chamadas sem operador registrado.
- Os dados cobrem cerca de 4 meses.

## Próximos passos
Testar outros limites de ineficiência e acompanhar os operadores priorizados em um novo período.

## Tecnologias
Python · pandas · NumPy · Matplotlib · SciPy · Tableau Public · Jupyter Notebook

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook callmemaybe_operadores_ineficientes.ipynb
```

Execute os comandos na pasta raiz do repositório, onde também devem ficar os dois arquivos `telecom_*.csv`.

## Autor
**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)

# Estudos de Python

Notebooks e bases de dados que usei para praticar análise de dados com Pandas, no curso **Python Impressionador**, da Hashtag Treinamentos. É um caderno de exercícios, não um projeto pronto. Os projetos ficam na lista no fim da página.

## O que tem aqui

| Arquivo | O que é |
|---|---|
| `Analise-Inicial.ipynb` | Análise das exportações do Brasil para a França: valor por ano, produtos mais exportados e cidades que mais exportaram em 2020 |
| `18.13 Exercícios Pandas.ipynb` | Exercício do curso sobre uma empresa de serviços: folha salarial, faturamento, contratos por área e ticket médio |
| `exportacoes_franca.csv` | Base das exportações (cerca de 34 MB), usada na primeira análise |
| `CadastroClientes.csv` e `BaseServiçosPrestados.xlsx` | Bases usadas no exercício |

O que pratiquei: ler CSV e Excel, filtrar, agrupar, ordenar, juntar tabelas e fazer gráficos simples.

## Como abrir

```bash
git clone https://github.com/niromurilo/estudos-python.git
cd estudos-python
python -m venv .venv
.venv\Scripts\activate        # no Linux ou macOS: source .venv/bin/activate
pip install pandas openpyxl matplotlib jupyter
jupyter notebook
```

Também dá para ver os notebooks, com os resultados, direto no GitHub.

## Limites

- `Analise-Inicial.ipynb` roda do começo ao fim com os arquivos daqui.
- `18.13 Exercícios Pandas.ipynb` **não roda de novo**: falta a base `CadastroFuncionarios.csv`. Os resultados salvos no notebook continuam visíveis.

## Progresso no curso

Última atualização: dezembro de 2026.

| Nível | Módulos concluídos |
|---|---|
| Fundamentos | 13 de 13 |
| Básico | 6 de 6 |
| Intermediário | 6 de 10 |
| Avançado | 1 de 9 |
| Impressionador | 1 de 10 |

## Projetos

- [enem-agent](https://github.com/niromurilo/enem-agent): simulado do ENEM com questões oficiais, correção pelo gabarito e geração de questões com IA revisada por uma pessoa.
- [pascom-live-manager](https://github.com/niromurilo/pascom-live-manager): prepara os arquivos de transmissões de missa para o OBS Studio.
- [api-contatos-fastapi](https://github.com/niromurilo/api-contatos-fastapi): API REST com FastAPI, validação e testes.

## Licença

[MIT](LICENSE)

Autor: Murilo (Niro) Santos · [LinkedIn](https://www.linkedin.com/in/murilo-niro/)

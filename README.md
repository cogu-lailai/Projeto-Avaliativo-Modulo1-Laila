# Transparência no Cartão Corporativo do Governo Federal (2025)

**Autor(a):** Laila Queiroz · **Turma:** T9 · **Módulo 1:** Análise de Dados com Python

## 1. O problema

Este projeto analisa os gastos realizados com o Cartão de Pagamento do Governo Federal durante 2025. O objetivo é organizar os arquivos mensais publicados no Portal da Transparência e responder perguntas sobre quem gastou, quanto gastou, quem recebeu e qual parte dos valores aparece como sigilosa ou sem favorecido identificado.

A análise usa os 12 arquivos mensais fornecidos para a atividade, com **160.799 transações** e valor total de **R$ 122.252.502,30**.

## 2. Tecnologias e técnicas

| Tecnologia | Para que foi usada |
|---|---|
| Python | Executar os scripts e organizar as etapas do projeto. |
| pandas | Apoiar a leitura e o tratamento de dados tabulares. |
| MySQL | Armazenar os dados em tabelas relacionadas. |
| SQL | Consultar, agrupar e resumir as transações. |
| matplotlib | Criar e salvar os gráficos em PNG. |
| seaborn | Aplicar um estilo visual aos gráficos do notebook. |
| Jupyter Notebook | Organizar as consultas, gráficos e conclusões. |
| Git e GitHub | Registrar as etapas e guardar o projeto. |

## 3. Arquitetura do pipeline

O projeto segue a Arquitetura Medallion:

- **Raw:** recebe os 12 CSVs sem alterar o conteúdo original. Os campos ficam como texto para preservar os dados de origem.
- **Silver:** organiza os dados em quatro tabelas relacionadas, converte valores para números e datas para o tipo DATE e trata os códigos especiais de favorecido.
- **Gold:** reúne consultas, indicadores, gráficos e resumos para apoiar a análise.

O caminho é: Google Drive → arquivos CSV → tabela `raw_cpgf` → tabelas Silver → consultas e resumos Gold.

## 4. Diagrama Entidade-Relacionamento (DER)

![DER da camada Silver](docs/DER.png)

As quatro tabelas da camada Silver são:

- `silver_orgao`: guarda os órgãos e seus órgãos superiores. A chave primária (PK) é `cod_orgao`.
- `silver_unidade_gestora`: guarda as unidades gestoras. A PK é `cod_ug` e `cod_orgao` é chave estrangeira (FK) para `silver_orgao`.
- `silver_favorecido`: guarda empresas e pessoas que receberam pagamentos. A PK é `cod_favorecido`.
- `silver_transacao`: guarda cada transação. A PK é `id_transacao`; `cod_ug` liga a transação à unidade gestora e `cod_favorecido` liga ao favorecido. O favorecido pode ficar vazio quando não existe identificação disponível.

Um órgão pode ter várias unidades gestoras (1:N). Uma unidade gestora pode realizar várias transações (1:N). Um favorecido pode aparecer em várias transações (1:N). A relação entre órgão e favorecido é N:N: um órgão pode pagar vários favorecidos e um favorecido pode receber de vários órgãos. A tabela `silver_transacao` resolve essa relação.

## 5. Como executar

Os comandos abaixo são para PowerShell no Windows. Execute-os dentro da pasta principal do projeto.

1. Confira se Python, Git e MySQL estão instalados.
2. Crie e ative o ambiente virtual:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

3. Instale as bibliotecas:

```powershell
python -m pip install -r requirements.txt
```

4. Crie o arquivo `.env` a partir do modelo e informe a senha local do MySQL:

```powershell
copy .env.example .env
```

5. No MySQL Workbench, abra e execute `sql/0_criar_banco.sql`.
6. Teste a configuração e execute o pipeline:

```powershell
python scripts/0_testar_ambiente.py
python scripts/1_extrair.py
python scripts/2_transformar.py
```

7. Abra `notebooks/3_analise.ipynb`, selecione o ambiente `.venv` como kernel e execute as células de cima para baixo.

**Importante:** não envie `.env`, `.venv/`, `data/`, arquivos `.csv` ou `.zip` para o GitHub. O `.gitignore` do projeto já foi preparado para ignorar esses arquivos. O arquivo `.env` contém a senha do banco e deve ficar somente no computador.

## 6. Principais insights

Os valores abaixo foram calculados a partir dos 12 CSVs fornecidos para a atividade.

### 1. O gasto aumentou ao longo do ano

O quarto trimestre concentrou **R$ 43,79 milhões**, enquanto o primeiro trimestre somou **R$ 17,41 milhões**.

![Gasto por trimestre](graficos/p01_gasto_trimestre.png)

### 2. A Polícia Federal foi o órgão com maior gasto

A Polícia Federal registrou **R$ 33,44 milhões** em 31.819 transações.

![Dez órgãos com maior gasto](graficos/p04_top10_orgaos.png)

### 3. Mais da metade do valor não tem favorecido identificado diretamente

Os destinos não identificados somaram **R$ 66,79 milhões**, cerca de **54,6%** do total. Essa categoria inclui registros sem favorecido, como saques e transações sigilosas.

![Tipo de favorecido](graficos/p07_tipo_favorecido.png)

### 4. O gasto sigiloso representa uma parte relevante do total

As transações sigilosas somaram **R$ 50,60 milhões**, aproximadamente **41,4%** do valor analisado.

![Gasto sigiloso](graficos/p13_gasto_sigiloso.png)

### 5. A participação do sigilo muda durante o ano

O percentual sigiloso variou de **33,2% em janeiro** a **48,3% em abril**.

![Gasto sigiloso por mês](graficos/p14_sigilo_mensal.png)

## 7. Transparência: o que dá e o que não dá para fiscalizar

A base permite acompanhar valores, órgãos, unidades gestoras e parte dos favorecidos. Porém, as transações sigilosas não apresentam data da compra, favorecido ou portador na camada Silver. Somando sigilo, saques e registros sem favorecido, são **R$ 66,79 milhões**, aproximadamente **54,6%** do total, sem identificação direta do recebedor na consulta. Por isso, a base ajuda a observar padrões gerais, mas não permite fiscalizar individualmente todos os pagamentos.

## 8. Limitações e melhorias futuras

- A base não apresenta os detalhes das transações classificadas como sigilosas.
- Em alguns registros, o favorecido é uma intermediadora de pagamento, e não necessariamente o fornecedor final.
- Valores altos ou repetidos são sinais para conferir, mas não provam irregularidade.
- Uma melhoria seria integrar notas fiscais, comprovantes e justificativas das despesas, respeitando as regras de sigilo e proteção de dados.
- Também seria útil atualizar os dados periodicamente e comparar diferentes anos.

## 9. Fonte dos dados e pesquisa complementar

- Dados: Portal da Transparência — Cartão de Pagamento do Governo Federal, arquivos mensais de 2025 fornecidos pela turma.
- Pesquisa sobre a Pagar.me: [Documentação oficial do PagBank/Pagar.me](https://developer.pagbank.com.br/docs/pagar-me) e [visão geral da Pagar.me](https://docs.pagar.me/docs/overview-principal).

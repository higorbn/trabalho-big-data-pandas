# 1. Importar a biblioteca python
import pandas as pd
from io import StringIO


# 2. Criação do arquivo
dados_csv = StringIO("""Nome,Idade,Cidade
Ana,22,Sao Paulo
Carlos,30,Rio de Janeiro
Mariana,25,Curitiba
Joao,28,Sao Paulo
Pedro,35,Belo Horizonte
Lucas,19,Curitiba
Beatriz,27,Rio de Janeiro
Fernanda,24,Sao Paulo
""")


# 3. Leitura do arquivo
df = pd.read_csv(dados_csv)

print("=DADOS ORIGINAIS=")
print(df)


# 4. Criação de sub conjunto selecionando colunas
subconjunto_colunas = df[["Nome", "Cidade"]]

print("\n===== SUBCONJUNTO: NOME E CIDADE =====")
print(subconjunto_colunas)


# 5. Criação de sub conjunto utilizando filtro
subconjunto_idade = df[df["Idade"] > 25]

print("\n===== PESSOAS COM IDADE SUPERIOR A 25 ANOS =====")
print(subconjunto_idade)


# 6. Configuração do número maximo de linha exibidas
pd.set_option("display.max_rows", 5)

print("\n===== VISUALIZAÇÃO COM LIMITE DE 5 LINHAS =====")
print(df)


# 7. Restauração da configuração padrão
pd.reset_option("display.max_rows")

print("\n===== CONFIGURAÇÃO PADRÃO RESTAURADA =====")
print(df)

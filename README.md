# Data-by-Chunks
Dealing with a large scale data base, working on it by bits.
I started with a data base realtaed to climate variations in Brazil. 
The data base was found in kaggel and its body contains 27 coluns with information captured hour pero hour of the 
atmospheric conditions in an specific location in Brazil.
Upon this data a model is contstructed in order to relate factors as humidity and wind speed with atmosprheric conditions.

#Select and download the data

# create the kit and read as a DataFrame

C/
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.metrics import r2_score
from sklearn.linear_model import LinearRegression

df = pd.read_csv("central_west.csv")
df

A/
DF with Colum names:
index,	Data,	Hora,	PRECIPITAÇÃO_TOTAL(mm),	PRESSAO_ATMOSFERICA_HORARIA(mB),	PRESSÃO_ATMOSFERICA_MAX(mB),	PRESSÃO_ATMOSFERICA_MIN(mB),	RADIACAO_GLOBAL(Kj/m²)	TEMPERATURA_DO_AR(°C)	TEMPERATURA_DO_PONTO_DE_ORVALHO(°C)	...	VENTO_DIREÇÃO_HORARIA_(gr) (° (gr))	VENTO_RAJADA_MAX(m/s)	VENTO_VELOCIDADE HORARIA (m/s)	region	state	station	station_code	latitude	longitude	height
Colum types
dtypes: float64(15), int64(6), object(6)
memory usage: 211.1+ KB

# learn about your file usin a chunk (amostra)

C/
amostra = pd.read_csv("central_west.csv", nrows=1000)
amostra.info()
amostra.head()


A/
  <class 'pandas.core.frame.DataFrame'>
  RangeIndex: 1000 entries, 0 to 999
  Data columns (total 27 columns):

# Process a part of the model and compare two variables

C/
from sklearn.linear_model import SGDRegressor
import numpy as np

model = SGDRegressor()
amostra_iteravel = pd.read_csv("central_west.csv", chunksize=1000)

for amostra in amostra_iteravel:
    X = amostra[["PRECIPITAÇÃO_TOTAL(mm)"]].values
    y = amostra [["PRESSAO_ATMOSFERICA_HORARIA(mB)"]].values
model.partial_fit(X,y)

A/


# average score of each chunk 

C/ 
total_soma = 0
total_elementos= 0

amostra_iteravel = pd.read_csv("central_west.csv", chunksize=1000)

for amostra in amostra_iteravel:
    total_elementos += len(amostra)
    total_soma += amostra["VENTO_VELOCIDADE HORARIA (m/s)"].sum()

    print("mini média de cada amostra", amostra["VENTO_VELOCIDADE HORARIA (m/s)"].sum()/len(amostra))

media = total_soma / total_elementos
print ("resultado", media)

A/
mini média de cada amostra -138.0886
mini média de cada amostra 1.8722
mini média de cada amostra 1.606
mini média de cada amostra 1.9707000000000001
mini média de cada amostra 1.949
mini média de cada amostra 2.2625
mini média de cada amostra 2.2399
mini média de cada amostra 2.3045999999999998
mini média de cada amostra 1.6853000000000002
mini média de cada amostra 2.0079000000000002
mini média de cada amostra -5608.468
mini média de cada amostra -128.9323
mini média de cada amostra 0.9977999999999999
mini média de cada amostra 1.062
mini média de cada amostra 1.6473000000000002
mini média de cada amostra 1.4826
mini média de cada amostra 1.6736
mini média de cada amostra 1.3182
mini média de cada amostra 1.0742
mini média de cada amostra 0.8686
mini média de cada amostra 0.8803
mini média de cada amostra 1.1235
mini média de cada amostra -138.8893
mini média de cada amostra 1.4742
mini média de cada amostra 0.7407
...
mini média de cada amostra -247.2383
mini média de cada amostra -407.8827
mini média de cada amostra -81.1
resultado -1408.0839189664543

# SGDRegressor applied to the first chunk

C/
from sklearn.linear_model import SGDRegressor
import numpy as np

model = SGDRegressor()
amostra_iteravel = pd.read_csv("central_west.csv", chunksize=1000)

#Create a model using two variables:
    X = amostra[["PRECIPITAÇÃO_TOTAL(mm)"]].values
    y = amostra [["PRESSAO_ATMOSFERICA_HORARIA(mB)"]].values
model.partial_fit(X,y)

A/
fit_intercept : True
max_iter    :1000
learning_rate : invscaling
validation_fraction : 0.1
n_iter_no_change : 5

# Linear Regression applied to the first chunk

C/
modelo = LinearRegression()

modelo.fit(X,y)

print ("intercepto:", modelo.intercept_)
print ("coeficiente angular:", modelo.coef_[0])

A/
intercepto: [898.89564522]
coeficiente angular: [1.08989821]

# First tryout of a previson model based in these variables

C/
#previsões
y_pred = modelo.predict(X)

#compara
resultado = pd.DataFrame({
    "PRECIPITAÇÃO total": X["PRECIPITAÇÃO_TOTAL(mm)"],
      "pressão atmosférica": y,
      "PRESSAO_ATMOSFERICA_HORARIA(mB)": X["PRESSAO_ATMOSFERICA_HORARIA(mB)"]
      })


A/
IndexError                                Traceback (most recent call last)
Cell In[20], line 6
      2 y_pred = modelo.predict(X)
      4 #compara
      5 resultado = pd.DataFrame({
----> 6     "PRECIPITAÇÃO total": X["PRECIPITAÇÃO_TOTAL(mm)"],
      7       "pressão atmosférica": y,
      8       "PRESSAO_ATMOSFERICA_HORARIA(mB)": X["PRESSAO_ATMOSFERICA_HORARIA(mB)"]
      9       })

IndexError: only integers, slices (`:`), ellipsis (`...`), numpy.newaxis (`None`) and integer or boolean arrays are valid indices

*So now I learn that these model may only be used with non-decimal numbers
# From this previous part of the description:
-----dtypes: float64(15), int64(6), object(6)
We had learned that some values are float64(numbers inlcuding decimals) and others int64(numbers that have no decimals). 
Values float64 can not be used with this model (apparently)

# change the choosen variables or look for another model?





# suppress first errors






#uponthis data 

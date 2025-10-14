# Data-by-Chunks
Dealing with a large scale data base, working on it by bits.
I started with a data base realtaed to climate variations in Brazil. 
The data base was found in kaggel and its body contains 27 coluns with information captured hour pero hour of the 
atmospheric conditions in an specific location in Brazil.
Upon this data a model is contstructed in order to relate factors as humidity and wind speed with atmosprheric conditions.

#Select and download the data

# create the kit and read as a DataFrame

import pandas as pd
import matplotlib.pyplot as plt
from sklearn.metrics import r2_score
from sklearn.linear_model import LinearRegression

df = pd.read_csv("central_west.csv")
df

A/
Colum names
index,	Data,	Hora,	PRECIPITAÇÃO_TOTAL(mm),	PRESSAO_ATMOSFERICA_HORARIA(mB),	PRESSÃO_ATMOSFERICA_MAX(mB),	PRESSÃO_ATMOSFERICA_MIN(mB),	RADIACAO_GLOBAL(Kj/m²)	TEMPERATURA_DO_AR(°C)	TEMPERATURA_DO_PONTO_DE_ORVALHO(°C)	...	VENTO_DIREÇÃO_HORARIA_(gr) (° (gr))	VENTO_RAJADA_MAX(m/s)	VENTO_VELOCIDADE HORARIA (m/s)	region	state	station	station_code	latitude	longitude	height
Colum types
dtypes: float64(15), int64(6), object(6)
memory usage: 211.1+ KB

# learn about your file usin a chunk (amostra)

amostra = pd.read_csv("central_west.csv", nrows=1000)
amostra.info()
amostra.head()

A/
  <class 'pandas.core.frame.DataFrame'>
  RangeIndex: 1000 entries, 0 to 999
  Data columns (total 27 columns):


# suppress first errors




#uponthis data 

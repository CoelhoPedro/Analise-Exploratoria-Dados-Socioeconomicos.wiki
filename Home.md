Esta é a documentação oficial do projeto, com as perguntas de negócio e as respostas que obtivemos com as nossas análises.

Fonte dos dados: https://data.world/laurel/world-happiness-report-data

Basicamente, queremos descobrir a relação entre as variáveis. Por isso, vamos criar um mapa de correlação para nos ajudar a ter uma visão geral.

![MapadeCorrelacao](https://user-images.githubusercontent.com/29600498/226112880-80b8f2bc-4da1-4435-a52c-5ba2b3cb5c52.png)

Agora, vamos às perguntas de negócio a serem respondidas.

Pergunta 1: O aumento do PIB per capita de um país afeta positivamente a expectativa de vida dos cidadãos ao nascer? Qual a correlação entre essas duas variáveis?

![grafico1](https://user-images.githubusercontent.com/29600498/226113068-ef6d3a76-aad3-4d2b-ad0b-64d7513b5d0b.png)

Coeficiente de correlação com o método de Pearson: 0.84

O resultado da correlação é bem alto, portanto as variáveis possuem uma forte correlação positiva

Pergunta 2: Existe uma correlação entre a escala de vida e a conscientização do público em geral sobre a corrupção nos negócios e no governo? Qual a correlação entre essas duas variáveis?

![grafico2](https://user-images.githubusercontent.com/29600498/226113105-5dd285c4-60f4-4619-845f-17f8ef004e08.png)

Coeficiente de correlação com o método de Pearson: -0.42

Vemos que a escada da vida e a conscientização do público sobre a corrupção possuem uma fraca correlação negativa

Pergunta 3: O aumento na escala de vida tem algum efeito na média de felicidade entre o público em geral? Qual a correlação entre essas duas variáveis?

![grafico3](https://user-images.githubusercontent.com/29600498/226113188-f4b8e122-9c41-472f-90f8-390cd40bc109.png)

Coeficiente de correlação com o método de Pearson: 0.52

Vemos que a escada da vida e a felicidade média geral possuem uma correlação positiva moderada

Pergunta 4: O país com o menor índice de suporte social tem maior percepção de corrupção em relação às empresas e ao governo no país?

Vamos checar o país com o menor índice de suporte social

![indicesocial](https://user-images.githubusercontent.com/29600498/226113262-8001f7e5-ca78-4c3e-a6d3-acaf90a33232.png)

O país com o menor índice de suporte racial é a República da África Central

A República da África Central não é o país com a maior percepção de corrupção. Na verdade, de 166 países, ele esta na posição número 54. Isso pode ser averiguado vendo a correlação entre o índice de suporte racial e a percepção de corrupção.

![grafico4](https://user-images.githubusercontent.com/29600498/226113326-bcf78ca8-1c7b-4697-b60e-b93bc69dea9f.png)

Coeficiente de correlação com o método de Pearson: -0.21

Conforme esperávamos, o suporte social e a percepção de corrupção possuem uma fraca correlação negativa, o que explica a situação da República da África Central em relação a essas duas variáveis

Pergunta 5: Pessoas generosas são mais felizes?

![grafico5](https://user-images.githubusercontent.com/29600498/226113389-c36461f2-fe39-4efb-9156-63b2ffae35bf.png)

Coeficiente de correlação com o método de Pearson: 0.35

Portanto, a generosidade possui uma correlação positiva fraca com a felicidade
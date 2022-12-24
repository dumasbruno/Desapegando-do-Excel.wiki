# Desapegando do Excel

Olá pessoal!

- A ideia deste repositório é compartilhar alguns códigos que estão me ajudando a desapegar do Excel, espero que te ajude também! 

- São mais de 15 anos de Curso Técnico, Gradução e Mestrado em Meteorologia e mais de 10 anos trabalhando com Meteorologia Operacional, então dá pra imaginar a quantidade de planilhas de Excel que já precisei elaborar e alimentar.

- Começo hoje com a manipulação dos dados das estações automáticas de superfície do Instituto Nacional de Meteorologia (INMET).

## Vossa Excelência, o dado observado!
- Na Meteorologia, **extrair informações dos dados observados é fundamental na interpretação das condições de tempo presente** e na **validação de modelos de previsão do tempo** de curto, médio e longo prazo. 

- Além é claro da construção de um banco de dados meteorológicos que nos permita **conhecer as características do clima de uma região** (falarei mais de tempo e clima no próximo texto, sobre visualização e interpretação dos dados).

- O site do INMET permite o download dos dados históricos de suas estações automáticas de 2000 até o ano presente (https://portal.inmet.gov.br/dadoshistoricos). 
O link das pastas zipadas com os dados de cada ano é do tipo "dadoshistoricos/'ano'.zip", assim, o primeiro passo neste código é importar os módulos _os_ e _zipfile_ para **criar um diretório e baixar estes arquivos* e *extrair os arquivos zipados**

      import os                     
      import zipfile                

      os.mkdir('dados_brutos')
      os.chdir('dados_brutos')

- Para melhorar o código, usei alguns loops e f-strings:

      #definindo o periodo dos dados
      #nesse caso, dados entre 2000 e 2022
      periodo = []
      for ano in range (2000, 2023):
        periodo.append(ano)
 
      for i in periodo:
        arquivo = [f'https://portal.inmet.gov.br/uploads/dadoshistoricos/{i}.zip']
        for i,j in zip(periodo, arquivo):
          download = os.system(f'wget -o {i}.zip {j}')

- Neste caso, o comando _wget -o_ baixa os arquivos .zip e os nomeia de acordo com a _f-string_ de j. A seguir, **os arquivos zipados são extraídos e os zips são deletados**:

      for i in periodo[1:-3]:
        zipfile.ZipFile(f'/content/dados_brutos/{i}.zip').extractall('/content/dados_brutos')
        os.remove(f'/content/dados_brutos/{i}.zip')

- Sim, você notou que a lista "periodo" está **recortada entre os elementos 1 e -3**. Manipular dados (e programar) é criar algoritmos que **resolvam os problemas que aparecem pelo caminho.** Neste caso, os arquivos entre 2001 e 2018 são obtidos diretamente, sem qualquer problema.

- Para 2019 em diante, é preciso fazer uma pequena alteração no código, já que a pasta extraída do site do INMET contém uma nova pasta com o nome do ano, e aí é que realmente se encontram os dados:

      for i in periodo[-3:]:
        zipfile.ZipFile(f'/content/dados_brutos/{i}.zip').extractall(f'/content/dados_brutos/{i}')
        os.remove(f'/content/dados_brutos/{i}.zip')

- **Feito!** Depois destes passos, a pasta dados_brutos conterá várias pastas com os dados de cada ano para as estações disponíveis.

![image](https://user-images.githubusercontent.com/106009031/209413590-7c075ca1-0439-42fd-94fb-305969c37a8e.png)

- Vamos agora a parte divertida: **concatenar e preparar o dataframe!**

## Concatenando os dados em um único dataframe #pandas


ds = None
for i in periodo[1:19]:
  if ds is None:
    ds = pd.read_csv(f'/content/dados_brutos/{i}/INMET_N_AM_A101_MANAUS_01-01-{i}_A_31-12-{i}.CSV', sep =';', 
                            thousands = '.', decimal = ',', skiprows=[0,1,2,3,4,5,6,7], 
                            encoding='latin-1', index_col=None)
  else:
    ds = pd.concat([ds, pd.read_csv(f'/content/dados_brutos/{i}/INMET_N_AM_A101_MANAUS_01-01-{i}_A_31-12-{i}.CSV', sep =';', 
                            thousands = '.', decimal = ',', skiprows=[0,1,2,3,4,5,6,7], 
                            encoding='latin-1', index_col=None)])
ds = ds.drop(['PRESSÃO ATMOSFERICA MAX.NA HORA ANT. (AUT) (mB)', 'PRESSÃO ATMOSFERICA MIN. NA HORA ANT. (AUT) (mB)',
          'TEMPERATURA ORVALHO MAX. NA HORA ANT. (AUT) (°C)', 'TEMPERATURA ORVALHO MIN. NA HORA ANT. (AUT) (°C)', 'UMIDADE REL. MAX. NA HORA ANT. (AUT) (%)', 
          'UMIDADE REL. MIN. NA HORA ANT. (AUT) (%)', 'Unnamed: 19'], axis=1)

ds.columns = ['Data', 'HoraZ', 'Chuva', 'P', 'Rad', 'TempC', 'TempOrvC', 'TempMaxC',	'TempMinC', 'UR', 'Dir', 'Rajadas', 'Vento']
ds['Data'] = pd.to_datetime(ds['Data'], dayfirst=True)
ds.head()

## Variáveis meteorológicas disponíveis - INMET

Ainda tenho muuuuuito a aprender, então qualquer sugestão é muito bem-vinda.

A manipulação dos dados das estações do INMET ficará para a próxima!


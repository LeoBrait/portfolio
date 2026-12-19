# Portfolio de Ciência de Dados
Portfolio desenvolvido por Leonardo Brait, com objetivos de apresentar produtos
autorais para seleção de bolsista para o projeto KISANGA-Q e GE-TERRAS QUILOMBOLAS

## Análises baseadas em bancos de dados públicos.
Já trabalhei com dados públicos de metagenomas microbianos em escala global. A
partir das bases de dados MG-RAST e NCBI, colaborei no desenvolvimento de dois
artigos científicos publicados. 

O primeiro artigo está publicado na Science of the Total Environment, no qual analisamos
a diferença entre as comunidades microbianas de aquíferos pelo planeta e identificamos que essa diversidade é influenciada pela paisagem, mais do que por proximidade geográfica. 

A seguir, um dos gráficos que auxiliei a elaborar para o artigo, e que ilustra a diferença entre comunidades microbianas em classes diferentes de aquíferos:  

![](https://github.com/MeirellesLab/aquifer_metagenomes/blob/master/outputs/Figures/abundant_phyla.svg)

Neste trabalho utilizamos os pacotes de geoprocessamento do R:
- geosphere(1.514)
- psych(2.2.9)
- raster(3.63)

Isto aliado às bases de dados:
- LUH2 (Land Use Harmonization 2) para solos
- WorldClim 2.1 para clima
- SoilGrids para solos

O repositório do código utilizado para análise está disponível no GitHub:
https://github.com/MeirellesLab/aquifer_metagenomes/tree/master

Em um segundo artigo, publicado na Microbial Ecology, expandimos nossa base de dados públicos e incluimos 9 ecossistemas para avaliarmos os padrões de estrutura microbiana no planeta com atenção especial para táxons recém descobertos.
Nossa principal análise geoespacial foi a avaliação da diversidade e abundância destes novos grupos em relação à latitude e longitude, utilizando mogelod aditivos generalizados (GAMs), ilustrado no gráfico a seguir que ajudei a construir:  

![](https://github.com/MeirellesLab/CPR_and_DPANN_global_overview_paper/blob/main/results/figures/panel_2_edited.svg)

Os repositórios dos códigos utilizados para curadoria e análise dos dados que compuseram este estudo está disponível no GitHub:
- https://github.com/MeirellesLab/metagenomic_public_database
- https://github.com/MeirellesLab/CPR_and_DPANN_global_overview_paper/tree/main  
obs: o segundo repositório foi re-upado, então não estão presentes os meus commits, mas meu nome pode ser verificado na autoria dos códigos.



## Análises com dados primários
Além de análises com dados públicos, também realizei análises com dados primários coletados em campo. Em um estudo de biomonitoramento e avaliação de integridade ambiental de riachos em uma comunidade quilombola na Bahia, compus a equipe do Laboratório de Entomologia Aquática (Leaq) da UFBA. 
Auxiliei no contato com a comunidade quilombola, coleta dos macroinvertebrados bentônicos, análise dos dados a partir de índices bióticos e multivariados, e na comunicação dos resultados com a comunidade. O estudo deu resultado a uma dissertação de mestrado, com dois capítulos e que serão publicados em artigos científicos.

O principal resultado do capítulo 1 foi que os métodos testados para coleta de macroinvertebrados bentônicos em riachos de pequeno porte não apresentaram diferenças significativas entre si, o que tem o resultado prático de baratear o custo de monitoramento ambiental em comunidades quilombolas. O gráfico que fiz a seguir sustenta esta conclusão:  
![](https://github.com/LeoBrait/macroinvertebrates_bocaina_2/blob/main/figuras/cap1/comparacao_redes/nmds_familias_bray_Editado.png)

Já para o capítulo 2, construímos um índice multimétrico, a partir do rebalanceamento de índices bióticos já existentes, que apresentou boa capacidade de discriminação entre riachos com diferentes níveis de integridade ambiental. O gráfico que fiz a seguir ilustra a diferença entre os riachos avaliados:
![](https://github.com/LeoBrait/macroinvertebrates_bocaina_2/blob/main/figuras/cap2/indice_multimetrico/indice_bocaina/indice_bocaina_imaturos_piata.png)






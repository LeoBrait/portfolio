# Portfólio de ciências de dados e ambientais
Portfolio desenvolvido por Leonardo Brait, com o objetivo de apresentar produtos
autorais para seleção de bolsista para o projeto KISANGA-Q e GE-TERRAS QUILOMBOLAS

## Análises baseadas em bancos de dados públicos.
Já trabalhei com dados públicos de metagenomas microbianos em escala global. A
partir das bases de dados MG-RAST e NCBI, colaborei no desenvolvimento de dois
artigos científicos publicados. 

O primeiro artigo está publicado na Science of the Total Environment (https://doi.org/10.1016/j.scitotenv.2022.160822), no qual analisamos a diferença entre as comunidades microbianas de aquíferos pelo planeta e identificamos que essa diversidade é influenciada pela paisagem, mais do que por proximidade geográfica. Neste trabalho fiz diretamente a limpeza dos dados, análises estatísticas univariadas e multivariadas, e também acompanhei a realização das análises geoespaciais.

A seguir, um dos gráficos que auxiliei a elaborar para o artigo, e que ilustra a diferença entre comunidades microbianas entre diferentes classes de aquíferos:  

![](https://github.com/MeirellesLab/aquifer_metagenomes/blob/master/outputs/Figures/abundant_phyla.svg)

Neste trabalho utilizamos os pacotes de geoprocessamento do R:
- geosphere(1.514)
- raster(3.63)

Isto aliado às bases de dados:
- LUH2 (Land Use Harmonization 2) para uso e cobertura da terra.
- WorldClim 2.1 para clima
- SoilGrids para propriedades dos solos.

A criação e manutenção do repositório do projeto é de minha autoria e está disponível no GitHub:  
https://github.com/MeirellesLab/aquifer_metagenomes/tree/master

Em um segundo artigo, publicado na Microbial Ecology (https://10.1007/s00248-025-02595-0), expandimos nossa base de dados públicos e incluimos nove ecossistemas para avaliarmos os padrões de estrutura microbiana no planeta com atenção especial para táxons recém descobertos. Neste trabalho, participei ativamente da curadoria minunciosa dos dados obtidos em bases públicas, e também da análise estatística univariada e multivariada.
Nossa principal análise geoespacial foi a avaliação da diversidade e abundância destes novos grupos em relação à latitude e longitude, utilizando mogelos aditivos generalizados (GAMs), ilustrado no gráfico a seguir que ajudei a construir:  

![](https://github.com/MeirellesLab/CPR_and_DPANN_global_overview_paper/blob/main/results/figures/panel_2_edited.svg)

Os repositórios dos códigos utilizados para curadoria de dados é de minha autoria e consta no link abaixo:
- https://github.com/MeirellesLab/metagenomic_public_database

Um segundo repositório, com os códigos utilizados para análise estatística e geoespacial, tem minha contribuição e está disponível no link abaixo:
- https://github.com/MeirellesLab/CPR_and_DPANN_global_overview_paper/tree/main   

obs: o segundo repositório foi _re-upado_, então não estão presentes os meus _commits_, mas meu nome pode ser verificado na autoria dos códigos.



## Análises com dados primários
Além de análises com dados públicos, também realizei análises com dados primários coletados em campo. Em um estudo de biomonitoramento e avaliação de integridade ambiental de riachos em uma comunidade quilombola na Bahia, compus a equipe do Laboratório de Entomologia Aquática (Leaq) da UFBA. 
Auxiliei no contato com a comunidade quilombola, coleta dos macroinvertebrados bentônicos, análise dos dados a partir de índices bióticos e multivariados, e na comunicação dos resultados com a comunidade. O estudo resultou em uma dissertação de mestrado da entomóloga Giovana Cerqueira, com dois capítulos e que serão publicados em artigos científicos.

No capítulo 1 foi identificado que os aparatos testados para coleta de macroinvertebrados bentônicos em riachos de pequeno porte não apresentaram diferenças significativas entre si, o que pode ter, no futuro, o resultado prático de baratear os custos de monitoramento ambiental em comunidades quilombolas. 

Elaborei um gráfico de orndenação NMDS e análise de PERMANOVA sobre as estruturas das comunidades de macroinvertebrados bentônicos. Na figura, as cores representam os riachos, enquanto as formas representam os métodos de coleta, e cada ponto é uma amostra. Observa-se uma tendência de agrupamento das amostras por riacho, independentemente do método utilizado:  
![](https://github.com/LeoBrait/macroinvertebrates_bocaina_2/blob/main/figuras/cap1/comparacao_redes/nmds_familias_bray_Editado.png)

Já para o capítulo 2, construímos um índice multimétrico, a partir do rebalanceamento de índices bióticos já existentes, que apresentou boa capacidade de discriminação entre riachos com diferentes níveis de integridade ambiental. O gráfico que fiz a seguir ilustra a diferença entre os riachos avaliados:  
![](https://github.com/LeoBrait/macroinvertebrates_bocaina_2/blob/main/figuras/cap2/indice_multimetrico/indice_bocaina/indice_bocaina_imaturos_piata.png)

No percurso do desenvolvimento das pesquisas com macroinvertebrados bentônicos, realizamos algumas oficinas com a comunidade quilombola, com o objetivo de apresentar os resultados obtidos e discutir sobre a importância da preservação ambiental. Abaixo, um flyer de uma das oficinas realizadas em 2015, a qual foi elaborada por mim, pela equipe do Leaq, e pela própria comunidade, na qual apresentamos os resultados do estudo e levamos microscópios para que a comunidade pudesse observar os macroinvertebrados bentônicos e diatomáceas coletados nos riachos da região:  

![](imagens/20250706_flyer_biologia_feijao.png)



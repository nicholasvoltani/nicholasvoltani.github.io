---
date: 2026-12-07
tags:
  - daily
draft: "false"
aliases:
---

up:: [[0x51 MOC Dissertação Mestrado]]

# Introdução
O debate climático costuma andar junto com pautas energéticas (como transição energética etc.), devido à emissão considerável de gases de efeito estufa pela queima de combustíveis fósseis. Mais que isso: a maior parte dessas emissões vem justamente de sua queima para *geração de energia e eletricidade*.[^1] Carvão, gás natural e petróleo (e seus derivativos), via de regra, servem como "energia de ativação" de processos de geração de eletricidade em geral, desde sua queima imediata em usinas termelétricas até seu uso para desvios fluviais ao redor de hidrelétricas, através de bombeação artificial, a fim de regular o fluxo hídrico e a consequente potência elétrica gerada. 

Tais combustíveis são também relevantes como fontes de *energia útil*: desde o diesel dos caminhões que transportam *commodities*, o combustível líquido de aviões, o óleo combustível de navios cargueiros, até a gasolina e o etanol dos automóveis do dia a dia. É seguro dizer que a sociedade moderna foi construída na base dos combustíveis fósseis, e deles depende para subsistir: as interrupções de sua oferta a nível mundial são os alarmes mais sonoros de choques de inflação de custos, em maior ou menor medida, a todos os países do globo. Tal foi o caso dos choques de petróleo durante a década de 1970, e também é o caso ao longo da década de 2020[^2], com a deflagração da guerra russo-ucraniana em 2022,[^3] o anúncio das tarifas estadunidenses ao resto do mundo em abril de 2025[^4] e a intervenção militar dos Estados Unidos contra o Irã, iniciada em fevereiro de 2026.[^5] A atual conjuntura socioeconômica e política, em meados da década de 2020, mostra não só como a demanda energética global é crescente, como pode se acelerar e exercer até mesmo influência *política* sobre infraestruturas nacionais e internacionais, assim como sobre alianças diplomáticas entre Estados historicamente aliados.[^6]

Por conta das quantidades assombrosas de capital envolvidas, comumente na ordem de dezenas ou centenas de *bilhões* de dólares, tal impulso industrial, é claro, reverbera sobre o resto da economia, não só diretamente — e.g. pressionando infraestruturas de redes elétricas —, como indiretamente — e.g. aumentando sobremaneira a demanda por componentes elétrico-eletrônicos.[^7] Tais choques de demanda induzem, direta e indiretamente, um aumento na demanda por *energia*: o caráter particular do setor da IA, de estar no setor tecnológico (eletrônico/computacional) da indústria, exerce pressão de demanda sobre setores altamente mecanizados e automatizados, i.e. crucialmente dependentes de serviços energéticos.

O que interessa ao presente trabalho, porém, é a empreitada global de expansão da produção de energia elétrica. Desde a cerimônia de inauguração presidencial do segundo mandato de Donald Trump (dia 20 de janeiro de 2025), várias empresas *big tech*[^8] não só aceleraram seus investimentos de capital fixo[^9] na construção de *data centers*, como também passaram a se envolver crescentemente com investimentos federais. De fato, *no dia seguinte à sua inauguração* (21/01/2025), Trump anunciou oficialmente "o maior projeto de infraestrutura de IA da história"[^10]: *Stargate*, uma *joint venture* entre OpenAI, o banco japonês SoftBank, a empresa estadunidense Oracle e o fundo de investimentos MGX, dos Emirados Árabes Unidos, com o objetivo de investir 500 bilhões de dólares na construção de *data centers* ao longo de 4 anos [@Gedeon2025]. 

A voracidade que a presente "bolha da Inteligência Artificial (IA)" possui por poder computacional tem impulsionado a construção em massa de *data centers* ao redor do mundo, através dos quais se conduz não só o *treinamento* de modelos de linguagem[^11], como também a *inferência* dos *prompts* de usuários que estejam usando modelos pré-treinados "na nuvem".[^12] 
%%Tal demanda por poder computacional — ou seja, por eletricidade —  por parte do treinamento de modelos se dá pela enorme quantidade de operações necessária para a otimização de seus parâmetros, tanto mais quanto mais dados de treinamento forem empregados no processo, enquanto a inferência — a geração do *output* do modelo, por assim dizer — 
%%
%% Não é à toa que foi somente com a proliferação de modelos GPT — *Generative Pre-Trained Transformers* — que modelos de *machine learning* se popularizaram para além de seus nichos e círculos de (bem aparelhados) *early adopters*: porque agora esses custos são ocultados, expandindo sua atratividade para possíveis usuários finais e, quiçá, clientes. 
%%

## 2020: A década da Inteligência Artificial
O marco zero da entrada da IA na vida cotidiana do indivíduo médio certamente pode ser atribuído ao lançamento público do modelo ChatGPT-3.5, pela empresa OpenAI, em 30 de novembro de 2022 [@Kotian2022, @Meyer2022]. Sua genuinamente impressionante capacidade de responder perguntas "quase como um ser humano", em particular *vis-à-vis* modelos de *machine learning* já existentes à época, se expressaram na sua excepcionalmente rápida adoção: mais de um milhão de usuários em meros 5 dias [@Vanian2022], 57 milhões em um mês (final de dezembro de 2022) [@Cerullo2023] e mais de 100 milhões em dois meses (final de janeiro de 2023) [@Milmo2023]. Aos investidores com capital livre no período pós-pandêmico[^13], anunciava-se uma possibilidade de negócios talvez sem precedentes na história.[^14] O modelo do ChatGPT ainda permaneceu livre para o uso gratuito, mas eventualmente passou a oferecer um plano pago de subscrição, a partir de fevereiro de 2023. 

Novos competidores rapidamente surgiram neste mercado emergente: a Meta (Facebook) anunciou seus modelos LLaMA ao final de fevereiro de 2023 [@Touvron2023]; a empresa Anthropic (fundada por antigos funcionários da OpenAI em 2021) anunciou publicamente seu modelo Claude 1 em março de 2023 [@Anthropic2023]; a xAI (de Elon Musk) anunciou o modelo Grok em novembro de 2023 [@Milmo2023a]; o Google anunciou seus modelos Gemini em dezembro de 2023 [@Google2023]. Não é casual que tais modelos foram anunciados pelas empresas pertencente aos *Magnificent Seven*[^15]: o treinamento de tais modelos, com bilhões de parâmetros, requer uma extensa mobilização de capital para garantir 1) a obtenção e disponibilidade de quantidades colossais de dados, além de seu armazenamento, e 2) capacidade computacional para processá-los e para realizar as operações de otimização dos modelos de IA. 

Em meio a tal adoção acelerada do uso da IA, surgiram empresas cujo modelo de negócios consiste em *alugar capacidade computacional* de GPUs[^16] para atender as crescentes demandas das empresas de IA. A depender do escopo da empresa, ela pode ser considerada ou uma *hyperscaler* ou uma *neocloud*. *Hyperscalers* são empresas grandes que detêm vários *data centers* como seus ativos, usando-os e/ou alugando sua capacidade para outrem (empresas e/ou indivíduos)[^17], enquanto *neoclouds* tendem a ser empresas menores, mas especializadas em oferecer a infraestrutura necessária para empresas no setor de IA[^18]. 
%% Ademais, o caráter altamente especulativo deste setor tem impulsionado somas cada vez maiores na construção e expansão não só de *data centers*, como também de geração e distribuição elétricas. 
%%

Depois da calma veio a tormenta, porém. Ao final de janeiro de 2025, manchetes ao redor do mundo anunciavam que uma empresa chinesa até então desconhecida pelo público ocidental, DeepSeek, treinara um modelo de IA — DeepSeek-V3 [@DeepSeek2024] —a um custo de treinamento de cerca de 6 *milhões* de dólares — o que é tecnicamente incorreto, pois considera somente custos de *pré-treino*[^19] — contra as dezenas de milhões de dólares demandados pelo treinamento de modelos ocidentais de IA. Por mais que tecnicamente incorreta[^20], tal notícia ameaçava jogar em descrédito os crescentes comprometimentos financeiros, na ordem de *bilhões* de dólares, no setor de IA ocidental, de tal forma que, no dia 27 de janeiro de 2025, houve uma violenta correção de mercado de cerca de 1 *trilhão* de dólares, cujos mais afetados, em perda de valor de mercado, foram: Alphabet, US\$ 100 bilhões; Microsoft, US\$ 7 bilhões; e, principalmente, Nvidia, US\$ 600 bilhões[^21] [@Milmo2025, @Carew2025]. 

Assim, ficou claro que não só a *disponibilidade* de recursos era relevante para o avanço dessa nova tecnologia, como também a *eficiência* com que tais recursos são empregados. A ferrenha concorrência por maiores fatias de mercado frequentemente tem sido decidida, desde então, não só pela qualidade de seus modelos, mas também, e principalmente, pelo custo-benefício de que o usuário final usufrui, o que necessariamente é reflexo do custo-benefício *para essas empresas que os fornecem*.[^22] 

Dessa forma, não é casual que o *paradoxo de Jevons* chegou ao debate público imediatamente após a revelação bombástica dos custos ínfimos de um modelo de IA[^23]. Este conceito econômico, cuja interpretação popular era de que "quando um recurso se torna mais eficiente em termos de uso, a [sua] demanda pode aumentar, em vez de diminuir" [@Raitano2025], coube como uma luva para apaziguar um mercado financeiro que havia destruído um trilhão de dólares em valor de ativos dentro de 24 horas: a entrada deste competidor mais eficiente no mercado *não* seria detrimental aos *players* já presentes, pois a própria demanda pelos modelos de mercado *aumentaria*. Em outras palavras: os gastos em capital fixo, que poderiam ser considerados exorbitantes, podiam ser vistos como *antecipação da demanda crescente*. Rapidamente os ânimos retornaram, e os negócios continuaram com mais vigor.




---
# Conclusão
[[Sobre data-center mania e a nova empreitada do capital]]

Ainda a ler:
- **Paradigma de crescimento, paradoxo de Jevons & Marxismo** [@Garza2024]
	- Também [@Bonente2014] **algum dia**

Poucos momentos na história foram tão ilustrativo do caráter intrínseco ao capital de abstrair de seus componentes materiais quanto a atual *gold rush* da IA e sua *sacra fames* por fontes energéticas para abastecer *data centers*. Falar de *energia* *lato sensu* não é uma mera abstração epistêmica, e tampouco meramente física: é também uma abstração que o capital faz, como desenvolvido acima, a *todos* os componentes materiais necessários à sua reprodução. Não lhe importa se a energia que abastece um *data center* vem da queima de carvão ou petróleo, se vem de hidrelétricas ou de usinas nucleares: importa-lhe que ela *o abasteça* e que seja útil a seu propósito de se valorizar e de se expandir. 

Sobre a cessão de territórios nacionais para a produção de *data centers* estrangeiros:
> O que se apresenta como modernização, na prática[,] é despossessão continuada. A soberania, nessa lógica, não é apenas ameaçada: é deliberadamente sacrificada em nome de uma promessa de progresso que se realiza em outro lugar. [@Teles2025]

De fato, a construção acelerada de *data centers* exerce pressão diretamente sobre a demanda agregada, em particular sobre os "componentes mais avançados do mundo", como "semicondutores, sistemas de redes [*networking systems*] de alta velocidade, tecnologias de resfriamento de precisão e equipamentos especializados de potência [elétrica]", os quais tendem a ser monopolisticamente produzidos em países do Norte Global, como EUA,[^24] Taiwan[^25] e Coreia do Sul[^26] [@Tan2025a]. Tais indústrias de ponta, automatizadas por excelência, exercem uma pressão considerável sobre o setor energético, não só por sua demanda própria, como também pela demanda que exercem sobre as indústrias das quais dependem em suas respectivas *supply chains*[^27]. 

#### Kuznets e inadequação da medida do PIB
> ==Pegar citações==


**Sobre concorrência e indução a "atos imorais"**
> O capital, que tem tão 'boas razões' para negar os sofrimentos das gerações de trabalhadores que o circundam, é, em seu movimento prático, tão pouco condicionado pela perspectiva do apodrecimento futuro da humanidade e seu irrefreável despovoamento final quanto pela possível queda da Terra sobre o Sol. [...] Às queixas sobre a degradação física e mental, a morte prematura, a tortura do sobretrabalho, ele responde: deveria esse martírio nos martirizar, ele que aumenta nosso gozo (o lucro)? De modo geral, no entanto, isso tampouco depende da boa ou má vontade do capitalista individual. A livre-concorrência impõe ao capitalista individual, como leis eternas inexoráveis, as leis imanentes da produção capitalista. [@Marx2017, p. 342]


No que diz respeito à discussão sobre efeito *rebound/backfire*, o objeto de estudo não pode ser senão a economia como um todo. Pode-se mesmo argumentar que o objeto da Economia enquanto ciência sempre é a economia em sua totalidade, por mais que certas facetas sejam abstraídas por alguns e tidas como foco por outros — afinal, toda ciência funciona assim —, mas a Economia da Energia, conquanto tem como objeto o estudo de um dos insumos mais basilares das economias modernas, incorrerá em tanto mais mistificações e becos sem saída quanto mais incorrer em muletas teóricas inadequadas a seu objeto de análise. Se deseja estudá-lo de forma cientificamente fiel, terá inevitavelmente de se debruçar não só sobre os aspectos positivos que se lhe apresentam, como também, e crucialmente, sobre os aspectos negativos que jazem debaixo deles e que os induzem necessariamente. 

Ou seja, é justamente quanto mais desnuda os aspectos mais atrozes do mundo capitalista que seu título de *ciência lúgubre* perde seu verniz de passividade conivente e assume um aspecto ativamente crítico e criticamente ativo. Seu objetivo, ao aflorar tais sintomas mórbidos da sociedade capitalista, é sua superação. Conquanto reconhece os "golpes da ultrajosa fortuna", não mais aceita curvar sua cerviz, lutando agora para tal extenso mar vencer de acerbos males.[^28] 


## O que escrevi no texto de IA (aproveitar do texto original em LaTeX)
Contudo, é importante reconhecer também que o cenário em que tais bolhas acontecem é influenciado pelo panorama político. A bolha das ponto-com deu-se num contexto de unipolarização do mundo ao redor dos Estados Unidos, e sob os auspícios do \textit{Telecommunications Act} de 1996, que visava ``desregular'' o mercado e viabilizar a indústria de telecomunicações --- na prática, deu rédeas ao livre-mercado doméstico e ao \textit{homo homini lupus} da concorrência capitalista desta indústria \footnote{``\textit{The Telecommunications Act of 1996, the first major overhaul of U.S. communications law in six decades, was marketed as deregulation but functioned as industrial policy. By privatizing the internet backbone and dismantling barriers between local and long-distance carriers, phone and cable companies, and telecom and internet services, it rewrote the rules to channel capital into fiber, switching, and long-haul infrastructure. The Act, presented as serving “the public interest,” opened new markets and spurred unprecedented private investment. Yet rather than fostering lasting competition, as its boosters claimed, it accelerated consolidation. Mergers among major telecommunications firms soon concentrated control of the internet’s backbone in the hands of a few corporations—an outcome industry insiders had anticipated.}''\cite{Kollar2025}}. A atual bolha da IA ocorre sob a vigência do \textit{CHIPS and Science Act} de 2022 e a guerra tarifária de Trump desde 2025, que funcionam efetivamente como políticas industriais defensivas frente à hegemonia chinesa, tomando mesmo o caráter de políticas de segurança nacional.\footnote{``\textit{Nvidia’s success, by contrast, is bound up with defensive industrial policy aimed at maintaining a lead over China. The CHIPS and Science Act channels billions into semiconductor research and fabrication, while export controls restrict the sale of advanced GPUs abroad, effectively enrolling Nvidia into U.S. national security strategy. \cite{Kollar2025}}''}

  

Como Kollar o resume,

\begin{quote}

    ``\textit{Where Cisco once rode a wave of \textbf{liberalization to global expansion}, Nvidia advances in a climate of \textbf{securitized competition}, with industrial policy aimed less at opening markets than at securing them.}'' \cite[grifo meu]{Kollar2025}

\end{quote}

  

Quando da bolha das ponto-com, houve muito capital fixo mobilizado para sua viabilização, o qual permaneceu após a crise --- a chamada \textit{dark fiber} --- e que foi avidamente empregada em ímpetos posteriores do capital --- dentre os quais seu atual ímpeto. Como também bem colocado por Kollar,

\begin{quote}

        ``\textit{The glut of idle `dark fiber' from the crash eventually lowered bandwidth costs and supported the growth of broadband and the cloud. Cisco's trajectory revealed how speculative booms can destroy financial capital while leaving lasting material legacies and a powerful firm [i.e. Cisco] intact.}'' \cite{Kollar2025}

\end{quote}

  

O mesmo pode ser dito da \textit{railway mania} do século XIX, que foi liberalmente sancionada pelo Parlamento britânico, como se pode constatar, por exemplo, pelos 263 (!) \textit{Acts of Parliament} que foram passados \textit{no ano de 1846} \cite{Roberts2025}, e que inegavelmente mobilizou capital fixo que viabilizou acumulações posteriores de capital.

\begin{quote}

    ``\textit{After all, even though the 1873 panic led to a market collapse in railway stocks and a deep recession, in the end, the US had a legacy of a rail network across the continent. Similarly in Britain, after the slump of the late 1840s, the subsequent long boom of the 1850s rested partly on the 6,000-mile rail network which then formed the backbone of the country's transportation system and helped Britain maintain its global hegemony.}'' \cite{Roberts2025}

\end{quote}

  

Analogamente, haverão muitos \textit{data centers} parcial ou totalmente inoperantes pós-crash da atual bolha de IA, o que fará o valor deste capital cair vertiginosamente. Em certo momento, este capital voltará a exercer atração a novas empreitadas --- e, como ele já está mobilizado e ``pronto para uso'', seria um ``\textit{desperdício}'' não empregá-lo.\footnote{Há, porém, o problema da depreciação, tanto do capital ocioso, quanto a depreciação moral das GPUs que ficarão \textit{outdated} com o tempo, que também deve ser tomado em mente.}

  

O resumo da ópera, porém, sempre é que, envolto pelo turbilhão de uma crise, o capitalista perde a cupidez com que enxergava sua propriedade --- seja ela física ou de \textit{papers}. Não consegue olhar senão com desilusão para o passado que o trouxe ao presente desfiladeiro, e com desespero para a queda contra a qual cambaleia --- alguns mais próximos do abismo, outros menos. Nada que impeça, não obstante, que alguns abram suas garrafas de espumante, e que suas rolhas caiam no abismo junto dos valores de capitais frescos no mercado.





---
### Referências

[^1]: [Breakdown of carbon dioxide, methane, and nitrous oxide emissions by sector \| Our World in Data](https://ourworldindata.org/emissions-by-sector): Desde 2000, este percentual sempre esteve acima de $30\%$ de toda queima de combustíveis fósseis; desde 2020, consistentemente acima de $33\%$. Tenha-se em vista que a massa de combustíveis fósseis queimada *cresceu consistentemente ao longo destes períodos*.
[^2]: O presente texto foi escrito entre 2025 e 2026.
[^3]: Ainda em andamento até o momento (dezembro de 2026), apesar de inúmeras (supostas) tentativas de acordos de paz.
[^4]: No entitulado "*Liberation Day*", em 2 de abril de 2025.
[^5]: Ainda em andamento, e apesar de inúmeras (supostas) tentativas de acordos de paz.
[^6]: O caso mais ilustrativo talvez seja o rompimento de vários acordos comerciais entre Estados Unidos e Canadá.
[^7]: Um dos grandes vencedores (até agora) deste *boom* da IA foi a Nvidia, produtora há décadas de placas de vídeo. ==Pegar o que já foi escrito no texto de IA no VSCode==
[^8]: Cujos CEOs famosamente estiveram presentes na cerimônia de inauguração presidencial de Trump, em janeiro de 2025: Mark Zuckerberg (Facebook/Meta), Jeff Bezos (Amazon), Sundar Pichai (Google/Alphabet), Elon Musk (Tesla/SpaceX), Tim Cook (Apple), entre outros [@Helmore2025].
[^9]: Em inglês, *capital expenditures*, ou *capex*.
[^10]: Típico de seu estilo idiossincraticamente hiperbólico, diga-se de passagem.
[^11]: Em inglês, *large language models* (LLM's).
[^12]: O centro das atenções da atual febre da IA são as empresas que desenvolveram os principais modelos atualmente empregados. Destacam-se a OpenAI, ainda uma empresa privada, e Anthropic, cujo IPO (*Initial Public Offering*) em 19 de novembro de 2026 foi de 1.5 *trilhão* de dólares, o maior IPO da história.
[^13]: A pandemia da Covid-19 foi declarada mundialmente pela OMS em março de 2020 [@OMS2020]. As quarentenas (*lockdowns*) foram mantidas ao longo de 2020 e 2021. Embora a OMS tenha oficialmente declarado o fim da pandemia em maio de 2023 [@OMS2023], pode-se considerar, para fins práticos, que a pandemia estava amainando já ao longo de 2022: isso pode ser constatado pelos picos de inflação ao redor do mundo, devido ao retorno do *business as usual*, e pela consequente tendência global de aumentos de taxas de juros.
[^14]: A capacidade destes modelos do ChatGPT, e eventualmente de demais modelos (como Claude), impressiona até mesmo quem esteve atento à revolução do aprendizado de máquina (*machine learning*) ao longo da década de 2010. Realmente houve uma ruptura qualitativa na capacidade dos modelos LLM que passaram a proliferar a partir de 2022, em particular *vis-à-vis* modelos de processamento de linguagem natural (*natural language processing*, NLP) já existentes na década anterior. Inclusive, a arquitetura dos LLMs atuais é, em maior ou menor medida, a arquitetura *transformer* [@Vaswani2017a] que se tornou hegemônica nos modelos NLP do final dos anos 2010; de fato, o GPT, do ChatGPT, é sigla para *Generative Pre-trained Transformer* (*transformer* generativo pré-treinado). 
[^15]: Alphabet, Amazon, Apple, Meta, Microsoft, Nvidia e Tesla (eventualmente anexada à empresa SpaceX) [@MagSeven].
[^16]: Sigla em inglês para *graphics processing units* (unidades de processamento gráfico). "A humilde GPU evoluiu de um dispositivo destinado meramente a executar jogos mais rapidamente do que uma CPU sozinha conseguiria, para um acelerador universal, presente em estações de trabalho, servidores e supercomputadores em todo o mundo." [@Evanson2024] Sua prevalência no meio de Aprendizado de Máquina se consolidou, em meados da década de 2010, em meio à proliferação de modelos de *redes neurais convolutivas*, por exemplo o modelo *Alexnet* — ele próprio treinado com "duas GPUs [Nvidia Geforce] GTX 580 de 3 GB [de memória]" [@Krizhevsky2012, p. 2] —, e de *redes neurais recorrentes*, como LSTMs [@Hochreiter1997] e *transfomers* [@Vaswani2017a]. 
[^17]: "Uma *hyperscaler* é uma empresa que opera computacionalmente em uma escala enorme, seja alugando essa capacidade para clientes ou usando-a para alimentar seus próprios serviços. As maiores [desse tipo de empresas] operam frotas globais de enormes *data centers*, executam milhões de servidores e usam *software* para gerenciá-los como um único sistema." [@Szczerba2026] As principais *hyperscalers* tendem a ser empresas que já estavam dentre as maiores do setor de tecnologia e que já se destacavam, antes do *boom* da IA, ao ofertar serviços computacionais pela nuvem: Amazon (*vide* Amazon Web Services, AWS), Microsoft (*vide* Microsoft Azure), Google (*vide* Google Cloud), Meta, Oracle, entre outras.
[^18]: "Uma *neocloud* é uma provedora de infraestrutura como serviço (IaaS) focada em IA. Uma *hyperscaler* vende centenas de serviços, desde bancos de dados até hospedagem de e-mail. Uma *neocloud*, por sua vez, vende principalmente acesso a grandes clusters de GPUs de alto desempenho, além da rede, armazenamento e software necessários para executar cargas de trabalho de IA nelas." [@Neocloud2026] As principais *neoclouds* são: CoreWeave, Nebius, Crusoe, Lambda, entre outras. Tais empresas são conhecidamente dependentes de endividamento para manter suas operações, de tal forma que uma mera reportagem no *The Verge*, apontando a duvidosa rentabilidade da CoreWeave, fez o valor de suas ações caírem em $6\%$ no mesmo dia dessa publicação [@Lopatto2025, @Juricic2025]. *Vide* Lopatto, que publicou a reportagem: "Essa empresa [CoreWeave] está assumindo o risco e os custos de construção de *data centers* que grandes empresas de tecnologia podem alugar enquanto constroem seus próprios *data centers*, que muito provavelmente acabarão competindo com a própria CoreWeave. Além disso, faz parte de um conjunto de empresas que estão impulsionando a demanda para o gigante do *boom* da IA: a Nvidia." [@Lopatto2025]
[^19]: "O custo de US$ 6 milhões mencionado no artigo" — expresso em [@DeepSeek2025, p. 5] — "se refere apenas ao custo da GPU *para o pré-treinamento*, que representa *apenas uma parte* do custo total do modelo. Componentes importantes, como *pesquisa e desenvolvimento* [*R\&D*] e o *custo total de propriedade* [*TCO*] do próprio hardware, *são excluídos*. Para efeito de comparação, o treinamento do [modelo] Claude 3.5 Sonnet custou dezenas de milhões de dólares, e[,] se esse fosse o custo total necessário para a Anthropic, [então] eles não teriam captado bilhões [de dólares] do Google e dezenas de bilhões da Amazon. Isso porque eles precisam experimentar, desenvolver novas arquiteturas, coletar e limpar dados, pagar funcionários e muito mais." [@Patel2025, grifo meu]
[^20]: A DeepSeek eventualmente publicou que seus custos para o treinamento do novo modelo R1 foram de cerca de 294 milhões de dólares [@DeepSeek2025, *Supplementary Information* anexado, p. 27]. 
[^21]: Nem OpenAI nem Anthropic possuíam IPO à época, de forma que suas desvalorizações de capital não eram públicas.
[^22]: Ou assim se espera. Trata-se de uma *bolha* de IA justamente pela quantidade exorbitante de dívida desses *players*. ==Compensa comentar status de dívidas de OpenAI, Anthropic etc??== 
[^23]: Ainda mais de um modelo *chinês* em um mercado cuja oferta vinha, via de regra, de empresas dos Estados Unidos. 
[^24]: Nvidia.
[^25]: O exemplo canônico é a *Taiwan Semiconductor Manufacturing Company* (TSMC).
[^26]: Na atual bolha da IA, destacam-se Samsung e SK Hynix.
[^27]: Além de "efeitos *spillover*" para o resto da economia.
[^28]:  ==Tradução de *Hamlet* feita por Machado de Assis. Aparentemente de coletânea "Ocidentais" de traduções de poemas feitas por ele.==

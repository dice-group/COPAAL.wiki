Welcome to the COPAAL wiki!

Use develop branch for running COPAAL
There is three sub project in main repo 
1- preprocess
2- service
3- ui

If you want just run copaal as a service then you need just service subproject
In the service direcory you have some options for run 
1 - load code in your IDE and run as a spring app
2- use MAVEN to build jar file then run the jar file
3- use docker to build image then run the docker image

For running the COPAAL the most important part is configure it correct 
Here is the configuration file 
https://github.com/dice-group/COPAAL/blob/develop/service/src/main/resources/application.properties


In the next line we will describe which options should set and how
Info.service.url.default: here you should set the sparql endpoint

Dataset.scorer.summarist.type can be one of these options 
adaptedrootmeansquaresummarist
cubicmeansummarist
fixedsummarist
higherordermeansummarist
negscoreshandlingsummarist
originalsummarist
squaredaveragesummarist
Or you can develop your idea and add it here https://github.com/dice-group/COPAAL/blob/57c97c0a6c2d5520cc9c5b50a4e9338dfe092936/service/src/main/java/org/dice_research/fc/config/Config.java#L550

dataset.filter.properties: here add properties to filter in queries , add comma seperated 


Dataset.filter.namespace: define name space here comma separated 


Dataset.file.path : if you set a file here it would considered as a triple store and load in the ram , it mean when this set the sparql endpoint is not use


Dataset.max.length: default is 3 , it show maximum the path in the graph which copaal look for relations 


Dataset.scorer.type: can be PNPMI and npmi


Dataset.file.preprocess.path: the path of preprocessed paths 


Dataset.file.metapaths : true then will use ImportedFactChecker( Similar to {@link PathBasedFactChecker}, but loads the search paths instead and might forego the scoring of individual paths (if these are present in file).
) 
If false then PathBasedFactChecker will use




Dataset.file.metapaths.processor if be “EstherPathProcessor” then pre-processes the saved paths by ascertaining their existence between two nodes in the knowledge graph and removing the non-existent.
if not NoopPathProcessor will used , and it means Does no further processing to the paths.


Copaal.factpreprocessor.type could be one of these and it will defined two module a) MaxCounter b)FactPreprocessor
Predicatefactory (use domain and range): will use DefaultMaxCounter and PredicateFactory
Virtualtypepredicatefactory (use virtual type ):will use VirtualTypesMaxCounter and VirtualTypePredicateFactory
Hybridpredicatefactory (first search for domain and range if could not find then switch to virtual type):will use HybridMaxCounter and HybridPredicateFactory
Hybridpredicatetentrisfactory: will use DefaultMaxCounter and HybridPredicateTentrisFactory (use json file as domain and range of properties)


copaal.factpreprocessor.ShouldUseBGPVirtualTypeRestriction if true the use BGPVirtualType in HybridPredicateFactory then if you dont use “HybridPredicateFactory” changing has no effect


Copaal.pathclausegenerator.type: define PathClauseGenerator it could be 
PropPathBasedPathClauseGenerator or BGPBasedPathClauseGenerator(you can set to have a loop or not in the paths)


 
cache=false keep it false it is deprecated and will remove in next version


Dataset.pathsearcher.type: define the path search module and could be 
Loadsavedecorator : will use database as a cach for paths
preprocess	: use when the paths are preprocessed 
default : no caching


Dataset.sparql.counter : define the counter module
Approximatingcountretriever : query need less time but not accurate
Paircountretriever : need more time to count but accurate, counts the exact number of  subject-object pairs that are connected by the given q-restricted path. The implementation relies on the usage of SPARQL property paths.


Paircountretrieverwithdb : use database as a cach
Preprocess : use when we do the counts beforehand
Tentris (for old version of tentris)
Tentriswithdb (old version of tentris)
Streamingcountretriever :  This class makes use of a SPARQL client to query for results and count them, locally. It shouldn't be used in production since streaming all results may lead to much higher runtimes than counting them within the SPARQL endpoint.
Default : is paircountretriever




dataset.sparql.foorbidLoop: it will just use in BGPBasedPathClauseGenerator


Spring.datasource.url: When use database as a cache this should define , for in memmory use jdbc:h2:mem:testdb and for save database as a file use jdbc:h2:file:[a path like this /home/farshad/pathsDB/path1];DB_CLOSE_ON_EXIT=FALSE
 
The other configurations are not need in usual runs of copaal 

***

when you use docker compose file you can see these parameters in the environment see here https://github.com/dice-group/COPAAL/blob/develop/service/docker-compose.yml


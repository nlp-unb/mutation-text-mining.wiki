# Centralized Resource for Development, Testing, Evaluation and Comparison of BioNLP Text Mining Systems in Domain of Mutations

***


**Background:** Experimental research on the automatic extraction of information about mutations from texts is greatly hindered by the lack of consensus evaluation facilities and easy-to-use infrastructure for the testing and benchmarking of mutation text mining systems.

**Work:** We propose a community-oriented annotation and benchmarking infrastructure to support development, testing, benchmarking, and comparison of mutation text mining systems. The design is based on semantic standards, where RDF is used to represent the annotations, an OWL ontology provides an extensible schema for the data and SPARQL is used to compute various performance metrics, so that in many cases no programming is needed to analyze results from a text-mining system. While large benchmark corpora for biological entity and relation extraction are focused mostly on genes, proteins, diseases, and species, our benchmarking infrastructure fills the gap for mutation information. The core infrastructure comprises (1) an ontology for modelling annotations, (2) SPARQL queries for computing performance metrics, and (3) a sizeable collection of manually curated documents, that can support mutation grounding and mutation impact extraction experiments.

**Summary:** Our infrastructure is the first of its kind for mutation text mining. The use of RDF and OWL as the representation for corpora ensures extensibility. The infrastructure is suitable for out-of-the-box use in several important scenarios and is ready, in its current state, for initial community adoption. 

Publication JBMS: [http://www.jbiomedsem.com/content/5/1/11 ]   
Presentation at Conference on Semantics in Healthcare and Life Sciences (CSHALS 2013): CSHALS2013presentation.pdf  
Please note: The URL of the server where Mutation Impact Extraction Ontology was published has been changed recently. Thus the examples below use old server URL.  
Old MIEO URL: http://unbsj.biordf.net/ontologies/mutation-impact-extraction-ontology.owl  
New MIEO URL: http://cbakerlab.unbsj.ca:8080/ontologies/mutation-impact-extraction-ontology.owl

# Corpora
Available corpora: Overview  
Demo corpus  
Easy registration form to get the full version (282 docs) corpus  

# Evaluation tasks
Mutation Grounding  
Mutation Impact Extraction  
Mutation Impact Sentence Recognition  
Mutation Impact Sentence Grounding  

# Ontologies and modelling
Mutation Impact Extraction Ontology (MIEO)  
Modelling Provenance: Using Annotation Ontology (AO) v1.0  
Modelling example: AO + MIEO

# Experiments
Analysis and Search  
Comparative evaluation of mutation impact extraction systems

# Utilities
Sesame Tools  
String Aligner  
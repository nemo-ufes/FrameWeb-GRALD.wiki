This is a work in progress. Further goals, tasks, resources, qualities and risks events that are common in the development of Linked Data Systems can be added in the future.

## Goals - Data Publication
	
* Access to RDF always available: the access to RDF always available for be processed by machines.
	
* Data Published in Linked Data: represents the main goal of the system to data publication.
	
* Keep info open for the community: goal to be achieved by a system regarding the need to keep info open to a particular community.
	
* Obtain RDF: this goal represents the need for a system to obtain the RDF for the publication of linked data.
	
* Use cool URIs: use adequate URIs for data publication according the _URI Design Principles_ and _URI Construction_ suggested by the W3C.
	

	
## Goals - Vocabulary Adoption
	
* Use active vocabularies: this goal refers to the use of active and non-depreciated vocabularies in the representation of the content published in Linked Data. 
	
* Use documented and self-descriptive vocabularies: this goal refers to the use of vocabulary documents, as well as with description of your classes and properties (e.g., comments or labels).
	
* Use known vocabularies: this goal refers to the vocabulary which has a substantial amount of incoming links.
	
* Obtain maintenance from publisher: this goal refers to the use of vocabularies published by an organization that supports and updates vocabulary, such as adding / removing new classes and properties.
	
* Use multilingual vocabulary: this goal refers to the use of vocabularies with more than one language.
	
* Use open license for the vocabulary: this goal refers to the use of vocabularies with open usage license.	
	

	
## Goals - Ontologies and RDF
	
* Domain Model provided: the ontology engineer's goal to be achieved to provide the system Domain Ontology.
	
* Knowledge about domain provided: represents the main goal of a _Domain Expert_, aiming to assist the _Ontology Engineer_ to create the Domain Ontology.
	
* Obtain knowledge about domain: this goal represents the need for the _Ontology Engineer_ obtain the  knowledge about the domain of the system on which the _Domain Ontology_ will be created.
	
* Obtain ontologies: this goal refers to the need for an actor to obtain ontologies, be it Domain or Operational Ontology.
	
* Obtain OWL: this goal refers to the need for an actor to obtain Operational Ontology.
	
* Ontologies Provided: refers to the main goal of the _Ontology Engineer_, to provide the Domain or Operational Ontology.
	
* Operational Ontology provided: goal to be reached to provide the Operational Ontology for the publication of data in Linked Data.
	
* RDF provided: goal to be reached to provide the RDF for the publication of data in Linked Data.
	

	
## Qualities - Data Publication
	
* Easier access to data: quality to be achieved with the publication of interconnected data for easy access in published content.
	
* Keep transparency: quality to be achieved  with the publication of interconnected data for transparency in processes related to, for example, a public sector.
	
* Content structured and processed by machines: quality to be achieved with the publication of interconnected data for data processed by machines on LOD Cloud.
	

	
## Qualities - Ontologies and RDF
	
* Establish consensus amid experts: the ontological model helps to establish a consensus among domain experts.
	
* Establish a shared conceptualization amid experts:  the ontological model helps to establish a shared conceptualization among domain experts.
	
* Greater expressiveness of the model: the creation of the Domain Ontology with OntoUML helps to greater expressiveness of the model.
	
* Higher computational performance: the task Generate OWL helps to higher computational performance, because this type of ontology is processed by machines.
	

	
## Tasks - Data Publication
	
* Publish with FrameWeb-LD: represents the main task to data publication, following the FrameWeb-LD guidelines or other way of publication.
	

	
## Tasks - Ontologies and RDF
	
* Create Domain Model: main tasks performed by the ontology engineer, this taks helps to establish a shared conceptualization, greater expressiveness of the model and establish consensus amid experts.
	
* Choose vocabulary :  in this task the external vocabularies are selected for the association with the Operational Ontology (OWL).
	
* Elaborate CQ's: task performed by a _Domain Expert_ or _Ontology User_ with a objective of elicit Functional Requirements to be represented by the ontology, questions that the ontology should be able to answer (see the SABiO approach).
	
* Elicit requirements: task performed by a _Domain Expert_ or _Ontology User_ with a objective of elicit Functional and Non-Functional Requirements.
	
* Encode Web Information System : in this task the external vocabularies is associated to OWL.
	
* Generate RDF: in this task the RDF is generated, with the vocabularies associated, for the publication of data.
	
* Generate OWL: in this task, from the Domain Ontology, the Operational Ontology is generated.
	
* Identify main concepts/ relations: according to the SABiO approach, in order to create the Domain Model the relevant concepts and relation should be identified.
	
* Organize main concepts/relations: according to the SABiO approach, the relevant concepts should by organized by taxonomies. The concepts should be classified according to the types defined in OntoUML (kind, subkind, phase, role, category, rolemixin, etc.).
	
* Search information in Linked Data: this task is performed by a stakeholder which has the need to seek some information in the linked data cloud.
	
* Specify constraints/inferences: according to the SABiO approach constraints and inference rules can be applied on the Domain Model
	
	
	
	
## Resources

* Design Domain Ontology tools: tool used to create a Domain Ontology and Generate OWL (Operational Ontology), e.g., [OLED](https://nemo.inf.ufes.br/projects/oled/) and [Menthor](http://www.menthor.net).
	
* Competency Questions (CQ's): questions elaborated and answered with the objective of helping to create the Domain Ontology.
	
* Requirements Elicited: the Requirements Elicited helps an _Ontology Engineer_ to create the Domain Ontology.
	
* OCL languages: are used to specify constraints and inferences rules in Domain Model_.
	
* Linked Data Search Engines: are used to search data sets and vocabularies. The W3C suggest [Linked Open Vocabularies (LOV)](https://lov.linkeddata.es/dataset/lov/), [Watson](http://watson.kmi.open.ac.uk/WatsonWUI/), [Prefix.cc](http://prefix.cc/), [Swoogle](http://swoogle.umbc.edu/2006/) or [Bioportal](http://bioportal.bioontology.org/) (biological domain).
	
	
* Encode web information System tools: this tools are used to relate external vocabularis with the OWL for RDF generation, e.g., [Jena](https://jena.apache.org/), [RDF.Net](http://www.dotnetrdf.org/) and ReMaT, proposed by FrameWeb-LD.
	

	
## Risk Events -  Vocabulary Adoption_
	
* No proper documentation available or sufficient: this risk event impacts the goal _Use documented and self-descriptive vocabularies_, because the documentation is very important for the choose of vocabularies, helps to understand classes properties and relationships.
	
* Reduced popularity: this risk event impact the goal _Use known vocabularies_, because the amount of incoming links is important for the choice of vocabularies.
	
* Non-existent representation: this risk event impacts the goal _Use active vocabularies_, in the case of, for example, deprecated vocabulary.
	
* No proficient publisher available:  this risk event impacts the goal _Obtain maintenance from publisher_ because it is very important the publisher of the vocabulary supports and updates the vocabulary.
	
* Multilingual vocabulary not provided:  this risk event impacts the goal _Use multilingual vocabulary_, because the internationalization of the vocabulary should by considered. 
	
* Open license not provided:  this risk event impacts the goal _Use open license for the vocabulary_, because the use of open license can be considered.
	

	
## Risk Events -  Data Publication_
	
* URI in accordance to the best practices is not provided: this risk event impacts the goal _Use Cool URI_, because the URI in not compliant with best practices.
	
* Inaccessible site: this risk event impacts the goal _Access to RDF always available_, in the case of the occurrence of an infrastructure problem.
	
* Data not updated or incorrect: this risk event impacts the goal _Data updated and accurate_ in the case of the wrong data registration or low validation of data.
	
* Unstructured content in RDF: this risk event impacts the goal _Structured content published_,  in the case of encode Web information system implementation error.

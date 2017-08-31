## Resources for learning about the Phenoscape KB

### Papers (preprints or published):

* Balhoff JP, Phenoscape Project Team. **The Phenoscape Knowledgebase: tools and APIs for computing across phenotypes from evolutionary diversity and model organisms**. bioRxiv. 2016. p. 071951. [doi:10.1101/071951](http://doi.org/10.1101/071951)

  _A short read (2 pages) that gives an overview of the data sources and ontologies going into building the KB, the tools and steps involved in building, and the web-service interfaces._

* Dececchi TA, Balhoff JP, Lapp H, Mabee PM. **Toward Synthesizing Our Knowledge of Morphology: Using Ontologies and Machine Reasoning to Extract Presence/Absence Evolutionary Phenotypes across Studies.** Syst Biol. 2015;64: 936–952. [doi:10.1093/sysbio/syv031](http://doi.org/10.1093/sysbio/syv031)

  _Paper describing how the KB uses machine reasoning to synthesize presence/absence characters that are implied but not expressly stated by published phenotype descriptions._

* Manda P, Balhoff JP, Lapp H, Mabee P, Vision TJ. **Using the phenoscape knowledgebase to relate genetic perturbations to phenotypic evolution.** Genesis. 2015;53: 561–571. [doi:10.1002/dvg.22878](http://doi.org/10.1002/dvg.22878)

  _Paper describing how algorithms for calculating semantic similarity and significance allow obtaining taxa with evolutionary phenotype transitions semantically similar to the phenotypes of a gene when mutated or knocked out._

### APIs

* Most current and complete documentation of the KB web-service API: <https://app.swaggerhub.com/apis/balhoff/phenoscape-kb-services/1.0.0>
  * The documentation was created from scratch in June 2017, and has not been fully reviewed yet for comprehensiveness and correctness. Until full review is completed, it may be useful to also consult the preceding [Apiary-based API documentation](http://docs.phenoscapekb.apiary.io/).

  _Note that this API is also what the [Phenoscape KB online UI](http://kb.phenoscape.org) uses for data access. Therefore, data that appears on the web UI but for which there appears to be no documented API method is likely from an API method not yet documented._

* Examples for API clients other than the Phenoscape KB UI:
    - [RPhenoscape](https://github.com/phenoscape/rphenoscape) (see also [talk from 2016 Evolution Meetings](https://www.slideshare.net/hlapp/rphenoscape-connecting-the-semantics-of-evolutionary-morphology-to-comparative-phylogenetics))

### Data formats

* Most API methods return data in **JSON** format. The structure of the returned data for each of the services is documented in the REST API documentation (see above). Typically, the identifier for a data item is returned as an IRI in the value of the `@id` property. Services that return lists of results place the list inside a top-level `results` property. Services that support paging of results will return the total items available (instead of returning results) when the `total=true` parameter is included. These results will return a single integer as the value of the `total` property. 

  Several services support returning TSV via content-negotiation (documented in the response section of the API documentation). TSV can be obtained by requesting the `text/plain` content type. If JSON is desired, an `application/json` content type should always be requested in the Accept header, since additional return formats may be added in the future.

* API methods that return a data matrix return data in **NeXML** format. The following papers may be useful in this regard:
    - Vos RA, Balhoff JP, Caravas JA, Holder MT, Lapp H, Maddison WP, et al. **NeXML: rich, extensible, and verifiable representation of comparative data and metadata**. Syst Biol. 2012;61: 675–689. [doi:10.1093/sysbio/sys025](http://dx.doi.org/10.1093/sysbio/sys025)

      _A description of the NeXML format as an exchange standard for comparative evolutionary analysis._

    - Boettiger C, Chamberlain S, Vos R, Lapp H. **RNeXML: a package for reading and writing richly annotated phylogenetic, character and trait data in R**. Methods Ecol Evol. 2016;7: 352–357. [doi:10.1111/2041-210X.12469](http://dx.doi.org/10.1111/2041-210X.12469)

      _A description of how the R package RNeXML does the heavy lifting of parsing NeXML in R to make it easy to consume for R users. Unfortunately there currently aren't comparable packages/libraries in other languages._

### Data content

* The Phenoscape KB UI includes an experimental [data content visualization interface](http://kb.phenoscape.org/#/visualization) that allows interactively exploring how the data content distributes along certain axes (right now these axes are taxonomy and anatomy). Examples as static images (top: data content across groups within otophysi; bottom: data content across parts of the neurocranium):

    [![KB data content across orders within otophysi](https://www.dropbox.com/s/19s1mvny7ccma5z/Screenshot%202017-06-01%2014.23.16.png?raw=1)](http://kb.phenoscape.org/#/visualization)
    [![KB data content across parts of the neurocranium](https://www.dropbox.com/s/r5wu2zi9yd4jo6r/Screenshot%202017-06-01%2014.24.14.png?raw=1)](http://kb.phenoscape.org/#/visualization)
  
### Diagrams and schematics:

* Schematic diagram of the data flow into and out of the KB (Figure 1 in Balhoff _et al_, 2016), which is from the Phenoscape Wiki page on the KB build process:

    [![Phenoscape build process](https://wiki.phenoscape.org/wg/phenoscape/images/8/8c/PhenoscapeKB-build-process.png)](https://wiki.phenoscape.org/wiki/KB_build_process)

* Schematic of the triple model in which data are represented in the KB ([high-res version](https://wiki.phenoscape.org/wg/phenoscape/images/1/18/PhenoscapeKB-RDF-model.png)):

    [![Triple model of the data in the KB](https://wiki.phenoscape.org/wg/phenoscape/images/1/18/PhenoscapeKB-RDF-model.png)](https://wiki.phenoscape.org/wiki/KB_build_process#RDF_data_model)
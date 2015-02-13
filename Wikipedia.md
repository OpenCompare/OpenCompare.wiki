## Process
![Wikipedia miner process](https://github.com/gbecan/PCM/wiki/figs/wikipedia_io_process.png)

## Mining from Wikipedia
* get wikitext (markdown language for describing Wikipedia pages)
* preprocess wikitext
* parse and normalize
* export

## Exporting to Wikitext
[Help:Table](http://en.wikipedia.org/wiki/Help:Table)



The goal of the project org.diverse.PCM.io.Wikipedia is to retrieve the source code of a Wikipedia
comparison pages, and transform it into a PCM model (that can be exported to .pcm, .html or
.csv file). Wikipedia comparison page table are composed of rows (products) and columns (features).


Functionnalities
================

After retrieving the code source from Wikipedia and stored it into a
String variable (code), there is three steps:

Preprocessing
-------------

Replace the Wikipedia template (for example
<span><span>FR</span></span>) with the value displayed on the HTML page
(France/French or whatever) in the String code variable.

Parsing
-------

Parse the String code variable (without template) into a Page object
which is composed by Matrix object, itself composed by Cell object. At
this point we have the translation of the comparison table (Wikipedia
HTML page) into a Java Object (Page).

Normalization
-------------

Normalize the different Page object. For example, it is possible to have
a feature with two sub-columns (F1 composed by C1 and C2). The parsing
will create two features for each sub-column (F1C1 and F1C2).

Now that we have normalized Page objects, we can format them as HTML,
CSV or PCM with the three classes HTMLExporter, CSVExporter and
PCMModelExporter.

![image](figs/pcm_structure.png)

Simplified parsing use case
---------------------------

Wikipedia [*EDIT*]=\> source code [*PREPROCESS*]=\> source code without
template (display that is visible. e.g. replacing
<span><span>FR</span></span>) [*PARSE*]=\> intermediate structure
[*normalization*]=\> HTML | CSV | PCM model=\> WikipediaPageMiner

  *  <span>[*EDIT*] = Templating</span>
  *  <span>[*PREPROCESS*] = `PreprocessVisitor`</span>
  *  <span>[*PARSE*] = `WikipediaPcmParser` , `PageVisitor` ,
    `TableVisitor` , `NodeToTextVisitor`</span>

Simplified PCM class diagram
----------------------------

![image](figs/simplified_data_model.png)


 ingest and display text
  - basic: read from txt file
  - target: ingest webpage and pdfs, vision: run original and autolinks window side by 
side, cf. storyfinder

* broker and interfaces
 - basic: support everything basic: different kinds of queries
 - target: have continuous integration involving swagger


SERVICES

* service for identifying terminology
  - basic: match against word list
  - target: NLP preprocessing with POS-based battern extraction

* service for returning beginnings of Wikipedia pages
  - basic: text and link
  - target: also include picture

* service for returning beginnings of Wikipedia pages
  - basic: text and link
  - target: also include picture

* service for returning taxonomy dags from Wikipedia Category graph

* service for storing nodes, edges and their content
  - basic: triple store plus timestamp; one single database table

* service for retrieving nodes, edges and their content from storage

VISUALIZATION


* choose correct of several possible senses from wikipedia
* expand/browse the categories; make sure to display every node only once
* add typed links between nodes
* add custom nodes
* everything is editable: nodes, edges, their content, their label, even position.
* "document lens" - style display of longer text documents
* information structure:
  - mark span and corresponding node/edge; connect text and viz closely (cf. 
highlighting?)
  - allow to subsume subgraphs into nodes cf: ( BCR = (B-cell 
receptor)--binds-->(antigen) )
  - allow for directed and undirected, typed relations (edges)
  - allow for arbitrary number of edges between nodes
* if you can, avoid popups

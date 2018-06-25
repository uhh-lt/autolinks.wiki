### Test User Management
1. register user
2. user login
3. user logout

***
The next tests assume a fresh User and a cleared browsercache (private instance)
***

### Document Handling Tests: 
1. Upload a document
2. Delete a document
3. Upload the same document
4. Upload the same document (with overwrite disable) -> should fail
5. Upload the same document (with overwrite enabled) -> should succeed
6. Upload a similar documents (a document that contains similar terms).

### Visualization Tests:
### Search:
1. activate demo service
2. search bcell
3. activate findarticle service 
4. search again
5. add relation
6. clear visualization, search again, make sure added relation also appears
7. delete a relation
8. clear visualization, search again, make sure relation doesn't appear
9. add a node 
10. clear visualization, search again, make sure added node also appears
11. delete a node
12. clear visualization, search again, make sure deleted node doesn't appear and connected relations do not appear
13. repeat steps 5-12 with compound nodes

### Test compound nodes
1. create a compound node
2. merge 2 nodes into a compound node
3. delete a node from a compound node
4. delete a compound node

### Test Annotations (with de-selected services)
1. open document
2. browse through sentences, are they complete?
3. select one annotation type
4. select multiple random annotations from multiple sentences
5. connect them (draw relations)
6. delete an annotation resource
7. clear visualization
8. select the same annotation and check if it appears again
9. create annotation with existing type
10. re-open document and check if annotation exists
11. create annotation with non-existing type
12. re-open document and check if annotation exists

### Test Resource Properties 
1. Select a document, select WordToken annotation type
2. In the annotation view, select a function word (e.g. 'a', 'the', ...) which appears in multiple documents
3. open annotation properties
4. check sources
5. follow sources
   1. annotation source
   2. service source
6. update metadata entry
7. clear visualization, select annotation, check if metadata changed
8. update metadata label
9. clear visualization, select annotation, check if node appearance and metadata changed
10. delete metadata entry 
11. clear visualization, select annotation, check if metadata entry is deleted
12. add metadata entry (e.g. label)
13. clear visualization, select annotation, check if metadata entry exists

### Test Resource Properties for relations and compound nodes
1. select a service that returns compound nodes and relations
2. repeat tests from above with relations and compound nodes

### Test Annotations (with selected services)
1. select at least two services
2. select a document, any annotation type, and any annotation
3. check that annotation information appears as well as information from services
4. de-select one service and select one other service
5. click the same annotation as before
6. check that one more compound node from the service appeared

### Usablity Tests:
1. check all buttons are functioning
2. check visualization is smooth


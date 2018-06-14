<a name="NucleusResourceRelationshipDatastore"></a>

## NucleusResourceRelationshipDatastore
**Kind**: global class  

* [NucleusResourceRelationshipDatastore](#NucleusResourceRelationshipDatastore)
    * [new NucleusResourceRelationshipDatastore($datastore)](#new_NucleusResourceRelationshipDatastore_new)
    * [.createRelationshipBetweenSubjectAndObject(subject, predicate, object)](#NucleusResourceRelationshipDatastore+createRelationshipBetweenSubjectAndObject) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.removeRelationshipBetweenSubjectAndObject(subject, predicate, object)](#NucleusResourceRelationshipDatastore+removeRelationshipBetweenSubjectAndObject) ⇒ <code>Promise</code>
    * [.removeAllRelationshipsToVector(vector)](#NucleusResourceRelationshipDatastore+removeAllRelationshipsToVector) ⇒ <code>Promise</code>
    * [.retrieveAllRelationshipsForSubject(subject)](#NucleusResourceRelationshipDatastore+retrieveAllRelationshipsForSubject) ⇒ <code>Promise.&lt;{predicate: String, object: Node}&gt;</code>
    * [.retrieveAllNodesByTypeForAnchorNode(nodeType, anchorNode)](#NucleusResourceRelationshipDatastore+retrieveAllNodesByTypeForAnchorNode) ⇒ <code>Promise.&lt;Array.&lt;Node&gt;&gt;</code>
    * [.retrieveObjectOfRelationshipWithSubject(subject, predicate)](#NucleusResourceRelationshipDatastore+retrieveObjectOfRelationshipWithSubject) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.retrieveSubjectOfRelationshipWithObject(object, predicate)](#NucleusResourceRelationshipDatastore+retrieveSubjectOfRelationshipWithObject) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.parseNode(node)](#NucleusResourceRelationshipDatastore+parseNode) ⇒ <code>Object</code>
    * [.validateVectorFormat(vector)](#NucleusResourceRelationshipDatastore+validateVectorFormat) ⇒ <code>Boolean</code>

<a name="new_NucleusResourceRelationshipDatastore_new"></a>

### new NucleusResourceRelationshipDatastore($datastore)
Creates a resource relationship datastore. The constructor returns a Proxy that interfaces the class and a Promise that resolves once
the server is connected.


| Param | Type |
| --- | --- |
| $datastore | <code>NucleusDatastore</code> | 

<a name="NucleusResourceRelationshipDatastore+createRelationshipBetweenSubjectAndObject"></a>

### nucleusResourceRelationshipDatastore.createRelationshipBetweenSubjectAndObject(subject, predicate, object) ⇒ <code>Promise.&lt;void&gt;</code>
Creates a relationship between the subject and the object.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| subject | <code>String</code> | 
| predicate | <code>String</code> | 
| object | <code>String</code> | 

<a name="NucleusResourceRelationshipDatastore+removeRelationshipBetweenSubjectAndObject"></a>

### nucleusResourceRelationshipDatastore.removeRelationshipBetweenSubjectAndObject(subject, predicate, object) ⇒ <code>Promise</code>
Removes a relationship between a subject and an object.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| subject | <code>String</code> \| <code>Node</code> | 
| predicate | <code>String</code> \| <code>Node</code> | 
| object | <code>String</code> \| <code>Node</code> | 

<a name="NucleusResourceRelationshipDatastore+removeAllRelationshipsToVector"></a>

### nucleusResourceRelationshipDatastore.removeAllRelationshipsToVector(vector) ⇒ <code>Promise</code>
Removes all relationship to the vector.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| vector | <code>String</code> \| <code>Node</code> | 

<a name="NucleusResourceRelationshipDatastore+retrieveAllRelationshipsForSubject"></a>

### nucleusResourceRelationshipDatastore.retrieveAllRelationshipsForSubject(subject) ⇒ <code>Promise.&lt;{predicate: String, object: Node}&gt;</code>
Retrieves all the relationship for a given subject node.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| subject | <code>String</code> \| <code>Node</code> \| <code>Array.&lt;String&gt;</code> \| <code>Array.&lt;Node&gt;</code> | 

<a name="NucleusResourceRelationshipDatastore+retrieveAllNodesByTypeForAnchorNode"></a>

### nucleusResourceRelationshipDatastore.retrieveAllNodesByTypeForAnchorNode(nodeType, anchorNode) ⇒ <code>Promise.&lt;Array.&lt;Node&gt;&gt;</code>
Retrieves all nodes by type for an anchor node given its ID.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| nodeType | <code>String</code> | 
| anchorNode | <code>String</code> \| <code>Node</code> | 

<a name="NucleusResourceRelationshipDatastore+retrieveObjectOfRelationshipWithSubject"></a>

### nucleusResourceRelationshipDatastore.retrieveObjectOfRelationshipWithSubject(subject, predicate) ⇒ <code>Promise.&lt;Array&gt;</code>
Retrieves the object of a subject's relationship.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| subject | <code>String</code> | 
| predicate | <code>String</code> | 

<a name="NucleusResourceRelationshipDatastore+retrieveSubjectOfRelationshipWithObject"></a>

### nucleusResourceRelationshipDatastore.retrieveSubjectOfRelationshipWithObject(object, predicate) ⇒ <code>Promise.&lt;Array&gt;</code>
Retrieves the subject of an object's relationship.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| object | <code>String</code> | 
| predicate | <code>String</code> | 

<a name="NucleusResourceRelationshipDatastore+parseNode"></a>

### nucleusResourceRelationshipDatastore.parseNode(node) ⇒ <code>Object</code>
Parses a string node to an object node.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| node | <code>String</code> | 

<a name="NucleusResourceRelationshipDatastore+validateVectorFormat"></a>

### nucleusResourceRelationshipDatastore.validateVectorFormat(vector) ⇒ <code>Boolean</code>
Validates that a vector is a resource type and a resource ID.

**Kind**: instance method of [<code>NucleusResourceRelationshipDatastore</code>](#NucleusResourceRelationshipDatastore)  

| Param | Type |
| --- | --- |
| vector | <code>String</code> | 


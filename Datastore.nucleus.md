# Global





* * *

## Class: NucleusDatastore



## Class: NucleusDatastore
Creates a Redis client. The constructor returns a Proxy that interfaces the class and a Promise that resolves once
the server is connected.

### NucleusDatastore.addItemToHashFieldByName(itemKey, itemField, item, hashList) 

Adds an item to a hash given a field and its key. `HMSET key field value`

**Parameters**

**itemKey**: `String`, Adds an item to a hash given a field and its key. `HMSET key field value`

**itemField**: `String`, Adds an item to a hash given a field and its key. `HMSET key field value`

**item**: `*`, Adds an item to a hash given a field and its key. `HMSET key field value`

**hashList**: `Array`, Adds an item to a hash given a field and its key. `HMSET key field value`

**Returns**: `Promise.&lt;*&gt;`

### NucleusDatastore.addItemToListByName(itemKey, item, itemList) 

Adds an item to a list given its key. `LPUSH key value`

**Parameters**

**itemKey**: `String`, Adds an item to a list given its key. `LPUSH key value`

**item**: `*`, Adds an item to a list given its key. `LPUSH key value`

**itemList**: `Array`, Adds an item to a list given its key. `LPUSH key value`

**Returns**: `Promise.&lt;*&gt;`

### NucleusDatastore.addItemToSetByName(itemKey, item) 

Adds an item to a set. `SADD key value`

**Parameters**

**itemKey**: `String`, Adds an item to a set. `SADD key value`

**item**: `String`, Adds an item to a set. `SADD key value`

**Returns**: `Promise.&lt;*&gt;`

### NucleusDatastore.addTripleToHexastore(itemKey, subject, predicate, object) 

Adds a triple to a hexastore.

**Parameters**

**itemKey**: `String`, Adds a triple to a hexastore.

**subject**: `String`, Adds a triple to a hexastore.

**predicate**: `String`, Adds a triple to a hexastore.

**object**: `String`, Adds a triple to a hexastore.

**Returns**: `Promise.&lt;void&gt;`

### NucleusDatastore.createItem(itemKey, item) 

Creates an item. `SET key value`

**Parameters**

**itemKey**: `String`, Creates an item. `SET key value`

**item**: `*`, Creates an item. `SET key value`

**Returns**: `Promise.&lt;*&gt;`

### NucleusDatastore.destroy() 

Destroys the Redis connection.

**Returns**: `Promise`

### NucleusDatastore.duplicateConnection(datastoreName) 

Duplicates the connection.

**Parameters**

**datastoreName**: `String`, Duplicates the connection.

**Returns**: `NucleusDatastore`

### NucleusDatastore.evaluateLUAScript(LUAscript, argumentList) 

Evaluates a LUA script.

**Parameters**

**LUAscript**: `String`, Evaluates a LUA script.

**argumentList**: `Array`, Evaluates a LUA script.

**Returns**: `Promise.&lt;*&gt;`

### NucleusDatastore.executeHandlerCallbackForChannelName(channelName, $event) 

Executes all handler callback for a given channel name.

**Parameters**

**channelName**: `String`, Executes all handler callback for a given channel name.

**$event**: `NucleusEvent`, Executes all handler callback for a given channel name.

**Returns**: `Promise`

### NucleusDatastore.itemIsMemberOfSet(itemKey, item) 

Verifies if an item is part of a given item set.

**Parameters**

**itemKey**: `String`, Verifies if an item is part of a given item set.

**item**: `String`, Verifies if an item is part of a given item set.

**Returns**: `Promise.&lt;Object&gt;`

### NucleusDatastore.handleEventByChannelName(channelName, handlerCallback) 

Handles event published to a specific channel given a handler callback.

**Parameters**

**channelName**: `String`, Handles event published to a specific channel given a handler callback.

**handlerCallback**: `function`, Handles event published to a specific channel given a handler callback.

**Returns**: `Promise.&lt;Object&gt;`

### NucleusDatastore.handleRedisEvent(argumentList) 

Handles Redis event.

**Parameters**

**argumentList**: `Array.&lt;String&gt;`, Handles Redis event.


### NucleusDatastore.removeAllTriplesFromHexastoreByVector(itemKey, vector) 

Removes a triple from a hexastore given the subject vector.
This will remove every relationship where the given vector is subject or object.

**Parameters**

**itemKey**: `String`, Removes a triple from a hexastore given the subject vector.
This will remove every relationship where the given vector is subject or object.

**vector**: `String`, Removes a triple from a hexastore given the subject vector.
This will remove every relationship where the given vector is subject or object.

**Returns**: `Promise.&lt;void&gt;`

### NucleusDatastore.removeItemByName(itemKey) 

Removes an item given its key. `DEL key`

**Parameters**

**itemKey**: `String`, Removes an item given its key. `DEL key`

**Returns**: `Promise.&lt;null&gt;`

### NucleusDatastore.removeItemFromFieldByName(itemKey, itemField) 

Removes an item from a hash given a field. `HMDEL key field`

**Parameters**

**itemKey**: `String`, Removes an item from a hash given a field. `HMDEL key field`

**itemField**: `String`, Removes an item from a hash given a field. `HMDEL key field`

**Returns**: `Promise.&lt;null&gt;`

### NucleusDatastore.retrieveAllItemsFromHashByName(itemKey) 

Retrieves all the items from a hash given its name. `HGETALL key`

**Parameters**

**itemKey**: , Retrieves all the items from a hash given its name. `HGETALL key`

**Returns**: `Promise.&lt;Array&gt;`

### NucleusDatastore.retrieveItemByName(itemKey) 

Retrieves an item given its key. `GET key`

**Parameters**

**itemKey**: `String`, Retrieves an item given its key. `GET key`

**Returns**: `Promise.&lt;*&gt;`

### NucleusDatastore.retrieveItemFromHashFieldByName(itemKey, itemField, itemFieldList) 

Remove an item from a hash given an item field. `HMDEL key field`

**Parameters**

**itemKey**: `String`, Remove an item from a hash given an item field. `HMDEL key field`

**itemField**: `String`, Remove an item from a hash given an item field. `HMDEL key field`

**itemFieldList**: `Array.&lt;String&gt;`, Remove an item from a hash given an item field. `HMDEL key field`

**Returns**: `Promise.&lt;*&gt;`

### NucleusDatastore.retrieveItemFromListDeferred(itemKey) 

Retrieves an item from a list but blocks the client if the list is empty. `BRPOP key timeout`

**Parameters**

**itemKey**: `String`, Retrieves an item from a list but blocks the client if the list is empty. `BRPOP key timeout`

**Returns**: `Promise`

### NucleusDatastore.retrieveRelationshipListFromHexastore(itemName, subject, object) 

Retrieves the relationship between a subject and an object from a hexastore.

**Parameters**

**itemName**: `String`, Retrieves the relationship between a subject and an object from a hexastore.

**subject**: `String`, Retrieves the relationship between a subject and an object from a hexastore.

**object**: `String`, Retrieves the relationship between a subject and an object from a hexastore.

**Returns**: `Promise.&lt;Array.&lt;String&gt;&gt;`

### NucleusDatastore.retrieveVectorByIndexSchemeFromHexastore(itemName, indexingScheme, vectorA, vectorB) 

Retrieves the any vector from any triple given the index scheme from a hexastore.

**Parameters**

**itemName**: `String`, Retrieves the any vector from any triple given the index scheme from a hexastore.

**indexingScheme**: `String`, Retrieves the any vector from any triple given the index scheme from a hexastore.

**vectorA**: `String`, Retrieves the any vector from any triple given the index scheme from a hexastore.

**vectorB**: `String`, Retrieves the any vector from any triple given the index scheme from a hexastore.

**Returns**: `Promise.&lt;Array.&lt;String&gt;&gt;`

**Example**:
```js
async $datastore.addTripleToHexastore('ResourceRelationship', userID, 'isMember', userGroupID);
const relationshipList = async $datastore.retrieveVectorByIndexSchemeFromHexastore('ResourceRelationship', 'SOP', userID, userGroupID);
```

### NucleusDatastore.subscribeToChannelName(channelName) 

Subscribes the client to a channel given its name.

**Parameters**

**channelName**: `String`, Subscribes the client to a channel given its name.

**Returns**: `Promise`

### NucleusDatastore.unsubscribeFromChannelName(channelName) 

Unsubscribes the client from a channel given its name.

**Parameters**

**channelName**: `String`, Unsubscribes the client from a channel given its name.

**Returns**: `Promise`

### NucleusDatastore.parseHashItem(itemList) 

Parses a hash item list into an object.

**Parameters**

**itemList**: `Array`, Parses a hash item list into an object.

**Returns**: `Object`

### NucleusDatastore.parseItem(item) 

Parses an item to a native data type.

**Parameters**

**item**: `String`, Parses an item to a native data type.

**Returns**: `*`

### NucleusDatastore.stringifyItem(item) 

Stringifies a native data type.

**Parameters**

**item**: `*`, Stringifies a native data type.

**Returns**: `String`



* * *



**Author:** Sebastien Filion



**Overview:** Define the Nucleus Datastore class that wraps a Redis client.


<a name="NucleusDatastore"></a>

## NucleusDatastore
**Kind**: global class  

* [NucleusDatastore](#NucleusDatastore)
    * [new NucleusDatastore(datastoreName, options)](#new_NucleusDatastore_new)
    * _instance_
        * [.addItemToHashFieldByName(itemKey, [itemField], [item], [...hashList])](#NucleusDatastore+addItemToHashFieldByName) ⇒ <code>Promise.&lt;\*&gt;</code>
        * [.addItemToListByName(itemKey, item, [itemList])](#NucleusDatastore+addItemToListByName) ⇒ <code>Promise.&lt;\*&gt;</code>
        * [.addItemToSetByName(itemKey, item)](#NucleusDatastore+addItemToSetByName) ⇒ <code>Promise.&lt;\*&gt;</code>
        * [.addTripleToHexastore(itemKey, subject, predicate, object)](#NucleusDatastore+addTripleToHexastore) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.createItem(itemKey, item)](#NucleusDatastore+createItem) ⇒ <code>Promise.&lt;\*&gt;</code>
        * [.destroy()](#NucleusDatastore+destroy) ⇒ <code>Promise</code>
        * [.duplicateConnection([datastoreName])](#NucleusDatastore+duplicateConnection) ⇒ [<code>NucleusDatastore</code>](#NucleusDatastore)
        * [.evaluateLUAScript(LUAscript, ...argumentList)](#NucleusDatastore+evaluateLUAScript) ⇒ <code>Promise.&lt;\*&gt;</code>
        * [.executeHandlerCallbackForChannelName(channelName, $event)](#NucleusDatastore+executeHandlerCallbackForChannelName) ⇒ <code>Promise</code>
        * [.itemIsMemberOfSet(itemKey, item)](#NucleusDatastore+itemIsMemberOfSet) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.handleEventByChannelName(channelName, handlerCallback)](#NucleusDatastore+handleEventByChannelName) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.handleRedisEvent(...argumentList)](#NucleusDatastore+handleRedisEvent)
        * [.removeAllTriplesFromHexastoreByVector(itemKey, vector)](#NucleusDatastore+removeAllTriplesFromHexastoreByVector) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.removeItemByName(itemKey)](#NucleusDatastore+removeItemByName) ⇒ <code>Promise.&lt;null&gt;</code>
        * [.removeItemFromFieldByName(itemKey, itemField)](#NucleusDatastore+removeItemFromFieldByName) ⇒ <code>Promise.&lt;null&gt;</code>
        * [.retrieveAllItemsFromHashByName(itemKey)](#NucleusDatastore+retrieveAllItemsFromHashByName) ⇒ <code>Promise.&lt;Array&gt;</code>
        * [.retrieveItemByName(itemKey)](#NucleusDatastore+retrieveItemByName) ⇒ <code>Promise.&lt;\*&gt;</code>
        * [.retrieveItemFromHashFieldByName(itemKey, [itemField], [...itemFieldList])](#NucleusDatastore+retrieveItemFromHashFieldByName) ⇒ <code>Promise.&lt;\*&gt;</code>
        * [.retrieveItemFromListDeferred(itemKey)](#NucleusDatastore+retrieveItemFromListDeferred) ⇒ <code>Promise</code>
        * [.retrieveRelationshipListFromHexastore(itemName, subject, object)](#NucleusDatastore+retrieveRelationshipListFromHexastore) ⇒ <code>Promise.&lt;Array.&lt;String&gt;&gt;</code>
        * [.retrieveVectorByIndexSchemeFromHexastore(itemName, indexingScheme, vectorA, vectorB)](#NucleusDatastore+retrieveVectorByIndexSchemeFromHexastore) ⇒ <code>Promise.&lt;Array.&lt;String&gt;&gt;</code>
        * [.searchItemInHashByName(itemKey, [fieldName], [fieldNameList])](#NucleusDatastore+searchItemInHashByName) ⇒ <code>\*</code>
        * [.subscribeToChannelName(channelName)](#NucleusDatastore+subscribeToChannelName) ⇒ <code>Promise</code>
        * [.unsubscribeFromChannelName(channelName)](#NucleusDatastore+unsubscribeFromChannelName) ⇒ <code>Promise</code>
    * _static_
        * [.collapseObjectToDotNotation(object)](#NucleusDatastore.collapseObjectToDotNotation) ⇒ <code>Object</code>
        * [.expandDotNotationObject(object)](#NucleusDatastore.expandDotNotationObject) ⇒ <code>Object</code>
        * [.parseHashItem(itemList)](#NucleusDatastore.parseHashItem) ⇒ <code>Object</code>
        * [.parseItem(item)](#NucleusDatastore.parseItem) ⇒ <code>\*</code>
        * [.stringifyItem(item)](#NucleusDatastore.stringifyItem) ⇒ <code>String</code>

<a name="new_NucleusDatastore_new"></a>

### new NucleusDatastore(datastoreName, options)
Creates a Redis client. The constructor returns a Proxy that interfaces the class and a Promise that resolves once
the server is connected.


| Param | Type | Default |
| --- | --- | --- |
| datastoreName | <code>String</code> | <code>Untitled</code> | 
| options | <code>Object</code> |  | 
| [options.index] | <code>Number</code> | <code>0</code> | 
| [options.port] | <code>Number</code> | <code>6379</code> | 
| [options.URL] | <code>String</code> | <code>&quot;localhost&quot;</code> | 

<a name="NucleusDatastore+addItemToHashFieldByName"></a>

### nucleusDatastore.addItemToHashFieldByName(itemKey, [itemField], [item], [...hashList]) ⇒ <code>Promise.&lt;\*&gt;</code>
Adds an item to a hash given a field and its key. `HMSET key field value`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.
- Will throw an error if the item field is missing or an empty string.
- Will throw an error if an inconsistent list of item field and item is passed.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| [itemField] | <code>String</code> | 
| [item] | <code>\*</code> | 
| [...hashList] | <code>Array</code> | 

<a name="NucleusDatastore+addItemToListByName"></a>

### nucleusDatastore.addItemToListByName(itemKey, item, [itemList]) ⇒ <code>Promise.&lt;\*&gt;</code>
Adds an item to a list given its key. `LPUSH key value`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| item | <code>\*</code> | 
| [itemList] | <code>Array</code> | 

<a name="NucleusDatastore+addItemToSetByName"></a>

### nucleusDatastore.addItemToSetByName(itemKey, item) ⇒ <code>Promise.&lt;\*&gt;</code>
Adds an item to a set. `SADD key value`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.
- Will throw an error if the item is not a string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| item | <code>String</code> | 

<a name="NucleusDatastore+addTripleToHexastore"></a>

### nucleusDatastore.addTripleToHexastore(itemKey, subject, predicate, object) ⇒ <code>Promise.&lt;void&gt;</code>
Adds a triple to a hexastore.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.
- Will throw an error if the subject is not a string.
- Will throw an error if the predicate is not a string.
- Will throw an error if the object is not a string.

**See**: [Hexastore paper](http://www.vldb.org/pvldb/1/1453965.pdf)  

| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| subject | <code>String</code> | 
| predicate | <code>String</code> | 
| object | <code>String</code> | 

<a name="NucleusDatastore+createItem"></a>

### nucleusDatastore.createItem(itemKey, item) ⇒ <code>Promise.&lt;\*&gt;</code>
Creates an item. `SET key value`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| item | <code>\*</code> | 

<a name="NucleusDatastore+destroy"></a>

### nucleusDatastore.destroy() ⇒ <code>Promise</code>
Destroys the Redis connection.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
<a name="NucleusDatastore+duplicateConnection"></a>

### nucleusDatastore.duplicateConnection([datastoreName]) ⇒ [<code>NucleusDatastore</code>](#NucleusDatastore)
Duplicates the connection.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type | Default |
| --- | --- | --- |
| [datastoreName] | <code>String</code> | <code>&#x60;${this.name}Duplicate&#x60;</code> | 

<a name="NucleusDatastore+evaluateLUAScript"></a>

### nucleusDatastore.evaluateLUAScript(LUAscript, ...argumentList) ⇒ <code>Promise.&lt;\*&gt;</code>
Evaluates a LUA script.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| LUAscript | <code>String</code> | 
| ...argumentList | <code>Array</code> | 

<a name="NucleusDatastore+executeHandlerCallbackForChannelName"></a>

### nucleusDatastore.executeHandlerCallbackForChannelName(channelName, $event) ⇒ <code>Promise</code>
Executes all handler callback for a given channel name.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 
| $event | <code>NucleusEvent</code> | 

<a name="NucleusDatastore+itemIsMemberOfSet"></a>

### nucleusDatastore.itemIsMemberOfSet(itemKey, item) ⇒ <code>Promise.&lt;Object&gt;</code>
Verifies if an item is part of a given item set.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.
- Will throw an error if the item is not a string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| item | <code>String</code> | 

<a name="NucleusDatastore+handleEventByChannelName"></a>

### nucleusDatastore.handleEventByChannelName(channelName, handlerCallback) ⇒ <code>Promise.&lt;Object&gt;</code>
Handles event published to a specific channel given a handler callback.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 
| handlerCallback | <code>function</code> | 

<a name="NucleusDatastore+handleRedisEvent"></a>

### nucleusDatastore.handleRedisEvent(...argumentList)
Handles Redis event.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| ...argumentList | <code>Array.&lt;String&gt;</code> | 

<a name="NucleusDatastore+removeAllTriplesFromHexastoreByVector"></a>

### nucleusDatastore.removeAllTriplesFromHexastoreByVector(itemKey, vector) ⇒ <code>Promise.&lt;void&gt;</code>
Removes a triple from a hexastore given the subject vector.
This will remove every relationship where the given vector is subject or object.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.
- Will throw an error if the vector is not a string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| vector | <code>String</code> | 

<a name="NucleusDatastore+removeItemByName"></a>

### nucleusDatastore.removeItemByName(itemKey) ⇒ <code>Promise.&lt;null&gt;</code>
Removes an item given its key. `DEL key`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 

<a name="NucleusDatastore+removeItemFromFieldByName"></a>

### nucleusDatastore.removeItemFromFieldByName(itemKey, itemField) ⇒ <code>Promise.&lt;null&gt;</code>
Removes an item from a hash given a field. `HMDEL key field`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.
- Will throw an error if the item field is missing or an empty string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| itemField | <code>String</code> | 

<a name="NucleusDatastore+retrieveAllItemsFromHashByName"></a>

### nucleusDatastore.retrieveAllItemsFromHashByName(itemKey) ⇒ <code>Promise.&lt;Array&gt;</code>
Retrieves all the items from a hash given its name. `HGETALL key`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.


| Param |
| --- |
| itemKey | 

<a name="NucleusDatastore+retrieveItemByName"></a>

### nucleusDatastore.retrieveItemByName(itemKey) ⇒ <code>Promise.&lt;\*&gt;</code>
Retrieves an item given its key. `GET key`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 

<a name="NucleusDatastore+retrieveItemFromHashFieldByName"></a>

### nucleusDatastore.retrieveItemFromHashFieldByName(itemKey, [itemField], [...itemFieldList]) ⇒ <code>Promise.&lt;\*&gt;</code>
Remove an item from a hash given an item field. `HMDEL key field`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**Throws**:

- Will throw an error if the item key is missing or an empty string.
- Will throw an error if the item field is missing or an empty string.


| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| [itemField] | <code>String</code> | 
| [...itemFieldList] | <code>Array.&lt;String&gt;</code> | 

<a name="NucleusDatastore+retrieveItemFromListDeferred"></a>

### nucleusDatastore.retrieveItemFromListDeferred(itemKey) ⇒ <code>Promise</code>
Retrieves an item from a list but blocks the client if the list is empty. `BRPOP key timeout`

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 

<a name="NucleusDatastore+retrieveRelationshipListFromHexastore"></a>

### nucleusDatastore.retrieveRelationshipListFromHexastore(itemName, subject, object) ⇒ <code>Promise.&lt;Array.&lt;String&gt;&gt;</code>
Retrieves the relationship between a subject and an object from a hexastore.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| itemName | <code>String</code> | 
| subject | <code>String</code> | 
| object | <code>String</code> | 

<a name="NucleusDatastore+retrieveVectorByIndexSchemeFromHexastore"></a>

### nucleusDatastore.retrieveVectorByIndexSchemeFromHexastore(itemName, indexingScheme, vectorA, vectorB) ⇒ <code>Promise.&lt;Array.&lt;String&gt;&gt;</code>
Retrieves the any vector from any triple given the index scheme from a hexastore.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  
**See**: [Hexastore paper](http://www.vldb.org/pvldb/1/1453965.pdf)  

| Param | Type | Default |
| --- | --- | --- |
| itemName | <code>String</code> |  | 
| indexingScheme | <code>String</code> | <code>SPO,SOP,OPS,OSP,PSO,POS</code> | 
| vectorA | <code>String</code> |  | 
| vectorB | <code>String</code> |  | 

**Example**  
```js
async $datastore.addTripleToHexastore('ResourceRelationship', userID, 'isMember', userGroupID);
const relationshipList = async $datastore.retrieveVectorByIndexSchemeFromHexastore('ResourceRelationship', 'SOP', userID, userGroupID);
```
<a name="NucleusDatastore+searchItemInHashByName"></a>

### nucleusDatastore.searchItemInHashByName(itemKey, [fieldName], [fieldNameList]) ⇒ <code>\*</code>
Searches for items in a hash given its name.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| itemKey | <code>String</code> | 
| [fieldName] | <code>String</code> | 
| [fieldNameList] | <code>Array.&lt;String&gt;</code> | 

**Example**  
```js
$datastore.searchItemInHashByName('UserSettings', 'localization');
$datastore.searchItemInHashByName('UserSettings', 'localization.defaultLanguageISO');
$datastore.searchItemInHashByName('UserSettings', ['localization', 'notifications');
$datastore.searchItemInHashByName('UserSettings', ['localization.defaultLanguageISO', 'notifications.channels.email']);
```
<a name="NucleusDatastore+subscribeToChannelName"></a>

### nucleusDatastore.subscribeToChannelName(channelName) ⇒ <code>Promise</code>
Subscribes the client to a channel given its name.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 

<a name="NucleusDatastore+unsubscribeFromChannelName"></a>

### nucleusDatastore.unsubscribeFromChannelName(channelName) ⇒ <code>Promise</code>
Unsubscribes the client from a channel given its name.

**Kind**: instance method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 

<a name="NucleusDatastore.collapseObjectToDotNotation"></a>

### NucleusDatastore.collapseObjectToDotNotation(object) ⇒ <code>Object</code>
Collaps an object to a dot notation object.

**Kind**: static method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| object | <code>Object</code> | 

**Example**  
```js
const collapsedObject = NucleusDatastore.collapseObjectToDotNotation({ a: { b: 'B' } });
collapsedObject['a.b'] === 'B';
```
<a name="NucleusDatastore.expandDotNotationObject"></a>

### NucleusDatastore.expandDotNotationObject(object) ⇒ <code>Object</code>
Expands a dot notation object.

**Kind**: static method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| object | <code>Object</code> | 

**Example**  
```js
const expandedObject = NucleusDatastore.expandDotNotationObject({ 'a.b': 'B' });
expandedObject.a.b === 'B';
```
<a name="NucleusDatastore.parseHashItem"></a>

### NucleusDatastore.parseHashItem(itemList) ⇒ <code>Object</code>
Parses a hash item list into an object.

**Kind**: static method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| itemList | <code>Array</code> | 

<a name="NucleusDatastore.parseItem"></a>

### NucleusDatastore.parseItem(item) ⇒ <code>\*</code>
Parses an item to a native data type.

**Kind**: static method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| item | <code>String</code> | 

<a name="NucleusDatastore.stringifyItem"></a>

### NucleusDatastore.stringifyItem(item) ⇒ <code>String</code>
Stringifies a native data type.

**Kind**: static method of [<code>NucleusDatastore</code>](#NucleusDatastore)  

| Param | Type |
| --- | --- |
| item | <code>\*</code> | 


## Classes

<dl>
<dt><a href="#NucleusResource">NucleusResource</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#ID">ID</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#ID">ID</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#meta">meta</a> : <code>Object</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#NucleusResource">NucleusResource</a></dt>
<dd></dd>
</dl>

<a name="NucleusResource"></a>

## NucleusResource
**Kind**: global class  

* [NucleusResource](#NucleusResource)
    * [new NucleusResource(resourceType, {Object, resourceAttributes, resourceMeta, authorUserID)](#new_NucleusResource_new)
    * [.generateAttributeProxy(object)](#NucleusResource.generateAttributeProxy) ⇒ <code>Proxy</code>

<a name="new_NucleusResource_new"></a>

### new NucleusResource(resourceType, {Object, resourceAttributes, resourceMeta, authorUserID)
Creates a Nucleus Resource.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| resourceType | <code>String</code> | <code>Undefined</code> |  |
| {Object |  |  | resourceStructure |
| resourceAttributes | <code>Object</code> |  |  |
| resourceMeta | <code>Object</code> |  |  |
| authorUserID | <code>String</code> |  |  |

**Example**  
```js
const $resource = new NucleusResource();
```
<a name="NucleusResource.generateAttributeProxy"></a>

### NucleusResource.generateAttributeProxy(object) ⇒ <code>Proxy</code>
Generates an attribute proxy, it will ensure that any property gets stringify as JSON.

**Kind**: static method of [<code>NucleusResource</code>](#NucleusResource)  

| Param | Type |
| --- | --- |
| object | <code>Object</code> | 

<a name="ID"></a>

## ID : <code>String</code>
**Kind**: global variable  
<a name="ID"></a>

## ID : <code>String</code>
**Kind**: global variable  
<a name="meta"></a>

## meta : <code>Object</code>
**Kind**: global variable  
<a name="NucleusResource"></a>

## NucleusResource
**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| ID | <code>String</code> | 
| meta | <code>Object</code> | 
| meta.createdISOTime | <code>String</code> | 
| [meta.modifiedISOTime] | <code>String</code> | 
| [meta.originUserID] | <code>String</code> | 


* [NucleusResource](#NucleusResource)
    * [new NucleusResource(resourceType, {Object, resourceAttributes, resourceMeta, authorUserID)](#new_NucleusResource_new)
    * [.generateAttributeProxy(object)](#NucleusResource.generateAttributeProxy) ⇒ <code>Proxy</code>

<a name="new_NucleusResource_new"></a>

### new NucleusResource(resourceType, {Object, resourceAttributes, resourceMeta, authorUserID)
Creates a Nucleus Resource.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| resourceType | <code>String</code> | <code>Undefined</code> |  |
| {Object |  |  | resourceStructure |
| resourceAttributes | <code>Object</code> |  |  |
| resourceMeta | <code>Object</code> |  |  |
| authorUserID | <code>String</code> |  |  |

**Example**  
```js
const $resource = new NucleusResource();
```
<a name="NucleusResource.generateAttributeProxy"></a>

### NucleusResource.generateAttributeProxy(object) ⇒ <code>Proxy</code>
Generates an attribute proxy, it will ensure that any property gets stringify as JSON.

**Kind**: static method of [<code>NucleusResource</code>](#NucleusResource)  

| Param | Type |
| --- | --- |
| object | <code>Object</code> | 


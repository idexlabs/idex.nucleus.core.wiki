## Classes

<dl>
<dt><a href="#NucleusEvent">NucleusEvent</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#name">name</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#message">message</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#originUserID">originUserID</a> : <code>String</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#NucleusEvent">NucleusEvent</a></dt>
<dd></dd>
</dl>

<a name="NucleusEvent"></a>

## NucleusEvent
**Kind**: global class  
<a name="new_NucleusEvent_new"></a>

### new NucleusEvent(eventName, eventMessage, [options])
Creates a Nucleus Event.

**Throws**:

- Will throw an error if the event name is missing or an empty string.


| Param | Type |
| --- | --- |
| eventName | <code>String</code> | 
| eventMessage | <code>Object</code> | 
| [options] | <code>Object</code> | 
| [options.originEngineID] | <code>String</code> | 
| [options.originEngineName] | <code>String</code> | 
| [options.originProcessID] | <code>String</code> | 

**Example**  
```js
const event = new NucleusEvent(eventName, eventMessage, options);
```
<a name="name"></a>

## name : <code>String</code>
**Kind**: global variable  
<a name="message"></a>

## message : <code>Object</code>
**Kind**: global variable  
<a name="originUserID"></a>

## originUserID : <code>String</code>
**Kind**: global variable  
<a name="NucleusEvent"></a>

## NucleusEvent
**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| ID | <code>String</code> | 
| meta | <code>Object</code> | 
| meta.createdISOTime | <code>String</code> | 
| meta.originEngineID | <code>String</code> | 
| meta.originEngineName | <code>String</code> | 
| meta.originProcessID | <code>String</code> | 
| name | <code>String</code> | 
| message | <code>Object</code> | 

<a name="new_NucleusEvent_new"></a>

### new NucleusEvent(eventName, eventMessage, [options])
Creates a Nucleus Event.

**Throws**:

- Will throw an error if the event name is missing or an empty string.


| Param | Type |
| --- | --- |
| eventName | <code>String</code> | 
| eventMessage | <code>Object</code> | 
| [options] | <code>Object</code> | 
| [options.originEngineID] | <code>String</code> | 
| [options.originEngineName] | <code>String</code> | 
| [options.originProcessID] | <code>String</code> | 

**Example**  
```js
const event = new NucleusEvent(eventName, eventMessage, options);
```

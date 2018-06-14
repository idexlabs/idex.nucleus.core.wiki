# Global





* * *

## Class: NucleusAction



## Class: NucleusAction
Creates a Nucleus Action.

**name**: `String` , Creates a Nucleus Action.
**originalMessage**: `Object` , Creates a Nucleus Action.
**originUserID**: `String` , Creates a Nucleus Action.
**CompletedActionStatus**:  , Creates a Nucleus Action.
**FailedActionStatus**:  , Creates a Nucleus Action.
**PendingActionStatus**:  , Creates a Nucleus Action.
**ProcessingActionStatus**:  , Creates a Nucleus Action.
**NucleusActionStatusWeightList**:  , Creates a Nucleus Action.
### NucleusAction.updateMessage(actionMessage) 

Updates the Nucleus Action final message.

**Parameters**

**actionMessage**: `Object`, Updates the Nucleus Action final message.


### NucleusAction.updateStatus(actionStatus) 

Updates the Nucleus Action status.

**Parameters**

**actionStatus**: `String`, Updates the Nucleus Action status.


**Example**:
```js
$action.updateStatus(NucleusAction.CompletedActionStatus);
```



* * *



**Author:** Sebastien Filion



**Overview:** Define the Nucleus Action class that is used to create an action.


## Classes

<dl>
<dt><a href="#NucleusAction">NucleusAction</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#name">name</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#originalMessage">originalMessage</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#originUserID">originUserID</a> : <code>String</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#NucleusAction">NucleusAction</a></dt>
<dd></dd>
</dl>

<a name="NucleusAction"></a>

## NucleusAction
**Kind**: global class  

* [NucleusAction](#NucleusAction)
    * [new NucleusAction(actionName, actionMessage, [options])](#new_NucleusAction_new)
    * _instance_
        * [.updateMessage(actionMessage)](#NucleusAction+updateMessage)
        * [.updateStatus(actionStatus)](#NucleusAction+updateStatus)
    * _static_
        * [.CompletedActionStatus](#NucleusAction.CompletedActionStatus)
        * [.FailedActionStatus](#NucleusAction.FailedActionStatus)
        * [.PendingActionStatus](#NucleusAction.PendingActionStatus)
        * [.ProcessingActionStatus](#NucleusAction.ProcessingActionStatus)
        * [.NucleusActionStatusWeightList](#NucleusAction.NucleusActionStatusWeightList)

<a name="new_NucleusAction_new"></a>

### new NucleusAction(actionName, actionMessage, [options])
Creates a Nucleus Action.

**Throws**:

- Will throw an error if the action name is missing or an empty string.


| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 
| actionMessage | <code>Object</code> | 
| [options] | <code>Object</code> | 
| [options.originEngineID] | <code>String</code> | 
| [options.originEngineName] | <code>String</code> | 
| [options.originProcessID] | <code>String</code> | 
| [options.originUserID] | <code>String</code> | 

**Example**  
```js
const $action = new NucleusAction(actionName, actionMessage, options);
const $action = new NucleusAction({ meta: { ... }, name: actionName, originalMessage: actionMessage,... });
```
<a name="NucleusAction+updateMessage"></a>

### nucleusAction.updateMessage(actionMessage)
Updates the Nucleus Action final message.

**Kind**: instance method of [<code>NucleusAction</code>](#NucleusAction)  
**Throws**:

- Will throw an error if the action message is not an object.


| Param | Type |
| --- | --- |
| actionMessage | <code>Object</code> | 

<a name="NucleusAction+updateStatus"></a>

### nucleusAction.updateStatus(actionStatus)
Updates the Nucleus Action status.

**Kind**: instance method of [<code>NucleusAction</code>](#NucleusAction)  

| Param | Type |
| --- | --- |
| actionStatus | <code>String</code> | 

**Example**  
```js
$action.updateStatus(NucleusAction.CompletedActionStatus);
```
<a name="NucleusAction.CompletedActionStatus"></a>

### NucleusAction.CompletedActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.FailedActionStatus"></a>

### NucleusAction.FailedActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.PendingActionStatus"></a>

### NucleusAction.PendingActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.ProcessingActionStatus"></a>

### NucleusAction.ProcessingActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.NucleusActionStatusWeightList"></a>

### NucleusAction.NucleusActionStatusWeightList
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="name"></a>

## name : <code>String</code>
**Kind**: global variable  
<a name="originalMessage"></a>

## originalMessage : <code>Object</code>
**Kind**: global variable  
<a name="originUserID"></a>

## originUserID : <code>String</code>
**Kind**: global variable  
<a name="NucleusActionStatusWeightList"></a>

## NucleusActionStatusWeightList : <code>enum</code>
The list of available action status.

**Kind**: global enum  
<a name="NucleusAction"></a>

## NucleusAction
**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| ID | <code>String</code> | 
| [finalMessage] | <code>Object</code> | 
| meta | <code>Object</code> | 
| meta.createdISOTime | <code>String</code> | 
| [meta.modifiedISOTime] | <code>String</code> | 
| meta.originEngineID | <code>String</code> | 
| meta.originEngineName | <code>String</code> | 
| meta.originProcessID | <code>String</code> | 
| meta.originUserID | <code>String</code> | 
| name | <code>String</code> | 
| originalMessage | <code>Object</code> | 
| originUserID | <code>String</code> | 
| [status] | <code>String</code> | 


* [NucleusAction](#NucleusAction)
    * [new NucleusAction(actionName, actionMessage, [options])](#new_NucleusAction_new)
    * _instance_
        * [.updateMessage(actionMessage)](#NucleusAction+updateMessage)
        * [.updateStatus(actionStatus)](#NucleusAction+updateStatus)
    * _static_
        * [.CompletedActionStatus](#NucleusAction.CompletedActionStatus)
        * [.FailedActionStatus](#NucleusAction.FailedActionStatus)
        * [.PendingActionStatus](#NucleusAction.PendingActionStatus)
        * [.ProcessingActionStatus](#NucleusAction.ProcessingActionStatus)
        * [.NucleusActionStatusWeightList](#NucleusAction.NucleusActionStatusWeightList)

<a name="new_NucleusAction_new"></a>

### new NucleusAction(actionName, actionMessage, [options])
Creates a Nucleus Action.

**Throws**:

- Will throw an error if the action name is missing or an empty string.


| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 
| actionMessage | <code>Object</code> | 
| [options] | <code>Object</code> | 
| [options.originEngineID] | <code>String</code> | 
| [options.originEngineName] | <code>String</code> | 
| [options.originProcessID] | <code>String</code> | 
| [options.originUserID] | <code>String</code> | 

**Example**  
```js
const $action = new NucleusAction(actionName, actionMessage, options);
const $action = new NucleusAction({ meta: { ... }, name: actionName, originalMessage: actionMessage,... });
```
<a name="NucleusAction+updateMessage"></a>

### nucleusAction.updateMessage(actionMessage)
Updates the Nucleus Action final message.

**Kind**: instance method of [<code>NucleusAction</code>](#NucleusAction)  
**Throws**:

- Will throw an error if the action message is not an object.


| Param | Type |
| --- | --- |
| actionMessage | <code>Object</code> | 

<a name="NucleusAction+updateStatus"></a>

### nucleusAction.updateStatus(actionStatus)
Updates the Nucleus Action status.

**Kind**: instance method of [<code>NucleusAction</code>](#NucleusAction)  

| Param | Type |
| --- | --- |
| actionStatus | <code>String</code> | 

**Example**  
```js
$action.updateStatus(NucleusAction.CompletedActionStatus);
```
<a name="NucleusAction.CompletedActionStatus"></a>

### NucleusAction.CompletedActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.FailedActionStatus"></a>

### NucleusAction.FailedActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.PendingActionStatus"></a>

### NucleusAction.PendingActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.ProcessingActionStatus"></a>

### NucleusAction.ProcessingActionStatus
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  
<a name="NucleusAction.NucleusActionStatusWeightList"></a>

### NucleusAction.NucleusActionStatusWeightList
**Kind**: static property of [<code>NucleusAction</code>](#NucleusAction)  

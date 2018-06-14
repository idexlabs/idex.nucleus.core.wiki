## Classes

<dl>
<dt><a href="#NucleusEngine">NucleusEngine</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#ID">ID</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#name">name</a> : <code>String</code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#parseNucleusTag">parseNucleusTag(docletTagList)</a> ⇒ <code>Object</code></dt>
<dd><p>Parses the Nucleus doclet tags.</p>
</dd>
<dt><a href="#retrieveAllDocletsInPath">retrieveAllDocletsInPath(path)</a> ⇒ <code>Promise.&lt;Array.&lt;doclet&gt;&gt;</code></dt>
<dd><p>Retrieves all doclets in path.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#actionConfiguration">actionConfiguration</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#extendableActionConfiguration">extendableActionConfiguration</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#resourceStructure">resourceStructure</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="NucleusEngine"></a>

## NucleusEngine
**Kind**: global class  

* [NucleusEngine](#NucleusEngine)
    * [new NucleusEngine(name, options)](#new_NucleusEngine_new)
    * _instance_
        * [.autodiscover()](#NucleusEngine+autodiscover) ⇒ <code>Promise.&lt;{actionConfigurationList: Array.&lt;actionConfiguration&gt;, extendableActionConfigurationList: Array.&lt;extendableActionConfiguration&gt;, resourceStructureList: Array.&lt;resourceStructure&gt;}&gt;</code>
        * [.destroy()](#NucleusEngine+destroy) ⇒ <code>Promise</code>
        * [.executeAction($action)](#NucleusEngine+executeAction) ⇒ <code>Promise.&lt;NucleusAction&gt;</code>
        * [.executeMethodInContext($action, actionSignature, contextName, filePath, methodName)](#NucleusEngine+executeMethodInContext) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.fixDatastoreIssues()](#NucleusEngine+fixDatastoreIssues) ⇒ <code>Promise</code>
        * [.fulfilActionSignature($action, actionSignatureList, argumentConfigurationByArgumentName)](#NucleusEngine+fulfilActionSignature) ⇒ <code>Array.&lt;String&gt;</code>
        * [.generateResourceModelFromResourceStructureByResourceType(resourceType)](#NucleusEngine+generateResourceModelFromResourceStructureByResourceType) ⇒ <code>Promise.&lt;function()&gt;</code>
        * [.publishActionToQueueByName(actionQueueName, $action)](#NucleusEngine+publishActionToQueueByName) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.publishActionByNameAndHandleResponse(actionName, actionMessage, originUserID)](#NucleusEngine+publishActionByNameAndHandleResponse) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.handleActionChannelRedisEvent($actionSubscriberDatastore, resolve, reject, channelName, redisCommand)](#NucleusEngine+handleActionChannelRedisEvent) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.handleActionStatusUpdated(actionItemKey, actionID, actionName, [resolve], [reject])](#NucleusEngine+handleActionStatusUpdated) ⇒ <code>Promise</code>
        * [.publishEventToChannelByName(channelName, $event)](#NucleusEngine+publishEventToChannelByName) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.retrieveActionConfigurationByActionName(actionName)](#NucleusEngine+retrieveActionConfigurationByActionName) ⇒ [<code>Promise.&lt;actionConfiguration&gt;</code>](#actionConfiguration)
        * [.retrieveExtendableActionConfigurationByActionName(actionName)](#NucleusEngine+retrieveExtendableActionConfigurationByActionName) ⇒ [<code>Promise.&lt;extendableActionConfiguration&gt;</code>](#extendableActionConfiguration)
        * [.retrievePendingAction(actionQueueName)](#NucleusEngine+retrievePendingAction) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.retrieveResourceStructureByResourceType(resourceType)](#NucleusEngine+retrieveResourceStructureByResourceType) ⇒ [<code>Promise.&lt;resourceStructure&gt;</code>](#resourceStructure)
        * [.storeActionConfiguration(defaultActionQueueName, actionConfiguration)](#NucleusEngine+storeActionConfiguration) ⇒ <code>Promise</code>
        * [.storeExtendableActionConfiguration(extendableActionConfiguration)](#NucleusEngine+storeExtendableActionConfiguration) ⇒ <code>Promise</code>
        * [.storeResourceStructure(resourceStructure)](#NucleusEngine+storeResourceStructure) ⇒ <code>Promise</code>
        * [.subscribeToActionQueueUpdate(actionQueueName)](#NucleusEngine+subscribeToActionQueueUpdate) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.subscribeToEventChannelByName(channelName)](#NucleusEngine+subscribeToEventChannelByName) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.unsubscribeFromEventChannelByName(channelName)](#NucleusEngine+unsubscribeFromEventChannelByName) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.verifyRedisConfiguration()](#NucleusEngine+verifyRedisConfiguration) ⇒ <code>Promise.&lt;void&gt;</code>
    * _static_
        * [.parseTemplateString(context, string)](#NucleusEngine.parseTemplateString) ⇒ <code>Promise</code> \| <code>\*</code>
        * [.retrieveModuleDirectoryPath([moduleNode], [moduleNode])](#NucleusEngine.retrieveModuleDirectoryPath) ⇒ <code>String</code>

<a name="new_NucleusEngine_new"></a>

### new NucleusEngine(name, options)
Creates a Nucleus engine. The constructor returns a Proxy that interfaces the class and a Promise that resolves once
the engine is ready. If no datastore is passed in the option, a default connection will be created.


| Param | Type | Default |
| --- | --- | --- |
| name | <code>String</code> |  | 
| options | <code>Object</code> |  | 
| [options.$actionDatastore] | <code>NucleusDatastore</code> |  | 
| [options.$engineDatastore] | <code>NucleusDatastore</code> |  | 
| [options.$eventDatastore] | <code>NucleusDatastore</code> |  | 
| [options.$resourceRelationshipDatastore] | <code>NucleusResourceRelationshipDatastore</code> |  | 
| [options.$logger] | <code>NucleusDatastore</code> |  | 
| [options.automaticallyAutodiscover] | <code>Boolean</code> | <code>false</code> | 
| [options.automaticallyManageResourceRelationship] | <code>Boolean</code> | <code>false</code> | 
| [options.automaticallyRetrievePendingActions] | <code>Boolean</code> | <code>false</code> | 
| [options.defaultActionQueueName] | <code>String</code> | <code>&lt;Engine&#x27;s name&gt;</code> | 

<a name="NucleusEngine+autodiscover"></a>

### nucleusEngine.autodiscover() ⇒ <code>Promise.&lt;{actionConfigurationList: Array.&lt;actionConfiguration&gt;, extendableActionConfigurationList: Array.&lt;extendableActionConfiguration&gt;, resourceStructureList: Array.&lt;resourceStructure&gt;}&gt;</code>
Autodiscovers the module's actions.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine+destroy"></a>

### nucleusEngine.destroy() ⇒ <code>Promise</code>
Destroys the engine and the related datastores.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine+executeAction"></a>

### nucleusEngine.executeAction($action) ⇒ <code>Promise.&lt;NucleusAction&gt;</code>
Executes a pending action.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| $action | <code>NucleusAction</code> | 

<a name="NucleusEngine+executeMethodInContext"></a>

### nucleusEngine.executeMethodInContext($action, actionSignature, contextName, filePath, methodName) ⇒ <code>Promise.&lt;Object&gt;</code>
Executes the action given its context.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type | Default |
| --- | --- | --- |
| $action | <code>NucleusAction</code> |  | 
| actionSignature | <code>Array.&lt;String&gt;</code> |  | 
| contextName | <code>String</code> | <code>Self</code> | 
| filePath | <code>String</code> |  | 
| methodName | <code>String</code> |  | 

<a name="NucleusEngine+fixDatastoreIssues"></a>

### nucleusEngine.fixDatastoreIssues() ⇒ <code>Promise</code>
Fixes issues with the datastore; trying to normalize the data to avoid flushing everything when a change is made.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine+fulfilActionSignature"></a>

### nucleusEngine.fulfilActionSignature($action, actionSignatureList, argumentConfigurationByArgumentName) ⇒ <code>Array.&lt;String&gt;</code>
Fulfils an action signature given different options and the argument configuration.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| $action | <code>NucleusAction</code> | 
| actionSignatureList | <code>Array.&lt;Array&gt;</code> | 
| argumentConfigurationByArgumentName | <code>Object</code> | 

<a name="NucleusEngine+generateResourceModelFromResourceStructureByResourceType"></a>

### nucleusEngine.generateResourceModelFromResourceStructureByResourceType(resourceType) ⇒ <code>Promise.&lt;function()&gt;</code>
Generates a Resource Model from a resource structure given the resource type.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| resourceType | <code>String</code> | 

<a name="NucleusEngine+publishActionToQueueByName"></a>

### nucleusEngine.publishActionToQueueByName(actionQueueName, $action) ⇒ <code>Promise.&lt;Object&gt;</code>
Publishes an action given a queue name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionQueueName | <code>String</code> | 
| $action | <code>NucleusAction</code> | 

**Example**  
```js
const queueName = 'Dummy';
const $action = new NucleusAction('DummyAction', {});

$engine.publishActionToQueueByName(queueName, $action);
```
<a name="NucleusEngine+publishActionByNameAndHandleResponse"></a>

### nucleusEngine.publishActionByNameAndHandleResponse(actionName, actionMessage, originUserID) ⇒ <code>Promise.&lt;Object&gt;</code>
Publishes an action given its name and a message, then handle the response.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 
| actionMessage | <code>Object</code> | 
| originUserID | <code>String</code> | 

**Example**  
```js
const { dummy } = await $engine.publishActionByNameAndHandleResponse('RetrieveDummyByID', { dummyID }, originUserID);
```
<a name="NucleusEngine+handleActionChannelRedisEvent"></a>

### nucleusEngine.handleActionChannelRedisEvent($actionSubscriberDatastore, resolve, reject, channelName, redisCommand) ⇒ <code>Promise.&lt;void&gt;</code>
Handles an action channel's Redis events.
This is used to trigger a check of the action's status in the attempt of resolving a publisher's request.
_This method is tightly coupled with the #publishActionByNameAndHandleResponse and should be refactored._

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type | Description |
| --- | --- | --- |
| $actionSubscriberDatastore | <code>NucleusDatastore</code> |  |
| resolve | <code>Promise.resolve</code> | The resolver to call when the action is completed. |
| reject | <code>Promise.reject</code> | The rejecter to call when the action is failed. |
| channelName | <code>String</code> |  |
| redisCommand | <code>String</code> |  |

<a name="NucleusEngine+handleActionStatusUpdated"></a>

### nucleusEngine.handleActionStatusUpdated(actionItemKey, actionID, actionName, [resolve], [reject]) ⇒ <code>Promise</code>
Handles an action's status update.
_This method is tightly coupled with the #publishActionByNameAndHandleResponse and should be refactored._

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionItemKey | <code>String</code> | 
| actionID | <code>String</code> | 
| actionName | <code>String</code> | 
| [resolve] | <code>Promise.resolve</code> | 
| [reject] | <code>Promise.reject</code> | 

<a name="NucleusEngine+publishEventToChannelByName"></a>

### nucleusEngine.publishEventToChannelByName(channelName, $event) ⇒ <code>Promise.&lt;Object&gt;</code>
Publishes an event given a channel name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 
| $event | <code>NucleusEvent</code> | 

**Example**  
```js
const channelName = 'Dummy';
const $event = new NucleusEvent('DummyEvent', {});

$engine.publishEventToChannelByName(channelName, $event);
```
<a name="NucleusEngine+retrieveActionConfigurationByActionName"></a>

### nucleusEngine.retrieveActionConfigurationByActionName(actionName) ⇒ [<code>Promise.&lt;actionConfiguration&gt;</code>](#actionConfiguration)
Retrieves the action configurations given an action name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 

<a name="NucleusEngine+retrieveExtendableActionConfigurationByActionName"></a>

### nucleusEngine.retrieveExtendableActionConfigurationByActionName(actionName) ⇒ [<code>Promise.&lt;extendableActionConfiguration&gt;</code>](#extendableActionConfiguration)
Retrieves the extendable action configurations given an action name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 

<a name="NucleusEngine+retrievePendingAction"></a>

### nucleusEngine.retrievePendingAction(actionQueueName) ⇒ <code>Promise.&lt;void&gt;</code>
Retrieves a pending action name and call the execution.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionQueueName | <code>String</code> | 

<a name="NucleusEngine+retrieveResourceStructureByResourceType"></a>

### nucleusEngine.retrieveResourceStructureByResourceType(resourceType) ⇒ [<code>Promise.&lt;resourceStructure&gt;</code>](#resourceStructure)
Retrieves the resource structure given a resource type.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| resourceType | <code>String</code> | 

<a name="NucleusEngine+storeActionConfiguration"></a>

### nucleusEngine.storeActionConfiguration(defaultActionQueueName, actionConfiguration) ⇒ <code>Promise</code>
Stores an action configuration.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| defaultActionQueueName | <code>String</code> | 
| actionConfiguration | [<code>actionConfiguration</code>](#actionConfiguration) | 

<a name="NucleusEngine+storeExtendableActionConfiguration"></a>

### nucleusEngine.storeExtendableActionConfiguration(extendableActionConfiguration) ⇒ <code>Promise</code>
Stores an extendable action configuration.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| extendableActionConfiguration | [<code>extendableActionConfiguration</code>](#extendableActionConfiguration) | 

<a name="NucleusEngine+storeResourceStructure"></a>

### nucleusEngine.storeResourceStructure(resourceStructure) ⇒ <code>Promise</code>
Stores a resource structure.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| resourceStructure | [<code>resourceStructure</code>](#resourceStructure) | 

<a name="NucleusEngine+subscribeToActionQueueUpdate"></a>

### nucleusEngine.subscribeToActionQueueUpdate(actionQueueName) ⇒ <code>Promise.&lt;void&gt;</code>
Subscribe to the action queue updates given its name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionQueueName | <code>String</code> | 

<a name="NucleusEngine+subscribeToEventChannelByName"></a>

### nucleusEngine.subscribeToEventChannelByName(channelName) ⇒ <code>Promise.&lt;void&gt;</code>
Subscribes to a channel given its name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 

<a name="NucleusEngine+unsubscribeFromEventChannelByName"></a>

### nucleusEngine.unsubscribeFromEventChannelByName(channelName) ⇒ <code>Promise.&lt;void&gt;</code>
Unsubscribes to a channel given its name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 

<a name="NucleusEngine+verifyRedisConfiguration"></a>

### nucleusEngine.verifyRedisConfiguration() ⇒ <code>Promise.&lt;void&gt;</code>
Verifies that the Redises connection are configured correctly.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine.parseTemplateString"></a>

### NucleusEngine.parseTemplateString(context, string) ⇒ <code>Promise</code> \| <code>\*</code>
Parses a template string.

**Kind**: static method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| context | <code>Object</code> | 
| string | <code>String</code> | 

**Example**  
```js
const parsedString = Nucleus.parseTemplateString({ world: "World" }, "`Hello ${world}!`");
// parsedString === 'Hello World!'
```
<a name="NucleusEngine.retrieveModuleDirectoryPath"></a>

### NucleusEngine.retrieveModuleDirectoryPath([moduleNode], [moduleNode]) ⇒ <code>String</code>
Retrieves the current module directory path.

**Kind**: static method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [moduleNode] | <code>Object</code> | <code>module.parent</code> | Used for recursion. |
| [moduleNode] | <code>Object</code> |  | Used for recursion. |

<a name="ID"></a>

## ID : <code>String</code>
**Kind**: global variable  
<a name="name"></a>

## name : <code>String</code>
**Kind**: global variable  
<a name="parseNucleusTag"></a>

## parseNucleusTag(docletTagList) ⇒ <code>Object</code>
Parses the Nucleus doclet tags.

**Kind**: global function  

| Param | Type | Default |
| --- | --- | --- |
| docletTagList | <code>Array</code> |  | 
| docletTagList[].originalTitle | <code>String</code> | <code>Nucleus</code> | 
| docletTagList[].title | <code>String</code> | <code>nucleus</code> | 
| docletTagList[].text | <code>String</code> |  | 
| docletTagList[].value | <code>String</code> |  | 

<a name="retrieveAllDocletsInPath"></a>

## retrieveAllDocletsInPath(path) ⇒ <code>Promise.&lt;Array.&lt;doclet&gt;&gt;</code>
Retrieves all doclets in path.

**Kind**: global function  
**See**: [JSDoc Doclet|](https://github.com/jsdoc3/jsdoc/blob/master/lib/jsdoc/doclet.js)  

| Param | Type |
| --- | --- |
| path | <code>String</code> | 

<a name="actionConfiguration"></a>

## actionConfiguration : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| actionName | <code>String</code> |  | 
| [alternativeActionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [actionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [argumentConfigurationByArgumentName] | <code>Object</code> |  | 
| contextName | <code>String</code> | <code>Self</code> | 
| [eventName] | <code>String</code> |  | 
| fileName | <code>String</code> |  | 
| filePath | <code>String</code> |  | 
| methodName | <code>String</code> |  | 

<a name="extendableActionConfiguration"></a>

## extendableActionConfiguration : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| extendableActionArgumentDefault | <code>Object</code> |  | 
| actionName | <code>String</code> |  | 
| [alternativeActionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [actionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [argumentConfigurationByArgumentName] | <code>Object</code> |  | 
| [extendableActionAlternativeSignature] | <code>Array.&lt;String&gt;</code> |  | 
| extendableActionName | <code>String</code> |  | 
| [extendableEventName] | <code>String</code> |  | 
| contextName | <code>String</code> | <code>Self</code> | 
| fileName | <code>String</code> |  | 
| filePath | <code>String</code> |  | 
| methodName | <code>String</code> |  | 

<a name="resourceStructure"></a>

## resourceStructure : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| contextName | <code>String</code> | <code>Self</code> | 
| fileName | <code>String</code> |  | 
| filePath | <code>String</code> |  | 
| propertiesByArgumentName | <code>Object</code> |  | 
| resourceAPIName | <code>String</code> |  | 
| resourceType | <code>String</code> |  | 

## Classes

<dl>
<dt><a href="#NucleusEngine">NucleusEngine</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#ID">ID</a> : <code>String</code></dt>
<dd></dd>
<dt><a href="#name">name</a> : <code>String</code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#parseNucleusTag">parseNucleusTag(docletTagList)</a> ⇒ <code>Object</code></dt>
<dd><p>Parses the Nucleus doclet tags.</p>
</dd>
<dt><a href="#retrieveAllDocletsInPath">retrieveAllDocletsInPath(path)</a> ⇒ <code>Promise.&lt;Array.&lt;doclet&gt;&gt;</code></dt>
<dd><p>Retrieves all doclets in path.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#actionConfiguration">actionConfiguration</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#extendableActionConfiguration">extendableActionConfiguration</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#resourceStructure">resourceStructure</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="NucleusEngine"></a>

## NucleusEngine
**Kind**: global class  

* [NucleusEngine](#NucleusEngine)
    * [new NucleusEngine(name, options)](#new_NucleusEngine_new)
    * _instance_
        * [.autodiscover()](#NucleusEngine+autodiscover) ⇒ <code>Promise.&lt;{actionConfigurationList: Array.&lt;actionConfiguration&gt;, extendableActionConfigurationList: Array.&lt;extendableActionConfiguration&gt;, resourceStructureList: Array.&lt;resourceStructure&gt;}&gt;</code>
        * [.destroy()](#NucleusEngine+destroy) ⇒ <code>Promise</code>
        * [.executeAction($action)](#NucleusEngine+executeAction) ⇒ <code>Promise.&lt;NucleusAction&gt;</code>
        * [.executeMethodInContext($action, actionSignature, contextName, filePath, methodName)](#NucleusEngine+executeMethodInContext) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.fixDatastoreIssues()](#NucleusEngine+fixDatastoreIssues) ⇒ <code>Promise</code>
        * [.fulfilActionSignature($action, actionSignatureList, argumentConfigurationByArgumentName)](#NucleusEngine+fulfilActionSignature) ⇒ <code>Array.&lt;String&gt;</code>
        * [.generateResourceModelFromResourceStructureByResourceType(resourceType)](#NucleusEngine+generateResourceModelFromResourceStructureByResourceType) ⇒ <code>Promise.&lt;function()&gt;</code>
        * [.publishActionToQueueByName(actionQueueName, $action)](#NucleusEngine+publishActionToQueueByName) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.publishActionByNameAndHandleResponse(actionName, actionMessage, originUserID)](#NucleusEngine+publishActionByNameAndHandleResponse) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.handleActionChannelRedisEvent($actionSubscriberDatastore, resolve, reject, channelName, redisCommand)](#NucleusEngine+handleActionChannelRedisEvent) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.handleActionStatusUpdated(actionItemKey, actionID, actionName, [resolve], [reject])](#NucleusEngine+handleActionStatusUpdated) ⇒ <code>Promise</code>
        * [.publishEventToChannelByName(channelName, $event)](#NucleusEngine+publishEventToChannelByName) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.retrieveActionConfigurationByActionName(actionName)](#NucleusEngine+retrieveActionConfigurationByActionName) ⇒ [<code>Promise.&lt;actionConfiguration&gt;</code>](#actionConfiguration)
        * [.retrieveExtendableActionConfigurationByActionName(actionName)](#NucleusEngine+retrieveExtendableActionConfigurationByActionName) ⇒ [<code>Promise.&lt;extendableActionConfiguration&gt;</code>](#extendableActionConfiguration)
        * [.retrievePendingAction(actionQueueName)](#NucleusEngine+retrievePendingAction) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.retrieveResourceStructureByResourceType(resourceType)](#NucleusEngine+retrieveResourceStructureByResourceType) ⇒ [<code>Promise.&lt;resourceStructure&gt;</code>](#resourceStructure)
        * [.storeActionConfiguration(defaultActionQueueName, actionConfiguration)](#NucleusEngine+storeActionConfiguration) ⇒ <code>Promise</code>
        * [.storeExtendableActionConfiguration(extendableActionConfiguration)](#NucleusEngine+storeExtendableActionConfiguration) ⇒ <code>Promise</code>
        * [.storeResourceStructure(resourceStructure)](#NucleusEngine+storeResourceStructure) ⇒ <code>Promise</code>
        * [.subscribeToActionQueueUpdate(actionQueueName)](#NucleusEngine+subscribeToActionQueueUpdate) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.subscribeToEventChannelByName(channelName)](#NucleusEngine+subscribeToEventChannelByName) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.unsubscribeFromEventChannelByName(channelName)](#NucleusEngine+unsubscribeFromEventChannelByName) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.verifyRedisConfiguration()](#NucleusEngine+verifyRedisConfiguration) ⇒ <code>Promise.&lt;void&gt;</code>
    * _static_
        * [.parseTemplateString(context, string)](#NucleusEngine.parseTemplateString) ⇒ <code>Promise</code> \| <code>\*</code>
        * [.retrieveModuleDirectoryPath([moduleNode], [moduleNode])](#NucleusEngine.retrieveModuleDirectoryPath) ⇒ <code>String</code>

<a name="new_NucleusEngine_new"></a>

### new NucleusEngine(name, options)
Creates a Nucleus engine. The constructor returns a Proxy that interfaces the class and a Promise that resolves once
the engine is ready. If no datastore is passed in the option, a default connection will be created.


| Param | Type | Default |
| --- | --- | --- |
| name | <code>String</code> |  | 
| options | <code>Object</code> |  | 
| [options.$actionDatastore] | <code>NucleusDatastore</code> |  | 
| [options.$engineDatastore] | <code>NucleusDatastore</code> |  | 
| [options.$eventDatastore] | <code>NucleusDatastore</code> |  | 
| [options.$resourceRelationshipDatastore] | <code>NucleusResourceRelationshipDatastore</code> |  | 
| [options.$logger] | <code>NucleusDatastore</code> |  | 
| [options.automaticallyAutodiscover] | <code>Boolean</code> | <code>false</code> | 
| [options.automaticallyManageResourceRelationship] | <code>Boolean</code> | <code>false</code> | 
| [options.automaticallyRetrievePendingActions] | <code>Boolean</code> | <code>false</code> | 
| [options.defaultActionQueueName] | <code>String</code> | <code>&lt;Engine&#x27;s name&gt;</code> | 

<a name="NucleusEngine+autodiscover"></a>

### nucleusEngine.autodiscover() ⇒ <code>Promise.&lt;{actionConfigurationList: Array.&lt;actionConfiguration&gt;, extendableActionConfigurationList: Array.&lt;extendableActionConfiguration&gt;, resourceStructureList: Array.&lt;resourceStructure&gt;}&gt;</code>
Autodiscovers the module's actions.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine+destroy"></a>

### nucleusEngine.destroy() ⇒ <code>Promise</code>
Destroys the engine and the related datastores.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine+executeAction"></a>

### nucleusEngine.executeAction($action) ⇒ <code>Promise.&lt;NucleusAction&gt;</code>
Executes a pending action.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| $action | <code>NucleusAction</code> | 

<a name="NucleusEngine+executeMethodInContext"></a>

### nucleusEngine.executeMethodInContext($action, actionSignature, contextName, filePath, methodName) ⇒ <code>Promise.&lt;Object&gt;</code>
Executes the action given its context.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type | Default |
| --- | --- | --- |
| $action | <code>NucleusAction</code> |  | 
| actionSignature | <code>Array.&lt;String&gt;</code> |  | 
| contextName | <code>String</code> | <code>Self</code> | 
| filePath | <code>String</code> |  | 
| methodName | <code>String</code> |  | 

<a name="NucleusEngine+fixDatastoreIssues"></a>

### nucleusEngine.fixDatastoreIssues() ⇒ <code>Promise</code>
Fixes issues with the datastore; trying to normalize the data to avoid flushing everything when a change is made.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine+fulfilActionSignature"></a>

### nucleusEngine.fulfilActionSignature($action, actionSignatureList, argumentConfigurationByArgumentName) ⇒ <code>Array.&lt;String&gt;</code>
Fulfils an action signature given different options and the argument configuration.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| $action | <code>NucleusAction</code> | 
| actionSignatureList | <code>Array.&lt;Array&gt;</code> | 
| argumentConfigurationByArgumentName | <code>Object</code> | 

<a name="NucleusEngine+generateResourceModelFromResourceStructureByResourceType"></a>

### nucleusEngine.generateResourceModelFromResourceStructureByResourceType(resourceType) ⇒ <code>Promise.&lt;function()&gt;</code>
Generates a Resource Model from a resource structure given the resource type.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| resourceType | <code>String</code> | 

<a name="NucleusEngine+publishActionToQueueByName"></a>

### nucleusEngine.publishActionToQueueByName(actionQueueName, $action) ⇒ <code>Promise.&lt;Object&gt;</code>
Publishes an action given a queue name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionQueueName | <code>String</code> | 
| $action | <code>NucleusAction</code> | 

**Example**  
```js
const queueName = 'Dummy';
const $action = new NucleusAction('DummyAction', {});

$engine.publishActionToQueueByName(queueName, $action);
```
<a name="NucleusEngine+publishActionByNameAndHandleResponse"></a>

### nucleusEngine.publishActionByNameAndHandleResponse(actionName, actionMessage, originUserID) ⇒ <code>Promise.&lt;Object&gt;</code>
Publishes an action given its name and a message, then handle the response.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 
| actionMessage | <code>Object</code> | 
| originUserID | <code>String</code> | 

**Example**  
```js
const { dummy } = await $engine.publishActionByNameAndHandleResponse('RetrieveDummyByID', { dummyID }, originUserID);
```
<a name="NucleusEngine+handleActionChannelRedisEvent"></a>

### nucleusEngine.handleActionChannelRedisEvent($actionSubscriberDatastore, resolve, reject, channelName, redisCommand) ⇒ <code>Promise.&lt;void&gt;</code>
Handles an action channel's Redis events.
This is used to trigger a check of the action's status in the attempt of resolving a publisher's request.
_This method is tightly coupled with the #publishActionByNameAndHandleResponse and should be refactored._

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type | Description |
| --- | --- | --- |
| $actionSubscriberDatastore | <code>NucleusDatastore</code> |  |
| resolve | <code>Promise.resolve</code> | The resolver to call when the action is completed. |
| reject | <code>Promise.reject</code> | The rejecter to call when the action is failed. |
| channelName | <code>String</code> |  |
| redisCommand | <code>String</code> |  |

<a name="NucleusEngine+handleActionStatusUpdated"></a>

### nucleusEngine.handleActionStatusUpdated(actionItemKey, actionID, actionName, [resolve], [reject]) ⇒ <code>Promise</code>
Handles an action's status update.
_This method is tightly coupled with the #publishActionByNameAndHandleResponse and should be refactored._

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionItemKey | <code>String</code> | 
| actionID | <code>String</code> | 
| actionName | <code>String</code> | 
| [resolve] | <code>Promise.resolve</code> | 
| [reject] | <code>Promise.reject</code> | 

<a name="NucleusEngine+publishEventToChannelByName"></a>

### nucleusEngine.publishEventToChannelByName(channelName, $event) ⇒ <code>Promise.&lt;Object&gt;</code>
Publishes an event given a channel name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 
| $event | <code>NucleusEvent</code> | 

**Example**  
```js
const channelName = 'Dummy';
const $event = new NucleusEvent('DummyEvent', {});

$engine.publishEventToChannelByName(channelName, $event);
```
<a name="NucleusEngine+retrieveActionConfigurationByActionName"></a>

### nucleusEngine.retrieveActionConfigurationByActionName(actionName) ⇒ [<code>Promise.&lt;actionConfiguration&gt;</code>](#actionConfiguration)
Retrieves the action configurations given an action name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 

<a name="NucleusEngine+retrieveExtendableActionConfigurationByActionName"></a>

### nucleusEngine.retrieveExtendableActionConfigurationByActionName(actionName) ⇒ [<code>Promise.&lt;extendableActionConfiguration&gt;</code>](#extendableActionConfiguration)
Retrieves the extendable action configurations given an action name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionName | <code>String</code> | 

<a name="NucleusEngine+retrievePendingAction"></a>

### nucleusEngine.retrievePendingAction(actionQueueName) ⇒ <code>Promise.&lt;void&gt;</code>
Retrieves a pending action name and call the execution.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionQueueName | <code>String</code> | 

<a name="NucleusEngine+retrieveResourceStructureByResourceType"></a>

### nucleusEngine.retrieveResourceStructureByResourceType(resourceType) ⇒ [<code>Promise.&lt;resourceStructure&gt;</code>](#resourceStructure)
Retrieves the resource structure given a resource type.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| resourceType | <code>String</code> | 

<a name="NucleusEngine+storeActionConfiguration"></a>

### nucleusEngine.storeActionConfiguration(defaultActionQueueName, actionConfiguration) ⇒ <code>Promise</code>
Stores an action configuration.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| defaultActionQueueName | <code>String</code> | 
| actionConfiguration | [<code>actionConfiguration</code>](#actionConfiguration) | 

<a name="NucleusEngine+storeExtendableActionConfiguration"></a>

### nucleusEngine.storeExtendableActionConfiguration(extendableActionConfiguration) ⇒ <code>Promise</code>
Stores an extendable action configuration.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| extendableActionConfiguration | [<code>extendableActionConfiguration</code>](#extendableActionConfiguration) | 

<a name="NucleusEngine+storeResourceStructure"></a>

### nucleusEngine.storeResourceStructure(resourceStructure) ⇒ <code>Promise</code>
Stores a resource structure.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| resourceStructure | [<code>resourceStructure</code>](#resourceStructure) | 

<a name="NucleusEngine+subscribeToActionQueueUpdate"></a>

### nucleusEngine.subscribeToActionQueueUpdate(actionQueueName) ⇒ <code>Promise.&lt;void&gt;</code>
Subscribe to the action queue updates given its name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| actionQueueName | <code>String</code> | 

<a name="NucleusEngine+subscribeToEventChannelByName"></a>

### nucleusEngine.subscribeToEventChannelByName(channelName) ⇒ <code>Promise.&lt;void&gt;</code>
Subscribes to a channel given its name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 

<a name="NucleusEngine+unsubscribeFromEventChannelByName"></a>

### nucleusEngine.unsubscribeFromEventChannelByName(channelName) ⇒ <code>Promise.&lt;void&gt;</code>
Unsubscribes to a channel given its name.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| channelName | <code>String</code> | 

<a name="NucleusEngine+verifyRedisConfiguration"></a>

### nucleusEngine.verifyRedisConfiguration() ⇒ <code>Promise.&lt;void&gt;</code>
Verifies that the Redises connection are configured correctly.

**Kind**: instance method of [<code>NucleusEngine</code>](#NucleusEngine)  
<a name="NucleusEngine.parseTemplateString"></a>

### NucleusEngine.parseTemplateString(context, string) ⇒ <code>Promise</code> \| <code>\*</code>
Parses a template string.

**Kind**: static method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type |
| --- | --- |
| context | <code>Object</code> | 
| string | <code>String</code> | 

**Example**  
```js
const parsedString = Nucleus.parseTemplateString({ world: "World" }, "`Hello ${world}!`");
// parsedString === 'Hello World!'
```
<a name="NucleusEngine.retrieveModuleDirectoryPath"></a>

### NucleusEngine.retrieveModuleDirectoryPath([moduleNode], [moduleNode]) ⇒ <code>String</code>
Retrieves the current module directory path.

**Kind**: static method of [<code>NucleusEngine</code>](#NucleusEngine)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [moduleNode] | <code>Object</code> | <code>module.parent</code> | Used for recursion. |
| [moduleNode] | <code>Object</code> |  | Used for recursion. |

<a name="ID"></a>

## ID : <code>String</code>
**Kind**: global variable  
<a name="name"></a>

## name : <code>String</code>
**Kind**: global variable  
<a name="parseNucleusTag"></a>

## parseNucleusTag(docletTagList) ⇒ <code>Object</code>
Parses the Nucleus doclet tags.

**Kind**: global function  

| Param | Type | Default |
| --- | --- | --- |
| docletTagList | <code>Array</code> |  | 
| docletTagList[].originalTitle | <code>String</code> | <code>Nucleus</code> | 
| docletTagList[].title | <code>String</code> | <code>nucleus</code> | 
| docletTagList[].text | <code>String</code> |  | 
| docletTagList[].value | <code>String</code> |  | 

<a name="retrieveAllDocletsInPath"></a>

## retrieveAllDocletsInPath(path) ⇒ <code>Promise.&lt;Array.&lt;doclet&gt;&gt;</code>
Retrieves all doclets in path.

**Kind**: global function  
**See**: [JSDoc Doclet|](https://github.com/jsdoc3/jsdoc/blob/master/lib/jsdoc/doclet.js)  

| Param | Type |
| --- | --- |
| path | <code>String</code> | 

<a name="actionConfiguration"></a>

## actionConfiguration : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| actionName | <code>String</code> |  | 
| [alternativeActionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [actionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [argumentConfigurationByArgumentName] | <code>Object</code> |  | 
| contextName | <code>String</code> | <code>Self</code> | 
| [eventName] | <code>String</code> |  | 
| fileName | <code>String</code> |  | 
| filePath | <code>String</code> |  | 
| methodName | <code>String</code> |  | 

<a name="extendableActionConfiguration"></a>

## extendableActionConfiguration : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| extendableActionArgumentDefault | <code>Object</code> |  | 
| actionName | <code>String</code> |  | 
| [alternativeActionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [actionSignature] | <code>Array.&lt;String&gt;</code> |  | 
| [argumentConfigurationByArgumentName] | <code>Object</code> |  | 
| [extendableActionAlternativeSignature] | <code>Array.&lt;String&gt;</code> |  | 
| extendableActionName | <code>String</code> |  | 
| [extendableEventName] | <code>String</code> |  | 
| contextName | <code>String</code> | <code>Self</code> | 
| fileName | <code>String</code> |  | 
| filePath | <code>String</code> |  | 
| methodName | <code>String</code> |  | 

<a name="resourceStructure"></a>

## resourceStructure : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| contextName | <code>String</code> | <code>Self</code> | 
| fileName | <code>String</code> |  | 
| filePath | <code>String</code> |  | 
| propertiesByArgumentName | <code>Object</code> |  | 
| resourceAPIName | <code>String</code> |  | 
| resourceType | <code>String</code> |  | 


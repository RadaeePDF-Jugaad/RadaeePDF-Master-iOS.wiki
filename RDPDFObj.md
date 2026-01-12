# class `RDPDFObj` {#interface_r_d_p_d_f_obj}

```
class RDPDFObj
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_OBJ`` `[`handle`](#interface_r_d_p_d_f_obj_1a80ab45b915a5129dce3ed473744c426c) | 
`public virtual id `[`init:`](#interface_r_d_p_d_f_obj_1ad994f9a5912ab4e3c8d666f40e13d000)`(``PDF_OBJ`` obj)` | 
`public virtual id `[`init`](#interface_r_d_p_d_f_obj_1a81f6f1c2ccdf4bcef06c02c54d11295f)`()` | 
`public virtual int `[`getType`](#interface_r_d_p_d_f_obj_1a33e0ae4e7c1cff21c7dca1b84709b305)`()` | get type of object
`public virtual int `[`getIntVal`](#interface_r_d_p_d_f_obj_1ad43cfac75a2798450678fde1f0d12bca)`()` | get int value from object.
`public virtual bool `[`getBoolVal`](#interface_r_d_p_d_f_obj_1aa708a6abad57c453d81385dc5ab29da0)`()` | get boolean value from object.
`public virtual float `[`getRealVal`](#interface_r_d_p_d_f_obj_1aa70d181ab554251b1567aafd9da286fe)`()` | get float value from object.
`public virtual ``PDF_OBJ_REF`` `[`getReferenceVal`](#interface_r_d_p_d_f_obj_1af26f5d4e54dbb2ce95e8586451ec576b)`()` | get cross reference from object.
`public virtual NSString * `[`getNameVal`](#interface_r_d_p_d_f_obj_1a3305f45306dddb537617c09ecf716ba9)`()` | get name value from object.
`public virtual NSString * `[`getAsciiStringVal`](#interface_r_d_p_d_f_obj_1a240241194d1fe21994e6460014105237)`()` | get string value from object.
`public virtual NSString * `[`getTextStringVal`](#interface_r_d_p_d_f_obj_1aebca67ba170c3db5b31b3b820b8857ad)`()` | get string value from object.
`public virtual const unsigned char * `[`getHexStrngVal:`](#interface_r_d_p_d_f_obj_1a3771f058ee5fa6cac3705dbbc2fec68a)`(int * plen)` | get string value from object.
`public virtual void `[`setIntVal:`](#interface_r_d_p_d_f_obj_1aafe2e54cc8d5ca5db098df37afe9e01a)`(int v)` | set int value to object, and set object type to int.
`public virtual void `[`setBoolVal:`](#interface_r_d_p_d_f_obj_1a25e5c567da2024f4a9aa88c8b7e15de0)`(bool v)` | set boolean value to object, and set object type to boolean.
`public virtual void `[`setRealVal:`](#interface_r_d_p_d_f_obj_1a7e6acd11ea9924bf23266ff316d8e117)`(float v)` | set float value to object, and set object type to float.
`public virtual void `[`setReferenceVal:`](#interface_r_d_p_d_f_obj_1a06785f27097dccc9e6f251829c6f703c)`(``PDF_OBJ_REF`` v)` | set cross reference to object, and set object type to reference.
`public virtual void `[`setNameVal:`](#interface_r_d_p_d_f_obj_1a90d83a69e9d8418f6a34b3a1f37365a2)`(NSString * v)` | set name value to object, and set object type to name.
`public virtual void `[`setAsciiStringVal:`](#interface_r_d_p_d_f_obj_1a1e875a82389d55b50c9dfa5905981849)`(NSString * v)` | set ascii string value to object, and set object type to string.
`public virtual void `[`setTextStringVal:`](#interface_r_d_p_d_f_obj_1a6c5670c2306e91011486cbf30c5fc488)`(NSString * v)` | set unicode string value to object, and set object type to string.
`public virtual void `[`setHexStringVal:v:`](#interface_r_d_p_d_f_obj_1a80438197fa57b25f905ddc6833a1e84f)`(unsigned char *,int len)` | set binary string value to object, and set object type to string.
`public virtual void `[`setDictionary`](#interface_r_d_p_d_f_obj_1a119edcc4f773368937b7036df865d0b1)`()` | 
`public virtual int `[`dictGetItemCount`](#interface_r_d_p_d_f_obj_1a0e52bb549d37b2a8ae8f40cef3307050)`()` | get item count of dictionary or stream obj
`public virtual NSString * `[`dictGetItemTag:`](#interface_r_d_p_d_f_obj_1a8a4f66e24280dbcf20c52333269e4ad7)`(int index)` | get item name of dictionary or stream by index
`public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`dictGetItemByIndex:`](#interface_r_d_p_d_f_obj_1ab0789cada45cfdee9fa3a92e19c7927f)`(int index)` | get item of dictionary or stream by index
`public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`dictGetItemByTag:`](#interface_r_d_p_d_f_obj_1a9a6ec6dbf5ea5442695822d11b6b2f3b)`(NSString * tag)` | get item of dictionary or stream by tag
`public virtual void `[`dictSetItem:`](#interface_r_d_p_d_f_obj_1aee4c789849dfc994a72028fa0392666b)`(NSString * tag)` | set empty object to item by tag.
`public virtual void `[`dictRemoveItem:`](#interface_r_d_p_d_f_obj_1abee68c3855da20034fa19ebf53fdf702)`(NSString * tag)` | remove item by tag
`public virtual void `[`setArray`](#interface_r_d_p_d_f_obj_1a979f89754d2888af362cfd9df0b56c05)`()` | 
`public virtual int `[`arrayGetItemCount`](#interface_r_d_p_d_f_obj_1a7e576c9835f7648a7cb7cd2b7f4577fb)`()` | get item count of array
`public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`arrayGetItem:`](#interface_r_d_p_d_f_obj_1acace3a5ee49444224f439605429df2be)`(int index)` | get item of array by index.
`public virtual void `[`arrayAppendItem`](#interface_r_d_p_d_f_obj_1a7ddeaffa3c87f3b8c76fc35505f0b934)`()` | add an empty object to tail of array.
`public virtual void `[`arrayInsertItem:`](#interface_r_d_p_d_f_obj_1afd475e69bf61bc4ea4c13801f6e132e8)`(int index)` | insert an empty object to array by position.
`public virtual void `[`arrayRemoveItem:`](#interface_r_d_p_d_f_obj_1a169547675924e066700e4908eaadad0c)`(int index)` | remove an item from array
`public virtual void `[`arrayClear`](#interface_r_d_p_d_f_obj_1a134292392fb349a5c81f43d8fd14d653)`()` | remove all items from array.
`protected ``PDF_OBJ`` `[`m_obj`](#interface_r_d_p_d_f_obj_1ae3c41005b62ae9d47b97b31c8e9b6737) | 
`protected bool `[`m_ref`](#interface_r_d_p_d_f_obj_1af3ae1a1be378605191a15d1217f2fe0b) | 

## Members

#### `{property} ``PDF_OBJ`` `[`handle`](#interface_r_d_p_d_f_obj_1a80ab45b915a5129dce3ed473744c426c) {#interface_r_d_p_d_f_obj_1a80ab45b915a5129dce3ed473744c426c}

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_obj_1ad994f9a5912ab4e3c8d666f40e13d000)`(``PDF_OBJ`` obj)` {#interface_r_d_p_d_f_obj_1ad994f9a5912ab4e3c8d666f40e13d000}

#### `public virtual id `[`init`](#interface_r_d_p_d_f_obj_1a81f6f1c2ccdf4bcef06c02c54d11295f)`()` {#interface_r_d_p_d_f_obj_1a81f6f1c2ccdf4bcef06c02c54d11295f}

#### `public virtual int `[`getType`](#interface_r_d_p_d_f_obj_1a33e0ae4e7c1cff21c7dca1b84709b305)`()` {#interface_r_d_p_d_f_obj_1a33e0ae4e7c1cff21c7dca1b84709b305}

get type of object

#### Returns
object type as following: null = 0, boolean = 1, int = 2, real = 3, string = 4, name = 5, array = 6, dictionary = 7, reference = 8, stream = 9, others unknown.,

#### `public virtual int `[`getIntVal`](#interface_r_d_p_d_f_obj_1ad43cfac75a2798450678fde1f0d12bca)`()` {#interface_r_d_p_d_f_obj_1ad43cfac75a2798450678fde1f0d12bca}

get int value from object.

#### Returns
int value.

#### `public virtual bool `[`getBoolVal`](#interface_r_d_p_d_f_obj_1aa708a6abad57c453d81385dc5ab29da0)`()` {#interface_r_d_p_d_f_obj_1aa708a6abad57c453d81385dc5ab29da0}

get boolean value from object.

#### Returns
boolean value.

#### `public virtual float `[`getRealVal`](#interface_r_d_p_d_f_obj_1aa70d181ab554251b1567aafd9da286fe)`()` {#interface_r_d_p_d_f_obj_1aa70d181ab554251b1567aafd9da286fe}

get float value from object.

#### Returns
float value.

#### `public virtual ``PDF_OBJ_REF`` `[`getReferenceVal`](#interface_r_d_p_d_f_obj_1af26f5d4e54dbb2ce95e8586451ec576b)`()` {#interface_r_d_p_d_f_obj_1af26f5d4e54dbb2ce95e8586451ec576b}

get cross reference from object.

#### Returns
cross reference item.

#### `public virtual NSString * `[`getNameVal`](#interface_r_d_p_d_f_obj_1a3305f45306dddb537617c09ecf716ba9)`()` {#interface_r_d_p_d_f_obj_1a3305f45306dddb537617c09ecf716ba9}

get name value from object.

#### Returns
name value.

#### `public virtual NSString * `[`getAsciiStringVal`](#interface_r_d_p_d_f_obj_1a240241194d1fe21994e6460014105237)`()` {#interface_r_d_p_d_f_obj_1a240241194d1fe21994e6460014105237}

get string value from object.

#### Returns
ascii string value.

#### `public virtual NSString * `[`getTextStringVal`](#interface_r_d_p_d_f_obj_1aebca67ba170c3db5b31b3b820b8857ad)`()` {#interface_r_d_p_d_f_obj_1aebca67ba170c3db5b31b3b820b8857ad}

get string value from object.

#### Returns
Unicode string value.

#### `public virtual const unsigned char * `[`getHexStrngVal:`](#interface_r_d_p_d_f_obj_1a3771f058ee5fa6cac3705dbbc2fec68a)`(int * plen)` {#interface_r_d_p_d_f_obj_1a3771f058ee5fa6cac3705dbbc2fec68a}

get string value from object.

#### Parameters
* `plen` binary string length 

#### Returns
binary string value.

#### `public virtual void `[`setIntVal:`](#interface_r_d_p_d_f_obj_1aafe2e54cc8d5ca5db098df37afe9e01a)`(int v)` {#interface_r_d_p_d_f_obj_1aafe2e54cc8d5ca5db098df37afe9e01a}

set int value to object, and set object type to int.

#### Parameters
* `v` int value

#### `public virtual void `[`setBoolVal:`](#interface_r_d_p_d_f_obj_1a25e5c567da2024f4a9aa88c8b7e15de0)`(bool v)` {#interface_r_d_p_d_f_obj_1a25e5c567da2024f4a9aa88c8b7e15de0}

set boolean value to object, and set object type to boolean.

#### Parameters
* `v` boolean value

#### `public virtual void `[`setRealVal:`](#interface_r_d_p_d_f_obj_1a7e6acd11ea9924bf23266ff316d8e117)`(float v)` {#interface_r_d_p_d_f_obj_1a7e6acd11ea9924bf23266ff316d8e117}

set float value to object, and set object type to float.

#### Parameters
* `v` float value

#### `public virtual void `[`setReferenceVal:`](#interface_r_d_p_d_f_obj_1a06785f27097dccc9e6f251829c6f703c)`(``PDF_OBJ_REF`` v)` {#interface_r_d_p_d_f_obj_1a06785f27097dccc9e6f251829c6f703c}

set cross reference to object, and set object type to reference.

#### Parameters
* `v` cross reference

#### `public virtual void `[`setNameVal:`](#interface_r_d_p_d_f_obj_1a90d83a69e9d8418f6a34b3a1f37365a2)`(NSString * v)` {#interface_r_d_p_d_f_obj_1a90d83a69e9d8418f6a34b3a1f37365a2}

set name value to object, and set object type to name.

#### Parameters
* `v` name value

#### `public virtual void `[`setAsciiStringVal:`](#interface_r_d_p_d_f_obj_1a1e875a82389d55b50c9dfa5905981849)`(NSString * v)` {#interface_r_d_p_d_f_obj_1a1e875a82389d55b50c9dfa5905981849}

set ascii string value to object, and set object type to string.

#### Parameters
* `v` ascii string value

#### `public virtual void `[`setTextStringVal:`](#interface_r_d_p_d_f_obj_1a6c5670c2306e91011486cbf30c5fc488)`(NSString * v)` {#interface_r_d_p_d_f_obj_1a6c5670c2306e91011486cbf30c5fc488}

set unicode string value to object, and set object type to string.

#### Parameters
* `v` unicode string value

#### `public virtual void `[`setHexStringVal:v:`](#interface_r_d_p_d_f_obj_1a80438197fa57b25f905ddc6833a1e84f)`(unsigned char *,int len)` {#interface_r_d_p_d_f_obj_1a80438197fa57b25f905ddc6833a1e84f}

set binary string value to object, and set object type to string.

#### Parameters
* `v` binary string value 

* `len` binary string length

#### `public virtual void `[`setDictionary`](#interface_r_d_p_d_f_obj_1a119edcc4f773368937b7036df865d0b1)`()` {#interface_r_d_p_d_f_obj_1a119edcc4f773368937b7036df865d0b1}

#### `public virtual int `[`dictGetItemCount`](#interface_r_d_p_d_f_obj_1a0e52bb549d37b2a8ae8f40cef3307050)`()` {#interface_r_d_p_d_f_obj_1a0e52bb549d37b2a8ae8f40cef3307050}

get item count of dictionary or stream obj

#### Returns
count.

#### `public virtual NSString * `[`dictGetItemTag:`](#interface_r_d_p_d_f_obj_1a8a4f66e24280dbcf20c52333269e4ad7)`(int index)` {#interface_r_d_p_d_f_obj_1a8a4f66e24280dbcf20c52333269e4ad7}

get item name of dictionary or stream by index

#### Parameters
* `index` 0 based index value. 

#### Returns
tag of item.

#### `public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`dictGetItemByIndex:`](#interface_r_d_p_d_f_obj_1ab0789cada45cfdee9fa3a92e19c7927f)`(int index)` {#interface_r_d_p_d_f_obj_1ab0789cada45cfdee9fa3a92e19c7927f}

get item of dictionary or stream by index

#### Parameters
* `index` 0 based index value. 

#### Returns
PDF object data.

#### `public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`dictGetItemByTag:`](#interface_r_d_p_d_f_obj_1a9a6ec6dbf5ea5442695822d11b6b2f3b)`(NSString * tag)` {#interface_r_d_p_d_f_obj_1a9a6ec6dbf5ea5442695822d11b6b2f3b}

get item of dictionary or stream by tag

#### Parameters
* `tag` name same as dictGetItemTag 

#### Returns
PDF object data.

#### `public virtual void `[`dictSetItem:`](#interface_r_d_p_d_f_obj_1aee4c789849dfc994a72028fa0392666b)`(NSString * tag)` {#interface_r_d_p_d_f_obj_1aee4c789849dfc994a72028fa0392666b}

set empty object to item by tag.

u can use DictGetItem(key) to get object, after DictSetItem. 
#### Parameters
* `tag` name same as dictGetItemTag

#### `public virtual void `[`dictRemoveItem:`](#interface_r_d_p_d_f_obj_1abee68c3855da20034fa19ebf53fdf702)`(NSString * tag)` {#interface_r_d_p_d_f_obj_1abee68c3855da20034fa19ebf53fdf702}

remove item by tag

#### Parameters
* `tag` tag of item, same as dictGetItemTag

#### `public virtual void `[`setArray`](#interface_r_d_p_d_f_obj_1a979f89754d2888af362cfd9df0b56c05)`()` {#interface_r_d_p_d_f_obj_1a979f89754d2888af362cfd9df0b56c05}

#### `public virtual int `[`arrayGetItemCount`](#interface_r_d_p_d_f_obj_1a7e576c9835f7648a7cb7cd2b7f4577fb)`()` {#interface_r_d_p_d_f_obj_1a7e576c9835f7648a7cb7cd2b7f4577fb}

get item count of array

#### Returns
count.

#### `public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`arrayGetItem:`](#interface_r_d_p_d_f_obj_1acace3a5ee49444224f439605429df2be)`(int index)` {#interface_r_d_p_d_f_obj_1acace3a5ee49444224f439605429df2be}

get item of array by index.

#### Parameters
* `index` 0 based index. 

#### Returns
PDF object data.

#### `public virtual void `[`arrayAppendItem`](#interface_r_d_p_d_f_obj_1a7ddeaffa3c87f3b8c76fc35505f0b934)`()` {#interface_r_d_p_d_f_obj_1a7ddeaffa3c87f3b8c76fc35505f0b934}

add an empty object to tail of array.

you can use arrayGetItem([arrayGetItemCount](#interface_r_d_p_d_f_obj_1a7e576c9835f7648a7cb7cd2b7f4577fb) - 1) to get Object after [arrayAppendItem](#interface_r_d_p_d_f_obj_1a7ddeaffa3c87f3b8c76fc35505f0b934)

#### `public virtual void `[`arrayInsertItem:`](#interface_r_d_p_d_f_obj_1afd475e69bf61bc4ea4c13801f6e132e8)`(int index)` {#interface_r_d_p_d_f_obj_1afd475e69bf61bc4ea4c13801f6e132e8}

insert an empty object to array by position.

you can use arrayGetItem(index) to get Object after arrayInsertItem() 
#### Parameters
* `index` 0 based index

#### `public virtual void `[`arrayRemoveItem:`](#interface_r_d_p_d_f_obj_1a169547675924e066700e4908eaadad0c)`(int index)` {#interface_r_d_p_d_f_obj_1a169547675924e066700e4908eaadad0c}

remove an item from array

#### Parameters
* `index` 0 based index.

#### `public virtual void `[`arrayClear`](#interface_r_d_p_d_f_obj_1a134292392fb349a5c81f43d8fd14d653)`()` {#interface_r_d_p_d_f_obj_1a134292392fb349a5c81f43d8fd14d653}

remove all items from array.

#### `protected ``PDF_OBJ`` `[`m_obj`](#interface_r_d_p_d_f_obj_1ae3c41005b62ae9d47b97b31c8e9b6737) {#interface_r_d_p_d_f_obj_1ae3c41005b62ae9d47b97b31c8e9b6737}

#### `protected bool `[`m_ref`](#interface_r_d_p_d_f_obj_1af3ae1a1be378605191a15d1217f2fe0b) {#interface_r_d_p_d_f_obj_1af3ae1a1be378605191a15d1217f2fe0b}


# class `RDPDFOutline` {#interface_r_d_p_d_f_outline}

```
class RDPDFOutline
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_OUTLINE`` `[`handle`](#interface_r_d_p_d_f_outline_1a66e977fbd5a852d87de200f8b137bc59) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_outline_1ae9586b596a413a6b80546752f8459cd0)`(PDF_DOC,``PDF_OUTLINE`` handle)` | create an Outline object.
`public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`next`](#interface_r_d_p_d_f_outline_1a720eb71761bce4dc578044b8658da4f2)`()` | get next sibling outline.
`public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`child`](#interface_r_d_p_d_f_outline_1a217b8ccea1928926f1a1d73141c5f8a4)`()` | get first child outline.
`public virtual int `[`dest`](#interface_r_d_p_d_f_outline_1a20382cc62a9ee365a66a71e8bcaab38b)`()` | get dest pageno.
`public virtual NSString * `[`label`](#interface_r_d_p_d_f_outline_1a939000b22a11bfa427203b8fd2b841fa)`()` | get title of this outline.
`public virtual NSString * `[`fileLink`](#interface_r_d_p_d_f_outline_1a6503f1bb2965d26bc49e1b8e94817b83)`()` | get file link path of Outline
`public virtual NSString * `[`url`](#interface_r_d_p_d_f_outline_1aca43200d8a38b37d07d434222cb07075)`()` | get url string of Outline
`public virtual bool `[`removeFromDoc`](#interface_r_d_p_d_f_outline_1a18622b5d499f0944f7401031b43604b7)`()` | remove this outline from PDF Document.
`public virtual bool `[`addNext:label:pageno:`](#interface_r_d_p_d_f_outline_1a1aa0015a27494fcba297a1efc3052d1c)`(NSString *,int,float top)` | insert outline after of this Outline.
`public virtual bool `[`addChild:label:pageno:`](#interface_r_d_p_d_f_outline_1a19664985ba5bcb706648625530084110)`(NSString *,int,float top)` | insert outline as first child of this Outline.
`protected ``PDF_OUTLINE`` `[`m_handle`](#interface_r_d_p_d_f_outline_1a2fe01ece63a7911d32d4e80fbd079668) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_outline_1a80c882ba5edc71f5ea73b1ce114c489d) | 

## Members

#### `{property} ``PDF_OUTLINE`` `[`handle`](#interface_r_d_p_d_f_outline_1a66e977fbd5a852d87de200f8b137bc59) {#interface_r_d_p_d_f_outline_1a66e977fbd5a852d87de200f8b137bc59}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_outline_1ae9586b596a413a6b80546752f8459cd0)`(PDF_DOC,``PDF_OUTLINE`` handle)` {#interface_r_d_p_d_f_outline_1ae9586b596a413a6b80546752f8459cd0}

create an Outline object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` outline handle.

#### `public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`next`](#interface_r_d_p_d_f_outline_1a720eb71761bce4dc578044b8658da4f2)`()` {#interface_r_d_p_d_f_outline_1a720eb71761bce4dc578044b8658da4f2}

get next sibling outline.

#### `public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`child`](#interface_r_d_p_d_f_outline_1a217b8ccea1928926f1a1d73141c5f8a4)`()` {#interface_r_d_p_d_f_outline_1a217b8ccea1928926f1a1d73141c5f8a4}

get first child outline.

#### `public virtual int `[`dest`](#interface_r_d_p_d_f_outline_1a20382cc62a9ee365a66a71e8bcaab38b)`()` {#interface_r_d_p_d_f_outline_1a20382cc62a9ee365a66a71e8bcaab38b}

get dest pageno.

#### Returns
0 based page NO.

#### `public virtual NSString * `[`label`](#interface_r_d_p_d_f_outline_1a939000b22a11bfa427203b8fd2b841fa)`()` {#interface_r_d_p_d_f_outline_1a939000b22a11bfa427203b8fd2b841fa}

get title of this outline.

#### Returns
title string.

#### `public virtual NSString * `[`fileLink`](#interface_r_d_p_d_f_outline_1a6503f1bb2965d26bc49e1b8e94817b83)`()` {#interface_r_d_p_d_f_outline_1a6503f1bb2965d26bc49e1b8e94817b83}

get file link path of Outline

#### Returns
file link path string or null.

#### `public virtual NSString * `[`url`](#interface_r_d_p_d_f_outline_1aca43200d8a38b37d07d434222cb07075)`()` {#interface_r_d_p_d_f_outline_1aca43200d8a38b37d07d434222cb07075}

get url string of Outline

#### Returns
url string or null.

#### `public virtual bool `[`removeFromDoc`](#interface_r_d_p_d_f_outline_1a18622b5d499f0944f7401031b43604b7)`()` {#interface_r_d_p_d_f_outline_1a18622b5d499f0944f7401031b43604b7}

remove this outline from PDF Document.

#### `public virtual bool `[`addNext:label:pageno:`](#interface_r_d_p_d_f_outline_1a1aa0015a27494fcba297a1efc3052d1c)`(NSString *,int,float top)` {#interface_r_d_p_d_f_outline_1a1aa0015a27494fcba297a1efc3052d1c}

insert outline after of this Outline.

a premium license is needed for this method. 
#### Parameters
* `label` output value: label text ot outline item. 

* `pageno` 0 based page NO. 

* `top` y in PDF coordinate 

#### Returns
true or false

#### `public virtual bool `[`addChild:label:pageno:`](#interface_r_d_p_d_f_outline_1a19664985ba5bcb706648625530084110)`(NSString *,int,float top)` {#interface_r_d_p_d_f_outline_1a19664985ba5bcb706648625530084110}

insert outline as first child of this Outline.

a premium license is needed for this method. 
#### Parameters
* `label` output value: label text ot outline item. 

* `pageno` 0 based page NO. 

* `top` y in PDF coordinate 

#### Returns
true or false

#### `protected ``PDF_OUTLINE`` `[`m_handle`](#interface_r_d_p_d_f_outline_1a2fe01ece63a7911d32d4e80fbd079668) {#interface_r_d_p_d_f_outline_1a2fe01ece63a7911d32d4e80fbd079668}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_outline_1a80c882ba5edc71f5ea73b1ce114c489d) {#interface_r_d_p_d_f_outline_1a80c882ba5edc71f5ea73b1ce114c489d}


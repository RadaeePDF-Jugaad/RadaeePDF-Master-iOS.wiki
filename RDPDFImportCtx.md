# class `RDPDFImportCtx` {#interface_r_d_p_d_f_import_ctx}

```
class RDPDFImportCtx
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_import_ctx_1ad7cc669950fdadce86e8d91797fd4e66)`(PDF_DOC,``PDF_IMPORTCTX`` handle)` | 
`public virtual bool `[`import:src_no:`](#interface_r_d_p_d_f_import_ctx_1a26cae94b38c31b9482182df314cadbcc)`(int,int dst_no)` | import a page to dest document.
`public virtual bool `[`import2Page:src_no:dst_no:`](#interface_r_d_p_d_f_import_ctx_1ae56dc922000ea5d8c266da0372eb674a)`(int,int,const PDF_RECT * rect)` | import a page to dest page.
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_import_ctx_1a8195eb9cbeea8b3fb6dd06d6979c74ce) | 
`protected ``PDF_IMPORTCTX`` `[`m_handle`](#interface_r_d_p_d_f_import_ctx_1afd7fc8cf42c233eef3d33029fb4bde05) | 

## Members

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_import_ctx_1ad7cc669950fdadce86e8d91797fd4e66)`(PDF_DOC,``PDF_IMPORTCTX`` handle)` {#interface_r_d_p_d_f_import_ctx_1ad7cc669950fdadce86e8d91797fd4e66}

#### `public virtual bool `[`import:src_no:`](#interface_r_d_p_d_f_import_ctx_1a26cae94b38c31b9482182df314cadbcc)`(int,int dst_no)` {#interface_r_d_p_d_f_import_ctx_1a26cae94b38c31b9482182df314cadbcc}

import a page to dest document.

a premium license is required for this method. 
#### Parameters
* `src_no` 0 based page NO. from source Document that passed to ImportStart. 

* `dst_no` 0 based page NO. to insert in dest document object. 

#### Returns
true or false.

#### `public virtual bool `[`import2Page:src_no:dst_no:`](#interface_r_d_p_d_f_import_ctx_1ae56dc922000ea5d8c266da0372eb674a)`(int,int,const PDF_RECT * rect)` {#interface_r_d_p_d_f_import_ctx_1ae56dc922000ea5d8c266da0372eb674a}

import a page to dest page.

a premium license is required for this method. 
#### Parameters
* `src_no` 0 based page NO. from source Document that passed to ImportStart. 

* `dst_no` 0 based page NO. to insert in dest document object. 

* `rect.` src_no Page object will draw on dst_no Page, in rect in dst_no Page coordinate. 

#### Returns
true or false.

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_import_ctx_1a8195eb9cbeea8b3fb6dd06d6979c74ce) {#interface_r_d_p_d_f_import_ctx_1a8195eb9cbeea8b3fb6dd06d6979c74ce}

#### `protected ``PDF_IMPORTCTX`` `[`m_handle`](#interface_r_d_p_d_f_import_ctx_1afd7fc8cf42c233eef3d33029fb4bde05) {#interface_r_d_p_d_f_import_ctx_1afd7fc8cf42c233eef3d33029fb4bde05}


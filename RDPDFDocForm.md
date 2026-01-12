# class `RDPDFDocForm` {#interface_r_d_p_d_f_doc_form}

```
class RDPDFDocForm
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_DOC_FORM`` `[`handle`](#interface_r_d_p_d_f_doc_form_1af981907ae2ebf5d3f0e8fd6452035891) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_form_1a6c1178ef1c161c8b40eff5fa9a07c0f1)`(PDF_DOC,``PDF_DOC_FORM`` handle)` | create a Form object.
`public virtual ``PDF_PAGE_FONT`` `[`addResFont:`](#interface_r_d_p_d_f_doc_form_1add644756e2d1629604f2bfe22b494c4e)`(`[`RDPDFDocFont`](RDPDFDocFont)` * font)` | add font as resource of form.
`public virtual ``PDF_PAGE_IMAGE`` `[`addResImage:`](#interface_r_d_p_d_f_doc_form_1a664be7eb6984609b4759b76d18b76a41)`(`[`RDPDFDocImage`](RDPDFDocImage)` * img)` | add image as resource of form.
`public virtual ``PDF_PAGE_GSTATE`` `[`addResGState:`](#interface_r_d_p_d_f_doc_form_1a7d4e12ad0d24977d56ca7eff38d6a908)`(`[`RDPDFDocGState`](RDPDFDocGState)` * gs)` | add Graphic State as resource of form.
`public virtual ``PDF_PAGE_FORM`` `[`addResForm:`](#interface_r_d_p_d_f_doc_form_1a75bc5a59f3839be3fc886ca4eb593d9e)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * form)` | add sub-form as resource of form.
`public virtual void `[`setContent:x:y:w:h:`](#interface_r_d_p_d_f_doc_form_1a2124a64954b851a3e3d196f900ce06c4)`(float,float,float,float,`[`RDPDFPageContent`](RDPDFPageContent)` * content)` | set content of form, need a box defined in form the box define edge of form area, which PageContent object includes.
`public virtual void `[`setTransparency:isolate:`](#interface_r_d_p_d_f_doc_form_1a7e2354ac50b0d3683b251e3ad85df208)`(bool,bool knockout)` | set this form as transparency.
`protected ``PDF_DOC_FORM`` `[`m_handle`](#interface_r_d_p_d_f_doc_form_1a809c664ff824066c3f64cbdde370bdcd) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_form_1abd78a698a925b43355f0ab237f557bb3) | 

## Members

#### `{property} ``PDF_DOC_FORM`` `[`handle`](#interface_r_d_p_d_f_doc_form_1af981907ae2ebf5d3f0e8fd6452035891) {#interface_r_d_p_d_f_doc_form_1af981907ae2ebf5d3f0e8fd6452035891}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_form_1a6c1178ef1c161c8b40eff5fa9a07c0f1)`(PDF_DOC,``PDF_DOC_FORM`` handle)` {#interface_r_d_p_d_f_doc_form_1a6c1178ef1c161c8b40eff5fa9a07c0f1}

create a Form object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` GState handle.

#### `public virtual ``PDF_PAGE_FONT`` `[`addResFont:`](#interface_r_d_p_d_f_doc_form_1add644756e2d1629604f2bfe22b494c4e)`(`[`RDPDFDocFont`](RDPDFDocFont)` * font)` {#interface_r_d_p_d_f_doc_form_1add644756e2d1629604f2bfe22b494c4e}

add font as resource of form.

a premium license is required for this method. 
#### Parameters
* `font` returned by Document_NewFontCID() 

#### Returns
resource handle

#### `public virtual ``PDF_PAGE_IMAGE`` `[`addResImage:`](#interface_r_d_p_d_f_doc_form_1a664be7eb6984609b4759b76d18b76a41)`(`[`RDPDFDocImage`](RDPDFDocImage)` * img)` {#interface_r_d_p_d_f_doc_form_1a664be7eb6984609b4759b76d18b76a41}

add image as resource of form.

a premium license is required for this method. 
#### Parameters
* `image` returned by Document_NewImage 

#### Returns
resource handle

#### `public virtual ``PDF_PAGE_GSTATE`` `[`addResGState:`](#interface_r_d_p_d_f_doc_form_1a7d4e12ad0d24977d56ca7eff38d6a908)`(`[`RDPDFDocGState`](RDPDFDocGState)` * gs)` {#interface_r_d_p_d_f_doc_form_1a7d4e12ad0d24977d56ca7eff38d6a908}

add Graphic State as resource of form.

a premium license is required for this method. 
#### Parameters
* `gs` returned by Document_newGState() 

#### Returns
resource handle

#### `public virtual ``PDF_PAGE_FORM`` `[`addResForm:`](#interface_r_d_p_d_f_doc_form_1a75bc5a59f3839be3fc886ca4eb593d9e)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * form)` {#interface_r_d_p_d_f_doc_form_1a75bc5a59f3839be3fc886ca4eb593d9e}

add sub-form as resource of form.

a premium license is required for this method. 
#### Parameters
* `form` destination form 

#### Returns
resource handle

#### `public virtual void `[`setContent:x:y:w:h:`](#interface_r_d_p_d_f_doc_form_1a2124a64954b851a3e3d196f900ce06c4)`(float,float,float,float,`[`RDPDFPageContent`](RDPDFPageContent)` * content)` {#interface_r_d_p_d_f_doc_form_1a2124a64954b851a3e3d196f900ce06c4}

set content of form, need a box defined in form the box define edge of form area, which PageContent object includes.

#### Parameters
* `x` x of form's box 

* `y` y of form's box 

* `w` width of form's box 

* `h` height of form's box 

* `content` PageContent object.

#### `public virtual void `[`setTransparency:isolate:`](#interface_r_d_p_d_f_doc_form_1a7e2354ac50b0d3683b251e3ad85df208)`(bool,bool knockout)` {#interface_r_d_p_d_f_doc_form_1a7e2354ac50b0d3683b251e3ad85df208}

set this form as transparency.

#### Parameters
* `isolate` set to isolate, mostly are false. 

* `knockout` set to knockout, mostly are false.

#### `protected ``PDF_DOC_FORM`` `[`m_handle`](#interface_r_d_p_d_f_doc_form_1a809c664ff824066c3f64cbdde370bdcd) {#interface_r_d_p_d_f_doc_form_1a809c664ff824066c3f64cbdde370bdcd}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_form_1abd78a698a925b43355f0ab237f557bb3) {#interface_r_d_p_d_f_doc_form_1abd78a698a925b43355f0ab237f557bb3}


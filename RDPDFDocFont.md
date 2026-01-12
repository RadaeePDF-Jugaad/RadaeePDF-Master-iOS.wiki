# class `RDPDFDocFont` {#interface_r_d_p_d_f_doc_font}

```
class RDPDFDocFont
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_DOC_FONT`` `[`handle`](#interface_r_d_p_d_f_doc_font_1ab28e40f30de6bbbd2aeeb4f80890832e) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_font_1ac972013f180a0fae35ec76b49dd587fc)`(PDF_DOC,``PDF_DOC_FONT`` handle)` | create an Font object.
`public virtual float `[`ascent`](#interface_r_d_p_d_f_doc_font_1aa3b9af3e7851e5b73a1220b9dc188c3f)`()` | get font ascent
`public virtual float `[`descent`](#interface_r_d_p_d_f_doc_font_1abd7c79a036a2ebdc974799c23f7c27c9)`()` | get font descent
`protected ``PDF_DOC_FONT`` `[`m_handle`](#interface_r_d_p_d_f_doc_font_1a0824e1344a4e8890834f9134d3154686) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_font_1a89cb29ab1a3cf1684b416ae50cc35b51) | 

## Members

#### `{property} ``PDF_DOC_FONT`` `[`handle`](#interface_r_d_p_d_f_doc_font_1ab28e40f30de6bbbd2aeeb4f80890832e) {#interface_r_d_p_d_f_doc_font_1ab28e40f30de6bbbd2aeeb4f80890832e}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_font_1ac972013f180a0fae35ec76b49dd587fc)`(PDF_DOC,``PDF_DOC_FONT`` handle)` {#interface_r_d_p_d_f_doc_font_1ac972013f180a0fae35ec76b49dd587fc}

create an Font object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` FONT handle.

#### `public virtual float `[`ascent`](#interface_r_d_p_d_f_doc_font_1aa3b9af3e7851e5b73a1220b9dc188c3f)`()` {#interface_r_d_p_d_f_doc_font_1aa3b9af3e7851e5b73a1220b9dc188c3f}

get font ascent

#### Returns
ascent based in 1, for example: 0.88f

#### `public virtual float `[`descent`](#interface_r_d_p_d_f_doc_font_1abd7c79a036a2ebdc974799c23f7c27c9)`()` {#interface_r_d_p_d_f_doc_font_1abd7c79a036a2ebdc974799c23f7c27c9}

get font descent

#### Returns
descent based in 1, for example: -0.12f

#### `protected ``PDF_DOC_FONT`` `[`m_handle`](#interface_r_d_p_d_f_doc_font_1a0824e1344a4e8890834f9134d3154686) {#interface_r_d_p_d_f_doc_font_1a0824e1344a4e8890834f9134d3154686}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_font_1a89cb29ab1a3cf1684b416ae50cc35b51) {#interface_r_d_p_d_f_doc_font_1a89cb29ab1a3cf1684b416ae50cc35b51}


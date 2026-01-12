# class `RDPDFEditNode` {#interface_r_d_p_d_f_edit_node}

```
class RDPDFEditNode
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_EDITNODE`` `[`handle`](#interface_r_d_p_d_f_edit_node_1af603cfe145a7142dbc0c4795a34583f6) | 
`public virtual id `[`init:`](#interface_r_d_p_d_f_edit_node_1affad4d3c1ea549c9abea75327f6e60cc)`(``PDF_EDITNODE`` node)` | 
`public virtual long long `[`caret_regular_start:`](#interface_r_d_p_d_f_edit_node_1ad339010acef978e7fa84215f1a088597)`(long long pos)` | 
`public virtual long long `[`getCharPos:pdfx:`](#interface_r_d_p_d_f_edit_node_1a44be8289a55a38bd60205443fcab9ede)`(float,float pdfy)` | 
`public virtual long long `[`getCharPrev:`](#interface_r_d_p_d_f_edit_node_1ada66263467bf146c56ba751c34296171)`(long long pos)` | 
`public virtual long long `[`getCharNext:`](#interface_r_d_p_d_f_edit_node_1a43b900b1d4a45ce8f47b3e05ecd5c1c9)`(long long pos)` | 
`public virtual PDF_RECT `[`getCharRect:`](#interface_r_d_p_d_f_edit_node_1ad84c4f2bb33b80e64816877394f46b6c)`(long long pos)` | 
`public virtual void `[`charDelete:start:`](#interface_r_d_p_d_f_edit_node_1ae0d0c09bc303aeabf834c96ef26f102d)`(long long,long long end)` | 
`public virtual NSString * `[`charGetString:start:`](#interface_r_d_p_d_f_edit_node_1a4d4b267fd2b41aa777a2df7786c7f667)`(long long,long long end)` | 
`public virtual void `[`charReturn:`](#interface_r_d_p_d_f_edit_node_1a5d50ef949593c0df48c527d89dd0ca2c)`(long long pos)` | 
`public virtual long long `[`charInsert:pos:`](#interface_r_d_p_d_f_edit_node_1a1a79961b1e894e176799b871b38b4dae)`(long long,NSString * sval)` | 
`public virtual int `[`getType`](#interface_r_d_p_d_f_edit_node_1a45a46473cd55934b88c20407f8eea0f1)`()` | 
`public virtual PDF_RECT `[`getRect`](#interface_r_d_p_d_f_edit_node_1a895ffe764ba9db01657427eaa2df85eb)`()` | 
`public virtual void `[`setRect:`](#interface_r_d_p_d_f_edit_node_1a2b4c52b7fdecbe41b69eb75aa361d327)`(PDF_RECT rect)` | 
`public virtual void `[`updateRect`](#interface_r_d_p_d_f_edit_node_1a273fd08e2f178e14d5a52679d89b89bf)`()` | 
`public virtual void `[`delete`](#interface_r_d_p_d_f_edit_node_1a22844eb60cb763ed680efd931d01f72e)`()` | 
`protected ``PDF_EDITNODE`` `[`m_node`](#interface_r_d_p_d_f_edit_node_1a74d06d3f0c6f2e37a8e63cb63886a1eb) | 

## Members

#### `{property} ``PDF_EDITNODE`` `[`handle`](#interface_r_d_p_d_f_edit_node_1af603cfe145a7142dbc0c4795a34583f6) {#interface_r_d_p_d_f_edit_node_1af603cfe145a7142dbc0c4795a34583f6}

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_edit_node_1affad4d3c1ea549c9abea75327f6e60cc)`(``PDF_EDITNODE`` node)` {#interface_r_d_p_d_f_edit_node_1affad4d3c1ea549c9abea75327f6e60cc}

#### `public virtual long long `[`caret_regular_start:`](#interface_r_d_p_d_f_edit_node_1ad339010acef978e7fa84215f1a088597)`(long long pos)` {#interface_r_d_p_d_f_edit_node_1ad339010acef978e7fa84215f1a088597}

#### `public virtual long long `[`getCharPos:pdfx:`](#interface_r_d_p_d_f_edit_node_1a44be8289a55a38bd60205443fcab9ede)`(float,float pdfy)` {#interface_r_d_p_d_f_edit_node_1a44be8289a55a38bd60205443fcab9ede}

#### `public virtual long long `[`getCharPrev:`](#interface_r_d_p_d_f_edit_node_1ada66263467bf146c56ba751c34296171)`(long long pos)` {#interface_r_d_p_d_f_edit_node_1ada66263467bf146c56ba751c34296171}

#### `public virtual long long `[`getCharNext:`](#interface_r_d_p_d_f_edit_node_1a43b900b1d4a45ce8f47b3e05ecd5c1c9)`(long long pos)` {#interface_r_d_p_d_f_edit_node_1a43b900b1d4a45ce8f47b3e05ecd5c1c9}

#### `public virtual PDF_RECT `[`getCharRect:`](#interface_r_d_p_d_f_edit_node_1ad84c4f2bb33b80e64816877394f46b6c)`(long long pos)` {#interface_r_d_p_d_f_edit_node_1ad84c4f2bb33b80e64816877394f46b6c}

#### `public virtual void `[`charDelete:start:`](#interface_r_d_p_d_f_edit_node_1ae0d0c09bc303aeabf834c96ef26f102d)`(long long,long long end)` {#interface_r_d_p_d_f_edit_node_1ae0d0c09bc303aeabf834c96ef26f102d}

#### `public virtual NSString * `[`charGetString:start:`](#interface_r_d_p_d_f_edit_node_1a4d4b267fd2b41aa777a2df7786c7f667)`(long long,long long end)` {#interface_r_d_p_d_f_edit_node_1a4d4b267fd2b41aa777a2df7786c7f667}

#### `public virtual void `[`charReturn:`](#interface_r_d_p_d_f_edit_node_1a5d50ef949593c0df48c527d89dd0ca2c)`(long long pos)` {#interface_r_d_p_d_f_edit_node_1a5d50ef949593c0df48c527d89dd0ca2c}

#### `public virtual long long `[`charInsert:pos:`](#interface_r_d_p_d_f_edit_node_1a1a79961b1e894e176799b871b38b4dae)`(long long,NSString * sval)` {#interface_r_d_p_d_f_edit_node_1a1a79961b1e894e176799b871b38b4dae}

#### `public virtual int `[`getType`](#interface_r_d_p_d_f_edit_node_1a45a46473cd55934b88c20407f8eea0f1)`()` {#interface_r_d_p_d_f_edit_node_1a45a46473cd55934b88c20407f8eea0f1}

#### `public virtual PDF_RECT `[`getRect`](#interface_r_d_p_d_f_edit_node_1a895ffe764ba9db01657427eaa2df85eb)`()` {#interface_r_d_p_d_f_edit_node_1a895ffe764ba9db01657427eaa2df85eb}

#### `public virtual void `[`setRect:`](#interface_r_d_p_d_f_edit_node_1a2b4c52b7fdecbe41b69eb75aa361d327)`(PDF_RECT rect)` {#interface_r_d_p_d_f_edit_node_1a2b4c52b7fdecbe41b69eb75aa361d327}

#### `public virtual void `[`updateRect`](#interface_r_d_p_d_f_edit_node_1a273fd08e2f178e14d5a52679d89b89bf)`()` {#interface_r_d_p_d_f_edit_node_1a273fd08e2f178e14d5a52679d89b89bf}

#### `public virtual void `[`delete`](#interface_r_d_p_d_f_edit_node_1a22844eb60cb763ed680efd931d01f72e)`()` {#interface_r_d_p_d_f_edit_node_1a22844eb60cb763ed680efd931d01f72e}

#### `protected ``PDF_EDITNODE`` `[`m_node`](#interface_r_d_p_d_f_edit_node_1a74d06d3f0c6f2e37a8e63cb63886a1eb) {#interface_r_d_p_d_f_edit_node_1a74d06d3f0c6f2e37a8e63cb63886a1eb}


# class `RDPDFPage` {#interface_r_d_p_d_f_page}

```
class RDPDFPage
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_PAGE`` `[`handle`](#interface_r_d_p_d_f_page_1a9ec9af15524c4cf909a50acad26825fa) | 
`public virtual id `[`init:`](#interface_r_d_p_d_f_page_1abe2acc1417b69d57a0814d4841f426ae)`(``PDF_PAGE`` hand)` | create [RDPDFPage](#interface_r_d_p_d_f_page) object, this method is not supplied for developers, but invoked inner.
`public virtual ``PDF_OBJ_REF`` `[`advanceGetRef`](#interface_r_d_p_d_f_page_1ad2bb5c69dd6c92520186f4baeadbf5ed)`()` | advanced function to get reference of annotation object.
`public virtual void `[`advanceReload`](#interface_r_d_p_d_f_page_1abfbe4f816f341f1289e5e581c23a0a32)`()` | advanced function to reload annotation object, after advanced methods update annotation object data.
`public virtual bool `[`importAnnot:rect:dat:`](#interface_r_d_p_d_f_page_1a232c257806928f0a840babe7c5449b0c)`(const PDF_RECT *,const unsigned char *,int dat_len)` | annotation from memory(byte array) a premium license is required for this method.
`public virtual bool `[`renderThumb:`](#interface_r_d_p_d_f_page_1a41ad56e81c854dae7411c886668820d5)`(`[`RDPDFDIB`](RDPDFDIB)` * dib)` | render thumb image to dib object.
`public virtual void `[`renderPrepare:`](#interface_r_d_p_d_f_page_1a722d47843bd4a8d1253df320690bb85f)`(`[`RDPDFDIB`](RDPDFDIB)` * dib)` | prepare to render, this method just erase DIB to white.
`public virtual bool `[`render:dib:mat:`](#interface_r_d_p_d_f_page_1a7f07904968c724c31797565a45c20b52)`(`[`RDPDFDIB`](RDPDFDIB)` *,`[`RDPDFMatrix`](RDPDFMatrix)` *,int quality)` | render page to dib object.
`public virtual void `[`renderCancel`](#interface_r_d_p_d_f_page_1adbe96f2929d904398355d7aa71eb2445)`()` | set page status to cancelled and cancel render function.
`public virtual bool `[`renderIsFinished`](#interface_r_d_p_d_f_page_1ae627b70274636802f75f94d7f822e724)`()` | check if page rendering is finished.
`public virtual float `[`reflowPrepare:width:`](#interface_r_d_p_d_f_page_1ab4b7c79d4a8aa69289774e38231c2c22)`(float,float scale)` | Start Reflow.
`public virtual bool `[`reflow:dib:orgx:`](#interface_r_d_p_d_f_page_1a90661cc2305e1b110c59624081fcffb4)`(`[`RDPDFDIB`](RDPDFDIB)` *,float,float orgy)` | Reflow to Bitmap object.
`public virtual int `[`getRotate`](#interface_r_d_p_d_f_page_1a9d948828abfc4eecf41404606f404b42)`()` | get rotate degree for page, example: 0 or 90
`public virtual bool `[`flatAnnots`](#interface_r_d_p_d_f_page_1a4e27faf526e594a7d5d818aa77307067)`()` | remove all annotations and display it as normal content on page.
`public virtual int `[`sign:appearence:box:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_page_1abe4a1fb6a288762171d0cba2daae51b1)`(`[`RDPDFDocForm`](RDPDFDocForm)` *,const PDF_RECT *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` | Sign and save the PDF file.
`public virtual void `[`objsStart:`](#interface_r_d_p_d_f_page_1a6bfb24aeda9f425198807c75e28d5306)`(bool rtol)` | get text objects to memory.
`public virtual int `[`objsCount`](#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7)`()` | get chars count in this page.
`public virtual NSString * `[`objsString:from:`](#interface_r_d_p_d_f_page_1a7cd17fbc15ea45c8ad98b785aa0557bb)`(int,int to)` | get string from range.
`public virtual int `[`objsGetCharUnicode:`](#interface_r_d_p_d_f_page_1a29d2de1d38d88f5e59372132fbb8f7d6)`(int index)` | return unicode from char index
`public virtual int `[`objsAlignWord:index:`](#interface_r_d_p_d_f_page_1a4db9671562265f98231b91e2b2eaa969)`(int,int dir)` | get index aligned by word.
`public virtual void `[`objsCharRect:index:`](#interface_r_d_p_d_f_page_1a27d208bc6dad10ace0e5836932bbe690)`(int,PDF_RECT * rect)` | get char's box in PDF coordinate system, this can be invoked after ObjsStart
`public virtual int `[`objsGetCharIndex:x:`](#interface_r_d_p_d_f_page_1adb3fa5cca76e775c3b81b9640a7f6243)`(float,float y)` | get char index nearest to point
`public virtual bool `[`objsGetImageInfo:index:`](#interface_r_d_p_d_f_page_1a637e0c10db13219f7a23350ebc02adfe)`(int,int * info)` | get image information
`public virtual bool `[`objsGetImageData:index:`](#interface_r_d_p_d_f_page_1a787882f2546e2ceac992f9f6309f3b06)`(int,`[`PDF_IMAGE_DATA`](PDF_IMAGE_DATA)` * data)` | get image pixels and palettes
`public virtual bool `[`objsSetImageJPEGByMem:index:data:len:`](#interface_r_d_p_d_f_page_1aa627acf30106846877f84665638f3cb9)`(int,const unsigned char *,int,bool interpolate)` | set image from jpeg byte array.
`public virtual bool `[`objsRemove:range:range_cnt:`](#interface_r_d_p_d_f_page_1a281bb458d7bda8a45dd4dcef32e235aa)`(const int *,int,bool reload)` | 
`public virtual bool `[`objsSetImageData:index:pixels:w:h:stride:has_alpha:`](#interface_r_d_p_d_f_page_1acac350e72b324f2526c9afffcc6ea024)`(int,unsigned char *,int,int,int,bool,bool interpolate)` | set image data
`public virtual bool `[`objsSetImageJPEG:index:path:`](#interface_r_d_p_d_f_page_1af88e90865960fdff59a8f793e6369876)`(int,NSString *,bool interpolate)` | set image from jpeg file.
`public virtual bool `[`objsSetImageJPX:index:path:`](#interface_r_d_p_d_f_page_1a48ea7c1990bb40603bd73285dfa75907)`(int,NSString *,bool interpolate)` | set image from jpx file.
`public virtual `[`RDPDFFinder`](RDPDFFinder)` * `[`find:key:match_case:`](#interface_r_d_p_d_f_page_1a5337ad1070e23a54837af89bdcb425d3)`(NSString *,bool,bool whole_word)` | create a find session.
`public virtual `[`RDPDFFinder`](RDPDFFinder)` * `[`find2:key:match_case:whole_word:`](#interface_r_d_p_d_f_page_1a521143ab50f6a1558f08ea70dc6d1b36)`(NSString *,bool,bool,bool skip_blanks)` | create a find session.
`public virtual int `[`annotCount`](#interface_r_d_p_d_f_page_1a80f2f50c0b79b002c7506c2e62317f29)`()` | get annotations count in this page.
`public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`annotAtIndex:`](#interface_r_d_p_d_f_page_1a55b0ae14816bb092c8de9139d84c0e23)`(int index)` | get annotations by index.
`public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`annotAtPoint:x:`](#interface_r_d_p_d_f_page_1a63a59a55d07ce9bc7b11d06d6a080fac)`(float,float y)` | get annotations by PDF point.
`public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`annotByName:`](#interface_r_d_p_d_f_page_1abf2a64c72ca008f5115ea1566836db3b)`(NSString * name)` | get annotation by name.
`public virtual bool `[`copyAnnot:annot:`](#interface_r_d_p_d_f_page_1a2331ea92d6a00af6073a602e0beb227a)`(`[`RDPDFAnnot`](RDPDFAnnot)` *,const PDF_RECT * rect)` | clone an annotation object to this page.
`public virtual bool `[`addAnnot:ref:`](#interface_r_d_p_d_f_page_1af3a56708dc1eb3983894b9fede88fa57)`(``PDF_OBJ_REF``,int index)` | 
`public virtual bool `[`addAnnotPopup:parent:rect:`](#interface_r_d_p_d_f_page_1ada30bb563d2fda98b0b7a9a4f735dcf3)`(`[`RDPDFAnnot`](RDPDFAnnot)` *,const PDF_RECT *,bool open)` | 
`public virtual bool `[`addAnnotMarkup:index1:index2:type:`](#interface_r_d_p_d_f_page_1a58d623b7eb40920d071281cabb263b11)`(int,int,int,int color)` | add a text-markup annotation to page.
`public virtual bool `[`addAnnotInk:`](#interface_r_d_p_d_f_page_1a6b17611f35b91362481635943abca465)`(`[`RDPDFInk`](RDPDFInk)` * ink)` | add hand-writing to page.
`public virtual bool `[`addAnnotGoto:rect:dest:`](#interface_r_d_p_d_f_page_1a440631ab2ffae00bbc5830a543f49f1d)`(const PDF_RECT *,int,float top)` | add goto-page link to page.
`public virtual bool `[`addAnnotURI:uri:`](#interface_r_d_p_d_f_page_1a88db18f9f9723bc4411a7e0e9463344f)`(NSString *,const PDF_RECT * rect)` | add URL link to page.
`public virtual bool `[`addAnnotLine:pt1:pt2:style1:style2:width:color:`](#interface_r_d_p_d_f_page_1a0a6d4b77b518a09bc7254256ea1afa74)`(const PDF_POINT *,const PDF_POINT *,int,int,float,int,int icolor)` | add line to page.
`public virtual bool `[`addAnnotRect:rect:width:color:`](#interface_r_d_p_d_f_page_1a1f7cea3d94bcb1fba3e8915df65f5d1c)`(const PDF_RECT *,float,int,int icolor)` | add rectangle to page.
`public virtual bool `[`addAnnotEllipse:rect:width:color:`](#interface_r_d_p_d_f_page_1a188220f4f93523256bcab3cf5ed76cfa)`(const PDF_RECT *,float,int,int icolor)` | add ellipse to page.
`public virtual bool `[`addAnnotPolygon:path:color:fill_color:`](#interface_r_d_p_d_f_page_1a74c661a69b2ac2d5e05a6b45290cf239)`(`[`RDPDFPath`](RDPDFPath)` *,int,int,float width)` | add polygon to page.
`public virtual bool `[`addAnnotPolyline:path:style1:style2:color:fill_color:`](#interface_r_d_p_d_f_page_1a0aeaa7840be313a8c0de4f072fd44075)`(`[`RDPDFPath`](RDPDFPath)` *,int,int,int,int,float width)` | add polyline to page.
`public virtual bool `[`addAnnotNote:`](#interface_r_d_p_d_f_page_1a90490ee610321f780d446983bcccd677)`(const PDF_POINT * pt)` | add a sticky text annotation to page.
`public virtual bool `[`addAnnotStamp:icon:`](#interface_r_d_p_d_f_page_1a9738d9d83204fd6c788d13530e53603a)`(int,const PDF_RECT * rect)` | add an Rubber Stamp to page.
`public virtual bool `[`addAnnotBitmap0:mat:dimage:`](#interface_r_d_p_d_f_page_1ac5b49ccd964e21df74133cc1666c08ab)`(`[`RDPDFMatrix`](RDPDFMatrix)` *,`[`RDPDFDocImage`](RDPDFDocImage)` *,const PDF_RECT * rect)` | add bitmap annotation to page to invoke this function, developers should call RDPDFPage.objsStart or RDPDFPage.render before.
`public virtual bool `[`addAnnotBitmap:dimage:`](#interface_r_d_p_d_f_page_1a39439b231b5264d8ec62088be071e344)`(`[`RDPDFDocImage`](RDPDFDocImage)` *,const PDF_RECT * rect)` | 
`public virtual bool `[`addAnnotRichMedia:path_player:path_content:type:dimage:`](#interface_r_d_p_d_f_page_1a6880779501b1097a94b7a2ad3bce1d5c)`(NSString *,NSString *,int,`[`RDPDFDocImage`](RDPDFDocImage)` *,const PDF_RECT * rect)` | add a RichMedia annotation to page.
`public virtual bool `[`addAnnotAttachment:att:icon:`](#interface_r_d_p_d_f_page_1a0a5ba3a92e887eac5031efd5bd035930)`(NSString *,int,const PDF_RECT * rect)` | add a file as an attachment to page.
`public virtual ``PDF_PAGE_FONT`` `[`addResFont:`](#interface_r_d_p_d_f_page_1a70fe87b5e2d300adc60890c5a193d62b)`(`[`RDPDFDocFont`](RDPDFDocFont)` * font)` | add a font as resource of this page.
`public virtual ``PDF_PAGE_IMAGE`` `[`addResImage:`](#interface_r_d_p_d_f_page_1a5be25fc435291068340b7757fe30be29)`(`[`RDPDFDocImage`](RDPDFDocImage)` * image)` | add an image as resource of this page.
`public virtual ``PDF_PAGE_GSTATE`` `[`addResGState:`](#interface_r_d_p_d_f_page_1ab759f627b1291233b24183ee226a3547)`(`[`RDPDFDocGState`](RDPDFDocGState)` * gstate)` | add GraphicState as resource of this page.
`public virtual ``PDF_PAGE_FORM`` `[`addResForm:`](#interface_r_d_p_d_f_page_1ab8535ff10f0dd93c342dfff7c0278e92)`(`[`RDPDFDocForm`](RDPDFDocForm)` * form)` | add sub-form as resource of form.
`public virtual bool `[`addContent:content:`](#interface_r_d_p_d_f_page_1aef019e62c22e51554fbe14397c5d4696)`(`[`RDPDFPageContent`](RDPDFPageContent)` *,bool flush)` | add content stream to this page.
`public virtual bool `[`addAnnotEditText:`](#interface_r_d_p_d_f_page_1ab013d05c2ad2ea025ef36664fa6482c4)`(const PDF_RECT * rect)` | add an edit-box.
`public virtual int `[`getPGEditorNodeCount`](#interface_r_d_p_d_f_page_1a1dc5824eb8175d7bd5f2c1f419b4c467)`()` | 
`public virtual void `[`setPGEditorNodeModified:`](#interface_r_d_p_d_f_page_1a4e8f2afbef73a172238c5873c7bf2d11)`(bool modified)` | 
`public virtual `[`RDPDFEditNode`](RDPDFEditNode)` * `[`getPGEditorNode:`](#interface_r_d_p_d_f_page_1af8fcca1426f7eb9067c1b5136f8f9a0d)`(int index)` | 
`public virtual `[`RDPDFEditNode`](RDPDFEditNode)` * `[`getPGEditorNode:pdfx:`](#interface_r_d_p_d_f_page_1a8d35403fbbbedcb464051c1dfbed89a9)`(float,float pdfy)` | 
`public virtual bool `[`renderWithPGEditor:dib:mat:`](#interface_r_d_p_d_f_page_1a9ecd6c065c0e7124d13e37d1b4938a9d)`(`[`RDPDFDIB`](RDPDFDIB)` *,`[`RDPDFMatrix`](RDPDFMatrix)` *,int quality)` | 
`public virtual bool `[`updateWithPGEditor`](#interface_r_d_p_d_f_page_1aebb7f5a739dc39e9fdc19c7e48174906)`()` | 
`public virtual bool `[`cancelWithPGEditor`](#interface_r_d_p_d_f_page_1a502b806cb49092826c163ebd0da3cdc9)`()` | 
`public virtual bool `[`addFieldButton:rect:name:label:`](#interface_r_d_p_d_f_page_1a16eaf2941a3e757afe54783e2c72092c)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` * app)` | add a button field.
`public virtual bool `[`addFieldCheck:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a37560885dd4dcca35f41865a01d8c982)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` *,`[`RDPDFDocForm`](RDPDFDocForm)` * app_off)` | add a checkbox field.
`public virtual bool `[`addFieldRadio:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a38e78b94b0d089806cd08fb1f72e4172)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` *,`[`RDPDFDocForm`](RDPDFDocForm)` * app_off)` | add an radiobox field.
`public virtual bool `[`addFieldCombo:rect:name:`](#interface_r_d_p_d_f_page_1a0eca38e5527ef6f94aa51cd16ebbf8b3)`(const PDF_RECT *,NSString *,NSArray * opts)` | add a Combo field.
`public virtual bool `[`addFieldList:rect:name:opts:`](#interface_r_d_p_d_f_page_1a2c0986ac42b4744384af08f96b6f2591)`(const PDF_RECT *,NSString *,NSArray *,bool multi_sel)` | add a list field.
`public virtual bool `[`addFieldEditbox:rect:name:multi_line:`](#interface_r_d_p_d_f_page_1a8f78fdf71d89a5ace42df28f7ab006f4)`(const PDF_RECT *,NSString *,bool,bool password)` | add an editbox field.
`public virtual bool `[`addFieldSign:rect:`](#interface_r_d_p_d_f_page_1a441cf41bedebc21848c47abd8ec0cffe)`(const PDF_RECT *,NSString * name)` | add a empty signature field.
`protected ``PDF_PAGE`` `[`m_page`](#interface_r_d_p_d_f_page_1a20ffda236f3b9191bf6ae45b9726147b) | 

## Members

#### `{property} ``PDF_PAGE`` `[`handle`](#interface_r_d_p_d_f_page_1a9ec9af15524c4cf909a50acad26825fa) {#interface_r_d_p_d_f_page_1a9ec9af15524c4cf909a50acad26825fa}

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_page_1abe2acc1417b69d57a0814d4841f426ae)`(``PDF_PAGE`` hand)` {#interface_r_d_p_d_f_page_1abe2acc1417b69d57a0814d4841f426ae}

create [RDPDFPage](#interface_r_d_p_d_f_page) object, this method is not supplied for developers, but invoked inner.

#### `public virtual ``PDF_OBJ_REF`` `[`advanceGetRef`](#interface_r_d_p_d_f_page_1ad2bb5c69dd6c92520186f4baeadbf5ed)`()` {#interface_r_d_p_d_f_page_1ad2bb5c69dd6c92520186f4baeadbf5ed}

advanced function to get reference of annotation object.

this method require premium license. 
#### Returns
reference

#### `public virtual void `[`advanceReload`](#interface_r_d_p_d_f_page_1abfbe4f816f341f1289e5e581c23a0a32)`()` {#interface_r_d_p_d_f_page_1abfbe4f816f341f1289e5e581c23a0a32}

advanced function to reload annotation object, after advanced methods update annotation object data.

this method require premium license.

#### `public virtual bool `[`importAnnot:rect:dat:`](#interface_r_d_p_d_f_page_1a232c257806928f0a840babe7c5449b0c)`(const PDF_RECT *,const unsigned char *,int dat_len)` {#interface_r_d_p_d_f_page_1a232c257806928f0a840babe7c5449b0c}

annotation from memory(byte array) a premium license is required for this method.

#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate. which is the import annotation's position. 

* `data` data returned from RDPDFPage.export() 

* `data_len` data length 

#### Returns
true or false.

#### `public virtual bool `[`renderThumb:`](#interface_r_d_p_d_f_page_1a41ad56e81c854dae7411c886668820d5)`(`[`RDPDFDIB`](RDPDFDIB)` * dib)` {#interface_r_d_p_d_f_page_1a41ad56e81c854dae7411c886668820d5}

render thumb image to dib object.

the image always scale and displayed in center of dib. 
#### Parameters
* `dib` DIB to render 

#### Returns
true if the page has thumb image, or false.

#### `public virtual void `[`renderPrepare:`](#interface_r_d_p_d_f_page_1a722d47843bd4a8d1253df320690bb85f)`(`[`RDPDFDIB`](RDPDFDIB)` * dib)` {#interface_r_d_p_d_f_page_1a722d47843bd4a8d1253df320690bb85f}

prepare to render, this method just erase DIB to white.

#### `public virtual bool `[`render:dib:mat:`](#interface_r_d_p_d_f_page_1a7f07904968c724c31797565a45c20b52)`(`[`RDPDFDIB`](RDPDFDIB)` *,`[`RDPDFMatrix`](RDPDFMatrix)` *,int quality)` {#interface_r_d_p_d_f_page_1a7f07904968c724c31797565a45c20b52}

render page to dib object.

this function returned for cancelled or finished. before render, you need invoke RenderPrePare. 
#### Parameters
* `dib` DIB object to render. obtained by Global.dibGet(). 

* `mat` Matrix object define scale, rotate, translate operations. 

* `quality` render quality applied to Image rendering. 0: draft 1: normal 2: best quality. 

#### Returns
true or false.

#### `public virtual void `[`renderCancel`](#interface_r_d_p_d_f_page_1adbe96f2929d904398355d7aa71eb2445)`()` {#interface_r_d_p_d_f_page_1adbe96f2929d904398355d7aa71eb2445}

set page status to cancelled and cancel render function.

#### `public virtual bool `[`renderIsFinished`](#interface_r_d_p_d_f_page_1ae627b70274636802f75f94d7f822e724)`()` {#interface_r_d_p_d_f_page_1ae627b70274636802f75f94d7f822e724}

check if page rendering is finished.

#### Returns
true or false

#### `public virtual float `[`reflowPrepare:width:`](#interface_r_d_p_d_f_page_1ab4b7c79d4a8aa69289774e38231c2c22)`(float,float scale)` {#interface_r_d_p_d_f_page_1ab4b7c79d4a8aa69289774e38231c2c22}

Start Reflow.

this method require professional or premium license 
#### Parameters
* `width` input width, function calculate height. 

* `scale` scale base to 72 DPI, 2.0 means 144 DPI. the reflowed text will displayed in scale 

#### Returns
the height that reflow needed.

#### `public virtual bool `[`reflow:dib:orgx:`](#interface_r_d_p_d_f_page_1a90661cc2305e1b110c59624081fcffb4)`(`[`RDPDFDIB`](RDPDFDIB)` *,float,float orgy)` {#interface_r_d_p_d_f_page_1a90661cc2305e1b110c59624081fcffb4}

Reflow to Bitmap object.

this method require professional or premium license 
#### Parameters
* `dib` dib object to reflow 

* `orgx` origin x coordinate 

* `orgy` origin y coordinate 

#### Returns
true or false

#### `public virtual int `[`getRotate`](#interface_r_d_p_d_f_page_1a9d948828abfc4eecf41404606f404b42)`()` {#interface_r_d_p_d_f_page_1a9d948828abfc4eecf41404606f404b42}

get rotate degree for page, example: 0 or 90

#### Returns
rotate degree for page

#### `public virtual bool `[`flatAnnots`](#interface_r_d_p_d_f_page_1a4e27faf526e594a7d5d818aa77307067)`()` {#interface_r_d_p_d_f_page_1a4e27faf526e594a7d5d818aa77307067}

remove all annotations and display it as normal content on page.

this method require premium license. 
#### Returns
true or false

#### `public virtual int `[`sign:appearence:box:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_page_1abe4a1fb6a288762171d0cba2daae51b1)`(`[`RDPDFDocForm`](RDPDFDocForm)` *,const PDF_RECT *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` {#interface_r_d_p_d_f_page_1abe4a1fb6a288762171d0cba2daae51b1}

Sign and save the PDF file.

this method required premium license, and signed feature native libs, which has bigger size. 
#### Parameters
* `appearence` appearance icon for signature DocForm object return from newForm 

* `box` RECT for sign field 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

* `pswd` password to open cert file. 

* `name` signer name string. 

* `reason` sign reason will write to signature. 

* `location` signature location will write to signature. 

* `contact` contact info will write to signature. 

#### Returns
0 mean OK -1: generate parameters error. -2: it is not signature field, or field has already signed. -3: invalid annotation data. -4: save PDF file failed. -5: cert file open failed.

#### `public virtual void `[`objsStart:`](#interface_r_d_p_d_f_page_1a6bfb24aeda9f425198807c75e28d5306)`(bool rtol)` {#interface_r_d_p_d_f_page_1a6bfb24aeda9f425198807c75e28d5306}

get text objects to memory.

a standard license is required for this method

#### `public virtual int `[`objsCount`](#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7)`()` {#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7}

get chars count in this page.

this can be invoked after ObjsStart a standard license is required for this method 
#### Returns
count or 0 if ObjsStart not invoked.

#### `public virtual NSString * `[`objsString:from:`](#interface_r_d_p_d_f_page_1a7cd17fbc15ea45c8ad98b785aa0557bb)`(int,int to)` {#interface_r_d_p_d_f_page_1a7cd17fbc15ea45c8ad98b785aa0557bb}

get string from range.

this can be invoked after ObjsStart 
#### Parameters
* `from` 0 based unicode index. 

* `to` 0 based unicode index. 

#### Returns
string or null.

#### `public virtual int `[`objsGetCharUnicode:`](#interface_r_d_p_d_f_page_1a29d2de1d38d88f5e59372132fbb8f7d6)`(int index)` {#interface_r_d_p_d_f_page_1a29d2de1d38d88f5e59372132fbb8f7d6}

return unicode from char index

#### Parameters
* `index` range:[0, ObjsGetCharCount()) 

#### Returns
-1 if char is image, others: text unicode

#### `public virtual int `[`objsAlignWord:index:`](#interface_r_d_p_d_f_page_1a4db9671562265f98231b91e2b2eaa969)`(int,int dir)` {#interface_r_d_p_d_f_page_1a4db9671562265f98231b91e2b2eaa969}

get index aligned by word.

this can be invoked after ObjsStart 
#### Parameters
* `index` 0 based unicode index. 

* `dir` if dir < 0, get start index of the word. otherwise get last index of the word. 

#### Returns
new index value.

#### `public virtual void `[`objsCharRect:index:`](#interface_r_d_p_d_f_page_1a27d208bc6dad10ace0e5836932bbe690)`(int,PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a27d208bc6dad10ace0e5836932bbe690}

get char's box in PDF coordinate system, this can be invoked after ObjsStart

#### Parameters
* `index` 0 based unicode index. 

* `rect` return 4 elements for PDF rectangle.

#### `public virtual int `[`objsGetCharIndex:x:`](#interface_r_d_p_d_f_page_1adb3fa5cca76e775c3b81b9640a7f6243)`(float,float y)` {#interface_r_d_p_d_f_page_1adb3fa5cca76e775c3b81b9640a7f6243}

get char index nearest to point

#### Parameters
* `x` point as [x,y] in PDF coordinate. 

* `y` point as [x,y] in PDF coordinate. 

#### Returns
char index or -1 failed.

#### `public virtual bool `[`objsGetImageInfo:index:`](#interface_r_d_p_d_f_page_1a637e0c10db13219f7a23350ebc02adfe)`(int,int * info)` {#interface_r_d_p_d_f_page_1a637e0c10db13219f7a23350ebc02adfe}

get image information

#### Parameters
* `index` range:[0, ObjsGetCharCount()-1] 

* `info` 10 elements int array, return informatiion of image. 

#### Returns
true or false

#### `public virtual bool `[`objsGetImageData:index:`](#interface_r_d_p_d_f_page_1a787882f2546e2ceac992f9f6309f3b06)`(int,`[`PDF_IMAGE_DATA`](PDF_IMAGE_DATA)` * data)` {#interface_r_d_p_d_f_page_1a787882f2546e2ceac992f9f6309f3b06}

get image pixels and palettes

#### Parameters
* `index` range:[0, ObjsGetCharCount()-1] 

* `data` null if char is not image, others: pixels data and information, array like [(bits<<16)|number_pals, stride, width, height, palette, pixels...]
 bits is bits number, must be 8 or 32.
 number_pals is number of palette entries.
 stride is number of ints per pixel line.
 palette is palette data. if number_pals is 0, this item is ignored.
 width is image width.
 height is image height.
 pixels: is all pixels data. 

#### Returns
true or false

#### `public virtual bool `[`objsSetImageJPEGByMem:index:data:len:`](#interface_r_d_p_d_f_page_1aa627acf30106846877f84665638f3cb9)`(int,const unsigned char *,int,bool interpolate)` {#interface_r_d_p_d_f_page_1aa627acf30106846877f84665638f3cb9}

set image from jpeg byte array.

#### Parameters
* `index` char index, range:[0, ObjsGetCharCount()-1] 

* `data` same as Document.NewImageJPEGByMem() 

* `len` same as Document.NewImageJPEGByMem() 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
true or false, mask image always return false.

#### `public virtual bool `[`objsRemove:range:range_cnt:`](#interface_r_d_p_d_f_page_1a281bb458d7bda8a45dd4dcef32e235aa)`(const int *,int,bool reload)` {#interface_r_d_p_d_f_page_1a281bb458d7bda8a45dd4dcef32e235aa}

#### `public virtual bool `[`objsSetImageData:index:pixels:w:h:stride:has_alpha:`](#interface_r_d_p_d_f_page_1acac350e72b324f2526c9afffcc6ea024)`(int,unsigned char *,int,int,int,bool,bool interpolate)` {#interface_r_d_p_d_f_page_1acac350e72b324f2526c9afffcc6ea024}

set image data

#### Parameters
* `pixels` pixels data 

* `w` width of image 

* `h` height of image 

* `stride` bytes per row, must aligned by 4. 

* `has_alpha` image has alpha? 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
true or false, mask image always return false.

#### `public virtual bool `[`objsSetImageJPEG:index:path:`](#interface_r_d_p_d_f_page_1af88e90865960fdff59a8f793e6369876)`(int,NSString *,bool interpolate)` {#interface_r_d_p_d_f_page_1af88e90865960fdff59a8f793e6369876}

set image from jpeg file.

#### Parameters
* `index` char index, range:[0, ObjsGetCharCount()-1] 

* `path` same as Document.NewImageJPEG() 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
true or false, mask image always return false.

#### `public virtual bool `[`objsSetImageJPX:index:path:`](#interface_r_d_p_d_f_page_1a48ea7c1990bb40603bd73285dfa75907)`(int,NSString *,bool interpolate)` {#interface_r_d_p_d_f_page_1a48ea7c1990bb40603bd73285dfa75907}

set image from jpx file.

#### Parameters
* `index` char index, range:[0, ObjsGetCharCount()-1] 

* `path` same as Document.NewImageJPX() 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
true or false, mask image always return false.

#### `public virtual `[`RDPDFFinder`](RDPDFFinder)` * `[`find:key:match_case:`](#interface_r_d_p_d_f_page_1a5337ad1070e23a54837af89bdcb425d3)`(NSString *,bool,bool whole_word)` {#interface_r_d_p_d_f_page_1a5337ad1070e23a54837af89bdcb425d3}

create a find session.

this can be invoked after ObjsStart 
#### Parameters
* `key` key string to find. 

* `match_case` match case? 

* `whole_word` match whole word? 

#### Returns
handle of find session, or 0 if no found.

#### `public virtual `[`RDPDFFinder`](RDPDFFinder)` * `[`find2:key:match_case:whole_word:`](#interface_r_d_p_d_f_page_1a521143ab50f6a1558f08ea70dc6d1b36)`(NSString *,bool,bool,bool skip_blanks)` {#interface_r_d_p_d_f_page_1a521143ab50f6a1558f08ea70dc6d1b36}

create a find session.

this can be invoked after ObjsStart this function treats line break as blank char. 
#### Parameters
* `key` key string to find. 

* `match_case` match case? 

* `whole_word` match whole word? 

* `skip_blank` skip blank? 

#### Returns
handle of find session, or 0 if no found.

#### `public virtual int `[`annotCount`](#interface_r_d_p_d_f_page_1a80f2f50c0b79b002c7506c2e62317f29)`()` {#interface_r_d_p_d_f_page_1a80f2f50c0b79b002c7506c2e62317f29}

get annotations count in this page.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Returns
count

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`annotAtIndex:`](#interface_r_d_p_d_f_page_1a55b0ae14816bb092c8de9139d84c0e23)`(int index)` {#interface_r_d_p_d_f_page_1a55b0ae14816bb092c8de9139d84c0e23}

get annotations by index.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `index` 0 based index value. range:[0, GetAnnotCount()-1] 

#### Returns
handle of annotation, valid until Close invoked.

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`annotAtPoint:x:`](#interface_r_d_p_d_f_page_1a63a59a55d07ce9bc7b11d06d6a080fac)`(float,float y)` {#interface_r_d_p_d_f_page_1a63a59a55d07ce9bc7b11d06d6a080fac}

get annotations by PDF point.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `x` x value in PDF coordinate system. 

* `y` y value in PDF coordinate system. 

#### Returns
handle of annotation, valid until Close invoked.

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`annotByName:`](#interface_r_d_p_d_f_page_1abf2a64c72ca008f5115ea1566836db3b)`(NSString * name)` {#interface_r_d_p_d_f_page_1abf2a64c72ca008f5115ea1566836db3b}

get annotation by name.

this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `name` name string in "NM" entry of annotation. 

#### Returns
Annotation object, valid until Page.Close invoked.

#### `public virtual bool `[`copyAnnot:annot:`](#interface_r_d_p_d_f_page_1a2331ea92d6a00af6073a602e0beb227a)`(`[`RDPDFAnnot`](RDPDFAnnot)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a2331ea92d6a00af6073a602e0beb227a}

clone an annotation object to this page.

this method need a professional or premium license. 
#### Parameters
* `annot` annotation object returned from RDPDFPage.annotAtIndex or RDPDFPage.annotAtPoint Annotation object must be in this document. 

* `rect` [left, top, right, bottom] in PDF coordinate. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnot:ref:`](#interface_r_d_p_d_f_page_1af3a56708dc1eb3983894b9fede88fa57)`(``PDF_OBJ_REF``,int index)` {#interface_r_d_p_d_f_page_1af3a56708dc1eb3983894b9fede88fa57}

#### `public virtual bool `[`addAnnotPopup:parent:rect:`](#interface_r_d_p_d_f_page_1ada30bb563d2fda98b0b7a9a4f735dcf3)`(`[`RDPDFAnnot`](RDPDFAnnot)` *,const PDF_RECT *,bool open)` {#interface_r_d_p_d_f_page_1ada30bb563d2fda98b0b7a9a4f735dcf3}

#### `public virtual bool `[`addAnnotMarkup:index1:index2:type:`](#interface_r_d_p_d_f_page_1a58d623b7eb40920d071281cabb263b11)`(int,int,int,int color)` {#interface_r_d_p_d_f_page_1a58d623b7eb40920d071281cabb263b11}

add a text-markup annotation to page.

you should re-render page to display modified data. this can be only invoked after ObjsStart. this method valid in professional or premium version 
#### Parameters
* `index1` first char index 

* `index2` second char index 

* `type` type as following: 0: Highlight 1: Underline 2: StrikeOut 3: Highlight without round corner 4: Squiggly underline. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotInk:`](#interface_r_d_p_d_f_page_1a6b17611f35b91362481635943abca465)`(`[`RDPDFInk`](RDPDFInk)` * ink)` {#interface_r_d_p_d_f_page_1a6b17611f35b91362481635943abca465}

add hand-writing to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `ink` Ink object in PDF coordinate. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotGoto:rect:dest:`](#interface_r_d_p_d_f_page_1a440631ab2ffae00bbc5830a543f49f1d)`(const PDF_RECT *,int,float top)` {#interface_r_d_p_d_f_page_1a440631ab2ffae00bbc5830a543f49f1d}

add goto-page link to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` link area rect [left, top, right, bottom] in PDF coordinate. 

* `dest` 0 based pageno to jump. 

* `top` y coordinate in PDF coordinate, page.height is top of page. and 0 is bottom of page. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotURI:uri:`](#interface_r_d_p_d_f_page_1a88db18f9f9723bc4411a7e0e9463344f)`(NSString *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a88db18f9f9723bc4411a7e0e9463344f}

add URL link to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` link area rect [left, top, right, bottom] in PDF coordinate. 

* `uri` url address, example: "http://www.radaee.com/en" 

#### Returns
true or false

#### `public virtual bool `[`addAnnotLine:pt1:pt2:style1:style2:width:color:`](#interface_r_d_p_d_f_page_1a0a6d4b77b518a09bc7254256ea1afa74)`(const PDF_POINT *,const PDF_POINT *,int,int,float,int,int icolor)` {#interface_r_d_p_d_f_page_1a0a6d4b77b518a09bc7254256ea1afa74}

add line to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `pt1` start point in PDF coordinate, 2 elements for x,y 

* `pt2` end point in PDF coordinate, 2 elements for x,y 

* `style1` style for start point: 0: None 1: Arrow 2: Closed Arrow 3: Square 4: Circle 5: Butt 6: Diamond 7: Reverted Arrow 8: Reverted Closed Arrow 9: Slash 

* `style2` style for end point, values are same as style1. 

* `width` line width in DIB coordinate 

* `color` line color. same as addAnnotRect. 

* `icolor` fill color, used to fill arrows of the line. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotRect:rect:width:color:`](#interface_r_d_p_d_f_page_1a1f7cea3d94bcb1fba3e8915df65f5d1c)`(const PDF_RECT *,float,int,int icolor)` {#interface_r_d_p_d_f_page_1a1f7cea3d94bcb1fba3e8915df65f5d1c}

add rectangle to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` 4 elements for left, top, right, bottom in PDF coordinate system 

* `width` line width in PDF coordinate. 

* `color` rectangle color, formated as 0xAARRGGBB 

* `icolor` fill color in rectangle, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 

#### Returns
true or false

#### `public virtual bool `[`addAnnotEllipse:rect:width:color:`](#interface_r_d_p_d_f_page_1a188220f4f93523256bcab3cf5ed76cfa)`(const PDF_RECT *,float,int,int icolor)` {#interface_r_d_p_d_f_page_1a188220f4f93523256bcab3cf5ed76cfa}

add ellipse to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` 4 elements for left, top, right, bottom in PDF coordinate system 

* `width` line width in PDF coordinate 

* `color` ellipse color, formated as 0xAARRGGBB 

* `icolor` fill color in ellipse, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 

#### Returns
true or false

#### `public virtual bool `[`addAnnotPolygon:path:color:fill_color:`](#interface_r_d_p_d_f_page_1a74c661a69b2ac2d5e05a6b45290cf239)`(`[`RDPDFPath`](RDPDFPath)` *,int,int,float width)` {#interface_r_d_p_d_f_page_1a74c661a69b2ac2d5e05a6b45290cf239}

add polygon to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `path` must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 

* `color` stroke color formated as 0xAARRGGBB. 

* `fill_color` fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 

* `width` stroke width in PDF coordinate 

#### Returns
true or false. the added annotation can be obtained by RDPDFPage.annotAtIndex([annotCount](#interface_r_d_p_d_f_page_1a80f2f50c0b79b002c7506c2e62317f29)- 1), if this method return true.

#### `public virtual bool `[`addAnnotPolyline:path:style1:style2:color:fill_color:`](#interface_r_d_p_d_f_page_1a0aeaa7840be313a8c0de4f072fd44075)`(`[`RDPDFPath`](RDPDFPath)` *,int,int,int,int,float width)` {#interface_r_d_p_d_f_page_1a0aeaa7840be313a8c0de4f072fd44075}

add polyline to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `path` must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 

* `style1` style for start point: 0: None 1: Arrow 2: Closed Arrow 3: Square 4: Circle 5: Butt 6: Diamond 7: Reverted Arrow 8: Reverted Closed Arrow 9: Slash 

* `style2` style for end point, values are same as style1. 

* `color` stroke color formated as 0xAARRGGBB. 

* `fill_color` fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 

* `width` stroke width in PDF coordinate 

#### Returns
true or false. the added annotation can be obtained by RDPDFPage.annotAtIndex([annotCount](#interface_r_d_p_d_f_page_1a80f2f50c0b79b002c7506c2e62317f29)- 1), if this method return true.

#### `public virtual bool `[`addAnnotNote:`](#interface_r_d_p_d_f_page_1a90490ee610321f780d446983bcccd677)`(const PDF_POINT * pt)` {#interface_r_d_p_d_f_page_1a90490ee610321f780d446983bcccd677}

add a sticky text annotation to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `pt` 2 elements: x, y in PDF coordinate system. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotStamp:icon:`](#interface_r_d_p_d_f_page_1a9738d9d83204fd6c788d13530e53603a)`(int,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a9738d9d83204fd6c788d13530e53603a}

add an Rubber Stamp to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` icon area rect [left, top, right, bottom] in PDF coordinate. 

* `icon` predefined value as below: 0: "Draft"(default icon) 1: "Approved" 2: "Experimental" 3: "NotApproved" 4: "AsIs" 5: "Expired" 6: "NotForPublicRelease" 7: "Confidential" 8: "Final" 9: "Sold" 10: "Departmental" 11: "ForComment" 12: "TopSecret" 13: "ForPublicRelease" 14: "Accepted" 15: "Rejected" 16: "Witness" 17: "InitialHere" 18: "SignHere" 19: "Void" 20: "Completed" 21: "PreliminaryResults" 22: "InformationOnly" 23: "End" 

#### Returns
true or false. the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public virtual bool `[`addAnnotBitmap0:mat:dimage:`](#interface_r_d_p_d_f_page_1ac5b49ccd964e21df74133cc1666c08ab)`(`[`RDPDFMatrix`](RDPDFMatrix)` *,`[`RDPDFDocImage`](RDPDFDocImage)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1ac5b49ccd964e21df74133cc1666c08ab}

add bitmap annotation to page to invoke this function, developers should call RDPDFPage.objsStart or RDPDFPage.render before.

this function valid in professional or premium license. you should re-render page to display modified data. 
#### Parameters
* `matrix` Matrix object passed to RDPDFPage.render 

* `dimg` bitmap data, must be in RGBA color space. 

* `rect` rect in PDF coordinate. 

#### Returns
true or false

#### `public virtual bool `[`addAnnotBitmap:dimage:`](#interface_r_d_p_d_f_page_1a39439b231b5264d8ec62088be071e344)`(`[`RDPDFDocImage`](RDPDFDocImage)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a39439b231b5264d8ec62088be071e344}

#### `public virtual bool `[`addAnnotRichMedia:path_player:path_content:type:dimage:`](#interface_r_d_p_d_f_page_1a6880779501b1097a94b7a2ad3bce1d5c)`(NSString *,NSString *,int,`[`RDPDFDocImage`](RDPDFDocImage)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a6880779501b1097a94b7a2ad3bce1d5c}

add a RichMedia annotation to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license, and RDPDFDoc.setCache invoked. 
#### Parameters
* `path_player` path-name to flash player. example: "/sdcard/VideoPlayer.swf", "/sdcard/AudioPlayer.swf" 

* `path_content` path-name to RichMedia content. example: "/sdcard/video.mp4", "/sdcard/audio.mp3" 

* `type` 0: Video, 1: Audio, 2: Flash, 3: 3D Video like *.mpg, *.mp4 ... Audio like *.mp3 ... 

* `dimage` DocImage object return from RDPDFDoc.NewImage. 

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotAttachment:att:icon:`](#interface_r_d_p_d_f_page_1a0a5ba3a92e887eac5031efd5bd035930)`(NSString *,int,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a0a5ba3a92e887eac5031efd5bd035930}

add a file as an attachment to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `att` absolute path name to the file. 

* `icon` icon display to the page. values as: 0: PushPin 1: Graph 2: Paperclip 3: Tag 

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

#### Returns
true or false.

#### `public virtual ``PDF_PAGE_FONT`` `[`addResFont:`](#interface_r_d_p_d_f_page_1a70fe87b5e2d300adc60890c5a193d62b)`(`[`RDPDFDocFont`](RDPDFDocFont)` * font)` {#interface_r_d_p_d_f_page_1a70fe87b5e2d300adc60890c5a193d62b}

add a font as resource of this page.

a premium license is required for this method. 
#### Parameters
* `font` font object created by RDPDFDoc.newFontCID 

#### Returns
ResFont or null.

#### `public virtual ``PDF_PAGE_IMAGE`` `[`addResImage:`](#interface_r_d_p_d_f_page_1a5be25fc435291068340b7757fe30be29)`(`[`RDPDFDocImage`](RDPDFDocImage)` * image)` {#interface_r_d_p_d_f_page_1a5be25fc435291068340b7757fe30be29}

add an image as resource of this page.

a premium license is required for this method. 
#### Parameters
* `image` image object created by RDPDFDoc.newImageXXX 

#### Returns
null means failed.

#### `public virtual ``PDF_PAGE_GSTATE`` `[`addResGState:`](#interface_r_d_p_d_f_page_1ab759f627b1291233b24183ee226a3547)`(`[`RDPDFDocGState`](RDPDFDocGState)` * gstate)` {#interface_r_d_p_d_f_page_1ab759f627b1291233b24183ee226a3547}

add GraphicState as resource of this page.

a premium license is required for this method. 
#### Parameters
* `gstate` ExtGraphicState created by [newGState (RDPDFDoc)](RDPDFDoc#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25); 

#### Returns
null means failed.

#### `public virtual ``PDF_PAGE_FORM`` `[`addResForm:`](#interface_r_d_p_d_f_page_1ab8535ff10f0dd93c342dfff7c0278e92)`(`[`RDPDFDocForm`](RDPDFDocForm)` * form)` {#interface_r_d_p_d_f_page_1ab8535ff10f0dd93c342dfff7c0278e92}

add sub-form as resource of form.

a premium license is required for this method. 
#### Parameters
* `dform` destination form 

#### Returns
resource handle

#### `public virtual bool `[`addContent:content:`](#interface_r_d_p_d_f_page_1aef019e62c22e51554fbe14397c5d4696)`(`[`RDPDFPageContent`](RDPDFPageContent)` *,bool flush)` {#interface_r_d_p_d_f_page_1aef019e62c22e51554fbe14397c5d4696}

add content stream to this page.

a premium license is required for this method. 
#### Parameters
* `content` PageContent object called PageContent.create(). 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotEditText:`](#interface_r_d_p_d_f_page_1ab013d05c2ad2ea025ef36664fa6482c4)`(const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1ab013d05c2ad2ea025ef36664fa6482c4}

add an edit-box.

to invoke this function, developers should call RDPDFPage.objsStart or RPDFPage.render before. this function valid in premium license. 
#### Parameters
* `rect` rect in PDF coordinate. 

#### Returns
true or false

#### `public virtual int `[`getPGEditorNodeCount`](#interface_r_d_p_d_f_page_1a1dc5824eb8175d7bd5f2c1f419b4c467)`()` {#interface_r_d_p_d_f_page_1a1dc5824eb8175d7bd5f2c1f419b4c467}

#### `public virtual void `[`setPGEditorNodeModified:`](#interface_r_d_p_d_f_page_1a4e8f2afbef73a172238c5873c7bf2d11)`(bool modified)` {#interface_r_d_p_d_f_page_1a4e8f2afbef73a172238c5873c7bf2d11}

#### `public virtual `[`RDPDFEditNode`](RDPDFEditNode)` * `[`getPGEditorNode:`](#interface_r_d_p_d_f_page_1af8fcca1426f7eb9067c1b5136f8f9a0d)`(int index)` {#interface_r_d_p_d_f_page_1af8fcca1426f7eb9067c1b5136f8f9a0d}

#### `public virtual `[`RDPDFEditNode`](RDPDFEditNode)` * `[`getPGEditorNode:pdfx:`](#interface_r_d_p_d_f_page_1a8d35403fbbbedcb464051c1dfbed89a9)`(float,float pdfy)` {#interface_r_d_p_d_f_page_1a8d35403fbbbedcb464051c1dfbed89a9}

#### `public virtual bool `[`renderWithPGEditor:dib:mat:`](#interface_r_d_p_d_f_page_1a9ecd6c065c0e7124d13e37d1b4938a9d)`(`[`RDPDFDIB`](RDPDFDIB)` *,`[`RDPDFMatrix`](RDPDFMatrix)` *,int quality)` {#interface_r_d_p_d_f_page_1a9ecd6c065c0e7124d13e37d1b4938a9d}

#### `public virtual bool `[`updateWithPGEditor`](#interface_r_d_p_d_f_page_1aebb7f5a739dc39e9fdc19c7e48174906)`()` {#interface_r_d_p_d_f_page_1aebb7f5a739dc39e9fdc19c7e48174906}

#### `public virtual bool `[`cancelWithPGEditor`](#interface_r_d_p_d_f_page_1a502b806cb49092826c163ebd0da3cdc9)`()` {#interface_r_d_p_d_f_page_1a502b806cb49092826c163ebd0da3cdc9}

#### `public virtual bool `[`addFieldButton:rect:name:label:`](#interface_r_d_p_d_f_page_1a16eaf2941a3e757afe54783e2c72092c)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` * app)` {#interface_r_d_p_d_f_page_1a16eaf2941a3e757afe54783e2c72092c}

add a button field.

this method require premium license. 
#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1" 

* `label` 

* `app` appearence of the button, if it is null, a transparency layer will displayed. 

#### Returns
true or false.

#### `public virtual bool `[`addFieldCheck:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a37560885dd4dcca35f41865a01d8c982)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` *,`[`RDPDFDocForm`](RDPDFDocForm)` * app_off)` {#interface_r_d_p_d_f_page_1a37560885dd4dcca35f41865a01d8c982}

add a checkbox field.

this method require premium license. 
#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1" 

* `val` the value to export when the checkbox is selected. 

* `app_on` appearence for on status. if it is null, a default appearence will be generated by native. 

* `app_off` appearence fof off status. if it is null, a default appearence will be generated by native. 

#### Returns
true or false

#### `public virtual bool `[`addFieldRadio:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a38e78b94b0d089806cd08fb1f72e4172)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` *,`[`RDPDFDocForm`](RDPDFDocForm)` * app_off)` {#interface_r_d_p_d_f_page_1a38e78b94b0d089806cd08fb1f72e4172}

add an radiobox field.

this method require premium license. 
#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1", if the name already exists, then the field is a group, and this new radio add to this radio group. 

* `val` the value to export when the checkbox is selected. 

* `app_on` appearence for on status. if it is null, a default appearence will be generated by native. 

* `app_off` appearence fof off status. if it is null, a default appearence will be generated by native. 

#### Returns
true or false

#### `public virtual bool `[`addFieldCombo:rect:name:`](#interface_r_d_p_d_f_page_1a0eca38e5527ef6f94aa51cd16ebbf8b3)`(const PDF_RECT *,NSString *,NSArray * opts)` {#interface_r_d_p_d_f_page_1a0eca38e5527ef6f94aa51cd16ebbf8b3}

add a Combo field.

this method require premium license. 
#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1" 

* `opts` option items to select. 

#### Returns
true or false

#### `public virtual bool `[`addFieldList:rect:name:opts:`](#interface_r_d_p_d_f_page_1a2c0986ac42b4744384af08f96b6f2591)`(const PDF_RECT *,NSString *,NSArray *,bool multi_sel)` {#interface_r_d_p_d_f_page_1a2c0986ac42b4744384af08f96b6f2591}

add a list field.

this method require premium license. 
#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1" 

* `opts` option items to select. 

* `multi_sel` is the list can selected more than 1 item? 

#### Returns
true or false

#### `public virtual bool `[`addFieldEditbox:rect:name:multi_line:`](#interface_r_d_p_d_f_page_1a8f78fdf71d89a5ace42df28f7ab006f4)`(const PDF_RECT *,NSString *,bool,bool password)` {#interface_r_d_p_d_f_page_1a8f78fdf71d89a5ace42df28f7ab006f4}

add an editbox field.

this method require premium license. 
#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1" 

* `multi_line` is the editbox multi-line? 

* `password` is the editbox password? 

#### Returns
true or false.

#### `public virtual bool `[`addFieldSign:rect:`](#interface_r_d_p_d_f_page_1a441cf41bedebc21848c47abd8ec0cffe)`(const PDF_RECT *,NSString * name)` {#interface_r_d_p_d_f_page_1a441cf41bedebc21848c47abd8ec0cffe}

add a empty signature field.

#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1" 

#### Returns
true or false

#### `protected ``PDF_PAGE`` `[`m_page`](#interface_r_d_p_d_f_page_1a20ffda236f3b9191bf6ae45b9726147b) {#interface_r_d_p_d_f_page_1a20ffda236f3b9191bf6ae45b9726147b}


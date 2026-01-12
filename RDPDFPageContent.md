# class `RDPDFPageContent` {#interface_r_d_p_d_f_page_content}

```
class RDPDFPageContent
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_PAGECONTENT`` `[`handle`](#interface_r_d_p_d_f_page_content_1a634c80df1d855fcee9d72faff227c73d) | 
`public virtual id `[`init`](#interface_r_d_p_d_f_page_content_1a063aefe01a049939b56797f64da688b7)`()` | create page content object
`public virtual void `[`gsSave`](#interface_r_d_p_d_f_page_content_1acab29219546cc15c492a2db43e59815b)`()` | save current graphic state
`public virtual void `[`gsRestore`](#interface_r_d_p_d_f_page_content_1ae5be584f3696e811eb9a6f84107983b0)`()` | restore graphic state
`public virtual void `[`gsSet:`](#interface_r_d_p_d_f_page_content_1a4064a309f395c5b8e26ef2511bfd4f72)`(``PDF_PAGE_GSTATE`` gs)` | set graphic state, like alpha values.
`public virtual void `[`gsCatMatrix:`](#interface_r_d_p_d_f_page_content_1aced1170948a66ab054253215b9796d8f)`(`[`RDPDFMatrix`](RDPDFMatrix)` * mat)` | concat current matrix
`public virtual void `[`textBegin`](#interface_r_d_p_d_f_page_content_1ab345686df18c6db7d606362825be2991)`()` | text section begin
`public virtual void `[`textEnd`](#interface_r_d_p_d_f_page_content_1a806faedc21ad9ab32556213a7acc0f1f)`()` | text section end
`public virtual void `[`drawImage:`](#interface_r_d_p_d_f_page_content_1a8f27b25d05d3116ba810a70422e6e826)`(``PDF_PAGE_IMAGE`` img)` | draw an image
`public virtual void `[`drawForm:`](#interface_r_d_p_d_f_page_content_1a133a7c3033f81e96279e7add2b5bb464)`(``PDF_PAGE_FORM`` form)` | PDF operator: show form.
`public virtual void `[`drawText:`](#interface_r_d_p_d_f_page_content_1a2824a0328f5102f04492d1a7db4f1328)`(NSString * text)` | draw text
`public virtual int `[`drawText:text:align:`](#interface_r_d_p_d_f_page_content_1a4fd588d1e04b97dd3f3d9383162aaf42)`(NSString *,int,float width)` | show text with special width
`public virtual ``PDF_TEXT_RET`` `[`drawText:text:align:width:`](#interface_r_d_p_d_f_page_content_1a1560051f209763b397b43b84d57b7d6e)`(NSString *,int,float,int max_lines)` | show text with special width and max line count.
`public virtual void `[`strokePath:`](#interface_r_d_p_d_f_page_content_1a5cea645ac987dd958f955288ac1f27c1)`(`[`RDPDFPath`](RDPDFPath)` * path)` | stroke the path
`public virtual void `[`fillPath:path:`](#interface_r_d_p_d_f_page_content_1a874fdb3cbe44e937a5397c54f67a5282)`(`[`RDPDFPath`](RDPDFPath)` *,bool winding)` | fill the path
`public virtual void `[`clipPath:path:`](#interface_r_d_p_d_f_page_content_1a561485326be6ff07408de83a2fd8056b)`(`[`RDPDFPath`](RDPDFPath)` *,bool winding)` | set the path to clip
`public virtual void `[`setFillColor:`](#interface_r_d_p_d_f_page_content_1a9abdc2261002c1b488d571139413ad1c)`(int color)` | set fill color
`public virtual void `[`setStrokeColor:`](#interface_r_d_p_d_f_page_content_1a32a5c4c82679bd4ae575cf8e03fbe958)`(int color)` | set stroke color
`public virtual void `[`setStrokeCap:`](#interface_r_d_p_d_f_page_content_1a391f4eedfa30227923972c8c4fe64b96)`(int cap)` | PDF operator: set line cap.
`public virtual void `[`setStrokeJoin:`](#interface_r_d_p_d_f_page_content_1a4f0e239fec205493b2edf8e2958bcee5)`(int join)` | PDF operator: set line join.
`public virtual void `[`setStrokeWidth:`](#interface_r_d_p_d_f_page_content_1a7824e7928774cb749be268b1ee085465)`(float w)` | PDF operator: set line width.
`public virtual void `[`setStrokeMiter:`](#interface_r_d_p_d_f_page_content_1ada6a599df637902bd501a90189d95335)`(float miter)` | PDF operator: set miter limit.
`public virtual void `[`setStrokeDash:dash:dash_cnt:`](#interface_r_d_p_d_f_page_content_1a709ab5abcc633a405526692af4be686c)`(const float *,int,float phase)` | set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.
`public virtual void `[`textSetCharSpace:`](#interface_r_d_p_d_f_page_content_1a49893fd4ffe336dc1f7208ed0068ed16)`(float space)` | PDF operator: set char space(extra space between chars).
`public virtual void `[`textSetWordSpace:`](#interface_r_d_p_d_f_page_content_1a7e47163920e77a1e67fbe8f39091f3c0)`(float space)` | PDF operator: set word space(extra space between words spit by blank char ' ' ).
`public virtual void `[`textSetLeading:`](#interface_r_d_p_d_f_page_content_1ae84498f20411b2e8d56d0feaacbd3a87)`(float leading)` | PDF operator: set text leading, height between 2 text lines.
`public virtual void `[`textSetRise:`](#interface_r_d_p_d_f_page_content_1a6f7f4ea95d718b7568e018a2f0d695b5)`(float rise)` | PDF operator: set text rise.
`public virtual void `[`textSetHScale:`](#interface_r_d_p_d_f_page_content_1ad791c9877ce308dd39fa1495df2278e4)`(int scale)` | PDF operator: set horizon scale for chars.
`public virtual void `[`textNextLine`](#interface_r_d_p_d_f_page_content_1a730972d70f718d751542ad66dfe69cf5)`()` | PDF operator: new a text line.
`public virtual void `[`textMove:x:`](#interface_r_d_p_d_f_page_content_1ab21f9a075f5d37fe258a1424018b4f73)`(float,float y)` | PDF operator: move text position relative to previous line.
`public virtual void `[`textSetFont:font:`](#interface_r_d_p_d_f_page_content_1a5e0bc88477f2e0a5769b3cd3d169fb0f)`(``PDF_PAGE_FONT``,float size)` | set text font
`public virtual void `[`textSetRenderMode:`](#interface_r_d_p_d_f_page_content_1afa3d75218c9f7b4fb1dfd691d830e113)`(int mode)` | PDF operator: set text render mode.
`protected ``PDF_PAGECONTENT`` `[`m_handle`](#interface_r_d_p_d_f_page_content_1aeb479e7214a0fbb7c221a93e8222c820) | 

## Members

#### `{property} ``PDF_PAGECONTENT`` `[`handle`](#interface_r_d_p_d_f_page_content_1a634c80df1d855fcee9d72faff227c73d) {#interface_r_d_p_d_f_page_content_1a634c80df1d855fcee9d72faff227c73d}

#### `public virtual id `[`init`](#interface_r_d_p_d_f_page_content_1a063aefe01a049939b56797f64da688b7)`()` {#interface_r_d_p_d_f_page_content_1a063aefe01a049939b56797f64da688b7}

create page content object

#### `public virtual void `[`gsSave`](#interface_r_d_p_d_f_page_content_1acab29219546cc15c492a2db43e59815b)`()` {#interface_r_d_p_d_f_page_content_1acab29219546cc15c492a2db43e59815b}

save current graphic state

#### `public virtual void `[`gsRestore`](#interface_r_d_p_d_f_page_content_1ae5be584f3696e811eb9a6f84107983b0)`()` {#interface_r_d_p_d_f_page_content_1ae5be584f3696e811eb9a6f84107983b0}

restore graphic state

#### `public virtual void `[`gsSet:`](#interface_r_d_p_d_f_page_content_1a4064a309f395c5b8e26ef2511bfd4f72)`(``PDF_PAGE_GSTATE`` gs)` {#interface_r_d_p_d_f_page_content_1a4064a309f395c5b8e26ef2511bfd4f72}

set graphic state, like alpha values.

#### `public virtual void `[`gsCatMatrix:`](#interface_r_d_p_d_f_page_content_1aced1170948a66ab054253215b9796d8f)`(`[`RDPDFMatrix`](RDPDFMatrix)` * mat)` {#interface_r_d_p_d_f_page_content_1aced1170948a66ab054253215b9796d8f}

concat current matrix

#### `public virtual void `[`textBegin`](#interface_r_d_p_d_f_page_content_1ab345686df18c6db7d606362825be2991)`()` {#interface_r_d_p_d_f_page_content_1ab345686df18c6db7d606362825be2991}

text section begin

#### `public virtual void `[`textEnd`](#interface_r_d_p_d_f_page_content_1a806faedc21ad9ab32556213a7acc0f1f)`()` {#interface_r_d_p_d_f_page_content_1a806faedc21ad9ab32556213a7acc0f1f}

text section end

#### `public virtual void `[`drawImage:`](#interface_r_d_p_d_f_page_content_1a8f27b25d05d3116ba810a70422e6e826)`(``PDF_PAGE_IMAGE`` img)` {#interface_r_d_p_d_f_page_content_1a8f27b25d05d3116ba810a70422e6e826}

draw an image

#### Parameters
* `img` image object returned from RDPDFPage.newImageXXX.

#### `public virtual void `[`drawForm:`](#interface_r_d_p_d_f_page_content_1a133a7c3033f81e96279e7add2b5bb464)`(``PDF_PAGE_FORM`` form)` {#interface_r_d_p_d_f_page_content_1a133a7c3033f81e96279e7add2b5bb464}

PDF operator: show form.

#### Parameters
* `frm` Form object created by RDPDFPage.addResForm()

#### `public virtual void `[`drawText:`](#interface_r_d_p_d_f_page_content_1a2824a0328f5102f04492d1a7db4f1328)`(NSString * text)` {#interface_r_d_p_d_f_page_content_1a2824a0328f5102f04492d1a7db4f1328}

draw text

#### Parameters
* `text` text to draw

#### `public virtual int `[`drawText:text:align:`](#interface_r_d_p_d_f_page_content_1a4fd588d1e04b97dd3f3d9383162aaf42)`(NSString *,int,float width)` {#interface_r_d_p_d_f_page_content_1a4fd588d1e04b97dd3f3d9383162aaf42}

show text with special width

#### Parameters
* `text` text to show. 

* `align` 0:left, 1: middle, 2:right 

* `width` bounding width to draw text 

#### Returns
line count of this text drawing.

#### `public virtual ``PDF_TEXT_RET`` `[`drawText:text:align:width:`](#interface_r_d_p_d_f_page_content_1a1560051f209763b397b43b84d57b7d6e)`(NSString *,int,float,int max_lines)` {#interface_r_d_p_d_f_page_content_1a1560051f209763b397b43b84d57b7d6e}

show text with special width and max line count.

#### Parameters
* `text` text to show. 

* `align` 0:left, 1: middle, 2:right 

* `width` bounding width to draw text 

* `max_lines` max line count of this drawing 

#### Returns
2 element as [count of unicodes have drawn, line count have drawn].

#### `public virtual void `[`strokePath:`](#interface_r_d_p_d_f_page_content_1a5cea645ac987dd958f955288ac1f27c1)`(`[`RDPDFPath`](RDPDFPath)` * path)` {#interface_r_d_p_d_f_page_content_1a5cea645ac987dd958f955288ac1f27c1}

stroke the path

#### Parameters
* `path` path to stroke

#### `public virtual void `[`fillPath:path:`](#interface_r_d_p_d_f_page_content_1a874fdb3cbe44e937a5397c54f67a5282)`(`[`RDPDFPath`](RDPDFPath)` *,bool winding)` {#interface_r_d_p_d_f_page_content_1a874fdb3cbe44e937a5397c54f67a5282}

fill the path

#### Parameters
* `path` path to fill 

* `winding` true if use winding rule, or even-odd rule.

#### `public virtual void `[`clipPath:path:`](#interface_r_d_p_d_f_page_content_1a561485326be6ff07408de83a2fd8056b)`(`[`RDPDFPath`](RDPDFPath)` *,bool winding)` {#interface_r_d_p_d_f_page_content_1a561485326be6ff07408de83a2fd8056b}

set the path to clip

#### Parameters
* `path` path to clip 

* `winding` true if use winding rule, or even-odd rule.

#### `public virtual void `[`setFillColor:`](#interface_r_d_p_d_f_page_content_1a9abdc2261002c1b488d571139413ad1c)`(int color)` {#interface_r_d_p_d_f_page_content_1a9abdc2261002c1b488d571139413ad1c}

set fill color

#### Parameters
* `color` formatted as 0xRRGGBB

#### `public virtual void `[`setStrokeColor:`](#interface_r_d_p_d_f_page_content_1a32a5c4c82679bd4ae575cf8e03fbe958)`(int color)` {#interface_r_d_p_d_f_page_content_1a32a5c4c82679bd4ae575cf8e03fbe958}

set stroke color

#### Parameters
* `color` formatted as 0xRRGGBB

#### `public virtual void `[`setStrokeCap:`](#interface_r_d_p_d_f_page_content_1a391f4eedfa30227923972c8c4fe64b96)`(int cap)` {#interface_r_d_p_d_f_page_content_1a391f4eedfa30227923972c8c4fe64b96}

PDF operator: set line cap.

#### Parameters
* `cap` 0:butt, 1:round: 2:square

#### `public virtual void `[`setStrokeJoin:`](#interface_r_d_p_d_f_page_content_1a4f0e239fec205493b2edf8e2958bcee5)`(int join)` {#interface_r_d_p_d_f_page_content_1a4f0e239fec205493b2edf8e2958bcee5}

PDF operator: set line join.

#### Parameters
* `join` 0:miter, 1:round, 2:bevel

#### `public virtual void `[`setStrokeWidth:`](#interface_r_d_p_d_f_page_content_1a7824e7928774cb749be268b1ee085465)`(float w)` {#interface_r_d_p_d_f_page_content_1a7824e7928774cb749be268b1ee085465}

PDF operator: set line width.

#### Parameters
* `w` line width in PDF coordinate

#### `public virtual void `[`setStrokeMiter:`](#interface_r_d_p_d_f_page_content_1ada6a599df637902bd501a90189d95335)`(float miter)` {#interface_r_d_p_d_f_page_content_1ada6a599df637902bd501a90189d95335}

PDF operator: set miter limit.

#### Parameters
* `miter` miter limit.

#### `public virtual void `[`setStrokeDash:dash:dash_cnt:`](#interface_r_d_p_d_f_page_content_1a709ab5abcc633a405526692af4be686c)`(const float *,int,float phase)` {#interface_r_d_p_d_f_page_content_1a709ab5abcc633a405526692af4be686c}

set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.

for free text or text field annotation: dash of edit-box border you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `page` returned from Document_getPage 

* `annot` annotation object returned from Page_getAnnot or Page_getAnnotFromPoint 

* `dash` stroke dash array units. 

* `cnt` stroke dash array length. 

#### Returns
true or false

#### `public virtual void `[`textSetCharSpace:`](#interface_r_d_p_d_f_page_content_1a49893fd4ffe336dc1f7208ed0068ed16)`(float space)` {#interface_r_d_p_d_f_page_content_1a49893fd4ffe336dc1f7208ed0068ed16}

PDF operator: set char space(extra space between chars).

#### Parameters
* `space` char space

#### `public virtual void `[`textSetWordSpace:`](#interface_r_d_p_d_f_page_content_1a7e47163920e77a1e67fbe8f39091f3c0)`(float space)` {#interface_r_d_p_d_f_page_content_1a7e47163920e77a1e67fbe8f39091f3c0}

PDF operator: set word space(extra space between words spit by blank char ' ' ).

#### Parameters
* `space` word space.

#### `public virtual void `[`textSetLeading:`](#interface_r_d_p_d_f_page_content_1ae84498f20411b2e8d56d0feaacbd3a87)`(float leading)` {#interface_r_d_p_d_f_page_content_1ae84498f20411b2e8d56d0feaacbd3a87}

PDF operator: set text leading, height between 2 text lines.

#### Parameters
* `leading` leading in PDF coordinate

#### `public virtual void `[`textSetRise:`](#interface_r_d_p_d_f_page_content_1a6f7f4ea95d718b7568e018a2f0d695b5)`(float rise)` {#interface_r_d_p_d_f_page_content_1a6f7f4ea95d718b7568e018a2f0d695b5}

PDF operator: set text rise.

#### Parameters
* `rise` rise value

#### `public virtual void `[`textSetHScale:`](#interface_r_d_p_d_f_page_content_1ad791c9877ce308dd39fa1495df2278e4)`(int scale)` {#interface_r_d_p_d_f_page_content_1ad791c9877ce308dd39fa1495df2278e4}

PDF operator: set horizon scale for chars.

#### Parameters
* `scale` 100 means scale value 1.0f

#### `public virtual void `[`textNextLine`](#interface_r_d_p_d_f_page_content_1a730972d70f718d751542ad66dfe69cf5)`()` {#interface_r_d_p_d_f_page_content_1a730972d70f718d751542ad66dfe69cf5}

PDF operator: new a text line.

#### `public virtual void `[`textMove:x:`](#interface_r_d_p_d_f_page_content_1ab21f9a075f5d37fe258a1424018b4f73)`(float,float y)` {#interface_r_d_p_d_f_page_content_1ab21f9a075f5d37fe258a1424018b4f73}

PDF operator: move text position relative to previous line.

#### Parameters
* `x` in PDF coordinate add to previous line position 

* `y` in PDF coordinate add to previous line position

#### `public virtual void `[`textSetFont:font:`](#interface_r_d_p_d_f_page_content_1a5e0bc88477f2e0a5769b3cd3d169fb0f)`(``PDF_PAGE_FONT``,float size)` {#interface_r_d_p_d_f_page_content_1a5e0bc88477f2e0a5769b3cd3d169fb0f}

set text font

#### Parameters
* `font` ResFont object created by Page.AddResFont() 

* `size` text size in PDF coordinate.

#### `public virtual void `[`textSetRenderMode:`](#interface_r_d_p_d_f_page_content_1afa3d75218c9f7b4fb1dfd691d830e113)`(int mode)` {#interface_r_d_p_d_f_page_content_1afa3d75218c9f7b4fb1dfd691d830e113}

PDF operator: set text render mode.

#### Parameters
* `mode` values as below: 0: filling 1: stroke 2: fill and stroke 3: do nothing 4: fill and set clip path 5: stroke and set clip path 6: fill/stroke/clip 7: set clip path.

#### `protected ``PDF_PAGECONTENT`` `[`m_handle`](#interface_r_d_p_d_f_page_content_1aeb479e7214a0fbb7c221a93e8222c820) {#interface_r_d_p_d_f_page_content_1aeb479e7214a0fbb7c221a93e8222c820}


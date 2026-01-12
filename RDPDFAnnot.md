# class `RDPDFAnnot` {#interface_r_d_p_d_f_annot}

```
class RDPDFAnnot
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} ``PDF_ANNOT`` `[`handle`](#interface_r_d_p_d_f_annot_1a9f0436118977bb27f69cdeacb1daec22) | 
`public virtual id `[`init:page:`](#interface_r_d_p_d_f_annot_1aaeeb4447fc9f88ce39cd32b1586fe33c)`(``PDF_PAGE``,``PDF_ANNOT`` handle)` | create an annotation object, this method is not supplied for developers, but invoked inner.
`public virtual ``PDF_OBJ_REF`` `[`advanceGetRef`](#interface_r_d_p_d_f_annot_1a4ed94b715d23db4209ac038d12ebac6a)`()` | advanced function to get reference of annotation object.
`public virtual void `[`advanceReload`](#interface_r_d_p_d_f_annot_1a7b75ea33a26161aa7936303290b63e52)`()` | advanced function to reload annotation object, after advanced methods update annotation object data.
`public virtual int `[`type`](#interface_r_d_p_d_f_annot_1aef6829d9dfd1ea6dd61f5daaeb7e8fc8)`()` | get annotation type.
`public virtual int `[`export:buf:`](#interface_r_d_p_d_f_annot_1aead47d35c42851eb9f20cbda80a37711)`(unsigned char *,int len)` | data from annotation.
`public virtual int `[`signField:appearence:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_annot_1ab17ae2499f9af171531a95b223e35ba9)`(`[`RDPDFDocForm`](RDPDFDocForm)` *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` | sign the empty field and save the PDF file.
`public virtual int `[`fieldType`](#interface_r_d_p_d_f_annot_1a29d86d8969f6bbd814ad3f7d1642b4d2)`()` | get annotation field type in acroForm.
`public virtual int `[`fieldFlag`](#interface_r_d_p_d_f_annot_1aa558d8a4d962c0d52a0bce815e389c77)`()` | get annotation field flag in acroForm.
`public virtual NSString * `[`fieldName`](#interface_r_d_p_d_f_annot_1abc1116649943785e05122ae1d1216e6e)`()` | get name of this annotation, example: "EditBox1[0]".
`public virtual NSString * `[`fieldNameWithNO`](#interface_r_d_p_d_f_annot_1aa7994eebd2d9471b0d6636119096bce1)`()` | get name of the annotation.
`public virtual NSString * `[`fieldFullName`](#interface_r_d_p_d_f_annot_1a2946b0625b9185504a3a8a0de04feed1)`()` | get full name of this annotation, example: "Form1.EditBox1".
`public virtual NSString * `[`fieldFullName2`](#interface_r_d_p_d_f_annot_1ac5a724038ab688aed2e591e796ac349e)`()` | get full name of this annotation with more details, example: "Form1[0].EditBox1[0]".
`public virtual NSString * `[`getFieldJS:`](#interface_r_d_p_d_f_annot_1a6c0b23026d78daca34da3ec71bb5a7b3)`(int idx)` | get jsvascript action of fields this method require premium license.
`public virtual bool `[`isLocked`](#interface_r_d_p_d_f_annot_1a3dd278755db54a2900702958b4d201c0)`()` | check if position and size of the annotation is locked?
`public virtual void `[`setLocked:`](#interface_r_d_p_d_f_annot_1afb1732c06263dc6714ad89b511837ed8)`(bool lock)` | set lock status for the annotation.
`public virtual NSString * `[`getName`](#interface_r_d_p_d_f_annot_1ae7b9206fe3a9c38385f7acd27bc1b9b4)`()` | get annotation's name("NM" entry).
`public virtual bool `[`setName:`](#interface_r_d_p_d_f_annot_1a423b75c75f07394be9d9d0dced687261)`(NSString * name)` | set annotation's name("NM" entry).
`public virtual bool `[`isReadonly`](#interface_r_d_p_d_f_annot_1a06fdf705a4f90c33d07f525b227ba033)`()` | is this annotation read-only?
`public virtual void `[`setReadonly:`](#interface_r_d_p_d_f_annot_1a9fc4b3fad9a54eab4b32f5c3f1409791)`(bool readonly)` | if annotation is field, then set field property otherwise, set annotation property.
`public virtual bool `[`isHidden`](#interface_r_d_p_d_f_annot_1aa03bd8ad5c4abf64a44db3816f05cfa4)`()` | check whether the annotation is hide.
`public virtual bool `[`setHidden:`](#interface_r_d_p_d_f_annot_1a4f512ba27575daa34d80475740d2453d)`(bool hide)` | set hide status for annotation.
`public virtual bool `[`render:dib:`](#interface_r_d_p_d_f_annot_1a8fff8e1195cc30f4354b5d5491f00eb5)`(`[`RDPDFDIB`](RDPDFDIB)` *,int back_color)` | 
`public virtual void `[`getRect:`](#interface_r_d_p_d_f_annot_1ae0e937e063318d623b2b5514462f5f3a)`(PDF_RECT * rect)` | get annotation's box rectangle.
`public virtual void `[`setRect:`](#interface_r_d_p_d_f_annot_1a00220f46d9ff92b2d8021763c510f900)`(const PDF_RECT * rect)` | set annotation's box rectangle.
`public virtual NSString * `[`getModDate`](#interface_r_d_p_d_f_annot_1af992979018f5ba7871a077101193a088)`()` | get modify DateTime of Annotation.
`public virtual bool `[`setModDate:`](#interface_r_d_p_d_f_annot_1a33b3e38be289d7ee37d1c7c9868d34b1)`(NSString * mdate)` | get modify DateTime of Annotation.
`public virtual int `[`getMarkupRects:rects:`](#interface_r_d_p_d_f_annot_1acd3749ad116f475800c12681db242d82)`(PDF_RECT *,int cnt)` | get markup annotation's rectangles.
`public virtual int `[`getIndex`](#interface_r_d_p_d_f_annot_1a81afd53350111e1e5c0e887d0fd4fa58)`()` | get annotation index.
`public virtual `[`RDPDFPath`](RDPDFPath)` * `[`getInkPath`](#interface_r_d_p_d_f_annot_1ab899c0b0113821f20a1712df74735a94)`()` | get Path object from Ink annotation.
`public virtual bool `[`setInkPath:`](#interface_r_d_p_d_f_annot_1a33ab6e806082a3226a00b2f400a967c1)`(`[`RDPDFPath`](RDPDFPath)` * path)` | set Path to Ink annotation.
`public virtual `[`RDPDFPath`](RDPDFPath)` * `[`getPolygonPath`](#interface_r_d_p_d_f_annot_1a664c11354bcbe2db7110ed327fc42a6f)`()` | get Path object from Polygon annotation.
`public virtual bool `[`setPolygonPath:`](#interface_r_d_p_d_f_annot_1a6a7edf9ab2aba0933a6d17c656892d92)`(`[`RDPDFPath`](RDPDFPath)` * path)` | set Path to Polygon annotation.
`public virtual `[`RDPDFPath`](RDPDFPath)` * `[`getPolylinePath`](#interface_r_d_p_d_f_annot_1a371866a99365387a9146224d17bdbfb2)`()` | get Path object from Polyline annotation.
`public virtual bool `[`setPolylinePath:`](#interface_r_d_p_d_f_annot_1a7fae07e09ecd5ddbd00d4f496a18e97f)`(`[`RDPDFPath`](RDPDFPath)` * path)` | set Path to Polyline annotation.
`public virtual int `[`getLineStyle`](#interface_r_d_p_d_f_annot_1ab425066c379dd151088dffe725eca319)`()` | get line style of line or polyline annotation.
`public virtual bool `[`setLineStyle:`](#interface_r_d_p_d_f_annot_1a7db098c5bb6f5d45bea37b4a88615bcb)`(int style)` | set line style of line or polyline annotation.
`public virtual PDF_POINT `[`getLinePoint:`](#interface_r_d_p_d_f_annot_1adec1853fa21b1a9dcc35fd4409badafc)`(int idx)` | get point of line annotation.
`public virtual bool `[`setLinePoint:x1:y1:x2:`](#interface_r_d_p_d_f_annot_1a2dab024d06fb0828843fe9fc47178db9)`(float,float,float,float y2)` | 
`public virtual int `[`getFillColor`](#interface_r_d_p_d_f_annot_1ad91f4a350b8f9e6c7717c3d796d70e67)`()` | get fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text annotation.
`public virtual bool `[`setFillColor:`](#interface_r_d_p_d_f_annot_1abb3e5fa9d0dcd4c2cc78959b9b4f8d35)`(int color)` | set fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text annotation.
`public virtual int `[`getStrokeColor`](#interface_r_d_p_d_f_annot_1aa9f7149c0f3c47a0b4ef373c9fcb1656)`()` | get stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text annotation.
`public virtual bool `[`setStrokeColor:`](#interface_r_d_p_d_f_annot_1a39d261d5b2e786e577d8185405d22301)`(int color)` | set stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text annotation.
`public virtual float `[`getStrokeWidth`](#interface_r_d_p_d_f_annot_1a0df9b145291b760074291afdfcc71580)`()` | get stroke width of square/circle/ink/line/ploygon/polyline/free text annotation.
`public virtual bool `[`setStrokeWidth:`](#interface_r_d_p_d_f_annot_1a5785bdef8a9f061a921fb9b9e860d795)`(float width)` | set stroke width of square/circle/ink/line/ploygon/polyline/free text annotation.
`public virtual int `[`getStrokeDash:dashs:`](#interface_r_d_p_d_f_annot_1ae0bb2ca121a20769d94f7c7062c52816)`(float *,int dashs_max)` | 
`public virtual bool `[`setStrokeDash:dash:`](#interface_r_d_p_d_f_annot_1a23e012a68d6e0265363335b4a7ced31c)`(float *,int cnt)` | set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.
`public virtual int `[`getIcon`](#interface_r_d_p_d_f_annot_1a6624357dbfb9123b92ade148f3222d5a)`()` | get icon value for sticky text note/file attachment annotation.
`public virtual bool `[`setIcon:`](#interface_r_d_p_d_f_annot_1abdf0b11905cfc59387c7db6f2ee8f619)`(int icon)` | set icon for sticky text note/file attachment annotation.
`public virtual bool `[`setIcon2:icon_name:`](#interface_r_d_p_d_f_annot_1aca011c2d7688eb2ffc8fc47500937ec1)`(NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` * icon)` | set customized icon for: sticky text note/file attachment annotation, and unsigned signature field.
`public virtual int `[`getDest`](#interface_r_d_p_d_f_annot_1a50285659d449d3016b8bb7cad1f382d1)`()` | get annotation's destination.
`public virtual NSString * `[`getURI`](#interface_r_d_p_d_f_annot_1a2cf1cca3609057906d952d7163a3767e)`()` | get annotation's URL link string.
`public virtual NSString * `[`getJS`](#interface_r_d_p_d_f_annot_1a00b75872bc4b7a6382514de631357379)`()` | get annotation's java-script string.
`public virtual NSString * `[`getAdditionalJS:`](#interface_r_d_p_d_f_annot_1aed27ddaf3db2f93bf7fc1cfd58c5df07)`(int idx)` | get additional action, for java script.
`public virtual NSString * `[`get3D`](#interface_r_d_p_d_f_annot_1a24e1a8f70e107fef5fca87c3e528b8a7)`()` | get annotation's 3D object name.
`public virtual NSString * `[`getMovie`](#interface_r_d_p_d_f_annot_1ac95cb7a26539024eddb1282e8dd82755)`()` | get annotation's movie name.
`public virtual NSString * `[`getSound`](#interface_r_d_p_d_f_annot_1a5ad4944c3ec7dc4831e7cd868a7efe5e)`()` | get annotation's sound name.
`public virtual NSString * `[`getAttachment`](#interface_r_d_p_d_f_annot_1a7d0eea989954d4a3dafff5b1b36af01a)`()` | get annotation's attachment name.
`public virtual NSString * `[`getRendition`](#interface_r_d_p_d_f_annot_1aeaf3edea471af313c13fe7e325bf041b)`()` | 
`public virtual bool `[`get3DData:`](#interface_r_d_p_d_f_annot_1a23f74ec5fdcd9a6f2ce2a483de4a5f49)`(NSString * save_file)` | get annotation's 3D data.
`public virtual bool `[`getMovieData:`](#interface_r_d_p_d_f_annot_1ab3d4ff043964134388eeb11b8bda90fc)`(NSString * save_file)` | get annotation's movie data.
`public virtual bool `[`getSoundData:paras:`](#interface_r_d_p_d_f_annot_1ab572fa16cfdc899e71d6917a56de37ad)`(int *,NSString * save_file)` | get annotation's sound data.
`public virtual bool `[`getAttachmentData:`](#interface_r_d_p_d_f_annot_1ab6890730c949bc568478b3e0f58344d3)`(NSString * save_file)` | get annotation's attachment data.
`public virtual int `[`getRichMediaItemCount`](#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22)`()` | get item count of RichMedia annotation.
`public virtual int `[`getRichMediaItemActived`](#interface_r_d_p_d_f_annot_1aebe4ebee5e28ffe24895666589e9887f)`()` | get actived item of RichMedia annotation.
`public virtual int `[`getRichMediaItemType:`](#interface_r_d_p_d_f_annot_1a09b3bf386a820f7bc04039a6610a9135)`(int idx)` | get content type of an item of RichMedia annotation.
`public virtual NSString * `[`getRichMediaItemAsset:`](#interface_r_d_p_d_f_annot_1a70c7a184139d0d5f4e1d085b6e78f3c2)`(int idx)` | return asset name of content of an item of RichMedia annotation.
`public virtual NSString * `[`getRichMediaItemPara:`](#interface_r_d_p_d_f_annot_1ab1ead840f7a30aebd77d0b56d8601ce6)`(int idx)` | return parameters of an item of RichMedia annotation.
`public virtual bool `[`getRichMediaItemSourceData:idx:`](#interface_r_d_p_d_f_annot_1a5cbc7d729bf27c0789f863de69303aea)`(int,NSString * save_path)` | return source of an item of RichMedia annotation.
`public virtual bool `[`getRichMediaData:asset:`](#interface_r_d_p_d_f_annot_1af51ebc532e2ac69a786c31632ff3c858)`(NSString *,NSString * save_path)` | save an asset to a file.
`public virtual NSString * `[`getFileLink`](#interface_r_d_p_d_f_annot_1a0cfff910e6cffb9d368bb8a99a561a3a)`()` | get annotation's file link path string.
`public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`getPopup`](#interface_r_d_p_d_f_annot_1a2b8f24292cf0d5f79a0fe17a62f11f29)`()` | get popup Annotation associate to this annotation.
`public virtual bool `[`getPopupOpen`](#interface_r_d_p_d_f_annot_1af1fbab84152cb663834da1d016f5ceaa)`()` | get open status for Popup Annotation.
`public virtual int `[`getReplyCount`](#interface_r_d_p_d_f_annot_1a0805ac9b605b14d959738c85c0efdf61)`()` | 
`public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`getReply:`](#interface_r_d_p_d_f_annot_1ae0987980f76f5759af3751ca647ca0e0)`(int idx)` | 
`public virtual NSString * `[`getPopupSubject`](#interface_r_d_p_d_f_annot_1acaf40cfcd7128514fd69ecc08c86f364)`()` | get annotation's popup subject.
`public virtual NSString * `[`getPopupText`](#interface_r_d_p_d_f_annot_1a998d35dbb7ae7481a2ea6fc474e8c80a)`()` | get annotation's popup text.
`public virtual NSString * `[`getPopupLabel`](#interface_r_d_p_d_f_annot_1ae04365159d34ab321285f1de8df6a38d)`()` | get text of popup label annotation.
`public virtual bool `[`setPopupOpen:`](#interface_r_d_p_d_f_annot_1a8ab444fbfc8aa45f510f485f5c7681a9)`(bool open)` | set open status for Popup Annotation.
`public virtual bool `[`setPopupSubject:`](#interface_r_d_p_d_f_annot_1a069121d1a081f685fe3eacaeed3ecab9)`(NSString * val)` | set annotation's popup subject.
`public virtual bool `[`setPopupText:`](#interface_r_d_p_d_f_annot_1a17cbe703cb849f57f925fe3600595b8c)`(NSString * val)` | set annotation's popup text.
`public virtual bool `[`setPopupLabel:`](#interface_r_d_p_d_f_annot_1a0ba6922f3db183b8987d442c4c1533f8)`(NSString * val)` | set text of popup label annotation.
`public virtual int `[`getEditType`](#interface_r_d_p_d_f_annot_1a04ac026bd929699a5cd8640d0839df31)`()` | get type of edit-box.
`public virtual bool `[`getEditRect:`](#interface_r_d_p_d_f_annot_1adad3240ea592355f5bc87fc64fc30da9)`(PDF_RECT * rect)` | get position and size of edit-box.
`public virtual float `[`getEditTextSize`](#interface_r_d_p_d_f_annot_1a9aceabf7b82b126b24a639df8c9586b8)`()` | get text size of edit-box.
`public virtual bool `[`setEditTextSize:`](#interface_r_d_p_d_f_annot_1ad87a312e19dc65a8f916b892dd241816)`(float fsize)` | set text size of edit-box and edit field.
`public virtual int `[`getEditTextAlign`](#interface_r_d_p_d_f_annot_1a6ae50e4ebc61ea4818e0b9a354059213)`()` | get text align of edit-box.
`public virtual bool `[`setEditTextAlign:`](#interface_r_d_p_d_f_annot_1a04c7719aee78c95fea79379660ca49ea)`(int align)` | set text align of edit-box and edit field.
`public virtual NSString * `[`getEditText`](#interface_r_d_p_d_f_annot_1aaf92b6ed7049f201d7f92e4f9294690b)`()` | get contents of edit-box.
`public virtual bool `[`setEditText:`](#interface_r_d_p_d_f_annot_1a1de0b26c9cdd7f48159f5d5b730cc39b)`(NSString * val)` | set contents of edit-box.
`public virtual bool `[`setEditFont:`](#interface_r_d_p_d_f_annot_1a8fd442ba4460ba9478afbd7c619157ec)`(`[`RDPDFDocFont`](RDPDFDocFont)` * font)` | set font of edittext.
`public virtual int `[`getEditTextColor`](#interface_r_d_p_d_f_annot_1a714060510198c63b67220d1e318b0eec)`()` | get text color for edit-box annotation.
`public virtual bool `[`setEditTextColor:`](#interface_r_d_p_d_f_annot_1a2628bb3b34bb4e1e309887704456ccef)`(int color)` | set text color for edit-box annotation.include text field and free-text this method require premium license
`public virtual int `[`getComboItemCount`](#interface_r_d_p_d_f_annot_1a754350b7c240e3c1cfbbb20ba50df83f)`()` | get item count of combo-box.
`public virtual NSString * `[`getComboItem:`](#interface_r_d_p_d_f_annot_1af81409a06a023422326e6d93d376ab51)`(int index)` | get an item of combo-box.
`public virtual NSString * `[`getComboItemVal:`](#interface_r_d_p_d_f_annot_1a8f30fb87b34066013da8293c9ae693f8)`(int index)` | get export value of combo-box.
`public virtual int `[`getComboSel`](#interface_r_d_p_d_f_annot_1a03d9b4255765cedd8544c37a2db19e52)`()` | get current selected item index of combo-box.
`public virtual bool `[`setComboSel:`](#interface_r_d_p_d_f_annot_1aeb62351b25e84110b1f92040aed295ed)`(int index)` | set current selected.
`public virtual bool `[`isMultiSel`](#interface_r_d_p_d_f_annot_1a8ed2700887a081ce03196d70782509a4)`()` | can list select more than 1 item?
`public virtual int `[`getListItemCount`](#interface_r_d_p_d_f_annot_1a69cbe8082b40c93bda70576e2e4afca1)`()` | get item count of list-box.
`public virtual NSString * `[`getListItem:`](#interface_r_d_p_d_f_annot_1a6e172b9da015ed39b672ecfc50508381)`(int index)` | get an item of list-box.
`public virtual NSString * `[`getListItemVal:`](#interface_r_d_p_d_f_annot_1a01523873f4dc7c72751df635fc3f5094)`(int index)` | get export value of list-box item.
`public virtual int `[`getListSels:sels:`](#interface_r_d_p_d_f_annot_1a6bf467fb3eadb15c0fb9b52a976fea7b)`(int *,int sels_max)` | get selected indexes of list-box.
`public virtual bool `[`setListSels:sels:`](#interface_r_d_p_d_f_annot_1abd0fcdff63a42a69d4e3439f1234158a)`(const int *,int sels_cnt)` | set selects of list-box this method valid in premium version
`public virtual int `[`getCheckStatus`](#interface_r_d_p_d_f_annot_1a39f0d6ae7602ff1f6382b222d553a827)`()` | get status of check-box and radio-box.
`public virtual bool `[`setCheckValue:`](#interface_r_d_p_d_f_annot_1a74f0389e06d883f3972c534ea68fe52b)`(bool check)` | set value to check-box.
`public virtual bool `[`setRadio`](#interface_r_d_p_d_f_annot_1a2a44a9d139d162108d8be9fcc3b61fae)`()` | check the radio-box and deselect others in radio group.
`public virtual bool `[`getReset`](#interface_r_d_p_d_f_annot_1a8555605069fd80f80659f3697051696f)`()` | check if the annotation is reset button?
`public virtual bool `[`setReset`](#interface_r_d_p_d_f_annot_1a59606217c93b4f352d3682f567c36010)`()` | perform the button and reset the form.
`public virtual NSString * `[`getSubmitTarget`](#interface_r_d_p_d_f_annot_1a060cf9609d8e4c870973186d36db4240)`()` | get annotation submit target.
`public virtual NSString * `[`getSubmitPara`](#interface_r_d_p_d_f_annot_1acaf646b4686daac1040fac255b8375f4)`()` | get annotation submit parameters.
`public virtual bool `[`removeFromPage`](#interface_r_d_p_d_f_annot_1a2a406cd35f9e546336b65c05cbc75160)`()` | remove annotation you should re-render page to display modified data.
`public virtual bool `[`flateFromPage`](#interface_r_d_p_d_f_annot_1a5b74bfedd5525b30a41f0556ba4452fc)`()` | flate single annotation you should render page again to display modified data.
`public virtual int `[`getSignStatus`](#interface_r_d_p_d_f_annot_1a95233685c8788490b9ceb450c90201b4)`()` | get status of signature field.
`public virtual `[`RDPDFSign`](RDPDFSign)` * `[`getSign`](#interface_r_d_p_d_f_annot_1a057da932207a1027fb17fbb18e219688)`()` | get signature field object.
`public virtual `[`RDPDFObj`](RDPDFObj)` * `[`getSignLock`](#interface_r_d_p_d_f_annot_1a2a073be3a44c6df0b38fc97ac8e93fe7)`()` | 
`public virtual bool `[`setSignLock:`](#interface_r_d_p_d_f_annot_1af785e713647fa4f60662b7954c21cdde)`(`[`RDPDFObj`](RDPDFObj)` * obj)` | 
`public virtual bool `[`MoveToPage:page:`](#interface_r_d_p_d_f_annot_1a81a21a1120ca4683e5992f800a3e7ce0)`(`[`RDPDFPage`](RDPDFPage)` *,const PDF_RECT * rect)` | move annotation to another page.
`public virtual BOOL `[`canMoveAnnot`](#interface_r_d_p_d_f_annot_1a98484af77fce976cdf39e56edd7bb608)`()` | 
`public virtual ``PDF_OBJ_REF`` `[`getRef`](#interface_r_d_p_d_f_annot_1acd144063409d7ba0a56c5afe458dc1ec)`()` | 
`protected ``PDF_ANNOT`` `[`m_handle`](#interface_r_d_p_d_f_annot_1a015879cd1c03bb81902a27116c91d9f2) | 
`protected ``PDF_PAGE`` `[`m_page`](#interface_r_d_p_d_f_annot_1a6e64be1b4444a8808a47712c4889478f) | 

## Members

#### `{property} ``PDF_ANNOT`` `[`handle`](#interface_r_d_p_d_f_annot_1a9f0436118977bb27f69cdeacb1daec22) {#interface_r_d_p_d_f_annot_1a9f0436118977bb27f69cdeacb1daec22}

#### `public virtual id `[`init:page:`](#interface_r_d_p_d_f_annot_1aaeeb4447fc9f88ce39cd32b1586fe33c)`(``PDF_PAGE``,``PDF_ANNOT`` handle)` {#interface_r_d_p_d_f_annot_1aaeeb4447fc9f88ce39cd32b1586fe33c}

create an annotation object, this method is not supplied for developers, but invoked inner.

#### `public virtual ``PDF_OBJ_REF`` `[`advanceGetRef`](#interface_r_d_p_d_f_annot_1a4ed94b715d23db4209ac038d12ebac6a)`()` {#interface_r_d_p_d_f_annot_1a4ed94b715d23db4209ac038d12ebac6a}

advanced function to get reference of annotation object.

this method require premium license. 
#### Returns
reference

#### `public virtual void `[`advanceReload`](#interface_r_d_p_d_f_annot_1a7b75ea33a26161aa7936303290b63e52)`()` {#interface_r_d_p_d_f_annot_1a7b75ea33a26161aa7936303290b63e52}

advanced function to reload annotation object, after advanced methods update annotation object data.

this method require premium license.

#### `public virtual int `[`type`](#interface_r_d_p_d_f_annot_1aef6829d9dfd1ea6dd61f5daaeb7e8fc8)`()` {#interface_r_d_p_d_f_annot_1aef6829d9dfd1ea6dd61f5daaeb7e8fc8}

get annotation type.

this method valid in professional or premium version 
#### Returns
type as these values: 0: unknown 1: text 2: link 3: free text 4: line 5: square 6: circle 7: polygon 8: polyline 9: text hilight 10: text under line 11: text squiggly 12: text strikeout 13: stamp 14: caret 15: ink 16: popup 17: file attachment 18: sound 19: movie 20: widget 21: screen 22: print mark 23: trap net 24: water mark 25: 3d object 26: rich media

#### `public virtual int `[`export:buf:`](#interface_r_d_p_d_f_annot_1aead47d35c42851eb9f20cbda80a37711)`(unsigned char *,int len)` {#interface_r_d_p_d_f_annot_1aead47d35c42851eb9f20cbda80a37711}

data from annotation.

a premium license is required for this method. 
#### Parameters
* `buf` data pointer 

* `len` data buffer size 

#### Returns
-1: if the export failed, otherwise: export success.

#### `public virtual int `[`signField:appearence:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_annot_1ab17ae2499f9af171531a95b223e35ba9)`(`[`RDPDFDocForm`](RDPDFDocForm)` *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` {#interface_r_d_p_d_f_annot_1ab17ae2499f9af171531a95b223e35ba9}

sign the empty field and save the PDF file.

if the signature field is not empty(signed), it will return failed. this method require premium license. 
#### Parameters
* `appearence` appearance icon for signature [RDPDFDocForm](RDPDFDocForm) object return from [newForm (RDPDFDoc)](RDPDFDoc#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

* `pswd` password to open cert file. 

* `name` signer name string. 

* `reason` sign reason will write to signature. 

* `location` signature location will write to signature. 

* `contact` contact info will write to signature. 

#### Returns
0 mean OK -1: generate parameters error. -2: it is not signature field, or field has already signed. -3: invalid annotation data. -4: save PDF file failed. -5: cert file open failed.

#### `public virtual int `[`fieldType`](#interface_r_d_p_d_f_annot_1a29d86d8969f6bbd814ad3f7d1642b4d2)`()` {#interface_r_d_p_d_f_annot_1a29d86d8969f6bbd814ad3f7d1642b4d2}

get annotation field type in acroForm.

this method valid in premium version 
#### Returns
type as these values: 0: unknown 1: button field 2: text field 3: choice field 4: signature field

#### `public virtual int `[`fieldFlag`](#interface_r_d_p_d_f_annot_1aa558d8a4d962c0d52a0bce815e389c77)`()` {#interface_r_d_p_d_f_annot_1aa558d8a4d962c0d52a0bce815e389c77}

get annotation field flag in acroForm.

this method require premium license 
#### Returns
flag&1 : read-only flag&2 : is required flag&4 : no export.

#### `public virtual NSString * `[`fieldName`](#interface_r_d_p_d_f_annot_1abc1116649943785e05122ae1d1216e6e)`()` {#interface_r_d_p_d_f_annot_1abc1116649943785e05122ae1d1216e6e}

get name of this annotation, example: "EditBox1[0]".

this method valid in premium version

#### `public virtual NSString * `[`fieldNameWithNO`](#interface_r_d_p_d_f_annot_1aa7994eebd2d9471b0d6636119096bce1)`()` {#interface_r_d_p_d_f_annot_1aa7994eebd2d9471b0d6636119096bce1}

get name of the annotation.

this method require premium license 
#### Returns
null if it is not field, or name of the annotation, example: "EditBox1[0]".

#### `public virtual NSString * `[`fieldFullName`](#interface_r_d_p_d_f_annot_1a2946b0625b9185504a3a8a0de04feed1)`()` {#interface_r_d_p_d_f_annot_1a2946b0625b9185504a3a8a0de04feed1}

get full name of this annotation, example: "Form1.EditBox1".

this method valid in premium version

#### `public virtual NSString * `[`fieldFullName2`](#interface_r_d_p_d_f_annot_1ac5a724038ab688aed2e591e796ac349e)`()` {#interface_r_d_p_d_f_annot_1ac5a724038ab688aed2e591e796ac349e}

get full name of this annotation with more details, example: "Form1[0].EditBox1[0]".

this method valid in premium version

#### `public virtual NSString * `[`getFieldJS:`](#interface_r_d_p_d_f_annot_1a6c0b23026d78daca34da3ec71bb5a7b3)`(int idx)` {#interface_r_d_p_d_f_annot_1a6c0b23026d78daca34da3ec71bb5a7b3}

get jsvascript action of fields this method require premium license.

#### Parameters
* `idx` action index: 0:'K' performed when the user types a keystroke 1:'F' to be performed before the field is formatted to display its current value. 2:'V' to be performed when the field’s value is changed 3:'C' to be performed to recalculate the value of this field when that of another field changes. 

#### Returns
javsscript of field's action, mostly a java-script like: AFDate_FormatEx("dd/mm/yy"); most common java script function invoked as: AFNumber_Format AFDate_Format AFTime_Format AFSpecial_Format AFPercent_Format and so on.

#### `public virtual bool `[`isLocked`](#interface_r_d_p_d_f_annot_1a3dd278755db54a2900702958b4d201c0)`()` {#interface_r_d_p_d_f_annot_1a3dd278755db54a2900702958b4d201c0}

check if position and size of the annotation is locked?

this method valid in professional or premium version 
#### Returns
true if locked, or not locked.

#### `public virtual void `[`setLocked:`](#interface_r_d_p_d_f_annot_1afb1732c06263dc6714ad89b511837ed8)`(bool lock)` {#interface_r_d_p_d_f_annot_1afb1732c06263dc6714ad89b511837ed8}

set lock status for the annotation.

this method valid in professional or premium version. 
#### Parameters
* `lock` lock status to be set.

#### `public virtual NSString * `[`getName`](#interface_r_d_p_d_f_annot_1ae7b9206fe3a9c38385f7acd27bc1b9b4)`()` {#interface_r_d_p_d_f_annot_1ae7b9206fe3a9c38385f7acd27bc1b9b4}

get annotation's name("NM" entry).

this method require professional or premium license 
#### Returns
name string.

#### `public virtual bool `[`setName:`](#interface_r_d_p_d_f_annot_1a423b75c75f07394be9d9d0dced687261)`(NSString * name)` {#interface_r_d_p_d_f_annot_1a423b75c75f07394be9d9d0dced687261}

set annotation's name("NM" entry).

this method require professional or premium license 
#### Parameters
* `name` name string to be set. 

#### Returns
true or false.

#### `public virtual bool `[`isReadonly`](#interface_r_d_p_d_f_annot_1a06fdf705a4f90c33d07f525b227ba033)`()` {#interface_r_d_p_d_f_annot_1a06fdf705a4f90c33d07f525b227ba033}

is this annotation read-only?

#### Returns
if annotation is field, return field property. otherwise return annotation property.

#### `public virtual void `[`setReadonly:`](#interface_r_d_p_d_f_annot_1a9fc4b3fad9a54eab4b32f5c3f1409791)`(bool readonly)` {#interface_r_d_p_d_f_annot_1a9fc4b3fad9a54eab4b32f5c3f1409791}

if annotation is field, then set field property otherwise, set annotation property.

#### Parameters
* `read_only` true or false.

#### `public virtual bool `[`isHidden`](#interface_r_d_p_d_f_annot_1aa03bd8ad5c4abf64a44db3816f05cfa4)`()` {#interface_r_d_p_d_f_annot_1aa03bd8ad5c4abf64a44db3816f05cfa4}

check whether the annotation is hide.

#### Returns
true or false.

#### `public virtual bool `[`setHidden:`](#interface_r_d_p_d_f_annot_1a4f512ba27575daa34d80475740d2453d)`(bool hide)` {#interface_r_d_p_d_f_annot_1a4f512ba27575daa34d80475740d2453d}

set hide status for annotation.

this method valid in professional or premium version. you need render page again to show modified annotation. 
#### Parameters
* `hide` true or false.

#### `public virtual bool `[`render:dib:`](#interface_r_d_p_d_f_annot_1a8fff8e1195cc30f4354b5d5491f00eb5)`(`[`RDPDFDIB`](RDPDFDIB)` *,int back_color)` {#interface_r_d_p_d_f_annot_1a8fff8e1195cc30f4354b5d5491f00eb5}

#### `public virtual void `[`getRect:`](#interface_r_d_p_d_f_annot_1ae0e937e063318d623b2b5514462f5f3a)`(PDF_RECT * rect)` {#interface_r_d_p_d_f_annot_1ae0e937e063318d623b2b5514462f5f3a}

get annotation's box rectangle.

this method valid in professional or premium version 
#### Parameters
* `rect` fill 4 elements: left, top, right, bottom in PDF coordinate system

#### `public virtual void `[`setRect:`](#interface_r_d_p_d_f_annot_1a00220f46d9ff92b2d8021763c510f900)`(const PDF_RECT * rect)` {#interface_r_d_p_d_f_annot_1a00220f46d9ff92b2d8021763c510f900}

set annotation's box rectangle.

this method valid in professional or premium version. you shall render page after this invoked, to resize or move annotation. 
#### Parameters
* `rect` rect in PDF coordinate system

#### `public virtual NSString * `[`getModDate`](#interface_r_d_p_d_f_annot_1af992979018f5ba7871a077101193a088)`()` {#interface_r_d_p_d_f_annot_1af992979018f5ba7871a077101193a088}

get modify DateTime of Annotation.

this method require professional or premium license 
#### Returns
DateTime String object format as (D:YYYYMMDDHHmmSSOHH'mm') where: YYYY is the year MM is the month DD is the day (01–31) HH is the hour (00–23) mm is the minute (00–59) SS is the second (00–59) O is the relationship of local time to Universal Time (UT), denoted by one of the characters +, −, or Z (see below) HH followed by ' is the absolute value of the offset from UT in hours (00–23) mm followed by ' is the absolute value of the offset from UT in minutes (00–59) more details see PDF-Reference-1.7 section 3.8.3

#### `public virtual bool `[`setModDate:`](#interface_r_d_p_d_f_annot_1a33b3e38be289d7ee37d1c7c9868d34b1)`(NSString * mdate)` {#interface_r_d_p_d_f_annot_1a33b3e38be289d7ee37d1c7c9868d34b1}

get modify DateTime of Annotation.

this method require professional or premium license 
#### Parameters
* `mdate` DateTime String object format as (D:YYYYMMDDHHmmSSOHH'mm') where: YYYY is the year MM is the month DD is the day (01–31) HH is the hour (00–23) mm is the minute (00–59) SS is the second (00–59) O is the relationship of local time to Universal Time (UT), denoted by one of the characters +, −, or Z (see below) HH followed by ' is the absolute value of the offset from UT in hours (00–23) mm followed by ' is the absolute value of the offset from UT in minutes (00–59) more details see PDF-Reference-1.7 section 3.8.3 

#### Returns
true or false

#### `public virtual int `[`getMarkupRects:rects:`](#interface_r_d_p_d_f_annot_1acd3749ad116f475800c12681db242d82)`(PDF_RECT *,int cnt)` {#interface_r_d_p_d_f_annot_1acd3749ad116f475800c12681db242d82}

get markup annotation's rectangles.

this method valid in professional or premium version. 
#### Parameters
* `rects` rects in PDF coordinate system, as out values. 

* `cnt` count of rects allocated. 

#### Returns
rects count that markup annotation has.

#### `public virtual int `[`getIndex`](#interface_r_d_p_d_f_annot_1a81afd53350111e1e5c0e887d0fd4fa58)`()` {#interface_r_d_p_d_f_annot_1a81afd53350111e1e5c0e887d0fd4fa58}

get annotation index.

#### Returns
annotation index

#### `public virtual `[`RDPDFPath`](RDPDFPath)` * `[`getInkPath`](#interface_r_d_p_d_f_annot_1ab899c0b0113821f20a1712df74735a94)`()` {#interface_r_d_p_d_f_annot_1ab899c0b0113821f20a1712df74735a94}

get Path object from Ink annotation.

this method require professional or premium license 
#### Returns
a new Path object, you need invoke Path_destroy() to free memory.

#### `public virtual bool `[`setInkPath:`](#interface_r_d_p_d_f_annot_1a33ab6e806082a3226a00b2f400a967c1)`(`[`RDPDFPath`](RDPDFPath)` * path)` {#interface_r_d_p_d_f_annot_1a33ab6e806082a3226a00b2f400a967c1}

set Path to Ink annotation.

you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `path` Path object. 

#### Returns
true or false.

#### `public virtual `[`RDPDFPath`](RDPDFPath)` * `[`getPolygonPath`](#interface_r_d_p_d_f_annot_1a664c11354bcbe2db7110ed327fc42a6f)`()` {#interface_r_d_p_d_f_annot_1a664c11354bcbe2db7110ed327fc42a6f}

get Path object from Polygon annotation.

this method require professional or premium license 
#### Returns
a new Path object, you need invoke Path_destroy() to free memory.

#### `public virtual bool `[`setPolygonPath:`](#interface_r_d_p_d_f_annot_1a6a7edf9ab2aba0933a6d17c656892d92)`(`[`RDPDFPath`](RDPDFPath)` * path)` {#interface_r_d_p_d_f_annot_1a6a7edf9ab2aba0933a6d17c656892d92}

set Path to Polygon annotation.

you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `path` Path object. 

#### Returns
true or false.

#### `public virtual `[`RDPDFPath`](RDPDFPath)` * `[`getPolylinePath`](#interface_r_d_p_d_f_annot_1a371866a99365387a9146224d17bdbfb2)`()` {#interface_r_d_p_d_f_annot_1a371866a99365387a9146224d17bdbfb2}

get Path object from Polyline annotation.

this method require professional or premium license 
#### Returns
a new Path object, you need invoke Path_destroy() to free memory.

#### `public virtual bool `[`setPolylinePath:`](#interface_r_d_p_d_f_annot_1a7fae07e09ecd5ddbd00d4f496a18e97f)`(`[`RDPDFPath`](RDPDFPath)` * path)` {#interface_r_d_p_d_f_annot_1a7fae07e09ecd5ddbd00d4f496a18e97f}

set Path to Polyline annotation.

you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `path` PDF_PATH object. 

#### Returns
true or false.

#### `public virtual int `[`getLineStyle`](#interface_r_d_p_d_f_annot_1ab425066c379dd151088dffe725eca319)`()` {#interface_r_d_p_d_f_annot_1ab425066c379dd151088dffe725eca319}

get line style of line or polyline annotation.

this method require professional or premium license 
#### Returns
(ret >> 16) is style of end point, (ret & 0xffff) is style of start point.

#### `public virtual bool `[`setLineStyle:`](#interface_r_d_p_d_f_annot_1a7db098c5bb6f5d45bea37b4a88615bcb)`(int style)` {#interface_r_d_p_d_f_annot_1a7db098c5bb6f5d45bea37b4a88615bcb}

set line style of line or polyline annotation.

this method require professional or premium license 
#### Parameters
* `style` (style >> 16) is style of end point, (style & 0xffff) is style of start point. 

#### Returns
true or false.

#### `public virtual PDF_POINT `[`getLinePoint:`](#interface_r_d_p_d_f_annot_1adec1853fa21b1a9dcc35fd4409badafc)`(int idx)` {#interface_r_d_p_d_f_annot_1adec1853fa21b1a9dcc35fd4409badafc}

get point of line annotation.

this method require professional or premium license 
#### Parameters
* `idx` 0: start point, others: end point. 

#### Returns
PDF_POINT object, array as [x,y], or null.

#### `public virtual bool `[`setLinePoint:x1:y1:x2:`](#interface_r_d_p_d_f_annot_1a2dab024d06fb0828843fe9fc47178db9)`(float,float,float,float y2)` {#interface_r_d_p_d_f_annot_1a2dab024d06fb0828843fe9fc47178db9}

#### `public virtual int `[`getFillColor`](#interface_r_d_p_d_f_annot_1ad91f4a350b8f9e6c7717c3d796d70e67)`()` {#interface_r_d_p_d_f_annot_1ad91f4a350b8f9e6c7717c3d796d70e67}

get fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text annotation.

this method valid in professional or premium version 
#### Returns
color value formatted as 0xAARRGGBB, if 0 returned, means false.

#### `public virtual bool `[`setFillColor:`](#interface_r_d_p_d_f_annot_1abb3e5fa9d0dcd4c2cc78959b9b4f8d35)`(int color)` {#interface_r_d_p_d_f_annot_1abb3e5fa9d0dcd4c2cc78959b9b4f8d35}

set fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text annotation.

you need render page again to show modified annotation. this method valid in professional or premium version 
#### Parameters
* `color` color value formatted as 0xAARRGGBB, if alpha channel is too less or 0, return false. 

#### Returns
true or false

#### `public virtual int `[`getStrokeColor`](#interface_r_d_p_d_f_annot_1aa9f7149c0f3c47a0b4ef373c9fcb1656)`()` {#interface_r_d_p_d_f_annot_1aa9f7149c0f3c47a0b4ef373c9fcb1656}

get stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text annotation.

this method valid in professional or premium version 
#### Returns
color value formatted as 0xAARRGGBB, if 0 returned, means false.

#### `public virtual bool `[`setStrokeColor:`](#interface_r_d_p_d_f_annot_1a39d261d5b2e786e577d8185405d22301)`(int color)` {#interface_r_d_p_d_f_annot_1a39d261d5b2e786e577d8185405d22301}

set stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text annotation.

you need render page again to show modified annotation. this method valid in professional or premium version 
#### Parameters
* `color` color value formatted as 0xAARRGGBB, if alpha channel is too less or 0, return false. 

#### Returns
true or false

#### `public virtual float `[`getStrokeWidth`](#interface_r_d_p_d_f_annot_1a0df9b145291b760074291afdfcc71580)`()` {#interface_r_d_p_d_f_annot_1a0df9b145291b760074291afdfcc71580}

get stroke width of square/circle/ink/line/ploygon/polyline/free text annotation.

for free text annotation: width of edit-box border. this method valid in professional or premium version 
#### Returns
width value in PDF coordinate, or 0 if error.

#### `public virtual bool `[`setStrokeWidth:`](#interface_r_d_p_d_f_annot_1a5785bdef8a9f061a921fb9b9e860d795)`(float width)` {#interface_r_d_p_d_f_annot_1a5785bdef8a9f061a921fb9b9e860d795}

set stroke width of square/circle/ink/line/ploygon/polyline/free text annotation.

for free text annotation: width of edit-box border you need render page again to show modified annotation. this method valid in professional or premium version. 
#### Parameters
* `width` stroke width in PDF coordinate. 

#### Returns
true or false

#### `public virtual int `[`getStrokeDash:dashs:`](#interface_r_d_p_d_f_annot_1ae0bb2ca121a20769d94f7c7062c52816)`(float *,int dashs_max)` {#interface_r_d_p_d_f_annot_1ae0bb2ca121a20769d94f7c7062c52816}

#### `public virtual bool `[`setStrokeDash:dash:`](#interface_r_d_p_d_f_annot_1a23e012a68d6e0265363335b4a7ced31c)`(float *,int cnt)` {#interface_r_d_p_d_f_annot_1a23e012a68d6e0265363335b4a7ced31c}

set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.

for free text or text field annotation: dash of edit-box border you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `dash` stroke dash array units. 

* `cnt` stroke dash array length. 

#### Returns
true or false

#### `public virtual int `[`getIcon`](#interface_r_d_p_d_f_annot_1a6624357dbfb9123b92ade148f3222d5a)`()` {#interface_r_d_p_d_f_annot_1a6624357dbfb9123b92ade148f3222d5a}

get icon value for sticky text note/file attachment annotation.

this method valid in professional or premium version 
#### Returns
icon value depends on annotation type. For sticky text note: 0: Note 1: Comment 2: Key 3: Help 4: NewParagraph 5: Paragraph 6: Insert 7: Check 8: Circle 9: Cross

For file attachment: 0: PushPin 1: Graph 2: Paperclip 3: Tag     For Rubber Stamp:
     0: "Draft"(default icon)
     1: "Approved"
     2: "Experimental"
     3: "NotApproved"
     4: "AsIs"
     5: "Expired"
     6: "NotForPublicRelease"
     7: "Confidential"
     8: "Final"
     9: "Sold"
    10: "Departmental"
    11: "ForComment"
    12: "TopSecret"
    13: "ForPublicRelease"
    14: "Accepted"
    15: "Rejected"
    16: "Witness"
    17: "InitialHere"
    18: "SignHere"
    19: "Void"
    20: "Completed"
    21: "PreliminaryResults"
    22: "InformationOnly"
    23: "End"

#### `public virtual bool `[`setIcon:`](#interface_r_d_p_d_f_annot_1abdf0b11905cfc59387c7db6f2ee8f619)`(int icon)` {#interface_r_d_p_d_f_annot_1abdf0b11905cfc59387c7db6f2ee8f619}

set icon for sticky text note/file attachment annotation.

you need render page again to show modified annotation. this method valid in professional or premium version 
#### Parameters
* `icon` icon value depends on annotation type. For sticky text note: 0: Note 1: Comment 2: Key 3: Help 4: NewParagraph 5: Paragraph 6: Insert 7: Check 8: Circle 9: Cross

For file attachment: 0: PushPin 1: Graph 2: Paperclip 3: Tag     For Rubber Stamp:
     0: "Draft"(default icon)
     1: "Approved"
     2: "Experimental"
     3: "NotApproved"
     4: "AsIs"
     5: "Expired"
     6: "NotForPublicRelease"
     7: "Confidential"
     8: "Final"
     9: "Sold"
    10: "Departmental"
    11: "ForComment"
    12: "TopSecret"
    13: "ForPublicRelease"
    14: "Accepted"
    15: "Rejected"
    16: "Witness"
    17: "InitialHere"
    18: "SignHere"
    19: "Void"
    20: "Completed"
    21: "PreliminaryResults"
    22: "InformationOnly"
    23: "End"

#### Returns
true or false.

#### `public virtual bool `[`setIcon2:icon_name:`](#interface_r_d_p_d_f_annot_1aca011c2d7688eb2ffc8fc47500937ec1)`(NSString *,`[`RDPDFDocForm`](RDPDFDocForm)` * icon)` {#interface_r_d_p_d_f_annot_1aca011c2d7688eb2ffc8fc47500937ec1}

set customized icon for: sticky text note/file attachment annotation, and unsigned signature field.

#### Parameters
* `icon_name` customized icon name. 

* `icon` DocForm object return from [newForm (RDPDFDoc)](RDPDFDoc#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)

#### Returns
true or false.

#### `public virtual int `[`getDest`](#interface_r_d_p_d_f_annot_1a50285659d449d3016b8bb7cad1f382d1)`()` {#interface_r_d_p_d_f_annot_1a50285659d449d3016b8bb7cad1f382d1}

get annotation's destination.

this method valid in professional or premium version 
#### Returns
0 based page NO, or -1 if failed.

#### `public virtual NSString * `[`getURI`](#interface_r_d_p_d_f_annot_1a2cf1cca3609057906d952d7163a3767e)`()` {#interface_r_d_p_d_f_annot_1a2cf1cca3609057906d952d7163a3767e}

get annotation's URL link string.

this method valid in professional or premium version 
#### Returns
string of URL, or null

#### `public virtual NSString * `[`getJS`](#interface_r_d_p_d_f_annot_1a00b75872bc4b7a6382514de631357379)`()` {#interface_r_d_p_d_f_annot_1a00b75872bc4b7a6382514de631357379}

get annotation's java-script string.

this method require professional or premium license 
#### Returns
string of java-script, or null.

#### `public virtual NSString * `[`getAdditionalJS:`](#interface_r_d_p_d_f_annot_1aed27ddaf3db2f93bf7fc1cfd58c5df07)`(int idx)` {#interface_r_d_p_d_f_annot_1aed27ddaf3db2f93bf7fc1cfd58c5df07}

get additional action, for java script.

#### Parameters
* `idx` ievent type as below: 0:(Optional; PDF 1.2) An action to be performed when the cursor enters the annotation’s active area. 1:(Optional; PDF 1.2) An action to be performed when the cursor exits the annotation’s active area. 2 (Optional; PDF 1.2) An action to be performed when the mouse button is pressed inside the annotation’s active area. (The name D stands for "down.") 3:(Optional; PDF 1.2) An action to be performed when the mouse button is released inside the annotation’s active area. (The name U stands for "up.") 4:(Optional; PDF 1.2; widget annotations only) An action to be performed when the annotation receives the input focus. 5:(Optional; PDF 1.2; widget annotations only) (Uppercase B, lowercase L) An action to be performed when the annotation loses the input focus. (The name Bl stands for "blurred.") 6:(Optional; PDF 1.5) An action to be performed when the page containing the annotation is opened (for example, when the user navigates to it from the next or previous page or by means of a link annotation or outline item). The action is executed after the O action in the page’s additional-actions dictionary (see Table 8.45) and the OpenAction entry in the document catalog (see Table 3.25), if such actions are present. 7:(Optional; PDF 1.5) An action to be performed when the page containing the annotation is closed (for example, when the user navigates to the next or previous page, or follows a link annotation or outline item). The action is executed before the C action in the page’s additional-actions dictionary (see Table 8.45), if present. 8:(Optional; PDF 1.5) An action to be performed when the page containing the annotation becomes visible in the viewer application’s user interface. 9:(Optional; PDF 1.5) An action to be performed when the page containing the annotation is no longer visible in the viewer application’s user interface. 

#### Returns
string of java-script, or null.

#### `public virtual NSString * `[`get3D`](#interface_r_d_p_d_f_annot_1a24e1a8f70e107fef5fca87c3e528b8a7)`()` {#interface_r_d_p_d_f_annot_1a24e1a8f70e107fef5fca87c3e528b8a7}

get annotation's 3D object name.

this method valid in professional or premium version 
#### Returns
name of the 3D object, or null

#### `public virtual NSString * `[`getMovie`](#interface_r_d_p_d_f_annot_1ac95cb7a26539024eddb1282e8dd82755)`()` {#interface_r_d_p_d_f_annot_1ac95cb7a26539024eddb1282e8dd82755}

get annotation's movie name.

this method valid in professional or premium version 
#### Returns
name of the movie, or null

#### `public virtual NSString * `[`getSound`](#interface_r_d_p_d_f_annot_1a5ad4944c3ec7dc4831e7cd868a7efe5e)`()` {#interface_r_d_p_d_f_annot_1a5ad4944c3ec7dc4831e7cd868a7efe5e}

get annotation's sound name.

this method valid in professional or premium version 
#### Returns
name of the audio, or null

#### `public virtual NSString * `[`getAttachment`](#interface_r_d_p_d_f_annot_1a7d0eea989954d4a3dafff5b1b36af01a)`()` {#interface_r_d_p_d_f_annot_1a7d0eea989954d4a3dafff5b1b36af01a}

get annotation's attachment name.

this method valid in professional or premium version 
#### Returns
name of the attachment, or null

#### `public virtual NSString * `[`getRendition`](#interface_r_d_p_d_f_annot_1aeaf3edea471af313c13fe7e325bf041b)`()` {#interface_r_d_p_d_f_annot_1aeaf3edea471af313c13fe7e325bf041b}

#### `public virtual bool `[`get3DData:`](#interface_r_d_p_d_f_annot_1a23f74ec5fdcd9a6f2ce2a483de4a5f49)`(NSString * save_file)` {#interface_r_d_p_d_f_annot_1a23f74ec5fdcd9a6f2ce2a483de4a5f49}

get annotation's 3D data.

must be *.u3d format. this method valid in professional or premium version 
#### Parameters
* `save_file` full path name to save data. 

#### Returns
true if save_file created, or false.

#### `public virtual bool `[`getMovieData:`](#interface_r_d_p_d_f_annot_1ab3d4ff043964134388eeb11b8bda90fc)`(NSString * save_file)` {#interface_r_d_p_d_f_annot_1ab3d4ff043964134388eeb11b8bda90fc}

get annotation's movie data.

this method valid in professional or premium version 
#### Parameters
* `save_file` full path name to save data. 

#### Returns
true if save_file created, or false.

#### `public virtual bool `[`getSoundData:paras:`](#interface_r_d_p_d_f_annot_1ab572fa16cfdc899e71d6917a56de37ad)`(int *,NSString * save_file)` {#interface_r_d_p_d_f_annot_1ab572fa16cfdc899e71d6917a56de37ad}

get annotation's sound data.

this method valid in professional or premium version 
#### Parameters
* `paras` paras[0] == 0, if formated audio file(*.mp3 ...). 

* `save_file` full path name to save data. 

#### Returns
true if save_file created, or false.

#### `public virtual bool `[`getAttachmentData:`](#interface_r_d_p_d_f_annot_1ab6890730c949bc568478b3e0f58344d3)`(NSString * save_file)` {#interface_r_d_p_d_f_annot_1ab6890730c949bc568478b3e0f58344d3}

get annotation's attachment data.

this method valid in professional or premium version 
#### Parameters
* `save_file` full path name to save data. 

#### Returns
true if save_file created, or false.

#### `public virtual int `[`getRichMediaItemCount`](#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22)`()` {#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22}

get item count of RichMedia annotation.

this method require professional or premium license. 
#### Returns
count of items, or -1 if not RichMedia annotation, and no premium license actived.

#### `public virtual int `[`getRichMediaItemActived`](#interface_r_d_p_d_f_annot_1aebe4ebee5e28ffe24895666589e9887f)`()` {#interface_r_d_p_d_f_annot_1aebe4ebee5e28ffe24895666589e9887f}

get actived item of RichMedia annotation.

this method require professional or premium license. 
#### Returns
index of actived item, or -1 if not RichMedia annotation, and no premium license actived.

#### `public virtual int `[`getRichMediaItemType:`](#interface_r_d_p_d_f_annot_1a09b3bf386a820f7bc04039a6610a9135)`(int idx)` {#interface_r_d_p_d_f_annot_1a09b3bf386a820f7bc04039a6610a9135}

get content type of an item of RichMedia annotation.

this method require professional or premium license. 
#### Parameters
* `idx` range in [0, [getRichMediaItemCount](#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22)] 

#### Returns
type of item: -1: unknown or error. 0: Video. 1：Sound. 2:Flash file object. 3:3D file object.

#### `public virtual NSString * `[`getRichMediaItemAsset:`](#interface_r_d_p_d_f_annot_1a70c7a184139d0d5f4e1d085b6e78f3c2)`(int idx)` {#interface_r_d_p_d_f_annot_1a70c7a184139d0d5f4e1d085b6e78f3c2}

return asset name of content of an item of RichMedia annotation.

this method require professional or premium license. 
#### Parameters
* `idx` range in [0, [getRichMediaItemCount](#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22)] 

#### Returns
asset name, or null. asset name example: "VideoPlayer.swf"

#### `public virtual NSString * `[`getRichMediaItemPara:`](#interface_r_d_p_d_f_annot_1ab1ead840f7a30aebd77d0b56d8601ce6)`(int idx)` {#interface_r_d_p_d_f_annot_1ab1ead840f7a30aebd77d0b56d8601ce6}

return parameters of an item of RichMedia annotation.

this method require professional or premium license. 
#### Parameters
* `idx` range in [0, [getRichMediaItemCount](#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22)] 

#### Returns
parameter string, or null. parameter example: "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00"

#### `public virtual bool `[`getRichMediaItemSourceData:idx:`](#interface_r_d_p_d_f_annot_1a5cbc7d729bf27c0789f863de69303aea)`(int,NSString * save_path)` {#interface_r_d_p_d_f_annot_1a5cbc7d729bf27c0789f863de69303aea}

return source of an item of RichMedia annotation.

this method require professional or premium license. 
#### Parameters
* `idx` range in [0, [getRichMediaItemCount](#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22)] 

#### Returns
parameter string, or null. parameter example: "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00" the source is "source=myvideo.mp4", return string is "myvideo.mp4"

save source of an item of RichMedia annotation to a file. this method require professional or premium license. 
#### Parameters
* `idx` range in [0, [getRichMediaItemCount](#interface_r_d_p_d_f_annot_1afd63ab5fc351aa8c60bb6301418d2d22)] 

* `save_path` absolute path to save file, like "/sdcard/app_data/myvideo.mp4" 

#### Returns
true or false.

#### `public virtual bool `[`getRichMediaData:asset:`](#interface_r_d_p_d_f_annot_1af51ebc532e2ac69a786c31632ff3c858)`(NSString *,NSString * save_path)` {#interface_r_d_p_d_f_annot_1af51ebc532e2ac69a786c31632ff3c858}

save an asset to a file.

this method require professional or premium license. 
#### Parameters
* `asset` asset name in RichMedia assets list. 

* `save_path` absolute path to save file, like "/sdcard/app_data/myvideo.mp4" 

#### Returns
true or false. example: GetRichMediaItemAsset(0) return player window named as "VideoPlayer.swf" GetRichMediaItemPara(0) return "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00". so we has 3 assets in item[0]: 1."VideoPlayer.swf" 2."myvideo.mp4" 3."SkinOverAllNoFullNoCaption.swf"

#### `public virtual NSString * `[`getFileLink`](#interface_r_d_p_d_f_annot_1a0cfff910e6cffb9d368bb8a99a561a3a)`()` {#interface_r_d_p_d_f_annot_1a0cfff910e6cffb9d368bb8a99a561a3a}

get annotation's file link path string.

this method require professional or premium license 
#### Returns
string of link path, or null

#### `public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`getPopup`](#interface_r_d_p_d_f_annot_1a2b8f24292cf0d5f79a0fe17a62f11f29)`()` {#interface_r_d_p_d_f_annot_1a2b8f24292cf0d5f79a0fe17a62f11f29}

get popup Annotation associate to this annotation.

#### Returns
Popup Annotation, or null, if this annotation is Popup Annotation, then return same as this.

#### `public virtual bool `[`getPopupOpen`](#interface_r_d_p_d_f_annot_1af1fbab84152cb663834da1d016f5ceaa)`()` {#interface_r_d_p_d_f_annot_1af1fbab84152cb663834da1d016f5ceaa}

get open status for Popup Annotation.

if this annotation is not popup annotation, it return Popup annotation open status, which associate to this annotation. this method require professional or premium license. 
#### Returns
true or false.

#### `public virtual int `[`getReplyCount`](#interface_r_d_p_d_f_annot_1a0805ac9b605b14d959738c85c0efdf61)`()` {#interface_r_d_p_d_f_annot_1a0805ac9b605b14d959738c85c0efdf61}

#### `public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`getReply:`](#interface_r_d_p_d_f_annot_1ae0987980f76f5759af3751ca647ca0e0)`(int idx)` {#interface_r_d_p_d_f_annot_1ae0987980f76f5759af3751ca647ca0e0}

#### `public virtual NSString * `[`getPopupSubject`](#interface_r_d_p_d_f_annot_1acaf40cfcd7128514fd69ecc08c86f364)`()` {#interface_r_d_p_d_f_annot_1acaf40cfcd7128514fd69ecc08c86f364}

get annotation's popup subject.

this method valid in professional or premium version 
#### Returns
subject string or null if failed.

#### `public virtual NSString * `[`getPopupText`](#interface_r_d_p_d_f_annot_1a998d35dbb7ae7481a2ea6fc474e8c80a)`()` {#interface_r_d_p_d_f_annot_1a998d35dbb7ae7481a2ea6fc474e8c80a}

get annotation's popup text.

this method valid in professional or premium version. 
#### Returns
text string or null if failed.

#### `public virtual NSString * `[`getPopupLabel`](#interface_r_d_p_d_f_annot_1ae04365159d34ab321285f1de8df6a38d)`()` {#interface_r_d_p_d_f_annot_1ae04365159d34ab321285f1de8df6a38d}

get text of popup label annotation.

to invoke this function, developers should call RDPDFPage.objsStart or RDPDFAnnot.render before. 
#### Returns
String value of label or null.

#### `public virtual bool `[`setPopupOpen:`](#interface_r_d_p_d_f_annot_1a8ab444fbfc8aa45f510f485f5c7681a9)`(bool open)` {#interface_r_d_p_d_f_annot_1a8ab444fbfc8aa45f510f485f5c7681a9}

set open status for Popup Annotation.

if this annotation is not popup annotation, it set Popup annotation open status, which associate to this annotation. this method require professional or premium license. 
#### Parameters
* `open` set annotation open status 

#### Returns
true or false.

#### `public virtual bool `[`setPopupSubject:`](#interface_r_d_p_d_f_annot_1a069121d1a081f685fe3eacaeed3ecab9)`(NSString * val)` {#interface_r_d_p_d_f_annot_1a069121d1a081f685fe3eacaeed3ecab9}

set annotation's popup subject.

this method valid in professional or premium version 
#### Parameters
* `val` subject string 

#### Returns
true or false

#### `public virtual bool `[`setPopupText:`](#interface_r_d_p_d_f_annot_1a17cbe703cb849f57f925fe3600595b8c)`(NSString * val)` {#interface_r_d_p_d_f_annot_1a17cbe703cb849f57f925fe3600595b8c}

set annotation's popup text.

this method valid in professional or premium version 
#### Parameters
* `val` text string 

#### Returns
true or false

#### `public virtual bool `[`setPopupLabel:`](#interface_r_d_p_d_f_annot_1a0ba6922f3db183b8987d442c4c1533f8)`(NSString * val)` {#interface_r_d_p_d_f_annot_1a0ba6922f3db183b8987d442c4c1533f8}

set text of popup label annotation.

to invoke this function, developers should call RDPDFPage.objsStart or RDPDFAnnot.render before. this function valid in professional or premium license. you should re-render page to display modified data. 
#### Parameters
* `val` text string 

#### Returns
true or false

#### `public virtual int `[`getEditType`](#interface_r_d_p_d_f_annot_1a04ac026bd929699a5cd8640d0839df31)`()` {#interface_r_d_p_d_f_annot_1a04ac026bd929699a5cd8640d0839df31}

get type of edit-box.

this method valid in premium version 
#### Returns
-1: this annotation is not text-box. 1: normal single line. 2: password. 3: MultiLine edit area.

#### `public virtual bool `[`getEditRect:`](#interface_r_d_p_d_f_annot_1adad3240ea592355f5bc87fc64fc30da9)`(PDF_RECT * rect)` {#interface_r_d_p_d_f_annot_1adad3240ea592355f5bc87fc64fc30da9}

get position and size of edit-box.

for FreeText annotation, position of edit-box is not the position of annotation. so this function is needed for edit-box. this method valid in premium version 
#### Parameters
* `rect` 4 elements in order: left, top, right, bottom, in PDF coordinate. 

#### Returns
true or false

#### `public virtual float `[`getEditTextSize`](#interface_r_d_p_d_f_annot_1a9aceabf7b82b126b24a639df8c9586b8)`()` {#interface_r_d_p_d_f_annot_1a9aceabf7b82b126b24a639df8c9586b8}

get text size of edit-box.

this method valid in premium version 
#### Returns
size of text, in PDF coordinate system.

#### `public virtual bool `[`setEditTextSize:`](#interface_r_d_p_d_f_annot_1ad87a312e19dc65a8f916b892dd241816)`(float fsize)` {#interface_r_d_p_d_f_annot_1ad87a312e19dc65a8f916b892dd241816}

set text size of edit-box and edit field.

this method require premium license 
#### Parameters
* `fsize` font size to set. 

#### Returns
true or false.

#### `public virtual int `[`getEditTextAlign`](#interface_r_d_p_d_f_annot_1a6ae50e4ebc61ea4818e0b9a354059213)`()` {#interface_r_d_p_d_f_annot_1a6ae50e4ebc61ea4818e0b9a354059213}

get text align of edit-box.

this method valid in premium version 
#### Returns
align of text, 0:left, 1:center, 2:right.

#### `public virtual bool `[`setEditTextAlign:`](#interface_r_d_p_d_f_annot_1a04c7719aee78c95fea79379660ca49ea)`(int align)` {#interface_r_d_p_d_f_annot_1a04c7719aee78c95fea79379660ca49ea}

set text align of edit-box and edit field.

this method require premium license 
#### Parameters
* `align` text align value, 0: left, 1: center, 2: right. 

#### Returns
true or false.

#### `public virtual NSString * `[`getEditText`](#interface_r_d_p_d_f_annot_1aaf92b6ed7049f201d7f92e4f9294690b)`()` {#interface_r_d_p_d_f_annot_1aaf92b6ed7049f201d7f92e4f9294690b}

get contents of edit-box.

this method valid in premium version 
#### Returns
content in edit-box

#### `public virtual bool `[`setEditText:`](#interface_r_d_p_d_f_annot_1a1de0b26c9cdd7f48159f5d5b730cc39b)`(NSString * val)` {#interface_r_d_p_d_f_annot_1a1de0b26c9cdd7f48159f5d5b730cc39b}

set contents of edit-box.

you should re-render page to display modified data. this method valid in premium version 
#### Parameters
* `val` contents to be set.in MultiLine mode: '\r' or '
' means change line.in password mode the edit box always display "*". 

#### Returns
true or false.

#### `public virtual bool `[`setEditFont:`](#interface_r_d_p_d_f_annot_1a8fd442ba4460ba9478afbd7c619157ec)`(`[`RDPDFDocFont`](RDPDFDocFont)` * font)` {#interface_r_d_p_d_f_annot_1a8fd442ba4460ba9478afbd7c619157ec}

set font of edittext.

you should re-render page to display modified data. this method require premium license. 
#### Parameters
* `font` DocFont object from RDPDFDoc.newFontCID(). 

#### Returns
true or false.

#### `public virtual int `[`getEditTextColor`](#interface_r_d_p_d_f_annot_1a714060510198c63b67220d1e318b0eec)`()` {#interface_r_d_p_d_f_annot_1a714060510198c63b67220d1e318b0eec}

get text color for edit-box annotation.

include text field and free-text. this method require premium license 
#### Returns
0 or color, format as 0xAARRGGBB.

#### `public virtual bool `[`setEditTextColor:`](#interface_r_d_p_d_f_annot_1a2628bb3b34bb4e1e309887704456ccef)`(int color)` {#interface_r_d_p_d_f_annot_1a2628bb3b34bb4e1e309887704456ccef}

set text color for edit-box annotation.include text field and free-text this method require premium license

#### Parameters
* `color` color format as 0xRRGGBB, alpha channel are ignored. 

#### Returns
true or false.

#### `public virtual int `[`getComboItemCount`](#interface_r_d_p_d_f_annot_1a754350b7c240e3c1cfbbb20ba50df83f)`()` {#interface_r_d_p_d_f_annot_1a754350b7c240e3c1cfbbb20ba50df83f}

get item count of combo-box.

this method valid in premium version 
#### Returns
-1: this is not combo. otherwise: items count.

#### `public virtual NSString * `[`getComboItem:`](#interface_r_d_p_d_f_annot_1af81409a06a023422326e6d93d376ab51)`(int index)` {#interface_r_d_p_d_f_annot_1af81409a06a023422326e6d93d376ab51}

get an item of combo-box.

this method valid in premium version 
#### Parameters
* `index` 0 based item index. range:[0, [getComboItemCount](#interface_r_d_p_d_f_annot_1a754350b7c240e3c1cfbbb20ba50df83f)-1] 

#### Returns
null if this is not combo-box, "" if no item selected, otherwise the item selected.

#### `public virtual NSString * `[`getComboItemVal:`](#interface_r_d_p_d_f_annot_1a8f30fb87b34066013da8293c9ae693f8)`(int index)` {#interface_r_d_p_d_f_annot_1a8f30fb87b34066013da8293c9ae693f8}

get export value of combo-box.

this method require premium license 
#### Parameters
* `index` 0 based item index. range:[0, [getComboItemCount](#interface_r_d_p_d_f_annot_1a754350b7c240e3c1cfbbb20ba50df83f)-1] 

#### Returns
String value or null

#### `public virtual int `[`getComboSel`](#interface_r_d_p_d_f_annot_1a03d9b4255765cedd8544c37a2db19e52)`()` {#interface_r_d_p_d_f_annot_1a03d9b4255765cedd8544c37a2db19e52}

get current selected item index of combo-box.

this method valid in premium version 
#### Returns
-1 if this is not combo-box or no item selected, otherwise the item index that selected.

#### `public virtual bool `[`setComboSel:`](#interface_r_d_p_d_f_annot_1aeb62351b25e84110b1f92040aed295ed)`(int index)` {#interface_r_d_p_d_f_annot_1aeb62351b25e84110b1f92040aed295ed}

set current selected.

you should re-render page to display modified data. this method valid in premium version 
#### Parameters
* `index` 0 based item index to set. 

#### Returns
true or false.

#### `public virtual bool `[`isMultiSel`](#interface_r_d_p_d_f_annot_1a8ed2700887a081ce03196d70782509a4)`()` {#interface_r_d_p_d_f_annot_1a8ed2700887a081ce03196d70782509a4}

can list select more than 1 item?

#### Returns
true or false.

#### `public virtual int `[`getListItemCount`](#interface_r_d_p_d_f_annot_1a69cbe8082b40c93bda70576e2e4afca1)`()` {#interface_r_d_p_d_f_annot_1a69cbe8082b40c93bda70576e2e4afca1}

get item count of list-box.

this method valid in premium version 
#### Returns
-1: this is not a list. otherwise: items count.

#### `public virtual NSString * `[`getListItem:`](#interface_r_d_p_d_f_annot_1a6e172b9da015ed39b672ecfc50508381)`(int index)` {#interface_r_d_p_d_f_annot_1a6e172b9da015ed39b672ecfc50508381}

get an item of list-box.

this method valid in premium version 
#### Parameters
* `index` 0 based item index. range:[0, [getListItemCount](#interface_r_d_p_d_f_annot_1a69cbe8082b40c93bda70576e2e4afca1)-1] 

#### Returns
null if this is not list-box, "" if no item selected, otherwise the item selected.

#### `public virtual NSString * `[`getListItemVal:`](#interface_r_d_p_d_f_annot_1a01523873f4dc7c72751df635fc3f5094)`(int index)` {#interface_r_d_p_d_f_annot_1a01523873f4dc7c72751df635fc3f5094}

get export value of list-box item.

this method require premium license 
#### Parameters
* `index` 0 based item index. range:[0, [getListItemCount](#interface_r_d_p_d_f_annot_1a69cbe8082b40c93bda70576e2e4afca1)-1] 

#### Returns
String value or null.

#### `public virtual int `[`getListSels:sels:`](#interface_r_d_p_d_f_annot_1a6bf467fb3eadb15c0fb9b52a976fea7b)`(int *,int sels_max)` {#interface_r_d_p_d_f_annot_1a6bf467fb3eadb15c0fb9b52a976fea7b}

get selected indexes of list-box.

this method valid in premium version 
#### Returns
-1 if it is not a list-box, or no items selected if return 0.

#### `public virtual bool `[`setListSels:sels:`](#interface_r_d_p_d_f_annot_1abd0fcdff63a42a69d4e3439f1234158a)`(const int *,int sels_cnt)` {#interface_r_d_p_d_f_annot_1abd0fcdff63a42a69d4e3439f1234158a}

set selects of list-box this method valid in premium version

#### Parameters
* `sels` 0 based indexes of items. 

#### Returns
true or false

#### `public virtual int `[`getCheckStatus`](#interface_r_d_p_d_f_annot_1a39f0d6ae7602ff1f6382b222d553a827)`()` {#interface_r_d_p_d_f_annot_1a39f0d6ae7602ff1f6382b222d553a827}

get status of check-box and radio-box.

this method valid in premium version 
#### Returns
-1 if annotation is not valid control. 0 if check-box is unchecked. 1 if check-box checked. 2 if radio-box is unchecked. 3 if radio-box checked.

#### `public virtual bool `[`setCheckValue:`](#interface_r_d_p_d_f_annot_1a74f0389e06d883f3972c534ea68fe52b)`(bool check)` {#interface_r_d_p_d_f_annot_1a74f0389e06d883f3972c534ea68fe52b}

set value to check-box.

you should re-render page to display modified data. this method valid in premium version 
#### Parameters
* `check` true or false. 

#### Returns
true or false.

#### `public virtual bool `[`setRadio`](#interface_r_d_p_d_f_annot_1a2a44a9d139d162108d8be9fcc3b61fae)`()` {#interface_r_d_p_d_f_annot_1a2a44a9d139d162108d8be9fcc3b61fae}

check the radio-box and deselect others in radio group.

you should re-render page to display modified data. this method valid in premium version 
#### Returns
true or false.

#### `public virtual bool `[`getReset`](#interface_r_d_p_d_f_annot_1a8555605069fd80f80659f3697051696f)`()` {#interface_r_d_p_d_f_annot_1a8555605069fd80f80659f3697051696f}

check if the annotation is reset button?

this method valid in premium version 
#### Returns
true or false.

#### `public virtual bool `[`setReset`](#interface_r_d_p_d_f_annot_1a59606217c93b4f352d3682f567c36010)`()` {#interface_r_d_p_d_f_annot_1a59606217c93b4f352d3682f567c36010}

perform the button and reset the form.

you should re-render page to display modified data. this method valid in premium version 
#### Returns
true or false.

#### `public virtual NSString * `[`getSubmitTarget`](#interface_r_d_p_d_f_annot_1a060cf9609d8e4c870973186d36db4240)`()` {#interface_r_d_p_d_f_annot_1a060cf9609d8e4c870973186d36db4240}

get annotation submit target.

this method valid in premium version 
#### Returns
null if this is not submit button.

#### `public virtual NSString * `[`getSubmitPara`](#interface_r_d_p_d_f_annot_1acaf646b4686daac1040fac255b8375f4)`()` {#interface_r_d_p_d_f_annot_1acaf646b4686daac1040fac255b8375f4}

get annotation submit parameters.

mail mode: return whole XML string for form data. other mode: url data likes: "para1=xxx&para2=xxx". this method valid in premium version 
#### Returns
null if this is not submit button.

#### `public virtual bool `[`removeFromPage`](#interface_r_d_p_d_f_annot_1a2a406cd35f9e546336b65c05cbc75160)`()` {#interface_r_d_p_d_f_annot_1a2a406cd35f9e546336b65c05cbc75160}

remove annotation you should re-render page to display modified data.

this method valid in professional or premium version 
#### Returns
true or false

#### `public virtual bool `[`flateFromPage`](#interface_r_d_p_d_f_annot_1a5b74bfedd5525b30a41f0556ba4452fc)`()` {#interface_r_d_p_d_f_annot_1a5b74bfedd5525b30a41f0556ba4452fc}

flate single annotation you should render page again to display modified data.

this method require professional or premium license 
#### Returns
true or false

#### `public virtual int `[`getSignStatus`](#interface_r_d_p_d_f_annot_1a95233685c8788490b9ceb450c90201b4)`()` {#interface_r_d_p_d_f_annot_1a95233685c8788490b9ceb450c90201b4}

get status of signature field.

this method require premium license 
#### Returns
-1 if this is not signature field 0 if not signed. 1 if signed.

#### `public virtual `[`RDPDFSign`](RDPDFSign)` * `[`getSign`](#interface_r_d_p_d_f_annot_1a057da932207a1027fb17fbb18e219688)`()` {#interface_r_d_p_d_f_annot_1a057da932207a1027fb17fbb18e219688}

get signature field object.

this method require premium license 
#### Returns
PDF Sign object

#### `public virtual `[`RDPDFObj`](RDPDFObj)` * `[`getSignLock`](#interface_r_d_p_d_f_annot_1a2a073be3a44c6df0b38fc97ac8e93fe7)`()` {#interface_r_d_p_d_f_annot_1a2a073be3a44c6df0b38fc97ac8e93fe7}

#### `public virtual bool `[`setSignLock:`](#interface_r_d_p_d_f_annot_1af785e713647fa4f60662b7954c21cdde)`(`[`RDPDFObj`](RDPDFObj)` * obj)` {#interface_r_d_p_d_f_annot_1af785e713647fa4f60662b7954c21cdde}

#### `public virtual bool `[`MoveToPage:page:`](#interface_r_d_p_d_f_annot_1a81a21a1120ca4683e5992f800a3e7ce0)`(`[`RDPDFPage`](RDPDFPage)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_annot_1a81a21a1120ca4683e5992f800a3e7ce0}

move annotation to another page.

this method require professional or premium license. this method just like invoke RDPDFPage.copyAnnot() and [removeFromPage](#interface_r_d_p_d_f_annot_1a2a406cd35f9e546336b65c05cbc75160), but less data generated. Notice: ObjsStart shall be invoked for page. 
#### Parameters
* `page` page destination. returned from RDPDFDoc.page(). 

* `rect` [left, top, right, bottom] in PDF coordinate in destination page. 

#### Returns
true or false.

#### `public virtual BOOL `[`canMoveAnnot`](#interface_r_d_p_d_f_annot_1a98484af77fce976cdf39e56edd7bb608)`()` {#interface_r_d_p_d_f_annot_1a98484af77fce976cdf39e56edd7bb608}

#### `public virtual ``PDF_OBJ_REF`` `[`getRef`](#interface_r_d_p_d_f_annot_1acd144063409d7ba0a56c5afe458dc1ec)`()` {#interface_r_d_p_d_f_annot_1acd144063409d7ba0a56c5afe458dc1ec}

#### `protected ``PDF_ANNOT`` `[`m_handle`](#interface_r_d_p_d_f_annot_1a015879cd1c03bb81902a27116c91d9f2) {#interface_r_d_p_d_f_annot_1a015879cd1c03bb81902a27116c91d9f2}

#### `protected ``PDF_PAGE`` `[`m_page`](#interface_r_d_p_d_f_annot_1a6e64be1b4444a8808a47712c4889478f) {#interface_r_d_p_d_f_annot_1a6e64be1b4444a8808a47712c4889478f}


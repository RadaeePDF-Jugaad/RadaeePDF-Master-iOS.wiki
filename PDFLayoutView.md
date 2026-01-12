# class `PDFLayoutView` {#interface_p_d_f_layout_view}

```
class PDFLayoutView
  : public UIScrollView
  : public <UIScrollViewDelegate>
  : public <PDFOffScreenDelegate>
  : public <RDVLayoutDelegate>
  : public <PDFJSDelegate>
  : public <UIKeyInput>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} NSUInteger `[`singleViewPageNo`](#interface_p_d_f_layout_view_1a8c85ad17562d5482d182a315ce532033) | 
`public virtual id `[`initWithFrame:`](#interface_p_d_f_layout_view_1ab832cf4bae0bc31d5495f8c71cd26c34)`(CGRect frame)` | 
`public virtual id `[`initWithCoder:`](#interface_p_d_f_layout_view_1a7ce6ab9d4af02c0bb10cadcbf1cf9366)`(NSCoder * aDecoder)` | 
`public virtual BOOL `[`PDFOpen:doc:page_gap:canvas:`](#interface_p_d_f_layout_view_1a5bcd7d1e173593fcb8da437cd1884195)`(`[`RDPDFDoc`](RDPDFDoc)` *,int,`[`RDPDFCanvas`](RDPDFCanvas)` *,id< ``PDFLayoutDelegate`` > del)` | 
`public virtual void `[`PDFClose`](#interface_p_d_f_layout_view_1afa98fd183e8c8ec203903329e8f0e22d)`()` | 
`public virtual int `[`PDFGetVMode`](#interface_p_d_f_layout_view_1a633a8908cb5f7d4c05fb49242bbce81f)`()` | 
`public virtual void `[`PDFSetVMode:`](#interface_p_d_f_layout_view_1afd52056cb0e6785b902a30808453f240)`(int vmode)` | 
`public virtual void `[`PDFSaveView`](#interface_p_d_f_layout_view_1a74aa267350b1fd32defe1ba11aa8eba4)`()` | 
`public virtual void `[`PDFRestoreView`](#interface_p_d_f_layout_view_1a27d5765be20a21a993311d4747b56ae0)`()` | 
`public virtual bool `[`vFindStart:pat:match_case:`](#interface_p_d_f_layout_view_1a18f2b74b73d3d315bf4e23912ac5a132)`(NSString *,bool,bool whole_word)` | 
`public virtual void `[`vFind:`](#interface_p_d_f_layout_view_1a633caf5ba783e4601425fd2fc7d27739)`(int dir)` | 
`public virtual void `[`vFindEnd`](#interface_p_d_f_layout_view_1a4c87ae4f31d9a23eaadb0981b1231bab)`()` | 
`public virtual void `[`vSelStart`](#interface_p_d_f_layout_view_1ac95f39e26f31108bdf68a78bab4c6760)`()` | 
`public virtual NSString * `[`vSelGetText`](#interface_p_d_f_layout_view_1ad2128085e9d7ed894a5cd718d35b592a)`()` | 
`public virtual BOOL `[`vSelMarkup:`](#interface_p_d_f_layout_view_1aeea079cb82e7dc176531c4630ea068a7)`(int type)` | 
`public virtual BOOL `[`vSelRemove`](#interface_p_d_f_layout_view_1aa2a8491181bdaa4866ee9e6f034d77fd)`()` | 
`public virtual void `[`vSelEnd`](#interface_p_d_f_layout_view_1a7e481ca6a79b4aa1c82026fe46867d3a)`()` | 
`public virtual bool `[`vNoteStart`](#interface_p_d_f_layout_view_1a1d498ef4a5402827bc5b3c273acdc41e)`()` | 
`public virtual void `[`vNoteEnd`](#interface_p_d_f_layout_view_1a14f3efe69148891a6dbfedb2a06095f4)`()` | 
`public virtual void `[`vNoteCancel`](#interface_p_d_f_layout_view_1a0ec789cfbf923227f63a54df0631c0ac)`()` | 
`public virtual bool `[`vInkStart`](#interface_p_d_f_layout_view_1acf86abbbcf26cc0dba2a1860c41c2b32)`()` | 
`public virtual void `[`vInkCancel`](#interface_p_d_f_layout_view_1a8ffff42906c033bab862d7328df9b26a)`()` | 
`public virtual void `[`vInkEnd`](#interface_p_d_f_layout_view_1ab25f06ce15a86d4ec598c57b84260105)`()` | 
`public virtual bool `[`vPolygonStart`](#interface_p_d_f_layout_view_1a1f680d836661d0fa91f1996cdb9d915a)`()` | 
`public virtual void `[`vPolygonCancel`](#interface_p_d_f_layout_view_1acdbb6aaf9609ebca045164c8f37dd24e)`()` | 
`public virtual void `[`vPolygonEnd`](#interface_p_d_f_layout_view_1ab94ce36e95f95cbdc8b51c75f6ea7e55)`()` | 
`public virtual bool `[`vPolylineStart`](#interface_p_d_f_layout_view_1ac6a722cc9097c43f9b094e574696ca5c)`()` | 
`public virtual void `[`vPolylineCancel`](#interface_p_d_f_layout_view_1a0584b7222f1e6b9051cbd39fb9aa5c34)`()` | 
`public virtual void `[`vPolylineEnd`](#interface_p_d_f_layout_view_1a73a208c2ec160db28e52e3ba113cfab0)`()` | 
`public virtual bool `[`vLineStart`](#interface_p_d_f_layout_view_1a4fa03e8abc38c426470d30709aacd525)`()` | 
`public virtual void `[`vLineCancel`](#interface_p_d_f_layout_view_1a3665b0a31477262c42e879444a6b7554)`()` | 
`public virtual void `[`vLineEnd`](#interface_p_d_f_layout_view_1ab19d10618d175ae192475ec074932464)`()` | 
`public virtual bool `[`vRectStart`](#interface_p_d_f_layout_view_1a3fe2a26f9fa9fafd62716bcedda4d8e1)`()` | 
`public virtual void `[`vRectCancel`](#interface_p_d_f_layout_view_1a43c8190c9c52dcaaa517cddd3b3b10f8)`()` | 
`public virtual void `[`vRectEnd`](#interface_p_d_f_layout_view_1a277c8f6b14942f43e1aa3598ced84c7d)`()` | 
`public virtual bool `[`vEllipseStart`](#interface_p_d_f_layout_view_1ac0c3453f7284308ed2fc7f130e8cfbdd)`()` | 
`public virtual void `[`vEllipseCancel`](#interface_p_d_f_layout_view_1a087f48bd67671f84e61c65be05b2bc7b)`()` | 
`public virtual void `[`vEllipseEnd`](#interface_p_d_f_layout_view_1ab07b9c0105dd8496d8fe5be7a90a17ed)`()` | 
`public virtual BOOL `[`vImageStart`](#interface_p_d_f_layout_view_1aef2b5466683fa1b5159ab508fa323735)`()` | 
`public virtual void `[`vImageCancel`](#interface_p_d_f_layout_view_1a943b276772d856ee8363222e81a69ed9)`()` | 
`public virtual void `[`vImageEnd`](#interface_p_d_f_layout_view_1a0c1436527f4378af2355111f3e974057)`()` | 
`public virtual BOOL `[`useTempImage`](#interface_p_d_f_layout_view_1a132a8a318bbd3c87944f490b3a43aeca)`()` | 
`public virtual bool `[`vEditboxStart`](#interface_p_d_f_layout_view_1a29fe9c1363860389160aba7ad4234812)`()` | 
`public virtual void `[`vEditboxCancel`](#interface_p_d_f_layout_view_1aa22e18e75b2bab2f5852b0c94eb88dd3)`()` | 
`public virtual void `[`vEditboxEnd`](#interface_p_d_f_layout_view_1a2cfe6f5f13767a6d66f7198f442d77d9)`()` | 
`public virtual void `[`vEditStart`](#interface_p_d_f_layout_view_1a7286bc695acdacf6319dc8b095d9fab0)`()` | 
`public virtual void `[`vEditCancel`](#interface_p_d_f_layout_view_1af58c0dd497f49d38d3bd3c27231e9b22)`()` | 
`public virtual void `[`vEditEnd`](#interface_p_d_f_layout_view_1a34f8726f74b551934645cf940e85c87e)`()` | 
`public virtual void `[`vAnnotPerform`](#interface_p_d_f_layout_view_1a2a6c956f07d86e3940dd04145618f60d)`()` | 
`public virtual void `[`vAnnotRemove`](#interface_p_d_f_layout_view_1a2e59c97e1610b0dec34e7d4f7b3df6ce)`()` | 
`public virtual void `[`vAnnotEnd`](#interface_p_d_f_layout_view_1a7da2a833cf1d5cb229623dea4768f5f5)`()` | 
`public virtual void `[`removeAnnot:`](#interface_p_d_f_layout_view_1afffbb5b8e524645f2da397941b8ee3b5)`(`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` | 
`public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`vGetTextAnnot:x:`](#interface_p_d_f_layout_view_1aa1ca8ae8cb15412118f846452ab58b02)`(int,int y)` | 
`public virtual void `[`vAddTextAnnot:x:y:text:`](#interface_p_d_f_layout_view_1a2da6a997230a45ef494c1151b4b993fd)`(int,int,NSString *,NSString * subject)` | 
`public virtual void `[`vGetPos:`](#interface_p_d_f_layout_view_1a0249d4f1a055bf9dc9c93c4328cd3037)`(RDVPos * pos)` | 
`public virtual void `[`vGetPos:x:y:`](#interface_p_d_f_layout_view_1ab743284982ca68495cffae297f019f62)`(RDVPos * pos,int x,int y)` | 
`public virtual void `[`vGoto:`](#interface_p_d_f_layout_view_1af4e285c431005411275ee7b4f3b88f1f)`(int pageno)` | 
`public virtual void `[`vUndo`](#interface_p_d_f_layout_view_1a72119d52688744a959616fdfa5d995d5)`()` | 
`public virtual void `[`vRedo`](#interface_p_d_f_layout_view_1a7d8dbe7d26579129bbea9e2efba0dfcc)`()` | 
`public virtual void `[`vClearOP`](#interface_p_d_f_layout_view_1a01b9693f91041a1bd72e5133283ab0df)`()` | 
`public virtual int `[`vGetCurrentPage`](#interface_p_d_f_layout_view_1ab33372ff15f8c04133d3e32979d37b2b)`()` | 
`public virtual void `[`PDFSetGBColor:`](#interface_p_d_f_layout_view_1a0fbe22592cb0f2ca65e1451ac630d652)`(int color)` | 
`public virtual void `[`setFirstPageCover:`](#interface_p_d_f_layout_view_1ade17b0aeefaa2b152a4c7c5d63f4df27)`(BOOL cover)` | 
`public virtual void `[`setDoubleTapZoomMode:`](#interface_p_d_f_layout_view_1adb9f24cd924d8af190cb3399ab0127bd)`(int mode)` | 
`public virtual void `[`vUpdateAnnotPage`](#interface_p_d_f_layout_view_1ac05bf1a520af0da700baf818ee971dbe)`()` | 
`public virtual void `[`vUpdatePage:`](#interface_p_d_f_layout_view_1a9ce679949ac82681730e4e5945e3a020)`(int pageno)` | 
`public virtual void `[`vUpdateRange`](#interface_p_d_f_layout_view_1abc371152b2307acb49c786c1e4173d03)`()` | 
`public virtual CGFloat `[`vGetScale`](#interface_p_d_f_layout_view_1a4c47578af66781edf6d579553844ea64)`()` | 
`public virtual CGFloat `[`vGetPixSize`](#interface_p_d_f_layout_view_1a6068219e58833d83ec4e49191f251412)`()` | 
`public virtual BOOL `[`isModified`](#interface_p_d_f_layout_view_1a44b37669eff11a045ca974289af3b389)`()` | 
`public virtual void `[`setModified:force:`](#interface_p_d_f_layout_view_1ada9693008b00d5bf3a7bda83434bdca1)`(BOOL modified,BOOL force)` | 
`public virtual BOOL `[`PDFSignField:vp:`](#interface_p_d_f_layout_view_1ae3bc14c5166bed20d5bbe302143ea4fd)`(RDVPage *,`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` | 
`public virtual BOOL `[`saveImageFromAnnotAtIndex:atPage:savePath:size:`](#interface_p_d_f_layout_view_1ae6064ac5e445b933c72bd137a4791378)`(int index,int pageno,NSString * path,CGSize size)` | 
`public virtual NSString * `[`getImageFromAnnot:`](#interface_p_d_f_layout_view_1aea96cdbfa2f7085fdad0df3bdba20493)`(`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` | 
`public virtual NSString * `[`emptyImageFromAnnot:`](#interface_p_d_f_layout_view_1a6dbb7553a43325208d4ba8a248b6915b)`(`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` | 
`public virtual NSString * `[`emptyAnnotWithSize:`](#interface_p_d_f_layout_view_1ab57fdbc747a391337e84887f420c3176)`(CGSize size)` | 
`public virtual BOOL `[`addAttachmentFromPath:`](#interface_p_d_f_layout_view_1aa07d9a757059e5e49047ff6e9733a507)`(NSString * path)` | 
`public virtual BOOL `[`canSaveDocument`](#interface_p_d_f_layout_view_1a1442ae273b5e5a94e54247105b565f16)`()` | 
`public virtual void `[`setReadOnly:`](#interface_p_d_f_layout_view_1ad2e616c4516ca3543ae3d17df3b634d9)`(BOOL enabled)` | 
`public virtual NSString * `[`getImageFromRect:top:right:left:bottom:`](#interface_p_d_f_layout_view_1a7432eaf57247450b352f4633f493a3dd)`(int,int,int,int,int pageNum)` | 
`public virtual PDF_RECT `[`pdfRectFromScreenRect:`](#interface_p_d_f_layout_view_1a7009d7ea5893e5ec577849e55bef4a8d)`(CGRect screenRect)` | 
`public virtual RDVFinder * `[`getView`](#interface_p_d_f_layout_view_1af372d16ae5e9afaa472a6a2d51eb0a17)`()` | 
`public virtual void `[`pageRotationRefreshContentSize`](#interface_p_d_f_layout_view_1a7902cf215f948f12e7e07395e119b7c5)`()` | 
`protected `[`RDPDFDoc`](RDPDFDoc)` * `[`m_doc`](#interface_p_d_f_layout_view_1a2c0b889b802d13398d6ff72d295cc2e6) | 
`protected RDVLayout * `[`m_layout`](#interface_p_d_f_layout_view_1a6879646a0d44f04b8f8f65eaf680e616) | 
`protected NSTimer * `[`m_timer`](#interface_p_d_f_layout_view_1a155c41b75c17067dc75a00e01fea856a) | 
`protected enum `[`LAYOUT_STATUS`](#interface_p_d_f_layout_view_1a3e2f67a5acf3528eca60fd18ece4d6f1)` `[`m_status`](#interface_p_d_f_layout_view_1a83d75ef140777b722882ae3ff3b6d560) | 
`protected float `[`m_scale_pix`](#interface_p_d_f_layout_view_1a6f5ffa23cfa68ede44fea0a3c0ecc813) | 
`protected float `[`m_zoom`](#interface_p_d_f_layout_view_1ac623f74e04092e573d6ae4661fc8131a) | 
`protected RDVPos `[`m_zoom_pos`](#interface_p_d_f_layout_view_1a6d4f5679c3bf965d4245a70f8cadd4bb) | 
`protected CGPoint `[`zoomPoint`](#interface_p_d_f_layout_view_1a31381d230527022659aa8545725240d8) | 
`protected UIView * `[`m_child`](#interface_p_d_f_layout_view_1ac26a5827fabf0677e9b30340e6c454d5) | 
`protected `[`RDPDFCanvas`](RDPDFCanvas)` * `[`m_canvas`](#interface_p_d_f_layout_view_1a08dae6f0f5ecf1777b9054dc1c045a27) | 
`protected id< ``PDFLayoutDelegate`` > `[`m_del`](#interface_p_d_f_layout_view_1a83fc0e0841ced429e7401f8f55ad585b) | 
`protected bool `[`m_modified`](#interface_p_d_f_layout_view_1ab0fce4dadf1f481ffdaa0fde31377648) | 
`protected NSTimeInterval `[`m_tstamp`](#interface_p_d_f_layout_view_1ac59a363ff7b99ee2454e92c1263bdde9) | 
`protected NSTimeInterval `[`m_tstamp_tap`](#interface_p_d_f_layout_view_1ab69f2ab6dcd2accb0c048752f0d28aad) | 
`protected float `[`m_tx`](#interface_p_d_f_layout_view_1aa529b6e211885d8cb35922fd7a7e278e) | 
`protected float `[`m_ty`](#interface_p_d_f_layout_view_1a5d5f696f8a52ba8bebc4018276499145) | 
`protected float `[`m_px`](#interface_p_d_f_layout_view_1a9f295b691bf5bf86287f3ffb4408f3a7) | 
`protected float `[`m_py`](#interface_p_d_f_layout_view_1a8a5883d04adff5bb75c05880d142c56a) | 
`protected int `[`m_page_gap`](#interface_p_d_f_layout_view_1a2e6fa6d44645040de22b20b7e3b4af01) | 
`protected int `[`m_w`](#interface_p_d_f_layout_view_1ad57feb9f8fdb6b4372efeac8b8f39b55) | 
`protected int `[`m_h`](#interface_p_d_f_layout_view_1ababc86cd799c93a57d83277a575fe13c) | 
`protected int `[`m_cur_page`](#interface_p_d_f_layout_view_1a10c42f038e7f06229c2898c0f057c051) | 
`protected RDVSel * `[`m_sel`](#interface_p_d_f_layout_view_1a54862b62bb724cebb9540c28d0318fbf) | 
`protected RDVPos `[`m_sel_pos`](#interface_p_d_f_layout_view_1a9c7d9c79b39fc55ef99ecb942c1eecd7) | 
`protected `[`RDPDFInk`](RDPDFInk)` * `[`m_ink`](#interface_p_d_f_layout_view_1a058ddd6622898f1e255c00ad18ab3e10) | 
`protected `[`RDPDFPath`](RDPDFPath)` * `[`m_polygon`](#interface_p_d_f_layout_view_1adc215d07f2c643b2d80b366ecc717d51) | 
`protected int `[`m_annot_idx`](#interface_p_d_f_layout_view_1a123740c4f5e6578cbd5f0475e2ca22cb) | 
`protected `[`RDPDFAnnot`](RDPDFAnnot)` * `[`m_annot`](#interface_p_d_f_layout_view_1aace0edb9ea0c1cf0d563cf1ad7240659) | 
`protected RDVPos `[`m_annot_pos`](#interface_p_d_f_layout_view_1ad4da06632e546987dc8e885ecaf21125) | 
`protected PDF_RECT `[`m_annot_rect`](#interface_p_d_f_layout_view_1afa8b6ec315617177e438aaa890bba60a) | 
`protected PDF_RECT `[`m_annot_rect0`](#interface_p_d_f_layout_view_1a26e8e19562acd1563fdddb63e4c91ffd) | 
`protected int `[`m_note_cur`](#interface_p_d_f_layout_view_1a9047378b3fdfd209e1280bf2c9495d35) | 
`protected PDF_POINT * `[`m_lines`](#interface_p_d_f_layout_view_1a3eb525c851afa8977574ea20ae27c8ff) | 
`protected int `[`m_lines_cnt`](#interface_p_d_f_layout_view_1ab14d048204f27dce042596dce47d7e24) | 
`protected int `[`m_lines_max`](#interface_p_d_f_layout_view_1aee4e9ccaa2d2c04d85952821b0c7c3b9) | 
`protected bool `[`m_lines_drawing`](#interface_p_d_f_layout_view_1af804640aeccc276690eeea34601c0845) | 
`protected PDF_POINT * `[`m_rects`](#interface_p_d_f_layout_view_1aa229a0275b3b3597544fb91a95a79abc) | 
`protected int `[`m_rects_cnt`](#interface_p_d_f_layout_view_1aa1f5bfe284de140b448f163a8ecee56b) | 
`protected int `[`m_rects_max`](#interface_p_d_f_layout_view_1acbec13c834dbdb9a0751b9c99505ca24) | 
`protected bool `[`m_rects_drawing`](#interface_p_d_f_layout_view_1a9621118a291040b2d606592c95d2be42) | 
`protected PDF_POINT * `[`m_ellipse`](#interface_p_d_f_layout_view_1aba02feb8801ca4b39e2bb07425f06f2c) | 
`protected int `[`m_ellipse_cnt`](#interface_p_d_f_layout_view_1ab0c1adb1054820fa429e2f9013f11cd0) | 
`protected int `[`m_ellipse_max`](#interface_p_d_f_layout_view_1ae163bb046cb33eab5c9aafaa7adeabab) | 
`protected bool `[`m_ellipse_drawing`](#interface_p_d_f_layout_view_1a2a4f4bbf177753c3ccbc151db8140d30) | 
`protected BOOL `[`readOnlyEnabled`](#interface_p_d_f_layout_view_1a9a9adc644fffcc42e47ac804e14cf1eb) | 
`protected UIImage * `[`m_aimg`](#interface_p_d_f_layout_view_1ac34717306cc61808804cbacce480102d) | 
`protected `[`RDPDFDocImage`](RDPDFDocImage)` * `[`m_dimg`](#interface_p_d_f_layout_view_1a48d32747030c9e4aede5abcae5627dab) | 
`protected BOOL `[`isResizing`](#interface_p_d_f_layout_view_1a92776549a3b4b1c0695eeac86e0857e0) | 
`protected BOOL `[`isRotating`](#interface_p_d_f_layout_view_1ac271ddcccbf6038d1bb7c0ee22f1581c) | 
`protected BOOL `[`coverPage`](#interface_p_d_f_layout_view_1a72dff4ea3019f4e097338f685905000a) | 
`protected BOOL `[`m_edit_mode`](#interface_p_d_f_layout_view_1a8b9bff48b2cbcb7c01b38c9e50aece6a) | 
`protected BOOL `[`isDecelerating`](#interface_p_d_f_layout_view_1afad55d8c53cdcefdd39d71210d9719d9) | 
`protected BOOL `[`isAnimating`](#interface_p_d_f_layout_view_1ad9b12da3b209950e56f3e6c3df646f6a) | 
`protected BOOL `[`singlePage`](#interface_p_d_f_layout_view_1a3f7681500ade5c02a246713b99de9171) | 
`protected BOOL `[`doublePage`](#interface_p_d_f_layout_view_1a84f1c821c15b7044ae60c71631e493c0) | 
`protected BOOL `[`firstPageSingle`](#interface_p_d_f_layout_view_1a3049552c653018d02aa46859b13fc0e5) | 
`protected CGPoint `[`touchBeginPoint`](#interface_p_d_f_layout_view_1acb2cfc0e152064542d20329b427ae496) | 
`protected CGPoint `[`touchPoint`](#interface_p_d_f_layout_view_1aba178d4cc82fcc750fe399a27c444c97) | 
`protected CGPoint `[`touchEndPoint`](#interface_p_d_f_layout_view_1acebcbd0b76d5fb5a4b3743afa668e8a4) | 
`protected CGPoint `[`animatePoint`](#interface_p_d_f_layout_view_1a60e329f6bdb3fa9a5a73b4a3b5f1b1fe) | 
`protected NSTimeInterval `[`m_doubleTapTime`](#interface_p_d_f_layout_view_1a1e04814b5cffd53ca21e462ff140c5b8) | 
`protected int `[`m_doubleTapCount`](#interface_p_d_f_layout_view_1a70164b4734b1851fb2098e9fd224093f) | 
`protected NSDate * `[`touchBeginTime`](#interface_p_d_f_layout_view_1a6ddb5322cb537daf32e387f63e671480) | 
`protected NSDate * `[`touchEndTime`](#interface_p_d_f_layout_view_1a5f7c8a4d2466699612e43ba25e0d77b6) | 
`protected int `[`begin_touch_page`](#interface_p_d_f_layout_view_1a8bec4d10a9b994ab1709ed65d789def0) | 
`protected int `[`doubleTapZoomMode`](#interface_p_d_f_layout_view_1a424f31acab89504bd11b6fa324e6bff4) | 
`protected int `[`readerBackgroundColor`](#interface_p_d_f_layout_view_1a296dc9c3af9a68020488d78992bd73e0) | 
`protected `[`RDPDFPage`](RDPDFPage)` * `[`tappedPage`](#interface_p_d_f_layout_view_1a214b9a1c4176bb2dfbdd0e0f0ccf909a) | 
`protected PDF_RECT `[`m_edit_caret_rect`](#interface_p_d_f_layout_view_1a0ea2d208bfc552ac29fcc25f9b809385) | 
`protected int `[`m_edit_caret_sta`](#interface_p_d_f_layout_view_1a1cf90836d1117d59e443490d2face76c) | 
`protected long long `[`m_edit_pos0`](#interface_p_d_f_layout_view_1a56657723747fc39c89907a0f16c87dc3) | 
`protected long long `[`m_edit_pos1`](#interface_p_d_f_layout_view_1a302d3d78fce53015fe1b1d34be315762) | 
`protected `[`RDPDFEditNode`](RDPDFEditNode)` * `[`m_edit_node`](#interface_p_d_f_layout_view_1a14523f29b4d376b1f70f8a883c94cf9b) | 
`protected NSTimer * `[`m_edit_timer`](#interface_p_d_f_layout_view_1a3d8ff77155fabb94b073736f952859c5) | 

## Members

#### `{property} NSUInteger `[`singleViewPageNo`](#interface_p_d_f_layout_view_1a8c85ad17562d5482d182a315ce532033) {#interface_p_d_f_layout_view_1a8c85ad17562d5482d182a315ce532033}

#### `public virtual id `[`initWithFrame:`](#interface_p_d_f_layout_view_1ab832cf4bae0bc31d5495f8c71cd26c34)`(CGRect frame)` {#interface_p_d_f_layout_view_1ab832cf4bae0bc31d5495f8c71cd26c34}

#### `public virtual id `[`initWithCoder:`](#interface_p_d_f_layout_view_1a7ce6ab9d4af02c0bb10cadcbf1cf9366)`(NSCoder * aDecoder)` {#interface_p_d_f_layout_view_1a7ce6ab9d4af02c0bb10cadcbf1cf9366}

#### `public virtual BOOL `[`PDFOpen:doc:page_gap:canvas:`](#interface_p_d_f_layout_view_1a5bcd7d1e173593fcb8da437cd1884195)`(`[`RDPDFDoc`](RDPDFDoc)` *,int,`[`RDPDFCanvas`](RDPDFCanvas)` *,id< ``PDFLayoutDelegate`` > del)` {#interface_p_d_f_layout_view_1a5bcd7d1e173593fcb8da437cd1884195}

#### `public virtual void `[`PDFClose`](#interface_p_d_f_layout_view_1afa98fd183e8c8ec203903329e8f0e22d)`()` {#interface_p_d_f_layout_view_1afa98fd183e8c8ec203903329e8f0e22d}

#### `public virtual int `[`PDFGetVMode`](#interface_p_d_f_layout_view_1a633a8908cb5f7d4c05fb49242bbce81f)`()` {#interface_p_d_f_layout_view_1a633a8908cb5f7d4c05fb49242bbce81f}

#### `public virtual void `[`PDFSetVMode:`](#interface_p_d_f_layout_view_1afd52056cb0e6785b902a30808453f240)`(int vmode)` {#interface_p_d_f_layout_view_1afd52056cb0e6785b902a30808453f240}

#### `public virtual void `[`PDFSaveView`](#interface_p_d_f_layout_view_1a74aa267350b1fd32defe1ba11aa8eba4)`()` {#interface_p_d_f_layout_view_1a74aa267350b1fd32defe1ba11aa8eba4}

#### `public virtual void `[`PDFRestoreView`](#interface_p_d_f_layout_view_1a27d5765be20a21a993311d4747b56ae0)`()` {#interface_p_d_f_layout_view_1a27d5765be20a21a993311d4747b56ae0}

#### `public virtual bool `[`vFindStart:pat:match_case:`](#interface_p_d_f_layout_view_1a18f2b74b73d3d315bf4e23912ac5a132)`(NSString *,bool,bool whole_word)` {#interface_p_d_f_layout_view_1a18f2b74b73d3d315bf4e23912ac5a132}

#### `public virtual void `[`vFind:`](#interface_p_d_f_layout_view_1a633caf5ba783e4601425fd2fc7d27739)`(int dir)` {#interface_p_d_f_layout_view_1a633caf5ba783e4601425fd2fc7d27739}

#### `public virtual void `[`vFindEnd`](#interface_p_d_f_layout_view_1a4c87ae4f31d9a23eaadb0981b1231bab)`()` {#interface_p_d_f_layout_view_1a4c87ae4f31d9a23eaadb0981b1231bab}

#### `public virtual void `[`vSelStart`](#interface_p_d_f_layout_view_1ac95f39e26f31108bdf68a78bab4c6760)`()` {#interface_p_d_f_layout_view_1ac95f39e26f31108bdf68a78bab4c6760}

#### `public virtual NSString * `[`vSelGetText`](#interface_p_d_f_layout_view_1ad2128085e9d7ed894a5cd718d35b592a)`()` {#interface_p_d_f_layout_view_1ad2128085e9d7ed894a5cd718d35b592a}

#### `public virtual BOOL `[`vSelMarkup:`](#interface_p_d_f_layout_view_1aeea079cb82e7dc176531c4630ea068a7)`(int type)` {#interface_p_d_f_layout_view_1aeea079cb82e7dc176531c4630ea068a7}

#### `public virtual BOOL `[`vSelRemove`](#interface_p_d_f_layout_view_1aa2a8491181bdaa4866ee9e6f034d77fd)`()` {#interface_p_d_f_layout_view_1aa2a8491181bdaa4866ee9e6f034d77fd}

#### `public virtual void `[`vSelEnd`](#interface_p_d_f_layout_view_1a7e481ca6a79b4aa1c82026fe46867d3a)`()` {#interface_p_d_f_layout_view_1a7e481ca6a79b4aa1c82026fe46867d3a}

#### `public virtual bool `[`vNoteStart`](#interface_p_d_f_layout_view_1a1d498ef4a5402827bc5b3c273acdc41e)`()` {#interface_p_d_f_layout_view_1a1d498ef4a5402827bc5b3c273acdc41e}

#### `public virtual void `[`vNoteEnd`](#interface_p_d_f_layout_view_1a14f3efe69148891a6dbfedb2a06095f4)`()` {#interface_p_d_f_layout_view_1a14f3efe69148891a6dbfedb2a06095f4}

#### `public virtual void `[`vNoteCancel`](#interface_p_d_f_layout_view_1a0ec789cfbf923227f63a54df0631c0ac)`()` {#interface_p_d_f_layout_view_1a0ec789cfbf923227f63a54df0631c0ac}

#### `public virtual bool `[`vInkStart`](#interface_p_d_f_layout_view_1acf86abbbcf26cc0dba2a1860c41c2b32)`()` {#interface_p_d_f_layout_view_1acf86abbbcf26cc0dba2a1860c41c2b32}

#### `public virtual void `[`vInkCancel`](#interface_p_d_f_layout_view_1a8ffff42906c033bab862d7328df9b26a)`()` {#interface_p_d_f_layout_view_1a8ffff42906c033bab862d7328df9b26a}

#### `public virtual void `[`vInkEnd`](#interface_p_d_f_layout_view_1ab25f06ce15a86d4ec598c57b84260105)`()` {#interface_p_d_f_layout_view_1ab25f06ce15a86d4ec598c57b84260105}

#### `public virtual bool `[`vPolygonStart`](#interface_p_d_f_layout_view_1a1f680d836661d0fa91f1996cdb9d915a)`()` {#interface_p_d_f_layout_view_1a1f680d836661d0fa91f1996cdb9d915a}

#### `public virtual void `[`vPolygonCancel`](#interface_p_d_f_layout_view_1acdbb6aaf9609ebca045164c8f37dd24e)`()` {#interface_p_d_f_layout_view_1acdbb6aaf9609ebca045164c8f37dd24e}

#### `public virtual void `[`vPolygonEnd`](#interface_p_d_f_layout_view_1ab94ce36e95f95cbdc8b51c75f6ea7e55)`()` {#interface_p_d_f_layout_view_1ab94ce36e95f95cbdc8b51c75f6ea7e55}

#### `public virtual bool `[`vPolylineStart`](#interface_p_d_f_layout_view_1ac6a722cc9097c43f9b094e574696ca5c)`()` {#interface_p_d_f_layout_view_1ac6a722cc9097c43f9b094e574696ca5c}

#### `public virtual void `[`vPolylineCancel`](#interface_p_d_f_layout_view_1a0584b7222f1e6b9051cbd39fb9aa5c34)`()` {#interface_p_d_f_layout_view_1a0584b7222f1e6b9051cbd39fb9aa5c34}

#### `public virtual void `[`vPolylineEnd`](#interface_p_d_f_layout_view_1a73a208c2ec160db28e52e3ba113cfab0)`()` {#interface_p_d_f_layout_view_1a73a208c2ec160db28e52e3ba113cfab0}

#### `public virtual bool `[`vLineStart`](#interface_p_d_f_layout_view_1a4fa03e8abc38c426470d30709aacd525)`()` {#interface_p_d_f_layout_view_1a4fa03e8abc38c426470d30709aacd525}

#### `public virtual void `[`vLineCancel`](#interface_p_d_f_layout_view_1a3665b0a31477262c42e879444a6b7554)`()` {#interface_p_d_f_layout_view_1a3665b0a31477262c42e879444a6b7554}

#### `public virtual void `[`vLineEnd`](#interface_p_d_f_layout_view_1ab19d10618d175ae192475ec074932464)`()` {#interface_p_d_f_layout_view_1ab19d10618d175ae192475ec074932464}

#### `public virtual bool `[`vRectStart`](#interface_p_d_f_layout_view_1a3fe2a26f9fa9fafd62716bcedda4d8e1)`()` {#interface_p_d_f_layout_view_1a3fe2a26f9fa9fafd62716bcedda4d8e1}

#### `public virtual void `[`vRectCancel`](#interface_p_d_f_layout_view_1a43c8190c9c52dcaaa517cddd3b3b10f8)`()` {#interface_p_d_f_layout_view_1a43c8190c9c52dcaaa517cddd3b3b10f8}

#### `public virtual void `[`vRectEnd`](#interface_p_d_f_layout_view_1a277c8f6b14942f43e1aa3598ced84c7d)`()` {#interface_p_d_f_layout_view_1a277c8f6b14942f43e1aa3598ced84c7d}

#### `public virtual bool `[`vEllipseStart`](#interface_p_d_f_layout_view_1ac0c3453f7284308ed2fc7f130e8cfbdd)`()` {#interface_p_d_f_layout_view_1ac0c3453f7284308ed2fc7f130e8cfbdd}

#### `public virtual void `[`vEllipseCancel`](#interface_p_d_f_layout_view_1a087f48bd67671f84e61c65be05b2bc7b)`()` {#interface_p_d_f_layout_view_1a087f48bd67671f84e61c65be05b2bc7b}

#### `public virtual void `[`vEllipseEnd`](#interface_p_d_f_layout_view_1ab07b9c0105dd8496d8fe5be7a90a17ed)`()` {#interface_p_d_f_layout_view_1ab07b9c0105dd8496d8fe5be7a90a17ed}

#### `public virtual BOOL `[`vImageStart`](#interface_p_d_f_layout_view_1aef2b5466683fa1b5159ab508fa323735)`()` {#interface_p_d_f_layout_view_1aef2b5466683fa1b5159ab508fa323735}

#### `public virtual void `[`vImageCancel`](#interface_p_d_f_layout_view_1a943b276772d856ee8363222e81a69ed9)`()` {#interface_p_d_f_layout_view_1a943b276772d856ee8363222e81a69ed9}

#### `public virtual void `[`vImageEnd`](#interface_p_d_f_layout_view_1a0c1436527f4378af2355111f3e974057)`()` {#interface_p_d_f_layout_view_1a0c1436527f4378af2355111f3e974057}

#### `public virtual BOOL `[`useTempImage`](#interface_p_d_f_layout_view_1a132a8a318bbd3c87944f490b3a43aeca)`()` {#interface_p_d_f_layout_view_1a132a8a318bbd3c87944f490b3a43aeca}

#### `public virtual bool `[`vEditboxStart`](#interface_p_d_f_layout_view_1a29fe9c1363860389160aba7ad4234812)`()` {#interface_p_d_f_layout_view_1a29fe9c1363860389160aba7ad4234812}

#### `public virtual void `[`vEditboxCancel`](#interface_p_d_f_layout_view_1aa22e18e75b2bab2f5852b0c94eb88dd3)`()` {#interface_p_d_f_layout_view_1aa22e18e75b2bab2f5852b0c94eb88dd3}

#### `public virtual void `[`vEditboxEnd`](#interface_p_d_f_layout_view_1a2cfe6f5f13767a6d66f7198f442d77d9)`()` {#interface_p_d_f_layout_view_1a2cfe6f5f13767a6d66f7198f442d77d9}

#### `public virtual void `[`vEditStart`](#interface_p_d_f_layout_view_1a7286bc695acdacf6319dc8b095d9fab0)`()` {#interface_p_d_f_layout_view_1a7286bc695acdacf6319dc8b095d9fab0}

#### `public virtual void `[`vEditCancel`](#interface_p_d_f_layout_view_1af58c0dd497f49d38d3bd3c27231e9b22)`()` {#interface_p_d_f_layout_view_1af58c0dd497f49d38d3bd3c27231e9b22}

#### `public virtual void `[`vEditEnd`](#interface_p_d_f_layout_view_1a34f8726f74b551934645cf940e85c87e)`()` {#interface_p_d_f_layout_view_1a34f8726f74b551934645cf940e85c87e}

#### `public virtual void `[`vAnnotPerform`](#interface_p_d_f_layout_view_1a2a6c956f07d86e3940dd04145618f60d)`()` {#interface_p_d_f_layout_view_1a2a6c956f07d86e3940dd04145618f60d}

#### `public virtual void `[`vAnnotRemove`](#interface_p_d_f_layout_view_1a2e59c97e1610b0dec34e7d4f7b3df6ce)`()` {#interface_p_d_f_layout_view_1a2e59c97e1610b0dec34e7d4f7b3df6ce}

#### `public virtual void `[`vAnnotEnd`](#interface_p_d_f_layout_view_1a7da2a833cf1d5cb229623dea4768f5f5)`()` {#interface_p_d_f_layout_view_1a7da2a833cf1d5cb229623dea4768f5f5}

#### `public virtual void `[`removeAnnot:`](#interface_p_d_f_layout_view_1afffbb5b8e524645f2da397941b8ee3b5)`(`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` {#interface_p_d_f_layout_view_1afffbb5b8e524645f2da397941b8ee3b5}

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot)` * `[`vGetTextAnnot:x:`](#interface_p_d_f_layout_view_1aa1ca8ae8cb15412118f846452ab58b02)`(int,int y)` {#interface_p_d_f_layout_view_1aa1ca8ae8cb15412118f846452ab58b02}

#### `public virtual void `[`vAddTextAnnot:x:y:text:`](#interface_p_d_f_layout_view_1a2da6a997230a45ef494c1151b4b993fd)`(int,int,NSString *,NSString * subject)` {#interface_p_d_f_layout_view_1a2da6a997230a45ef494c1151b4b993fd}

#### `public virtual void `[`vGetPos:`](#interface_p_d_f_layout_view_1a0249d4f1a055bf9dc9c93c4328cd3037)`(RDVPos * pos)` {#interface_p_d_f_layout_view_1a0249d4f1a055bf9dc9c93c4328cd3037}

#### `public virtual void `[`vGetPos:x:y:`](#interface_p_d_f_layout_view_1ab743284982ca68495cffae297f019f62)`(RDVPos * pos,int x,int y)` {#interface_p_d_f_layout_view_1ab743284982ca68495cffae297f019f62}

#### `public virtual void `[`vGoto:`](#interface_p_d_f_layout_view_1af4e285c431005411275ee7b4f3b88f1f)`(int pageno)` {#interface_p_d_f_layout_view_1af4e285c431005411275ee7b4f3b88f1f}

#### `public virtual void `[`vUndo`](#interface_p_d_f_layout_view_1a72119d52688744a959616fdfa5d995d5)`()` {#interface_p_d_f_layout_view_1a72119d52688744a959616fdfa5d995d5}

#### `public virtual void `[`vRedo`](#interface_p_d_f_layout_view_1a7d8dbe7d26579129bbea9e2efba0dfcc)`()` {#interface_p_d_f_layout_view_1a7d8dbe7d26579129bbea9e2efba0dfcc}

#### `public virtual void `[`vClearOP`](#interface_p_d_f_layout_view_1a01b9693f91041a1bd72e5133283ab0df)`()` {#interface_p_d_f_layout_view_1a01b9693f91041a1bd72e5133283ab0df}

#### `public virtual int `[`vGetCurrentPage`](#interface_p_d_f_layout_view_1ab33372ff15f8c04133d3e32979d37b2b)`()` {#interface_p_d_f_layout_view_1ab33372ff15f8c04133d3e32979d37b2b}

#### `public virtual void `[`PDFSetGBColor:`](#interface_p_d_f_layout_view_1a0fbe22592cb0f2ca65e1451ac630d652)`(int color)` {#interface_p_d_f_layout_view_1a0fbe22592cb0f2ca65e1451ac630d652}

#### `public virtual void `[`setFirstPageCover:`](#interface_p_d_f_layout_view_1ade17b0aeefaa2b152a4c7c5d63f4df27)`(BOOL cover)` {#interface_p_d_f_layout_view_1ade17b0aeefaa2b152a4c7c5d63f4df27}

#### `public virtual void `[`setDoubleTapZoomMode:`](#interface_p_d_f_layout_view_1adb9f24cd924d8af190cb3399ab0127bd)`(int mode)` {#interface_p_d_f_layout_view_1adb9f24cd924d8af190cb3399ab0127bd}

#### `public virtual void `[`vUpdateAnnotPage`](#interface_p_d_f_layout_view_1ac05bf1a520af0da700baf818ee971dbe)`()` {#interface_p_d_f_layout_view_1ac05bf1a520af0da700baf818ee971dbe}

#### `public virtual void `[`vUpdatePage:`](#interface_p_d_f_layout_view_1a9ce679949ac82681730e4e5945e3a020)`(int pageno)` {#interface_p_d_f_layout_view_1a9ce679949ac82681730e4e5945e3a020}

#### `public virtual void `[`vUpdateRange`](#interface_p_d_f_layout_view_1abc371152b2307acb49c786c1e4173d03)`()` {#interface_p_d_f_layout_view_1abc371152b2307acb49c786c1e4173d03}

#### `public virtual CGFloat `[`vGetScale`](#interface_p_d_f_layout_view_1a4c47578af66781edf6d579553844ea64)`()` {#interface_p_d_f_layout_view_1a4c47578af66781edf6d579553844ea64}

#### `public virtual CGFloat `[`vGetPixSize`](#interface_p_d_f_layout_view_1a6068219e58833d83ec4e49191f251412)`()` {#interface_p_d_f_layout_view_1a6068219e58833d83ec4e49191f251412}

#### `public virtual BOOL `[`isModified`](#interface_p_d_f_layout_view_1a44b37669eff11a045ca974289af3b389)`()` {#interface_p_d_f_layout_view_1a44b37669eff11a045ca974289af3b389}

#### `public virtual void `[`setModified:force:`](#interface_p_d_f_layout_view_1ada9693008b00d5bf3a7bda83434bdca1)`(BOOL modified,BOOL force)` {#interface_p_d_f_layout_view_1ada9693008b00d5bf3a7bda83434bdca1}

#### `public virtual BOOL `[`PDFSignField:vp:`](#interface_p_d_f_layout_view_1ae3bc14c5166bed20d5bbe302143ea4fd)`(RDVPage *,`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` {#interface_p_d_f_layout_view_1ae3bc14c5166bed20d5bbe302143ea4fd}

#### `public virtual BOOL `[`saveImageFromAnnotAtIndex:atPage:savePath:size:`](#interface_p_d_f_layout_view_1ae6064ac5e445b933c72bd137a4791378)`(int index,int pageno,NSString * path,CGSize size)` {#interface_p_d_f_layout_view_1ae6064ac5e445b933c72bd137a4791378}

#### `public virtual NSString * `[`getImageFromAnnot:`](#interface_p_d_f_layout_view_1aea96cdbfa2f7085fdad0df3bdba20493)`(`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` {#interface_p_d_f_layout_view_1aea96cdbfa2f7085fdad0df3bdba20493}

#### `public virtual NSString * `[`emptyImageFromAnnot:`](#interface_p_d_f_layout_view_1a6dbb7553a43325208d4ba8a248b6915b)`(`[`RDPDFAnnot`](RDPDFAnnot)` * annot)` {#interface_p_d_f_layout_view_1a6dbb7553a43325208d4ba8a248b6915b}

#### `public virtual NSString * `[`emptyAnnotWithSize:`](#interface_p_d_f_layout_view_1ab57fdbc747a391337e84887f420c3176)`(CGSize size)` {#interface_p_d_f_layout_view_1ab57fdbc747a391337e84887f420c3176}

#### `public virtual BOOL `[`addAttachmentFromPath:`](#interface_p_d_f_layout_view_1aa07d9a757059e5e49047ff6e9733a507)`(NSString * path)` {#interface_p_d_f_layout_view_1aa07d9a757059e5e49047ff6e9733a507}

#### `public virtual BOOL `[`canSaveDocument`](#interface_p_d_f_layout_view_1a1442ae273b5e5a94e54247105b565f16)`()` {#interface_p_d_f_layout_view_1a1442ae273b5e5a94e54247105b565f16}

#### `public virtual void `[`setReadOnly:`](#interface_p_d_f_layout_view_1ad2e616c4516ca3543ae3d17df3b634d9)`(BOOL enabled)` {#interface_p_d_f_layout_view_1ad2e616c4516ca3543ae3d17df3b634d9}

#### `public virtual NSString * `[`getImageFromRect:top:right:left:bottom:`](#interface_p_d_f_layout_view_1a7432eaf57247450b352f4633f493a3dd)`(int,int,int,int,int pageNum)` {#interface_p_d_f_layout_view_1a7432eaf57247450b352f4633f493a3dd}

#### `public virtual PDF_RECT `[`pdfRectFromScreenRect:`](#interface_p_d_f_layout_view_1a7009d7ea5893e5ec577849e55bef4a8d)`(CGRect screenRect)` {#interface_p_d_f_layout_view_1a7009d7ea5893e5ec577849e55bef4a8d}

#### `public virtual RDVFinder * `[`getView`](#interface_p_d_f_layout_view_1af372d16ae5e9afaa472a6a2d51eb0a17)`()` {#interface_p_d_f_layout_view_1af372d16ae5e9afaa472a6a2d51eb0a17}

#### `public virtual void `[`pageRotationRefreshContentSize`](#interface_p_d_f_layout_view_1a7902cf215f948f12e7e07395e119b7c5)`()` {#interface_p_d_f_layout_view_1a7902cf215f948f12e7e07395e119b7c5}

#### `protected `[`RDPDFDoc`](RDPDFDoc)` * `[`m_doc`](#interface_p_d_f_layout_view_1a2c0b889b802d13398d6ff72d295cc2e6) {#interface_p_d_f_layout_view_1a2c0b889b802d13398d6ff72d295cc2e6}

#### `protected RDVLayout * `[`m_layout`](#interface_p_d_f_layout_view_1a6879646a0d44f04b8f8f65eaf680e616) {#interface_p_d_f_layout_view_1a6879646a0d44f04b8f8f65eaf680e616}

#### `protected NSTimer * `[`m_timer`](#interface_p_d_f_layout_view_1a155c41b75c17067dc75a00e01fea856a) {#interface_p_d_f_layout_view_1a155c41b75c17067dc75a00e01fea856a}

#### `protected enum `[`LAYOUT_STATUS`](#interface_p_d_f_layout_view_1a3e2f67a5acf3528eca60fd18ece4d6f1)` `[`m_status`](#interface_p_d_f_layout_view_1a83d75ef140777b722882ae3ff3b6d560) {#interface_p_d_f_layout_view_1a83d75ef140777b722882ae3ff3b6d560}

#### `protected float `[`m_scale_pix`](#interface_p_d_f_layout_view_1a6f5ffa23cfa68ede44fea0a3c0ecc813) {#interface_p_d_f_layout_view_1a6f5ffa23cfa68ede44fea0a3c0ecc813}

#### `protected float `[`m_zoom`](#interface_p_d_f_layout_view_1ac623f74e04092e573d6ae4661fc8131a) {#interface_p_d_f_layout_view_1ac623f74e04092e573d6ae4661fc8131a}

#### `protected RDVPos `[`m_zoom_pos`](#interface_p_d_f_layout_view_1a6d4f5679c3bf965d4245a70f8cadd4bb) {#interface_p_d_f_layout_view_1a6d4f5679c3bf965d4245a70f8cadd4bb}

#### `protected CGPoint `[`zoomPoint`](#interface_p_d_f_layout_view_1a31381d230527022659aa8545725240d8) {#interface_p_d_f_layout_view_1a31381d230527022659aa8545725240d8}

#### `protected UIView * `[`m_child`](#interface_p_d_f_layout_view_1ac26a5827fabf0677e9b30340e6c454d5) {#interface_p_d_f_layout_view_1ac26a5827fabf0677e9b30340e6c454d5}

#### `protected `[`RDPDFCanvas`](RDPDFCanvas)` * `[`m_canvas`](#interface_p_d_f_layout_view_1a08dae6f0f5ecf1777b9054dc1c045a27) {#interface_p_d_f_layout_view_1a08dae6f0f5ecf1777b9054dc1c045a27}

#### `protected id< ``PDFLayoutDelegate`` > `[`m_del`](#interface_p_d_f_layout_view_1a83fc0e0841ced429e7401f8f55ad585b) {#interface_p_d_f_layout_view_1a83fc0e0841ced429e7401f8f55ad585b}

#### `protected bool `[`m_modified`](#interface_p_d_f_layout_view_1ab0fce4dadf1f481ffdaa0fde31377648) {#interface_p_d_f_layout_view_1ab0fce4dadf1f481ffdaa0fde31377648}

#### `protected NSTimeInterval `[`m_tstamp`](#interface_p_d_f_layout_view_1ac59a363ff7b99ee2454e92c1263bdde9) {#interface_p_d_f_layout_view_1ac59a363ff7b99ee2454e92c1263bdde9}

#### `protected NSTimeInterval `[`m_tstamp_tap`](#interface_p_d_f_layout_view_1ab69f2ab6dcd2accb0c048752f0d28aad) {#interface_p_d_f_layout_view_1ab69f2ab6dcd2accb0c048752f0d28aad}

#### `protected float `[`m_tx`](#interface_p_d_f_layout_view_1aa529b6e211885d8cb35922fd7a7e278e) {#interface_p_d_f_layout_view_1aa529b6e211885d8cb35922fd7a7e278e}

#### `protected float `[`m_ty`](#interface_p_d_f_layout_view_1a5d5f696f8a52ba8bebc4018276499145) {#interface_p_d_f_layout_view_1a5d5f696f8a52ba8bebc4018276499145}

#### `protected float `[`m_px`](#interface_p_d_f_layout_view_1a9f295b691bf5bf86287f3ffb4408f3a7) {#interface_p_d_f_layout_view_1a9f295b691bf5bf86287f3ffb4408f3a7}

#### `protected float `[`m_py`](#interface_p_d_f_layout_view_1a8a5883d04adff5bb75c05880d142c56a) {#interface_p_d_f_layout_view_1a8a5883d04adff5bb75c05880d142c56a}

#### `protected int `[`m_page_gap`](#interface_p_d_f_layout_view_1a2e6fa6d44645040de22b20b7e3b4af01) {#interface_p_d_f_layout_view_1a2e6fa6d44645040de22b20b7e3b4af01}

#### `protected int `[`m_w`](#interface_p_d_f_layout_view_1ad57feb9f8fdb6b4372efeac8b8f39b55) {#interface_p_d_f_layout_view_1ad57feb9f8fdb6b4372efeac8b8f39b55}

#### `protected int `[`m_h`](#interface_p_d_f_layout_view_1ababc86cd799c93a57d83277a575fe13c) {#interface_p_d_f_layout_view_1ababc86cd799c93a57d83277a575fe13c}

#### `protected int `[`m_cur_page`](#interface_p_d_f_layout_view_1a10c42f038e7f06229c2898c0f057c051) {#interface_p_d_f_layout_view_1a10c42f038e7f06229c2898c0f057c051}

#### `protected RDVSel * `[`m_sel`](#interface_p_d_f_layout_view_1a54862b62bb724cebb9540c28d0318fbf) {#interface_p_d_f_layout_view_1a54862b62bb724cebb9540c28d0318fbf}

#### `protected RDVPos `[`m_sel_pos`](#interface_p_d_f_layout_view_1a9c7d9c79b39fc55ef99ecb942c1eecd7) {#interface_p_d_f_layout_view_1a9c7d9c79b39fc55ef99ecb942c1eecd7}

#### `protected `[`RDPDFInk`](RDPDFInk)` * `[`m_ink`](#interface_p_d_f_layout_view_1a058ddd6622898f1e255c00ad18ab3e10) {#interface_p_d_f_layout_view_1a058ddd6622898f1e255c00ad18ab3e10}

#### `protected `[`RDPDFPath`](RDPDFPath)` * `[`m_polygon`](#interface_p_d_f_layout_view_1adc215d07f2c643b2d80b366ecc717d51) {#interface_p_d_f_layout_view_1adc215d07f2c643b2d80b366ecc717d51}

#### `protected int `[`m_annot_idx`](#interface_p_d_f_layout_view_1a123740c4f5e6578cbd5f0475e2ca22cb) {#interface_p_d_f_layout_view_1a123740c4f5e6578cbd5f0475e2ca22cb}

#### `protected `[`RDPDFAnnot`](RDPDFAnnot)` * `[`m_annot`](#interface_p_d_f_layout_view_1aace0edb9ea0c1cf0d563cf1ad7240659) {#interface_p_d_f_layout_view_1aace0edb9ea0c1cf0d563cf1ad7240659}

#### `protected RDVPos `[`m_annot_pos`](#interface_p_d_f_layout_view_1ad4da06632e546987dc8e885ecaf21125) {#interface_p_d_f_layout_view_1ad4da06632e546987dc8e885ecaf21125}

#### `protected PDF_RECT `[`m_annot_rect`](#interface_p_d_f_layout_view_1afa8b6ec315617177e438aaa890bba60a) {#interface_p_d_f_layout_view_1afa8b6ec315617177e438aaa890bba60a}

#### `protected PDF_RECT `[`m_annot_rect0`](#interface_p_d_f_layout_view_1a26e8e19562acd1563fdddb63e4c91ffd) {#interface_p_d_f_layout_view_1a26e8e19562acd1563fdddb63e4c91ffd}

#### `protected int `[`m_note_cur`](#interface_p_d_f_layout_view_1a9047378b3fdfd209e1280bf2c9495d35) {#interface_p_d_f_layout_view_1a9047378b3fdfd209e1280bf2c9495d35}

#### `protected PDF_POINT * `[`m_lines`](#interface_p_d_f_layout_view_1a3eb525c851afa8977574ea20ae27c8ff) {#interface_p_d_f_layout_view_1a3eb525c851afa8977574ea20ae27c8ff}

#### `protected int `[`m_lines_cnt`](#interface_p_d_f_layout_view_1ab14d048204f27dce042596dce47d7e24) {#interface_p_d_f_layout_view_1ab14d048204f27dce042596dce47d7e24}

#### `protected int `[`m_lines_max`](#interface_p_d_f_layout_view_1aee4e9ccaa2d2c04d85952821b0c7c3b9) {#interface_p_d_f_layout_view_1aee4e9ccaa2d2c04d85952821b0c7c3b9}

#### `protected bool `[`m_lines_drawing`](#interface_p_d_f_layout_view_1af804640aeccc276690eeea34601c0845) {#interface_p_d_f_layout_view_1af804640aeccc276690eeea34601c0845}

#### `protected PDF_POINT * `[`m_rects`](#interface_p_d_f_layout_view_1aa229a0275b3b3597544fb91a95a79abc) {#interface_p_d_f_layout_view_1aa229a0275b3b3597544fb91a95a79abc}

#### `protected int `[`m_rects_cnt`](#interface_p_d_f_layout_view_1aa1f5bfe284de140b448f163a8ecee56b) {#interface_p_d_f_layout_view_1aa1f5bfe284de140b448f163a8ecee56b}

#### `protected int `[`m_rects_max`](#interface_p_d_f_layout_view_1acbec13c834dbdb9a0751b9c99505ca24) {#interface_p_d_f_layout_view_1acbec13c834dbdb9a0751b9c99505ca24}

#### `protected bool `[`m_rects_drawing`](#interface_p_d_f_layout_view_1a9621118a291040b2d606592c95d2be42) {#interface_p_d_f_layout_view_1a9621118a291040b2d606592c95d2be42}

#### `protected PDF_POINT * `[`m_ellipse`](#interface_p_d_f_layout_view_1aba02feb8801ca4b39e2bb07425f06f2c) {#interface_p_d_f_layout_view_1aba02feb8801ca4b39e2bb07425f06f2c}

#### `protected int `[`m_ellipse_cnt`](#interface_p_d_f_layout_view_1ab0c1adb1054820fa429e2f9013f11cd0) {#interface_p_d_f_layout_view_1ab0c1adb1054820fa429e2f9013f11cd0}

#### `protected int `[`m_ellipse_max`](#interface_p_d_f_layout_view_1ae163bb046cb33eab5c9aafaa7adeabab) {#interface_p_d_f_layout_view_1ae163bb046cb33eab5c9aafaa7adeabab}

#### `protected bool `[`m_ellipse_drawing`](#interface_p_d_f_layout_view_1a2a4f4bbf177753c3ccbc151db8140d30) {#interface_p_d_f_layout_view_1a2a4f4bbf177753c3ccbc151db8140d30}

#### `protected BOOL `[`readOnlyEnabled`](#interface_p_d_f_layout_view_1a9a9adc644fffcc42e47ac804e14cf1eb) {#interface_p_d_f_layout_view_1a9a9adc644fffcc42e47ac804e14cf1eb}

#### `protected UIImage * `[`m_aimg`](#interface_p_d_f_layout_view_1ac34717306cc61808804cbacce480102d) {#interface_p_d_f_layout_view_1ac34717306cc61808804cbacce480102d}

#### `protected `[`RDPDFDocImage`](RDPDFDocImage)` * `[`m_dimg`](#interface_p_d_f_layout_view_1a48d32747030c9e4aede5abcae5627dab) {#interface_p_d_f_layout_view_1a48d32747030c9e4aede5abcae5627dab}

#### `protected BOOL `[`isResizing`](#interface_p_d_f_layout_view_1a92776549a3b4b1c0695eeac86e0857e0) {#interface_p_d_f_layout_view_1a92776549a3b4b1c0695eeac86e0857e0}

#### `protected BOOL `[`isRotating`](#interface_p_d_f_layout_view_1ac271ddcccbf6038d1bb7c0ee22f1581c) {#interface_p_d_f_layout_view_1ac271ddcccbf6038d1bb7c0ee22f1581c}

#### `protected BOOL `[`coverPage`](#interface_p_d_f_layout_view_1a72dff4ea3019f4e097338f685905000a) {#interface_p_d_f_layout_view_1a72dff4ea3019f4e097338f685905000a}

#### `protected BOOL `[`m_edit_mode`](#interface_p_d_f_layout_view_1a8b9bff48b2cbcb7c01b38c9e50aece6a) {#interface_p_d_f_layout_view_1a8b9bff48b2cbcb7c01b38c9e50aece6a}

#### `protected BOOL `[`isDecelerating`](#interface_p_d_f_layout_view_1afad55d8c53cdcefdd39d71210d9719d9) {#interface_p_d_f_layout_view_1afad55d8c53cdcefdd39d71210d9719d9}

#### `protected BOOL `[`isAnimating`](#interface_p_d_f_layout_view_1ad9b12da3b209950e56f3e6c3df646f6a) {#interface_p_d_f_layout_view_1ad9b12da3b209950e56f3e6c3df646f6a}

#### `protected BOOL `[`singlePage`](#interface_p_d_f_layout_view_1a3f7681500ade5c02a246713b99de9171) {#interface_p_d_f_layout_view_1a3f7681500ade5c02a246713b99de9171}

#### `protected BOOL `[`doublePage`](#interface_p_d_f_layout_view_1a84f1c821c15b7044ae60c71631e493c0) {#interface_p_d_f_layout_view_1a84f1c821c15b7044ae60c71631e493c0}

#### `protected BOOL `[`firstPageSingle`](#interface_p_d_f_layout_view_1a3049552c653018d02aa46859b13fc0e5) {#interface_p_d_f_layout_view_1a3049552c653018d02aa46859b13fc0e5}

#### `protected CGPoint `[`touchBeginPoint`](#interface_p_d_f_layout_view_1acb2cfc0e152064542d20329b427ae496) {#interface_p_d_f_layout_view_1acb2cfc0e152064542d20329b427ae496}

#### `protected CGPoint `[`touchPoint`](#interface_p_d_f_layout_view_1aba178d4cc82fcc750fe399a27c444c97) {#interface_p_d_f_layout_view_1aba178d4cc82fcc750fe399a27c444c97}

#### `protected CGPoint `[`touchEndPoint`](#interface_p_d_f_layout_view_1acebcbd0b76d5fb5a4b3743afa668e8a4) {#interface_p_d_f_layout_view_1acebcbd0b76d5fb5a4b3743afa668e8a4}

#### `protected CGPoint `[`animatePoint`](#interface_p_d_f_layout_view_1a60e329f6bdb3fa9a5a73b4a3b5f1b1fe) {#interface_p_d_f_layout_view_1a60e329f6bdb3fa9a5a73b4a3b5f1b1fe}

#### `protected NSTimeInterval `[`m_doubleTapTime`](#interface_p_d_f_layout_view_1a1e04814b5cffd53ca21e462ff140c5b8) {#interface_p_d_f_layout_view_1a1e04814b5cffd53ca21e462ff140c5b8}

#### `protected int `[`m_doubleTapCount`](#interface_p_d_f_layout_view_1a70164b4734b1851fb2098e9fd224093f) {#interface_p_d_f_layout_view_1a70164b4734b1851fb2098e9fd224093f}

#### `protected NSDate * `[`touchBeginTime`](#interface_p_d_f_layout_view_1a6ddb5322cb537daf32e387f63e671480) {#interface_p_d_f_layout_view_1a6ddb5322cb537daf32e387f63e671480}

#### `protected NSDate * `[`touchEndTime`](#interface_p_d_f_layout_view_1a5f7c8a4d2466699612e43ba25e0d77b6) {#interface_p_d_f_layout_view_1a5f7c8a4d2466699612e43ba25e0d77b6}

#### `protected int `[`begin_touch_page`](#interface_p_d_f_layout_view_1a8bec4d10a9b994ab1709ed65d789def0) {#interface_p_d_f_layout_view_1a8bec4d10a9b994ab1709ed65d789def0}

#### `protected int `[`doubleTapZoomMode`](#interface_p_d_f_layout_view_1a424f31acab89504bd11b6fa324e6bff4) {#interface_p_d_f_layout_view_1a424f31acab89504bd11b6fa324e6bff4}

#### `protected int `[`readerBackgroundColor`](#interface_p_d_f_layout_view_1a296dc9c3af9a68020488d78992bd73e0) {#interface_p_d_f_layout_view_1a296dc9c3af9a68020488d78992bd73e0}

#### `protected `[`RDPDFPage`](RDPDFPage)` * `[`tappedPage`](#interface_p_d_f_layout_view_1a214b9a1c4176bb2dfbdd0e0f0ccf909a) {#interface_p_d_f_layout_view_1a214b9a1c4176bb2dfbdd0e0f0ccf909a}

#### `protected PDF_RECT `[`m_edit_caret_rect`](#interface_p_d_f_layout_view_1a0ea2d208bfc552ac29fcc25f9b809385) {#interface_p_d_f_layout_view_1a0ea2d208bfc552ac29fcc25f9b809385}

#### `protected int `[`m_edit_caret_sta`](#interface_p_d_f_layout_view_1a1cf90836d1117d59e443490d2face76c) {#interface_p_d_f_layout_view_1a1cf90836d1117d59e443490d2face76c}

#### `protected long long `[`m_edit_pos0`](#interface_p_d_f_layout_view_1a56657723747fc39c89907a0f16c87dc3) {#interface_p_d_f_layout_view_1a56657723747fc39c89907a0f16c87dc3}

#### `protected long long `[`m_edit_pos1`](#interface_p_d_f_layout_view_1a302d3d78fce53015fe1b1d34be315762) {#interface_p_d_f_layout_view_1a302d3d78fce53015fe1b1d34be315762}

#### `protected `[`RDPDFEditNode`](RDPDFEditNode)` * `[`m_edit_node`](#interface_p_d_f_layout_view_1a14523f29b4d376b1f70f8a883c94cf9b) {#interface_p_d_f_layout_view_1a14523f29b4d376b1f70f8a883c94cf9b}

#### `protected NSTimer * `[`m_edit_timer`](#interface_p_d_f_layout_view_1a3d8ff77155fabb94b073736f952859c5) {#interface_p_d_f_layout_view_1a3d8ff77155fabb94b073736f952859c5}


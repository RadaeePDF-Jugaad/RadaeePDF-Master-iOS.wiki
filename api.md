# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`PDFLayoutView`](#interface_p_d_f_layout_view) | 
`class `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot) | 
`class `[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas) | 
`class `[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b) | 
`class `[`RDPDFDoc`](#interface_r_d_p_d_f_doc) | 
`class `[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font) | 
`class `[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form) | 
`class `[`RDPDFDocGState`](#interface_r_d_p_d_f_doc_g_state) | 
`class `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image) | 
`class `[`RDPDFEditNode`](#interface_r_d_p_d_f_edit_node) | 
`class `[`RDPDFFinder`](#interface_r_d_p_d_f_finder) | 
`class `[`RDPDFImportCtx`](#interface_r_d_p_d_f_import_ctx) | 
`class `[`RDPDFInk`](#interface_r_d_p_d_f_ink) | 
`class `[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix) | 
`class `[`RDPDFObj`](#interface_r_d_p_d_f_obj) | 
`class `[`RDPDFOutline`](#interface_r_d_p_d_f_outline) | 
`class `[`RDPDFPage`](#interface_r_d_p_d_f_page) | 
`class `[`RDPDFPageContent`](#interface_r_d_p_d_f_page_content) | 
`class `[`RDPDFPath`](#interface_r_d_p_d_f_path) | 
`class `[`RDPDFSign`](#interface_r_d_p_d_f_sign) | 
`class `[`RDPDFThumb`](#interface_r_d_p_d_f_thumb) | 
`class `[`RDPDFView`](#interface_r_d_p_d_f_view) | 
`struct `[`_PDF_TEXT_RET_`](#struct___p_d_f___t_e_x_t___r_e_t__) | 
`struct `[`PDF_DEST`](#struct_p_d_f___d_e_s_t) | 
`struct `[`PDF_IMAGE_DATA`](#struct_p_d_f___i_m_a_g_e___d_a_t_a) | 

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
`public virtual BOOL `[`PDFOpen:doc:page_gap:canvas:`](#interface_p_d_f_layout_view_1a5bcd7d1e173593fcb8da437cd1884195)`(`[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` *,int,`[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` *,id< `[`PDFLayoutDelegate`](#protocol_p_d_f_layout_delegate-p)` > del)` | 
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
`public virtual void `[`removeAnnot:`](#interface_p_d_f_layout_view_1afffbb5b8e524645f2da397941b8ee3b5)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` | 
`public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`vGetTextAnnot:x:`](#interface_p_d_f_layout_view_1aa1ca8ae8cb15412118f846452ab58b02)`(int,int y)` | 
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
`public virtual BOOL `[`PDFSignField:vp:`](#interface_p_d_f_layout_view_1ae3bc14c5166bed20d5bbe302143ea4fd)`(RDVPage *,`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` | 
`public virtual BOOL `[`saveImageFromAnnotAtIndex:atPage:savePath:size:`](#interface_p_d_f_layout_view_1ae6064ac5e445b933c72bd137a4791378)`(int index,int pageno,NSString * path,CGSize size)` | 
`public virtual NSString * `[`getImageFromAnnot:`](#interface_p_d_f_layout_view_1aea96cdbfa2f7085fdad0df3bdba20493)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` | 
`public virtual NSString * `[`emptyImageFromAnnot:`](#interface_p_d_f_layout_view_1a6dbb7553a43325208d4ba8a248b6915b)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` | 
`public virtual NSString * `[`emptyAnnotWithSize:`](#interface_p_d_f_layout_view_1ab57fdbc747a391337e84887f420c3176)`(CGSize size)` | 
`public virtual BOOL `[`addAttachmentFromPath:`](#interface_p_d_f_layout_view_1aa07d9a757059e5e49047ff6e9733a507)`(NSString * path)` | 
`public virtual BOOL `[`canSaveDocument`](#interface_p_d_f_layout_view_1a1442ae273b5e5a94e54247105b565f16)`()` | 
`public virtual void `[`setReadOnly:`](#interface_p_d_f_layout_view_1ad2e616c4516ca3543ae3d17df3b634d9)`(BOOL enabled)` | 
`public virtual NSString * `[`getImageFromRect:top:right:left:bottom:`](#interface_p_d_f_layout_view_1a7432eaf57247450b352f4633f493a3dd)`(int,int,int,int,int pageNum)` | 
`public virtual PDF_RECT `[`pdfRectFromScreenRect:`](#interface_p_d_f_layout_view_1a7009d7ea5893e5ec577849e55bef4a8d)`(CGRect screenRect)` | 
`public virtual RDVFinder * `[`getView`](#interface_p_d_f_layout_view_1af372d16ae5e9afaa472a6a2d51eb0a17)`()` | 
`public virtual void `[`pageRotationRefreshContentSize`](#interface_p_d_f_layout_view_1a7902cf215f948f12e7e07395e119b7c5)`()` | 
`protected `[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` * `[`m_doc`](#interface_p_d_f_layout_view_1a2c0b889b802d13398d6ff72d295cc2e6) | 
`protected RDVLayout * `[`m_layout`](#interface_p_d_f_layout_view_1a6879646a0d44f04b8f8f65eaf680e616) | 
`protected NSTimer * `[`m_timer`](#interface_p_d_f_layout_view_1a155c41b75c17067dc75a00e01fea856a) | 
`protected enum `[`LAYOUT_STATUS`](#interface_p_d_f_layout_view_1a3e2f67a5acf3528eca60fd18ece4d6f1)` `[`m_status`](#interface_p_d_f_layout_view_1a83d75ef140777b722882ae3ff3b6d560) | 
`protected float `[`m_scale_pix`](#interface_p_d_f_layout_view_1a6f5ffa23cfa68ede44fea0a3c0ecc813) | 
`protected float `[`m_zoom`](#interface_p_d_f_layout_view_1ac623f74e04092e573d6ae4661fc8131a) | 
`protected RDVPos `[`m_zoom_pos`](#interface_p_d_f_layout_view_1a6d4f5679c3bf965d4245a70f8cadd4bb) | 
`protected CGPoint `[`zoomPoint`](#interface_p_d_f_layout_view_1a31381d230527022659aa8545725240d8) | 
`protected UIView * `[`m_child`](#interface_p_d_f_layout_view_1ac26a5827fabf0677e9b30340e6c454d5) | 
`protected `[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` * `[`m_canvas`](#interface_p_d_f_layout_view_1a08dae6f0f5ecf1777b9054dc1c045a27) | 
`protected id< `[`PDFLayoutDelegate`](#protocol_p_d_f_layout_delegate-p)` > `[`m_del`](#interface_p_d_f_layout_view_1a83fc0e0841ced429e7401f8f55ad585b) | 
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
`protected `[`RDPDFInk`](#interface_r_d_p_d_f_ink)` * `[`m_ink`](#interface_p_d_f_layout_view_1a058ddd6622898f1e255c00ad18ab3e10) | 
`protected `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`m_polygon`](#interface_p_d_f_layout_view_1adc215d07f2c643b2d80b366ecc717d51) | 
`protected int `[`m_annot_idx`](#interface_p_d_f_layout_view_1a123740c4f5e6578cbd5f0475e2ca22cb) | 
`protected `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`m_annot`](#interface_p_d_f_layout_view_1aace0edb9ea0c1cf0d563cf1ad7240659) | 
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
`protected `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`m_dimg`](#interface_p_d_f_layout_view_1a48d32747030c9e4aede5abcae5627dab) | 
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
`protected `[`RDPDFPage`](#interface_r_d_p_d_f_page)` * `[`tappedPage`](#interface_p_d_f_layout_view_1a214b9a1c4176bb2dfbdd0e0f0ccf909a) | 
`protected PDF_RECT `[`m_edit_caret_rect`](#interface_p_d_f_layout_view_1a0ea2d208bfc552ac29fcc25f9b809385) | 
`protected int `[`m_edit_caret_sta`](#interface_p_d_f_layout_view_1a1cf90836d1117d59e443490d2face76c) | 
`protected long long `[`m_edit_pos0`](#interface_p_d_f_layout_view_1a56657723747fc39c89907a0f16c87dc3) | 
`protected long long `[`m_edit_pos1`](#interface_p_d_f_layout_view_1a302d3d78fce53015fe1b1d34be315762) | 
`protected `[`RDPDFEditNode`](#interface_r_d_p_d_f_edit_node)` * `[`m_edit_node`](#interface_p_d_f_layout_view_1a14523f29b4d376b1f70f8a883c94cf9b) | 
`protected NSTimer * `[`m_edit_timer`](#interface_p_d_f_layout_view_1a3d8ff77155fabb94b073736f952859c5) | 

## Members

#### `{property} NSUInteger `[`singleViewPageNo`](#interface_p_d_f_layout_view_1a8c85ad17562d5482d182a315ce532033) {#interface_p_d_f_layout_view_1a8c85ad17562d5482d182a315ce532033}

#### `public virtual id `[`initWithFrame:`](#interface_p_d_f_layout_view_1ab832cf4bae0bc31d5495f8c71cd26c34)`(CGRect frame)` {#interface_p_d_f_layout_view_1ab832cf4bae0bc31d5495f8c71cd26c34}

#### `public virtual id `[`initWithCoder:`](#interface_p_d_f_layout_view_1a7ce6ab9d4af02c0bb10cadcbf1cf9366)`(NSCoder * aDecoder)` {#interface_p_d_f_layout_view_1a7ce6ab9d4af02c0bb10cadcbf1cf9366}

#### `public virtual BOOL `[`PDFOpen:doc:page_gap:canvas:`](#interface_p_d_f_layout_view_1a5bcd7d1e173593fcb8da437cd1884195)`(`[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` *,int,`[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` *,id< `[`PDFLayoutDelegate`](#protocol_p_d_f_layout_delegate-p)` > del)` {#interface_p_d_f_layout_view_1a5bcd7d1e173593fcb8da437cd1884195}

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

#### `public virtual void `[`removeAnnot:`](#interface_p_d_f_layout_view_1afffbb5b8e524645f2da397941b8ee3b5)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` {#interface_p_d_f_layout_view_1afffbb5b8e524645f2da397941b8ee3b5}

#### `public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`vGetTextAnnot:x:`](#interface_p_d_f_layout_view_1aa1ca8ae8cb15412118f846452ab58b02)`(int,int y)` {#interface_p_d_f_layout_view_1aa1ca8ae8cb15412118f846452ab58b02}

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

#### `public virtual BOOL `[`PDFSignField:vp:`](#interface_p_d_f_layout_view_1ae3bc14c5166bed20d5bbe302143ea4fd)`(RDVPage *,`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` {#interface_p_d_f_layout_view_1ae3bc14c5166bed20d5bbe302143ea4fd}

#### `public virtual BOOL `[`saveImageFromAnnotAtIndex:atPage:savePath:size:`](#interface_p_d_f_layout_view_1ae6064ac5e445b933c72bd137a4791378)`(int index,int pageno,NSString * path,CGSize size)` {#interface_p_d_f_layout_view_1ae6064ac5e445b933c72bd137a4791378}

#### `public virtual NSString * `[`getImageFromAnnot:`](#interface_p_d_f_layout_view_1aea96cdbfa2f7085fdad0df3bdba20493)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` {#interface_p_d_f_layout_view_1aea96cdbfa2f7085fdad0df3bdba20493}

#### `public virtual NSString * `[`emptyImageFromAnnot:`](#interface_p_d_f_layout_view_1a6dbb7553a43325208d4ba8a248b6915b)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * annot)` {#interface_p_d_f_layout_view_1a6dbb7553a43325208d4ba8a248b6915b}

#### `public virtual NSString * `[`emptyAnnotWithSize:`](#interface_p_d_f_layout_view_1ab57fdbc747a391337e84887f420c3176)`(CGSize size)` {#interface_p_d_f_layout_view_1ab57fdbc747a391337e84887f420c3176}

#### `public virtual BOOL `[`addAttachmentFromPath:`](#interface_p_d_f_layout_view_1aa07d9a757059e5e49047ff6e9733a507)`(NSString * path)` {#interface_p_d_f_layout_view_1aa07d9a757059e5e49047ff6e9733a507}

#### `public virtual BOOL `[`canSaveDocument`](#interface_p_d_f_layout_view_1a1442ae273b5e5a94e54247105b565f16)`()` {#interface_p_d_f_layout_view_1a1442ae273b5e5a94e54247105b565f16}

#### `public virtual void `[`setReadOnly:`](#interface_p_d_f_layout_view_1ad2e616c4516ca3543ae3d17df3b634d9)`(BOOL enabled)` {#interface_p_d_f_layout_view_1ad2e616c4516ca3543ae3d17df3b634d9}

#### `public virtual NSString * `[`getImageFromRect:top:right:left:bottom:`](#interface_p_d_f_layout_view_1a7432eaf57247450b352f4633f493a3dd)`(int,int,int,int,int pageNum)` {#interface_p_d_f_layout_view_1a7432eaf57247450b352f4633f493a3dd}

#### `public virtual PDF_RECT `[`pdfRectFromScreenRect:`](#interface_p_d_f_layout_view_1a7009d7ea5893e5ec577849e55bef4a8d)`(CGRect screenRect)` {#interface_p_d_f_layout_view_1a7009d7ea5893e5ec577849e55bef4a8d}

#### `public virtual RDVFinder * `[`getView`](#interface_p_d_f_layout_view_1af372d16ae5e9afaa472a6a2d51eb0a17)`()` {#interface_p_d_f_layout_view_1af372d16ae5e9afaa472a6a2d51eb0a17}

#### `public virtual void `[`pageRotationRefreshContentSize`](#interface_p_d_f_layout_view_1a7902cf215f948f12e7e07395e119b7c5)`()` {#interface_p_d_f_layout_view_1a7902cf215f948f12e7e07395e119b7c5}

#### `protected `[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` * `[`m_doc`](#interface_p_d_f_layout_view_1a2c0b889b802d13398d6ff72d295cc2e6) {#interface_p_d_f_layout_view_1a2c0b889b802d13398d6ff72d295cc2e6}

#### `protected RDVLayout * `[`m_layout`](#interface_p_d_f_layout_view_1a6879646a0d44f04b8f8f65eaf680e616) {#interface_p_d_f_layout_view_1a6879646a0d44f04b8f8f65eaf680e616}

#### `protected NSTimer * `[`m_timer`](#interface_p_d_f_layout_view_1a155c41b75c17067dc75a00e01fea856a) {#interface_p_d_f_layout_view_1a155c41b75c17067dc75a00e01fea856a}

#### `protected enum `[`LAYOUT_STATUS`](#interface_p_d_f_layout_view_1a3e2f67a5acf3528eca60fd18ece4d6f1)` `[`m_status`](#interface_p_d_f_layout_view_1a83d75ef140777b722882ae3ff3b6d560) {#interface_p_d_f_layout_view_1a83d75ef140777b722882ae3ff3b6d560}

#### `protected float `[`m_scale_pix`](#interface_p_d_f_layout_view_1a6f5ffa23cfa68ede44fea0a3c0ecc813) {#interface_p_d_f_layout_view_1a6f5ffa23cfa68ede44fea0a3c0ecc813}

#### `protected float `[`m_zoom`](#interface_p_d_f_layout_view_1ac623f74e04092e573d6ae4661fc8131a) {#interface_p_d_f_layout_view_1ac623f74e04092e573d6ae4661fc8131a}

#### `protected RDVPos `[`m_zoom_pos`](#interface_p_d_f_layout_view_1a6d4f5679c3bf965d4245a70f8cadd4bb) {#interface_p_d_f_layout_view_1a6d4f5679c3bf965d4245a70f8cadd4bb}

#### `protected CGPoint `[`zoomPoint`](#interface_p_d_f_layout_view_1a31381d230527022659aa8545725240d8) {#interface_p_d_f_layout_view_1a31381d230527022659aa8545725240d8}

#### `protected UIView * `[`m_child`](#interface_p_d_f_layout_view_1ac26a5827fabf0677e9b30340e6c454d5) {#interface_p_d_f_layout_view_1ac26a5827fabf0677e9b30340e6c454d5}

#### `protected `[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` * `[`m_canvas`](#interface_p_d_f_layout_view_1a08dae6f0f5ecf1777b9054dc1c045a27) {#interface_p_d_f_layout_view_1a08dae6f0f5ecf1777b9054dc1c045a27}

#### `protected id< `[`PDFLayoutDelegate`](#protocol_p_d_f_layout_delegate-p)` > `[`m_del`](#interface_p_d_f_layout_view_1a83fc0e0841ced429e7401f8f55ad585b) {#interface_p_d_f_layout_view_1a83fc0e0841ced429e7401f8f55ad585b}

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

#### `protected `[`RDPDFInk`](#interface_r_d_p_d_f_ink)` * `[`m_ink`](#interface_p_d_f_layout_view_1a058ddd6622898f1e255c00ad18ab3e10) {#interface_p_d_f_layout_view_1a058ddd6622898f1e255c00ad18ab3e10}

#### `protected `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`m_polygon`](#interface_p_d_f_layout_view_1adc215d07f2c643b2d80b366ecc717d51) {#interface_p_d_f_layout_view_1adc215d07f2c643b2d80b366ecc717d51}

#### `protected int `[`m_annot_idx`](#interface_p_d_f_layout_view_1a123740c4f5e6578cbd5f0475e2ca22cb) {#interface_p_d_f_layout_view_1a123740c4f5e6578cbd5f0475e2ca22cb}

#### `protected `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`m_annot`](#interface_p_d_f_layout_view_1aace0edb9ea0c1cf0d563cf1ad7240659) {#interface_p_d_f_layout_view_1aace0edb9ea0c1cf0d563cf1ad7240659}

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

#### `protected `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`m_dimg`](#interface_p_d_f_layout_view_1a48d32747030c9e4aede5abcae5627dab) {#interface_p_d_f_layout_view_1a48d32747030c9e4aede5abcae5627dab}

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

#### `protected `[`RDPDFPage`](#interface_r_d_p_d_f_page)` * `[`tappedPage`](#interface_p_d_f_layout_view_1a214b9a1c4176bb2dfbdd0e0f0ccf909a) {#interface_p_d_f_layout_view_1a214b9a1c4176bb2dfbdd0e0f0ccf909a}

#### `protected PDF_RECT `[`m_edit_caret_rect`](#interface_p_d_f_layout_view_1a0ea2d208bfc552ac29fcc25f9b809385) {#interface_p_d_f_layout_view_1a0ea2d208bfc552ac29fcc25f9b809385}

#### `protected int `[`m_edit_caret_sta`](#interface_p_d_f_layout_view_1a1cf90836d1117d59e443490d2face76c) {#interface_p_d_f_layout_view_1a1cf90836d1117d59e443490d2face76c}

#### `protected long long `[`m_edit_pos0`](#interface_p_d_f_layout_view_1a56657723747fc39c89907a0f16c87dc3) {#interface_p_d_f_layout_view_1a56657723747fc39c89907a0f16c87dc3}

#### `protected long long `[`m_edit_pos1`](#interface_p_d_f_layout_view_1a302d3d78fce53015fe1b1d34be315762) {#interface_p_d_f_layout_view_1a302d3d78fce53015fe1b1d34be315762}

#### `protected `[`RDPDFEditNode`](#interface_r_d_p_d_f_edit_node)` * `[`m_edit_node`](#interface_p_d_f_layout_view_1a14523f29b4d376b1f70f8a883c94cf9b) {#interface_p_d_f_layout_view_1a14523f29b4d376b1f70f8a883c94cf9b}

#### `protected NSTimer * `[`m_edit_timer`](#interface_p_d_f_layout_view_1a3d8ff77155fabb94b073736f952859c5) {#interface_p_d_f_layout_view_1a3d8ff77155fabb94b073736f952859c5}

# class `RDPDFAnnot` {#interface_r_d_p_d_f_annot}

```
class RDPDFAnnot
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_ANNOT`](#_r_d_p_d_f_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` `[`handle`](#interface_r_d_p_d_f_annot_1a9f0436118977bb27f69cdeacb1daec22) | 
`public virtual id `[`init:page:`](#interface_r_d_p_d_f_annot_1aaeeb4447fc9f88ce39cd32b1586fe33c)`(`[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)`,`[`PDF_ANNOT`](#_r_d_p_d_f_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` handle)` | create an annotation object, this method is not supplied for developers, but invoked inner.
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](#interface_r_d_p_d_f_annot_1a4ed94b715d23db4209ac038d12ebac6a)`()` | advanced function to get reference of annotation object.
`public virtual void `[`advanceReload`](#interface_r_d_p_d_f_annot_1a7b75ea33a26161aa7936303290b63e52)`()` | advanced function to reload annotation object, after advanced methods update annotation object data.
`public virtual int `[`type`](#interface_r_d_p_d_f_annot_1aef6829d9dfd1ea6dd61f5daaeb7e8fc8)`()` | get annotation type.
`public virtual int `[`export:buf:`](#interface_r_d_p_d_f_annot_1aead47d35c42851eb9f20cbda80a37711)`(unsigned char *,int len)` | data from annotation.
`public virtual int `[`signField:appearence:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_annot_1ab17ae2499f9af171531a95b223e35ba9)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` | sign the empty field and save the PDF file.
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
`public virtual bool `[`render:dib:`](#interface_r_d_p_d_f_annot_1a8fff8e1195cc30f4354b5d5491f00eb5)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,int back_color)` | 
`public virtual void `[`getRect:`](#interface_r_d_p_d_f_annot_1ae0e937e063318d623b2b5514462f5f3a)`(PDF_RECT * rect)` | get annotation's box rectangle.
`public virtual void `[`setRect:`](#interface_r_d_p_d_f_annot_1a00220f46d9ff92b2d8021763c510f900)`(const PDF_RECT * rect)` | set annotation's box rectangle.
`public virtual NSString * `[`getModDate`](#interface_r_d_p_d_f_annot_1af992979018f5ba7871a077101193a088)`()` | get modify DateTime of Annotation.
`public virtual bool `[`setModDate:`](#interface_r_d_p_d_f_annot_1a33b3e38be289d7ee37d1c7c9868d34b1)`(NSString * mdate)` | get modify DateTime of Annotation.
`public virtual int `[`getMarkupRects:rects:`](#interface_r_d_p_d_f_annot_1acd3749ad116f475800c12681db242d82)`(PDF_RECT *,int cnt)` | get markup annotation's rectangles.
`public virtual int `[`getIndex`](#interface_r_d_p_d_f_annot_1a81afd53350111e1e5c0e887d0fd4fa58)`()` | get annotation index.
`public virtual `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`getInkPath`](#interface_r_d_p_d_f_annot_1ab899c0b0113821f20a1712df74735a94)`()` | get Path object from Ink annotation.
`public virtual bool `[`setInkPath:`](#interface_r_d_p_d_f_annot_1a33ab6e806082a3226a00b2f400a967c1)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` | set Path to Ink annotation.
`public virtual `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`getPolygonPath`](#interface_r_d_p_d_f_annot_1a664c11354bcbe2db7110ed327fc42a6f)`()` | get Path object from Polygon annotation.
`public virtual bool `[`setPolygonPath:`](#interface_r_d_p_d_f_annot_1a6a7edf9ab2aba0933a6d17c656892d92)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` | set Path to Polygon annotation.
`public virtual `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`getPolylinePath`](#interface_r_d_p_d_f_annot_1a371866a99365387a9146224d17bdbfb2)`()` | get Path object from Polyline annotation.
`public virtual bool `[`setPolylinePath:`](#interface_r_d_p_d_f_annot_1a7fae07e09ecd5ddbd00d4f496a18e97f)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` | set Path to Polyline annotation.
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
`public virtual bool `[`setIcon2:icon_name:`](#interface_r_d_p_d_f_annot_1aca011c2d7688eb2ffc8fc47500937ec1)`(NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * icon)` | set customized icon for: sticky text note/file attachment annotation, and unsigned signature field.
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
`public virtual bool `[`setEditFont:`](#interface_r_d_p_d_f_annot_1a8fd442ba4460ba9478afbd7c619157ec)`(`[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * font)` | set font of edittext.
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
`public virtual `[`RDPDFSign`](#interface_r_d_p_d_f_sign)` * `[`getSign`](#interface_r_d_p_d_f_annot_1a057da932207a1027fb17fbb18e219688)`()` | get signature field object.
`public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`getSignLock`](#interface_r_d_p_d_f_annot_1a2a073be3a44c6df0b38fc97ac8e93fe7)`()` | 
`public virtual bool `[`setSignLock:`](#interface_r_d_p_d_f_annot_1af785e713647fa4f60662b7954c21cdde)`(`[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * obj)` | 
`public virtual bool `[`MoveToPage:page:`](#interface_r_d_p_d_f_annot_1a81a21a1120ca4683e5992f800a3e7ce0)`(`[`RDPDFPage`](#interface_r_d_p_d_f_page)` *,const PDF_RECT * rect)` | move annotation to another page.
`public virtual BOOL `[`canMoveAnnot`](#interface_r_d_p_d_f_annot_1a98484af77fce976cdf39e56edd7bb608)`()` | 
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`getRef`](#interface_r_d_p_d_f_annot_1acd144063409d7ba0a56c5afe458dc1ec)`()` | 
`protected `[`PDF_ANNOT`](#_r_d_p_d_f_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` `[`m_handle`](#interface_r_d_p_d_f_annot_1a015879cd1c03bb81902a27116c91d9f2) | 
`protected `[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#interface_r_d_p_d_f_annot_1a6e64be1b4444a8808a47712c4889478f) | 

## Members

#### `{property} `[`PDF_ANNOT`](#_r_d_p_d_f_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` `[`handle`](#interface_r_d_p_d_f_annot_1a9f0436118977bb27f69cdeacb1daec22) {#interface_r_d_p_d_f_annot_1a9f0436118977bb27f69cdeacb1daec22}

#### `public virtual id `[`init:page:`](#interface_r_d_p_d_f_annot_1aaeeb4447fc9f88ce39cd32b1586fe33c)`(`[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)`,`[`PDF_ANNOT`](#_r_d_p_d_f_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` handle)` {#interface_r_d_p_d_f_annot_1aaeeb4447fc9f88ce39cd32b1586fe33c}

create an annotation object, this method is not supplied for developers, but invoked inner.

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](#interface_r_d_p_d_f_annot_1a4ed94b715d23db4209ac038d12ebac6a)`()` {#interface_r_d_p_d_f_annot_1a4ed94b715d23db4209ac038d12ebac6a}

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

#### `public virtual int `[`signField:appearence:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_annot_1ab17ae2499f9af171531a95b223e35ba9)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` {#interface_r_d_p_d_f_annot_1ab17ae2499f9af171531a95b223e35ba9}

sign the empty field and save the PDF file.

if the signature field is not empty(signed), it will return failed. this method require premium license. 
#### Parameters
* `appearence` appearance icon for signature [RDPDFDocForm](#interface_r_d_p_d_f_doc_form) object return from [newForm (RDPDFDoc)](#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)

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

#### `public virtual bool `[`render:dib:`](#interface_r_d_p_d_f_annot_1a8fff8e1195cc30f4354b5d5491f00eb5)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,int back_color)` {#interface_r_d_p_d_f_annot_1a8fff8e1195cc30f4354b5d5491f00eb5}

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

#### `public virtual `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`getInkPath`](#interface_r_d_p_d_f_annot_1ab899c0b0113821f20a1712df74735a94)`()` {#interface_r_d_p_d_f_annot_1ab899c0b0113821f20a1712df74735a94}

get Path object from Ink annotation.

this method require professional or premium license 
#### Returns
a new Path object, you need invoke Path_destroy() to free memory.

#### `public virtual bool `[`setInkPath:`](#interface_r_d_p_d_f_annot_1a33ab6e806082a3226a00b2f400a967c1)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` {#interface_r_d_p_d_f_annot_1a33ab6e806082a3226a00b2f400a967c1}

set Path to Ink annotation.

you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `path` Path object. 

#### Returns
true or false.

#### `public virtual `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`getPolygonPath`](#interface_r_d_p_d_f_annot_1a664c11354bcbe2db7110ed327fc42a6f)`()` {#interface_r_d_p_d_f_annot_1a664c11354bcbe2db7110ed327fc42a6f}

get Path object from Polygon annotation.

this method require professional or premium license 
#### Returns
a new Path object, you need invoke Path_destroy() to free memory.

#### `public virtual bool `[`setPolygonPath:`](#interface_r_d_p_d_f_annot_1a6a7edf9ab2aba0933a6d17c656892d92)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` {#interface_r_d_p_d_f_annot_1a6a7edf9ab2aba0933a6d17c656892d92}

set Path to Polygon annotation.

you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `path` Path object. 

#### Returns
true or false.

#### `public virtual `[`RDPDFPath`](#interface_r_d_p_d_f_path)` * `[`getPolylinePath`](#interface_r_d_p_d_f_annot_1a371866a99365387a9146224d17bdbfb2)`()` {#interface_r_d_p_d_f_annot_1a371866a99365387a9146224d17bdbfb2}

get Path object from Polyline annotation.

this method require professional or premium license 
#### Returns
a new Path object, you need invoke Path_destroy() to free memory.

#### `public virtual bool `[`setPolylinePath:`](#interface_r_d_p_d_f_annot_1a7fae07e09ecd5ddbd00d4f496a18e97f)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` {#interface_r_d_p_d_f_annot_1a7fae07e09ecd5ddbd00d4f496a18e97f}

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

#### `public virtual bool `[`setIcon2:icon_name:`](#interface_r_d_p_d_f_annot_1aca011c2d7688eb2ffc8fc47500937ec1)`(NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * icon)` {#interface_r_d_p_d_f_annot_1aca011c2d7688eb2ffc8fc47500937ec1}

set customized icon for: sticky text note/file attachment annotation, and unsigned signature field.

#### Parameters
* `icon_name` customized icon name. 

* `icon` DocForm object return from [newForm (RDPDFDoc)](#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)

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

#### `public virtual bool `[`setEditFont:`](#interface_r_d_p_d_f_annot_1a8fd442ba4460ba9478afbd7c619157ec)`(`[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * font)` {#interface_r_d_p_d_f_annot_1a8fd442ba4460ba9478afbd7c619157ec}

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

#### `public virtual `[`RDPDFSign`](#interface_r_d_p_d_f_sign)` * `[`getSign`](#interface_r_d_p_d_f_annot_1a057da932207a1027fb17fbb18e219688)`()` {#interface_r_d_p_d_f_annot_1a057da932207a1027fb17fbb18e219688}

get signature field object.

this method require premium license 
#### Returns
PDF Sign object

#### `public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`getSignLock`](#interface_r_d_p_d_f_annot_1a2a073be3a44c6df0b38fc97ac8e93fe7)`()` {#interface_r_d_p_d_f_annot_1a2a073be3a44c6df0b38fc97ac8e93fe7}

#### `public virtual bool `[`setSignLock:`](#interface_r_d_p_d_f_annot_1af785e713647fa4f60662b7954c21cdde)`(`[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * obj)` {#interface_r_d_p_d_f_annot_1af785e713647fa4f60662b7954c21cdde}

#### `public virtual bool `[`MoveToPage:page:`](#interface_r_d_p_d_f_annot_1a81a21a1120ca4683e5992f800a3e7ce0)`(`[`RDPDFPage`](#interface_r_d_p_d_f_page)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_annot_1a81a21a1120ca4683e5992f800a3e7ce0}

move annotation to another page.

this method require professional or premium license. this method just like invoke RDPDFPage.copyAnnot() and [removeFromPage](#interface_r_d_p_d_f_annot_1a2a406cd35f9e546336b65c05cbc75160), but less data generated. Notice: ObjsStart shall be invoked for page. 
#### Parameters
* `page` page destination. returned from RDPDFDoc.page(). 

* `rect` [left, top, right, bottom] in PDF coordinate in destination page. 

#### Returns
true or false.

#### `public virtual BOOL `[`canMoveAnnot`](#interface_r_d_p_d_f_annot_1a98484af77fce976cdf39e56edd7bb608)`()` {#interface_r_d_p_d_f_annot_1a98484af77fce976cdf39e56edd7bb608}

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`getRef`](#interface_r_d_p_d_f_annot_1acd144063409d7ba0a56c5afe458dc1ec)`()` {#interface_r_d_p_d_f_annot_1acd144063409d7ba0a56c5afe458dc1ec}

#### `protected `[`PDF_ANNOT`](#_r_d_p_d_f_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` `[`m_handle`](#interface_r_d_p_d_f_annot_1a015879cd1c03bb81902a27116c91d9f2) {#interface_r_d_p_d_f_annot_1a015879cd1c03bb81902a27116c91d9f2}

#### `protected `[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#interface_r_d_p_d_f_annot_1a6e64be1b4444a8808a47712c4889478f) {#interface_r_d_p_d_f_annot_1a6e64be1b4444a8808a47712c4889478f}

# class `RDPDFCanvas` {#interface_r_d_p_d_f_canvas}

```
class RDPDFCanvas
  : public UIView
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`setView:`](#interface_r_d_p_d_f_canvas_1a9f7dc3d96c80928b53bd7799498c03d5)`(`[`PDFLayoutView`](#interface_p_d_f_layout_view)` * view)` | 
`protected `[`PDFLayoutView`](#interface_p_d_f_layout_view)` * `[`m_view`](#interface_r_d_p_d_f_canvas_1a3d00d1800b36868dd0de8720db947a84) | 

## Members

#### `public virtual void `[`setView:`](#interface_r_d_p_d_f_canvas_1a9f7dc3d96c80928b53bd7799498c03d5)`(`[`PDFLayoutView`](#interface_p_d_f_layout_view)` * view)` {#interface_r_d_p_d_f_canvas_1a9f7dc3d96c80928b53bd7799498c03d5}

#### `protected `[`PDFLayoutView`](#interface_p_d_f_layout_view)` * `[`m_view`](#interface_r_d_p_d_f_canvas_1a3d00d1800b36868dd0de8720db947a84) {#interface_r_d_p_d_f_canvas_1a3d00d1800b36868dd0de8720db947a84}

# class `RDPDFDIB` {#interface_r_d_p_d_f_d_i_b}

```
class RDPDFDIB
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} PDF_DIB `[`handle`](#interface_r_d_p_d_f_d_i_b_1a20f33599dec5a43f105edde002aebefd) | 
`public virtual id `[`init:width:`](#interface_r_d_p_d_f_d_i_b_1aef7281d18b3eb5cc8b66b8561a8c17f3)`(int,int height)` | create a DIB object
`public virtual void `[`resize:newWidth:`](#interface_r_d_p_d_f_d_i_b_1a1ab02aa270a9ae2879e11354f7851262)`(int,int newHeight)` | resize a DIB object
`public virtual void * `[`data`](#interface_r_d_p_d_f_d_i_b_1a0f35f54d48ef1c4242baf928075d34b0)`()` | get pixels data.
`public virtual int `[`width`](#interface_r_d_p_d_f_d_i_b_1a6934e36d564962cfda897685fa32725f)`()` | get width.
`public virtual int `[`height`](#interface_r_d_p_d_f_d_i_b_1a7d80a1d4fe3a52c6f110c630a25dc94b)`()` | get height.
`public virtual void `[`erase:`](#interface_r_d_p_d_f_d_i_b_1a3dda4ead38972bb1e89639b5d5bc89d6)`(int color)` | 
`public virtual CGImageRef `[`image`](#interface_r_d_p_d_f_d_i_b_1a79808d81b11dedde5295f7836a02e010)`()` | 
`protected PDF_DIB `[`m_dib`](#interface_r_d_p_d_f_d_i_b_1ae09fb25f2785ece67dc5a3e7560f145b) | 

## Members

#### `{property} PDF_DIB `[`handle`](#interface_r_d_p_d_f_d_i_b_1a20f33599dec5a43f105edde002aebefd) {#interface_r_d_p_d_f_d_i_b_1a20f33599dec5a43f105edde002aebefd}

#### `public virtual id `[`init:width:`](#interface_r_d_p_d_f_d_i_b_1aef7281d18b3eb5cc8b66b8561a8c17f3)`(int,int height)` {#interface_r_d_p_d_f_d_i_b_1aef7281d18b3eb5cc8b66b8561a8c17f3}

create a DIB object

#### Parameters
* `width` width in pixels 

* `height` height in pixels

#### `public virtual void `[`resize:newWidth:`](#interface_r_d_p_d_f_d_i_b_1a1ab02aa270a9ae2879e11354f7851262)`(int,int newHeight)` {#interface_r_d_p_d_f_d_i_b_1a1ab02aa270a9ae2879e11354f7851262}

resize a DIB object

#### Parameters
* `newWidth` width in pixels 

* `newHeight` height in pixels

#### `public virtual void * `[`data`](#interface_r_d_p_d_f_d_i_b_1a0f35f54d48ef1c4242baf928075d34b0)`()` {#interface_r_d_p_d_f_d_i_b_1a0f35f54d48ef1c4242baf928075d34b0}

get pixels data.

#### `public virtual int `[`width`](#interface_r_d_p_d_f_d_i_b_1a6934e36d564962cfda897685fa32725f)`()` {#interface_r_d_p_d_f_d_i_b_1a6934e36d564962cfda897685fa32725f}

get width.

#### Returns
width in pixels

#### `public virtual int `[`height`](#interface_r_d_p_d_f_d_i_b_1a7d80a1d4fe3a52c6f110c630a25dc94b)`()` {#interface_r_d_p_d_f_d_i_b_1a7d80a1d4fe3a52c6f110c630a25dc94b}

get height.

#### Returns
height in pixels

#### `public virtual void `[`erase:`](#interface_r_d_p_d_f_d_i_b_1a3dda4ead38972bb1e89639b5d5bc89d6)`(int color)` {#interface_r_d_p_d_f_d_i_b_1a3dda4ead38972bb1e89639b5d5bc89d6}

#### `public virtual CGImageRef `[`image`](#interface_r_d_p_d_f_d_i_b_1a79808d81b11dedde5295f7836a02e010)`()` {#interface_r_d_p_d_f_d_i_b_1a79808d81b11dedde5295f7836a02e010}

#### `protected PDF_DIB `[`m_dib`](#interface_r_d_p_d_f_d_i_b_1ae09fb25f2785ece67dc5a3e7560f145b) {#interface_r_d_p_d_f_d_i_b_1ae09fb25f2785ece67dc5a3e7560f145b}

# class `RDPDFDoc` {#interface_r_d_p_d_f_doc}

```
class RDPDFDoc
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} PDF_DOC `[`handle`](#interface_r_d_p_d_f_doc_1a88e6033c3973113d73781cd34faf191a) | 
`public virtual int `[`open:path:`](#interface_r_d_p_d_f_doc_1ade2ea87020a263a55d985ae83cbaf905)`(NSString *,NSString * password)` | open document.
`public virtual int `[`openMem:data:data_size:`](#interface_r_d_p_d_f_doc_1a05f7c93fe06757cfe349dde1bdcb7627)`(void *,int,NSString * password)` | open document in memory.
`public virtual int `[`openStream:stream:`](#interface_r_d_p_d_f_doc_1adee25f438a802042bebd3aab162970d8)`(id< PDFStream >,NSString * password)` | open document from stream.
`public virtual int `[`openWithCert:path:cert_file:`](#interface_r_d_p_d_f_doc_1ad8a6d418cea5e3971d075970f87a7317)`(NSString *,NSString *,NSString * password)` | open PDF and decrypt PDF using public-key.
`public virtual int `[`openMemWithCert:data:data_size:cert_file:`](#interface_r_d_p_d_f_doc_1a1228890a0274701f96df373479d33e47)`(void *,int,NSString *,NSString * password)` | open document from memory and decrypt PDF using public-key.
`public virtual int `[`openStreamWithCert:stream:cert_file:`](#interface_r_d_p_d_f_doc_1a9c575391b70822d1dd480985c5de8cbc)`(id< PDFStream >,NSString *,NSString * password)` | open document from stream and decrypt PDF using public-key.
`public virtual int `[`getLinearizedStatus`](#interface_r_d_p_d_f_doc_1a00b0594191d0a027d924c5b13fb8ef02)`()` | get linearizied status.
`public virtual int `[`create:`](#interface_r_d_p_d_f_doc_1a364fe4da284bbb1fe96a791bdec39b56)`(NSString * path)` | create a empty PDF document
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](#interface_r_d_p_d_f_doc_1af6d04e13c0e551031421d4979402867b)`()` | advanced function to get reference of catalog object(root object of PDF).
`public virtual void `[`advanceReload`](#interface_r_d_p_d_f_doc_1a5591210b350fa8d29b7258a2bdd0624b)`()` | advanced function to reload document objects.
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewFlateStream:source:`](#interface_r_d_p_d_f_doc_1a0bb1293175d3eeb8a278bb61db3b20e7)`(const unsigned char *,int len)` | advanced function to create a stream using zflate compression(zlib).
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewRawStream:source:`](#interface_r_d_p_d_f_doc_1a7807f27a5a25ce9fd816c5d3ca32dce2)`(const unsigned char *,int len)` | advanced function to create a stream using raw data.
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObj`](#interface_r_d_p_d_f_doc_1aa7ac492b4735651e6825c0d4a10e8f56)`()` | advanced function to create an empty indirect object to edit.
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObjAndCopy:`](#interface_r_d_p_d_f_doc_1ae7fed90c494232b887c38cf742d4aba7)`(`[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * obj)` | advanced function to create an indirect object, and then copy source object to this indirect object.
`public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`advanceGetObj:`](#interface_r_d_p_d_f_doc_1a4cededbafa0b37e028a51f5a84afc39a)`(`[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` ref)` | advanced function to get object from Document to edit.
`public virtual bool `[`setCache:`](#interface_r_d_p_d_f_doc_1af2685a6bf37a5fda4fdf9433e288db10)`(NSString * path)` | set cache file to PDF.
`public virtual bool `[`setPageRotate:pageno:`](#interface_r_d_p_d_f_doc_1a580567efffa04da6bede9e81c683bd85)`(int,int degree)` | set page rotate.
`public virtual bool `[`runJS:js:`](#interface_r_d_p_d_f_doc_1ab2bb3a72afb64df853e2bdc9791c0650)`(NSString *,id< `[`PDFJSDelegate`](#protocol_p_d_f_j_s_delegate-p)` > del)` | run javascript, NOTICE:considering some complex js, this method is not thread-safe.
`public virtual void `[`setGenPDFA:`](#interface_r_d_p_d_f_doc_1a290a87569ede0769d9d1bdccf2893e77)`(bool gen)` | set flag to generate PDFA header when PDF_Document_Save(), PDF_Document_Save() or [PDF_Document_encryptAs()](#_r_d_p_d_f_8h_1a0f32808e623a6d18a01705d9e6d861f4) invoking.
`public virtual int `[`verifySign:`](#interface_r_d_p_d_f_doc_1a483e3777f2c67ac560a78794dcad0482)`(`[`RDPDFSign`](#interface_r_d_p_d_f_sign)` * sign)` | verify the signature a premium license is required for this method.
`public virtual bool `[`canSave`](#interface_r_d_p_d_f_doc_1ab67977afb0f89e391463deeb6d3b2097)`()` | check if document can be modified or saved.
`public virtual bool `[`isEncrypted`](#interface_r_d_p_d_f_doc_1a8f9949a1105d58a3deb97481dd0666be)`()` | is document encrypted?
`public virtual int `[`getEmbedFileCount`](#interface_r_d_p_d_f_doc_1aa549f9690af4720bc447ac0299e3b2c4)`()` | get embed files count, for document level.
`public virtual NSString * `[`getEmbedFileName:`](#interface_r_d_p_d_f_doc_1aca4855286c424840ccd156f724c636eb)`(int idx)` | get name of embed file.
`public virtual NSString * `[`getEmbedFileDesc:`](#interface_r_d_p_d_f_doc_1a6f93d468c46f41befd23a5b19638b05f)`(int idx)` | get Description of embed file.
`public virtual bool `[`getEmbedFileData:idx:`](#interface_r_d_p_d_f_doc_1abed0ad48680a285372c15d4cf03108a8)`(int,NSString * path)` | get embed file data, and save to save_path
`public virtual bool `[`delEmbedFile:`](#interface_r_d_p_d_f_doc_1afdf75b37bbd439255adf1102de9d879d)`(int idx)` | delete embed file.
`public virtual bool `[`newEmbedFile:`](#interface_r_d_p_d_f_doc_1a9c5326b83af5a144f02e333d150420d0)`(NSString * path)` | new embed file.
`public virtual int `[`getJSCount`](#interface_r_d_p_d_f_doc_1a9edc0e3c7c77c0cfdb95a345790706fd)`()` | get java script count, for document level.
`public virtual NSString * `[`getJSName:`](#interface_r_d_p_d_f_doc_1ae8b9798fa25d58249e5a42d6c3f279f7)`(int idx)` | get name of javascript.
`public virtual NSString * `[`getJS:`](#interface_r_d_p_d_f_doc_1a42a32a2e860962ead0dd4431b1c89033)`(int idx)` | get javascript.
`public virtual NSString * `[`exportForm`](#interface_r_d_p_d_f_doc_1abeda910426dcf5042dbbb485756b34bd)`()` | export form data as xml string.
`public virtual NSString * `[`exportXFDF:`](#interface_r_d_p_d_f_doc_1a06fc51e9f7e34ca2e95986e23c37551e)`(NSString * href)` | Export XFDF format to string(xml).
`public virtual bool `[`importXFDF:`](#interface_r_d_p_d_f_doc_1a684b1383c85b8d79ead7b9494945faaf)`(NSString * xfdf)` | import XFDF format data from string.
`public virtual NSString * `[`getXMP`](#interface_r_d_p_d_f_doc_1abd9044c2a841d53dcbdf1626160417e5)`()` | get XMP string from document.
`public virtual bool `[`setXMP:`](#interface_r_d_p_d_f_doc_1a59c4135c723014f10876015eac443060)`(NSString * xmp)` | set XMP string from document.
`public virtual bool `[`save`](#interface_r_d_p_d_f_doc_1a369074d7544726e18fe6b434625a1fe4)`()` | save the document.
`public virtual bool `[`saveAs:dst:`](#interface_r_d_p_d_f_doc_1a74973cc1ef385f2114c06432c0c91b4b)`(NSString *,bool rem_sec)` | save as the document to another file.
`public virtual bool `[`optimizeAs:dst:opts:`](#interface_r_d_p_d_f_doc_1a304b7637931dc714873f3bc97b0186f6)`(NSString *,const unsigned char *,float img_dpi)` | save to file using optimize flags
`public virtual bool `[`encryptAs:dst:upswd:opswd:perm:method:`](#interface_r_d_p_d_f_doc_1a3266c3717ef4ea1bb347459e80e0b03f)`(NSString *,NSString *,NSString *,int,int,unsigned char * fid)` | encrypt PDF file as another file.
`public virtual NSString * `[`meta:`](#interface_r_d_p_d_f_doc_1a3c5ad1efc810bcfedfe306b2df15f5aa)`(NSString * tag)` | get meta data for document.
`public virtual bool `[`setMeta:tag:`](#interface_r_d_p_d_f_doc_1a7bd59c43063f32504ca1b57f0b43a132)`(NSString *,NSString * val)` | set meta data for document.
`public virtual bool `[`PDFID:`](#interface_r_d_p_d_f_doc_1aa6d822e8920f61215f3fd54f8bdc271d)`(unsigned char * buf)` | get ID of PDF file.
`public virtual int `[`pageCount`](#interface_r_d_p_d_f_doc_1aef5e6695157771d5664ad4e3e0b6eee9)`()` | get pages count.
`public virtual PDF_SIZE `[`getPagesMaxSize`](#interface_r_d_p_d_f_doc_1a1ca8c7c0a5137a053589911c7d4e044f)`()` | get max width and max height of all pages.
`public virtual `[`RDPDFPage`](#interface_r_d_p_d_f_page)` * `[`page:`](#interface_r_d_p_d_f_doc_1a76ff07ec5014e14637308c70ce9f46d6)`(int pageno)` | get a Page object for page NO.
`public virtual float `[`pageWidth:`](#interface_r_d_p_d_f_doc_1ad4d9a1409605e4fb5ff44d12d0a40f84)`(int pageno)` | get page width by page NO.
`public virtual float `[`pageHeight:`](#interface_r_d_p_d_f_doc_1a8c200499b20a4c53dbce51874fd406c7)`(int pageno)` | get page height by page NO.
`public virtual NSString * `[`pageLabel:`](#interface_r_d_p_d_f_doc_1a982cccbac1305bc9c5fd653d749db9e1)`(int pageno)` | get label of page
`public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`rootOutline`](#interface_r_d_p_d_f_doc_1a61dda66ecf40f75576a9f44e9be14fc4)`()` | get first root outline item.
`public virtual bool `[`newRootOutline:label:pageno:`](#interface_r_d_p_d_f_doc_1adab0450c68378c18b85b1a8e0e6a07cd)`(NSString *,int,float top)` | new a root outline to document, it insert first root outline to Document.
`public virtual `[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * `[`newFontCID:name:`](#interface_r_d_p_d_f_doc_1a0cbe8f03109eb10a30cf12a28e017638)`(NSString *,int style)` | create a font object, used to write texts.
`public virtual `[`RDPDFDocGState`](#interface_r_d_p_d_f_doc_g_state)` * `[`newGState`](#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25)`()` | create a ExtGraphicState object, used to set alpha values.
`public virtual `[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * `[`newForm`](#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)`()` | new a form from Document level.
`public virtual `[`RDPDFPage`](#interface_r_d_p_d_f_page)` * `[`newPage:pageno:w:`](#interface_r_d_p_d_f_doc_1a92a2c9c2baeb424ddc5e5dc4fbad379e)`(int,float,float h)` | insert a page to Document if pagheno >= page_count, it do same as append.
`public virtual `[`RDPDFImportCtx`](#interface_r_d_p_d_f_import_ctx)` * `[`newImportCtx:`](#interface_r_d_p_d_f_doc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d)`(`[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` * src_doc)` | Start import operations, import page from src a premium license is required for this method.
`public virtual bool `[`movePage:pageno1:`](#interface_r_d_p_d_f_doc_1a42c5b378b35fde744c15d9b84d8587e0)`(int,int pageno2)` | move the page to other position.
`public virtual bool `[`removePage:`](#interface_r_d_p_d_f_doc_1a713d3d0e3122c1c4badd998c082229ac)`(int pageno)` | remove page by page NO.
`public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImage:img:has_alpha:`](#interface_r_d_p_d_f_doc_1ab37658702d03eb128590e83ba3703cf8)`(CGImageRef,bool,bool interpolate)` | create an image from CGImageRef Bitmap object.
`public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImage2:img:matte:`](#interface_r_d_p_d_f_doc_1a27e17d81bdb05e71493943a44f29845a)`(CGImageRef,unsigned int,bool interpolate)` | create an image from CGImageRef Bitmap object.
`public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImageJPEG:path:`](#interface_r_d_p_d_f_doc_1ac7e28ab8243aa5880e40f48ae3e72a43)`(NSString *,bool interpolate)` | create an image from JPEG/JPG file.
`public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImageJPX:path:`](#interface_r_d_p_d_f_doc_1a64b1c6bae8000f0830bc1810bdc2ee66)`(NSString *,bool interpolate)` | create an image from JPX/JPEG 2k file.
`public virtual `[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)` `[`thmExpStart:`](#interface_r_d_p_d_f_doc_1a34b4045256e32fd9d6c18de05a50b65a)`(NSString * path)` | create HTML exporter.
`public virtual bool `[`htmExpPage:exp:`](#interface_r_d_p_d_f_doc_1aca915c9ae0fc14153026c4787218e880)`(`[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)`,int pageno)` | 
`public virtual void `[`htmExpEnd:`](#interface_r_d_p_d_f_doc_1ac11c35b4a373cb518492154dc4c54f52)`(`[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)` exp)` | 
`public virtual void `[`htmExpBinEnd:`](#interface_r_d_p_d_f_doc_1a51851561876c0e5ab3913b2e73584ccf)`(`[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)` exp)` | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_1a8738d684647465862ac2081b9be11e91) | 

## Members

#### `{property} PDF_DOC `[`handle`](#interface_r_d_p_d_f_doc_1a88e6033c3973113d73781cd34faf191a) {#interface_r_d_p_d_f_doc_1a88e6033c3973113d73781cd34faf191a}

#### `public virtual int `[`open:path:`](#interface_r_d_p_d_f_doc_1ade2ea87020a263a55d985ae83cbaf905)`(NSString *,NSString * password)` {#interface_r_d_p_d_f_doc_1ade2ea87020a263a55d985ae83cbaf905}

open document.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `path` PDF file to be open. 

* `password` password or null if not need password. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openMem:data:data_size:`](#interface_r_d_p_d_f_doc_1a05f7c93fe06757cfe349dde1bdcb7627)`(void *,int,NSString * password)` {#interface_r_d_p_d_f_doc_1a05f7c93fe06757cfe349dde1bdcb7627}

open document in memory.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `data` data for whole PDF file in byte array. developers should retain array data, till document closed. 

* `data_size` data array length 

* `password` password or null. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openStream:stream:`](#interface_r_d_p_d_f_doc_1adee25f438a802042bebd3aab162970d8)`(id< PDFStream >,NSString * password)` {#interface_r_d_p_d_f_doc_1adee25f438a802042bebd3aab162970d8}

open document from stream.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `stream` PDFStream object. 

* `password` password or null. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openWithCert:path:cert_file:`](#interface_r_d_p_d_f_doc_1ad8a6d418cea5e3971d075970f87a7317)`(NSString *,NSString *,NSString * password)` {#interface_r_d_p_d_f_doc_1ad8a6d418cea5e3971d075970f87a7317}

open PDF and decrypt PDF using public-key.

this feature only enabled on signed feature version. which native libs has bigger size. 
#### Parameters
* `path` PDF file path 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

* `password` password to open cert file. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openMemWithCert:data:data_size:cert_file:`](#interface_r_d_p_d_f_doc_1a1228890a0274701f96df373479d33e47)`(void *,int,NSString *,NSString * password)` {#interface_r_d_p_d_f_doc_1a1228890a0274701f96df373479d33e47}

open document from memory and decrypt PDF using public-key.

this feature only enabled on signed feature version. which native libs has bigger size. 
#### Parameters
* `data` data for whole PDF file in byte array. developers should retain array data, till document closed. 

* `data_size` data array length 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

* `password` password to open cert file. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openStreamWithCert:stream:cert_file:`](#interface_r_d_p_d_f_doc_1a9c575391b70822d1dd480985c5de8cbc)`(id< PDFStream >,NSString *,NSString * password)` {#interface_r_d_p_d_f_doc_1a9c575391b70822d1dd480985c5de8cbc}

open document from stream and decrypt PDF using public-key.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `stream` PDFStream object. 

* `password` password or null. 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

#### Returns
err error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`getLinearizedStatus`](#interface_r_d_p_d_f_doc_1a00b0594191d0a027d924c5b13fb8ef02)`()` {#interface_r_d_p_d_f_doc_1a00b0594191d0a027d924c5b13fb8ef02}

get linearizied status.

#### Returns
0: linearized header not loaded or no linearized header.(if setOpenFlag(0); cause always return 0) 1: there is linearized header, but linearized entry checked as failed. 2: there is linearized header, linearized entry checked succeeded, but hint table is damaged.* linearized header loaded succeeded.

#### `public virtual int `[`create:`](#interface_r_d_p_d_f_doc_1a364fe4da284bbb1fe96a791bdec39b56)`(NSString * path)` {#interface_r_d_p_d_f_doc_1a364fe4da284bbb1fe96a791bdec39b56}

create a empty PDF document

#### Parameters
* `path` path to create 

#### Returns
0 or less than 0 means failed, same as Open.

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](#interface_r_d_p_d_f_doc_1af6d04e13c0e551031421d4979402867b)`()` {#interface_r_d_p_d_f_doc_1af6d04e13c0e551031421d4979402867b}

advanced function to get reference of catalog object(root object of PDF).

this method require premium license. 
#### Returns
PDF cross reference to new object, using RDPDFDoc.advanceGetObj to get Object data.

#### `public virtual void `[`advanceReload`](#interface_r_d_p_d_f_doc_1a5591210b350fa8d29b7258a2bdd0624b)`()` {#interface_r_d_p_d_f_doc_1a5591210b350fa8d29b7258a2bdd0624b}

advanced function to reload document objects.

this method require premium license. all pages object return from RDPDFDoc.Page() shall not available, after this method invoked.

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewFlateStream:source:`](#interface_r_d_p_d_f_doc_1a0bb1293175d3eeb8a278bb61db3b20e7)`(const unsigned char *,int len)` {#interface_r_d_p_d_f_doc_1a0bb1293175d3eeb8a278bb61db3b20e7}

advanced function to create a stream using zflate compression(zlib).

stream byte contents can't modified, once created. the byte contents shall auto compress and encrypt by native library. this method require premium license, and need RDPDFDoc.setCache() invoked. 
#### Parameters
* `source` source data 

* `len` source length 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewRawStream:source:`](#interface_r_d_p_d_f_doc_1a7807f27a5a25ce9fd816c5d3ca32dce2)`(const unsigned char *,int len)` {#interface_r_d_p_d_f_doc_1a7807f27a5a25ce9fd816c5d3ca32dce2}

advanced function to create a stream using raw data.

if u pass compressed data to this method, u shall modify dictionary of this stream. like "Filter" and other item from dictionary. the byte contents shall auto encrypt by native library, if document if encrypted. this method require premium license, and need RDPDFDoc.setCache() invoked. 
#### Parameters
* `source` source data 

* `len` source length 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObj`](#interface_r_d_p_d_f_doc_1aa7ac492b4735651e6825c0d4a10e8f56)`()` {#interface_r_d_p_d_f_doc_1aa7ac492b4735651e6825c0d4a10e8f56}

advanced function to create an empty indirect object to edit.

this method require premium license. 
#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObjAndCopy:`](#interface_r_d_p_d_f_doc_1ae7fed90c494232b887c38cf742d4aba7)`(`[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * obj)` {#interface_r_d_p_d_f_doc_1ae7fed90c494232b887c38cf742d4aba7}

advanced function to create an indirect object, and then copy source object to this indirect object.

this method require premium license. 
#### Parameters
* `obj` source object to be copied. 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`RDPDFObj`](#interface_r_d_p_d_f_obj)` * `[`advanceGetObj:`](#interface_r_d_p_d_f_doc_1a4cededbafa0b37e028a51f5a84afc39a)`(`[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` ref)` {#interface_r_d_p_d_f_doc_1a4cededbafa0b37e028a51f5a84afc39a}

advanced function to get object from Document to edit.

this method require premium license. 
#### Parameters
* `ref` PDF cross reference ID, which got from: [advanceNewIndirectObj](#interface_r_d_p_d_f_doc_1aa7ac492b4735651e6825c0d4a10e8f56) RDPDFDoc.advanceNewFlateStream() RDPDFDoc.advanceNewRawStream() 

#### Returns
PDF Object or null.

#### `public virtual bool `[`setCache:`](#interface_r_d_p_d_f_doc_1af2685a6bf37a5fda4fdf9433e288db10)`(NSString * path)` {#interface_r_d_p_d_f_doc_1af2685a6bf37a5fda4fdf9433e288db10}

set cache file to PDF.

a professional or premium license is required for this method. 
#### Parameters
* `path` a path to save some temporary data, compressed images and so on 

#### Returns
true or false

#### `public virtual bool `[`setPageRotate:pageno:`](#interface_r_d_p_d_f_doc_1a580567efffa04da6bede9e81c683bd85)`(int,int degree)` {#interface_r_d_p_d_f_doc_1a580567efffa04da6bede9e81c683bd85}

set page rotate.

a premium license is required for this method. 
#### Parameters
* `pageno` 0 based page NO. 

* `degree` rotate angle in degree, must be 90 * n. 

#### Returns
true or false

#### `public virtual bool `[`runJS:js:`](#interface_r_d_p_d_f_doc_1ab2bb3a72afb64df853e2bdc9791c0650)`(NSString *,id< `[`PDFJSDelegate`](#protocol_p_d_f_j_s_delegate-p)` > del)` {#interface_r_d_p_d_f_doc_1ab2bb3a72afb64df853e2bdc9791c0650}

run javascript, NOTICE:considering some complex js, this method is not thread-safe.

this method require premium license, it always return false if using other license type. 
#### Parameters
* `js` javascript string, can't be null. 

* `del` delegate for javascript running, can't be null. 

#### Returns
if js or del is null, or no premium license actived, return false. if success running, return true. otherwise, an exception shall throw to java.

#### `public virtual void `[`setGenPDFA:`](#interface_r_d_p_d_f_doc_1a290a87569ede0769d9d1bdccf2893e77)`(bool gen)` {#interface_r_d_p_d_f_doc_1a290a87569ede0769d9d1bdccf2893e77}

set flag to generate PDFA header when PDF_Document_Save(), PDF_Document_Save() or [PDF_Document_encryptAs()](#_r_d_p_d_f_8h_1a0f32808e623a6d18a01705d9e6d861f4) invoking.

#### Parameters
* `gen` flag to set to generate PDFA header

#### `public virtual int `[`verifySign:`](#interface_r_d_p_d_f_doc_1a483e3777f2c67ac560a78794dcad0482)`(`[`RDPDFSign`](#interface_r_d_p_d_f_sign)` * sign)` {#interface_r_d_p_d_f_doc_1a483e3777f2c67ac560a78794dcad0482}

verify the signature a premium license is required for this method.

#### Parameters
* `sign` signature object from getSign() 

#### Returns
0 if verify OK, others are error.

#### `public virtual bool `[`canSave`](#interface_r_d_p_d_f_doc_1ab67977afb0f89e391463deeb6d3b2097)`()` {#interface_r_d_p_d_f_doc_1ab67977afb0f89e391463deeb6d3b2097}

check if document can be modified or saved.

this always return false, if no license actived. 
#### Returns
true or false.

#### `public virtual bool `[`isEncrypted`](#interface_r_d_p_d_f_doc_1a8f9949a1105d58a3deb97481dd0666be)`()` {#interface_r_d_p_d_f_doc_1a8f9949a1105d58a3deb97481dd0666be}

is document encrypted?

#### Returns
true or false.

#### `public virtual int `[`getEmbedFileCount`](#interface_r_d_p_d_f_doc_1aa549f9690af4720bc447ac0299e3b2c4)`()` {#interface_r_d_p_d_f_doc_1aa549f9690af4720bc447ac0299e3b2c4}

get embed files count, for document level.

this method require premium license, it always return 0 if using other license type. 
#### Returns
embed files count

#### `public virtual NSString * `[`getEmbedFileName:`](#interface_r_d_p_d_f_doc_1aca4855286c424840ccd156f724c636eb)`(int idx)` {#interface_r_d_p_d_f_doc_1aca4855286c424840ccd156f724c636eb}

get name of embed file.

#### Parameters
* `idx` range in [0, [getEmbedFileCount](#interface_r_d_p_d_f_doc_1aa549f9690af4720bc447ac0299e3b2c4)] 

#### Returns
name of embed file

#### `public virtual NSString * `[`getEmbedFileDesc:`](#interface_r_d_p_d_f_doc_1a6f93d468c46f41befd23a5b19638b05f)`(int idx)` {#interface_r_d_p_d_f_doc_1a6f93d468c46f41befd23a5b19638b05f}

get Description of embed file.

#### Parameters
* `idx` range in [0, [getEmbedFileCount](#interface_r_d_p_d_f_doc_1aa549f9690af4720bc447ac0299e3b2c4)] 

#### Returns
Description of embed file

#### `public virtual bool `[`getEmbedFileData:idx:`](#interface_r_d_p_d_f_doc_1abed0ad48680a285372c15d4cf03108a8)`(int,NSString * path)` {#interface_r_d_p_d_f_doc_1abed0ad48680a285372c15d4cf03108a8}

get embed file data, and save to save_path

#### Parameters
* `idx` range in [0, [getEmbedFileCount](#interface_r_d_p_d_f_doc_1aa549f9690af4720bc447ac0299e3b2c4)] 

* `path` absolute path to save embed file. 

#### Returns
true or false.

#### `public virtual bool `[`delEmbedFile:`](#interface_r_d_p_d_f_doc_1afdf75b37bbd439255adf1102de9d879d)`(int idx)` {#interface_r_d_p_d_f_doc_1afdf75b37bbd439255adf1102de9d879d}

delete embed file.

#### Parameters
* `doc` Document object returned from PDF_Document_open 

* `index` range in [0, [PDF_Document_getEFCount()](#_r_d_p_d_f_8h_1abf5df38fe504a1dd0e5657ccb4d7bf73)) 

#### Returns
true or false

#### `public virtual bool `[`newEmbedFile:`](#interface_r_d_p_d_f_doc_1a9c5326b83af5a144f02e333d150420d0)`(NSString * path)` {#interface_r_d_p_d_f_doc_1a9c5326b83af5a144f02e333d150420d0}

new embed file.

#### Parameters
* `path` absolute path to the file to be embed. 

#### Returns
true or false

#### `public virtual int `[`getJSCount`](#interface_r_d_p_d_f_doc_1a9edc0e3c7c77c0cfdb95a345790706fd)`()` {#interface_r_d_p_d_f_doc_1a9edc0e3c7c77c0cfdb95a345790706fd}

get java script count, for document level.

this method require premium license, it always return 0 if using other license type. 
#### Returns
count

#### `public virtual NSString * `[`getJSName:`](#interface_r_d_p_d_f_doc_1ae8b9798fa25d58249e5a42d6c3f279f7)`(int idx)` {#interface_r_d_p_d_f_doc_1ae8b9798fa25d58249e5a42d6c3f279f7}

get name of javascript.

#### Parameters
* `idx` range in [0, [getJSCount](#interface_r_d_p_d_f_doc_1a9edc0e3c7c77c0cfdb95a345790706fd)] 

#### Returns
name of javascript

#### `public virtual NSString * `[`getJS:`](#interface_r_d_p_d_f_doc_1a42a32a2e860962ead0dd4431b1c89033)`(int idx)` {#interface_r_d_p_d_f_doc_1a42a32a2e860962ead0dd4431b1c89033}

get javascript.

#### Parameters
* `idx` range in [0, [getJSCount](#interface_r_d_p_d_f_doc_1a9edc0e3c7c77c0cfdb95a345790706fd)] 

#### Returns
javascript string

#### `public virtual NSString * `[`exportForm`](#interface_r_d_p_d_f_doc_1abeda910426dcf5042dbbb485756b34bd)`()` {#interface_r_d_p_d_f_doc_1abeda910426dcf5042dbbb485756b34bd}

export form data as xml string.

this method require premium license. 
#### Returns
xml string or null.

#### `public virtual NSString * `[`exportXFDF:`](#interface_r_d_p_d_f_doc_1a06fc51e9f7e34ca2e95986e23c37551e)`(NSString * href)` {#interface_r_d_p_d_f_doc_1a06fc51e9f7e34ca2e95986e23c37551e}

Export XFDF format to string(xml).

#### Parameters
* `href` reference to source PDF file, it can be null. 

#### Returns
a xml string with encoding header, defined by XFDF format.

#### `public virtual bool `[`importXFDF:`](#interface_r_d_p_d_f_doc_1a684b1383c85b8d79ead7b9494945faaf)`(NSString * xfdf)` {#interface_r_d_p_d_f_doc_1a684b1383c85b8d79ead7b9494945faaf}

import XFDF format data from string.

#### Parameters
* `xfdf` XFDF format string, that mean a xml string with encoding header. 

#### Returns
true or false.

#### `public virtual NSString * `[`getXMP`](#interface_r_d_p_d_f_doc_1abd9044c2a841d53dcbdf1626160417e5)`()` {#interface_r_d_p_d_f_doc_1abd9044c2a841d53dcbdf1626160417e5}

get XMP string from document.

#### Returns
null or XML string.

#### `public virtual bool `[`setXMP:`](#interface_r_d_p_d_f_doc_1a59c4135c723014f10876015eac443060)`(NSString * xmp)` {#interface_r_d_p_d_f_doc_1a59c4135c723014f10876015eac443060}

set XMP string from document.

this method require premium license. 
#### Parameters
* `xmp` xmp string to set. 

#### Returns
true or false.

#### `public virtual bool `[`save`](#interface_r_d_p_d_f_doc_1a369074d7544726e18fe6b434625a1fe4)`()` {#interface_r_d_p_d_f_doc_1a369074d7544726e18fe6b434625a1fe4}

save the document.

this always return false, if no license actived or standard license actived. 
#### Returns
true or false

#### `public virtual bool `[`saveAs:dst:`](#interface_r_d_p_d_f_doc_1a74973cc1ef385f2114c06432c0c91b4b)`(NSString *,bool rem_sec)` {#interface_r_d_p_d_f_doc_1a74973cc1ef385f2114c06432c0c91b4b}

save as the document to another file.

it remove any security information. this always return false, if no license actived or standard license actived. 
#### Parameters
* `dst` path to save. 

* `rem_sec` to remove security handler. 

#### Returns
true or false.

#### `public virtual bool `[`optimizeAs:dst:opts:`](#interface_r_d_p_d_f_doc_1a304b7637931dc714873f3bc97b0186f6)`(NSString *,const unsigned char *,float img_dpi)` {#interface_r_d_p_d_f_doc_1a304b7637931dc714873f3bc97b0186f6}

save to file using optimize flags

#### Parameters
* `path` dst path to save. 

* `opts` 10 elements set flags, it can pass null, if using default flag. opts[0]: 1-convert transparency group to image, this may make poor quality. opts[1]: convert flag for colored images, 0-non, 1-to jpg, 2-to jpx(reserved), 3-to zlib. opts[2]: convert flag for grayed images, 0-non, 1-to zlib compressed opts[3]: convert for mask and mono images, 0-non, 1-to zlib, 2-to jbig2 opts[4]: remove unsed objects?(ignored, set to 0 or 1 has same effect) opts[5]: remove tags?(ignored, set to 0 or 1 has same effect) opts[6]: remove thumbnail for each page? opts[7]: merge little piece of images in same area to an big image?(not support yet) opts[8]: generate linearized header? this mean web optimizing. opts[9]: generate pdf/a 

* `img_dpi` if dpi of image in page is greater than this value, image will be resized. 

#### Returns
true or false

#### `public virtual bool `[`encryptAs:dst:upswd:opswd:perm:method:`](#interface_r_d_p_d_f_doc_1a3266c3717ef4ea1bb347459e80e0b03f)`(NSString *,NSString *,NSString *,int,int,unsigned char * fid)` {#interface_r_d_p_d_f_doc_1a3266c3717ef4ea1bb347459e80e0b03f}

encrypt PDF file as another file.

this function require premium license.

#### Parameters
* `dst` full path to save. 

* `upswd` user password. 

* `opswd` owner password. 

* `perm` permission to set, see PDF reference or Document_getPermission(). 

* `method` reserved. 

* `fid` file ID to be set. must be 32 bytes long. 

#### Returns
true or false.

#### `public virtual NSString * `[`meta:`](#interface_r_d_p_d_f_doc_1a3c5ad1efc810bcfedfe306b2df15f5aa)`(NSString * tag)` {#interface_r_d_p_d_f_doc_1a3c5ad1efc810bcfedfe306b2df15f5aa}

get meta data for document.

#### Parameters
* `tag` Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate". or you can pass any key that self-defined. 

#### Returns
Meta string value, or null.

#### `public virtual bool `[`setMeta:tag:`](#interface_r_d_p_d_f_doc_1a7bd59c43063f32504ca1b57f0b43a132)`(NSString *,NSString * val)` {#interface_r_d_p_d_f_doc_1a7bd59c43063f32504ca1b57f0b43a132}

set meta data for document.

this method valid only in premium version. 
#### Parameters
* `tag` Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate". or you can pass any key that self-defined. 

* `val` string value. 

#### Returns
true or false.

#### `public virtual bool `[`PDFID:`](#interface_r_d_p_d_f_doc_1aa6d822e8920f61215f3fd54f8bdc271d)`(unsigned char * buf)` {#interface_r_d_p_d_f_doc_1aa6d822e8920f61215f3fd54f8bdc271d}

get ID of PDF file.

#### Parameters
* `buf` receive 32 bytes as PDF ID, must be 32 bytes long. 

#### Returns
true or false.

#### `public virtual int `[`pageCount`](#interface_r_d_p_d_f_doc_1aef5e6695157771d5664ad4e3e0b6eee9)`()` {#interface_r_d_p_d_f_doc_1aef5e6695157771d5664ad4e3e0b6eee9}

get pages count.

#### Returns
pages count.

#### `public virtual PDF_SIZE `[`getPagesMaxSize`](#interface_r_d_p_d_f_doc_1a1ca8c7c0a5137a053589911c7d4e044f)`()` {#interface_r_d_p_d_f_doc_1a1ca8c7c0a5137a053589911c7d4e044f}

get max width and max height of all pages.

#### Returns
2 elements container width and height values, or null if failed.

#### `public virtual `[`RDPDFPage`](#interface_r_d_p_d_f_page)` * `[`page:`](#interface_r_d_p_d_f_doc_1a76ff07ec5014e14637308c70ce9f46d6)`(int pageno)` {#interface_r_d_p_d_f_doc_1a76ff07ec5014e14637308c70ce9f46d6}

get a Page object for page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, [pageCount](#interface_r_d_p_d_f_doc_1aef5e6695157771d5664ad4e3e0b6eee9)-1] 

#### Returns
Page object

#### `public virtual float `[`pageWidth:`](#interface_r_d_p_d_f_doc_1ad4d9a1409605e4fb5ff44d12d0a40f84)`(int pageno)` {#interface_r_d_p_d_f_doc_1ad4d9a1409605e4fb5ff44d12d0a40f84}

get page width by page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, GetPageCount()-1] 

#### Returns
width value.

#### `public virtual float `[`pageHeight:`](#interface_r_d_p_d_f_doc_1a8c200499b20a4c53dbce51874fd406c7)`(int pageno)` {#interface_r_d_p_d_f_doc_1a8c200499b20a4c53dbce51874fd406c7}

get page height by page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, GetPageCount()-1] 

#### Returns
height value.

#### `public virtual NSString * `[`pageLabel:`](#interface_r_d_p_d_f_doc_1a982cccbac1305bc9c5fd653d749db9e1)`(int pageno)` {#interface_r_d_p_d_f_doc_1a982cccbac1305bc9c5fd653d749db9e1}

get label of page

#### Parameters
* `pageno` 0 based page index number 

#### Returns
json string or pure text. for json: name is style name of number. for example: {"D":2} is "2" {"R":3} is "III" {"r":4} is "iv" {"A":5} is "E" {"a":6} is "f" for pure text: the text is the label.

#### `public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`rootOutline`](#interface_r_d_p_d_f_doc_1a61dda66ecf40f75576a9f44e9be14fc4)`()` {#interface_r_d_p_d_f_doc_1a61dda66ecf40f75576a9f44e9be14fc4}

get first root outline item.

#### Returns
handle value of first root outline item. or null if no outlines.

#### `public virtual bool `[`newRootOutline:label:pageno:`](#interface_r_d_p_d_f_doc_1adab0450c68378c18b85b1a8e0e6a07cd)`(NSString *,int,float top)` {#interface_r_d_p_d_f_doc_1adab0450c68378c18b85b1a8e0e6a07cd}

new a root outline to document, it insert first root outline to Document.

the old first root outline, shall be next of this outline. 
#### Parameters
* `label` label to display 

* `pageno` pageno to jump 

* `top` y position in PDF coordinate 

#### Returns
true or false

#### `public virtual `[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * `[`newFontCID:name:`](#interface_r_d_p_d_f_doc_1a0cbe8f03109eb10a30cf12a28e017638)`(NSString *,int style)` {#interface_r_d_p_d_f_doc_1a0cbe8f03109eb10a30cf12a28e017638}

create a font object, used to write texts.

a premium license is required for this method. 
#### Parameters
* `name` font name exists in font list. using Global.getFaceCount(), Global.getFaceName() to enumerate fonts. 

* `style` (style&1) means bold (style&2) means Italic (style&8) means embed (style&16) means vertical writing, mostly used in Asia fonts. 

#### Returns
DocFont object or null is failed.

#### `public virtual `[`RDPDFDocGState`](#interface_r_d_p_d_f_doc_g_state)` * `[`newGState`](#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25)`()` {#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25}

create a ExtGraphicState object, used to set alpha values.

a premium license is required for this method. 
#### Returns
DocGState object or null.

#### `public virtual `[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * `[`newForm`](#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)`()` {#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c}

new a form from Document level.

this method require RDPDFDoc.setCache invoked. 
#### Returns
DocForm object or null.

#### `public virtual `[`RDPDFPage`](#interface_r_d_p_d_f_page)` * `[`newPage:pageno:w:`](#interface_r_d_p_d_f_doc_1a92a2c9c2baeb424ddc5e5dc4fbad379e)`(int,float,float h)` {#interface_r_d_p_d_f_doc_1a92a2c9c2baeb424ddc5e5dc4fbad379e}

insert a page to Document if pagheno >= page_count, it do same as append.

otherwise, insert to pageno. a premium license is required for this method. 
#### Parameters
* `pageno` 0 based page NO. 

* `w` page width in PDF coordinate 

* `h` page height in PDF coordinate 

#### Returns
Page object or null means failed.

#### `public virtual `[`RDPDFImportCtx`](#interface_r_d_p_d_f_import_ctx)` * `[`newImportCtx:`](#interface_r_d_p_d_f_doc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d)`(`[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` * src_doc)` {#interface_r_d_p_d_f_doc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d}

Start import operations, import page from src a premium license is required for this method.

you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked. 
#### Parameters
* `src_doc` source Document object that opened. 

#### Returns
a context object used in ImportPage.

#### `public virtual bool `[`movePage:pageno1:`](#interface_r_d_p_d_f_doc_1a42c5b378b35fde744c15d9b84d8587e0)`(int,int pageno2)` {#interface_r_d_p_d_f_doc_1a42c5b378b35fde744c15d9b84d8587e0}

move the page to other position.

a premium license is required for this method. 
#### Parameters
* `pageno1` page NO, move from 

* `pageno2` page NO, move to 

#### Returns
true or false

#### `public virtual bool `[`removePage:`](#interface_r_d_p_d_f_doc_1a713d3d0e3122c1c4badd998c082229ac)`(int pageno)` {#interface_r_d_p_d_f_doc_1a713d3d0e3122c1c4badd998c082229ac}

remove page by page NO.

a premium license is required for this method. 
#### Parameters
* `pageno` 0 based page NO. 

#### Returns
true or false

#### `public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImage:img:has_alpha:`](#interface_r_d_p_d_f_doc_1ab37658702d03eb128590e83ba3703cf8)`(CGImageRef,bool,bool interpolate)` {#interface_r_d_p_d_f_doc_1ab37658702d03eb128590e83ba3703cf8}

create an image from CGImageRef Bitmap object.

#### Parameters
* `img` CGImageRef Bitmap object 

* `has_alpha` generate alpha channel information? 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
[RDPDFDocImage](#interface_r_d_p_d_f_doc_image) object or null.

#### `public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImage2:img:matte:`](#interface_r_d_p_d_f_doc_1a27e17d81bdb05e71493943a44f29845a)`(CGImageRef,unsigned int,bool interpolate)` {#interface_r_d_p_d_f_doc_1a27e17d81bdb05e71493943a44f29845a}

create an image from CGImageRef Bitmap object.

this method will generate an image with alpha channel. 
#### Parameters
* `img` CGImageRef Bitmap object 

* `matte` matte value. 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
[RDPDFDocImage](#interface_r_d_p_d_f_doc_image) object or null.

#### `public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImageJPEG:path:`](#interface_r_d_p_d_f_doc_1ac7e28ab8243aa5880e40f48ae3e72a43)`(NSString *,bool interpolate)` {#interface_r_d_p_d_f_doc_1ac7e28ab8243aa5880e40f48ae3e72a43}

create an image from JPEG/JPG file.

supported image color space: GRAY RGB CMYK a professional or premium license is required for this method. 
#### Parameters
* `path` path to JPEG file. 

#### Returns
DocImage object or null.

#### `public virtual `[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * `[`newImageJPX:path:`](#interface_r_d_p_d_f_doc_1a64b1c6bae8000f0830bc1810bdc2ee66)`(NSString *,bool interpolate)` {#interface_r_d_p_d_f_doc_1a64b1c6bae8000f0830bc1810bdc2ee66}

create an image from JPX/JPEG 2k file.

a professional or premium license is required for this method. 
#### Parameters
* `path` path to JPX file. 

#### Returns
DocImage object or null.

#### `public virtual `[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)` `[`thmExpStart:`](#interface_r_d_p_d_f_doc_1a34b4045256e32fd9d6c18de05a50b65a)`(NSString * path)` {#interface_r_d_p_d_f_doc_1a34b4045256e32fd9d6c18de05a50b65a}

create HTML exporter.

#### Parameters
* `path` base path for html directory, if path = "/sdcard/exp", then the html, javascript file, and css file shall generate to this directory.

#### Returns
html exporter object

#### `public virtual bool `[`htmExpPage:exp:`](#interface_r_d_p_d_f_doc_1aca915c9ae0fc14153026c4787218e880)`(`[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)`,int pageno)` {#interface_r_d_p_d_f_doc_1aca915c9ae0fc14153026c4787218e880}

#### `public virtual void `[`htmExpEnd:`](#interface_r_d_p_d_f_doc_1ac11c35b4a373cb518492154dc4c54f52)`(`[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)` exp)` {#interface_r_d_p_d_f_doc_1ac11c35b4a373cb518492154dc4c54f52}

#### `public virtual void `[`htmExpBinEnd:`](#interface_r_d_p_d_f_doc_1a51851561876c0e5ab3913b2e73584ccf)`(`[`PDF_HTML_EXPORTER`](#_r_d_p_d_f_8h_1a08508807fd2725f162e8d4b701362a5a)` exp)` {#interface_r_d_p_d_f_doc_1a51851561876c0e5ab3913b2e73584ccf}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_1a8738d684647465862ac2081b9be11e91) {#interface_r_d_p_d_f_doc_1a8738d684647465862ac2081b9be11e91}

# class `RDPDFDocFont` {#interface_r_d_p_d_f_doc_font}

```
class RDPDFDocFont
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC_FONT`](#_r_d_p_d_f_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`handle`](#interface_r_d_p_d_f_doc_font_1ab28e40f30de6bbbd2aeeb4f80890832e) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_font_1ac972013f180a0fae35ec76b49dd587fc)`(PDF_DOC,`[`PDF_DOC_FONT`](#_r_d_p_d_f_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` handle)` | create an Font object.
`public virtual float `[`ascent`](#interface_r_d_p_d_f_doc_font_1aa3b9af3e7851e5b73a1220b9dc188c3f)`()` | get font ascent
`public virtual float `[`descent`](#interface_r_d_p_d_f_doc_font_1abd7c79a036a2ebdc974799c23f7c27c9)`()` | get font descent
`protected `[`PDF_DOC_FONT`](#_r_d_p_d_f_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`m_handle`](#interface_r_d_p_d_f_doc_font_1a0824e1344a4e8890834f9134d3154686) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_font_1a89cb29ab1a3cf1684b416ae50cc35b51) | 

## Members

#### `{property} `[`PDF_DOC_FONT`](#_r_d_p_d_f_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`handle`](#interface_r_d_p_d_f_doc_font_1ab28e40f30de6bbbd2aeeb4f80890832e) {#interface_r_d_p_d_f_doc_font_1ab28e40f30de6bbbd2aeeb4f80890832e}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_font_1ac972013f180a0fae35ec76b49dd587fc)`(PDF_DOC,`[`PDF_DOC_FONT`](#_r_d_p_d_f_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` handle)` {#interface_r_d_p_d_f_doc_font_1ac972013f180a0fae35ec76b49dd587fc}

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

#### `protected `[`PDF_DOC_FONT`](#_r_d_p_d_f_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`m_handle`](#interface_r_d_p_d_f_doc_font_1a0824e1344a4e8890834f9134d3154686) {#interface_r_d_p_d_f_doc_font_1a0824e1344a4e8890834f9134d3154686}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_font_1a89cb29ab1a3cf1684b416ae50cc35b51) {#interface_r_d_p_d_f_doc_font_1a89cb29ab1a3cf1684b416ae50cc35b51}

# class `RDPDFDocForm` {#interface_r_d_p_d_f_doc_form}

```
class RDPDFDocForm
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC_FORM`](#_r_d_p_d_f_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`handle`](#interface_r_d_p_d_f_doc_form_1af981907ae2ebf5d3f0e8fd6452035891) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_form_1a6c1178ef1c161c8b40eff5fa9a07c0f1)`(PDF_DOC,`[`PDF_DOC_FORM`](#_r_d_p_d_f_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` handle)` | create a Form object.
`public virtual `[`PDF_PAGE_FONT`](#_r_d_p_d_f_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](#interface_r_d_p_d_f_doc_form_1add644756e2d1629604f2bfe22b494c4e)`(`[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * font)` | add font as resource of form.
`public virtual `[`PDF_PAGE_IMAGE`](#_r_d_p_d_f_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](#interface_r_d_p_d_f_doc_form_1a664be7eb6984609b4759b76d18b76a41)`(`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * img)` | add image as resource of form.
`public virtual `[`PDF_PAGE_GSTATE`](#_r_d_p_d_f_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](#interface_r_d_p_d_f_doc_form_1a7d4e12ad0d24977d56ca7eff38d6a908)`(`[`RDPDFDocGState`](#interface_r_d_p_d_f_doc_g_state)` * gs)` | add Graphic State as resource of form.
`public virtual `[`PDF_PAGE_FORM`](#_r_d_p_d_f_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](#interface_r_d_p_d_f_doc_form_1a75bc5a59f3839be3fc886ca4eb593d9e)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * form)` | add sub-form as resource of form.
`public virtual void `[`setContent:x:y:w:h:`](#interface_r_d_p_d_f_doc_form_1a2124a64954b851a3e3d196f900ce06c4)`(float,float,float,float,`[`RDPDFPageContent`](#interface_r_d_p_d_f_page_content)` * content)` | set content of form, need a box defined in form the box define edge of form area, which PageContent object includes.
`public virtual void `[`setTransparency:isolate:`](#interface_r_d_p_d_f_doc_form_1a7e2354ac50b0d3683b251e3ad85df208)`(bool,bool knockout)` | set this form as transparency.
`protected `[`PDF_DOC_FORM`](#_r_d_p_d_f_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`m_handle`](#interface_r_d_p_d_f_doc_form_1a809c664ff824066c3f64cbdde370bdcd) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_form_1abd78a698a925b43355f0ab237f557bb3) | 

## Members

#### `{property} `[`PDF_DOC_FORM`](#_r_d_p_d_f_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`handle`](#interface_r_d_p_d_f_doc_form_1af981907ae2ebf5d3f0e8fd6452035891) {#interface_r_d_p_d_f_doc_form_1af981907ae2ebf5d3f0e8fd6452035891}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_form_1a6c1178ef1c161c8b40eff5fa9a07c0f1)`(PDF_DOC,`[`PDF_DOC_FORM`](#_r_d_p_d_f_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` handle)` {#interface_r_d_p_d_f_doc_form_1a6c1178ef1c161c8b40eff5fa9a07c0f1}

create a Form object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` GState handle.

#### `public virtual `[`PDF_PAGE_FONT`](#_r_d_p_d_f_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](#interface_r_d_p_d_f_doc_form_1add644756e2d1629604f2bfe22b494c4e)`(`[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * font)` {#interface_r_d_p_d_f_doc_form_1add644756e2d1629604f2bfe22b494c4e}

add font as resource of form.

a premium license is required for this method. 
#### Parameters
* `font` returned by Document_NewFontCID() 

#### Returns
resource handle

#### `public virtual `[`PDF_PAGE_IMAGE`](#_r_d_p_d_f_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](#interface_r_d_p_d_f_doc_form_1a664be7eb6984609b4759b76d18b76a41)`(`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * img)` {#interface_r_d_p_d_f_doc_form_1a664be7eb6984609b4759b76d18b76a41}

add image as resource of form.

a premium license is required for this method. 
#### Parameters
* `image` returned by Document_NewImage 

#### Returns
resource handle

#### `public virtual `[`PDF_PAGE_GSTATE`](#_r_d_p_d_f_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](#interface_r_d_p_d_f_doc_form_1a7d4e12ad0d24977d56ca7eff38d6a908)`(`[`RDPDFDocGState`](#interface_r_d_p_d_f_doc_g_state)` * gs)` {#interface_r_d_p_d_f_doc_form_1a7d4e12ad0d24977d56ca7eff38d6a908}

add Graphic State as resource of form.

a premium license is required for this method. 
#### Parameters
* `gs` returned by Document_newGState() 

#### Returns
resource handle

#### `public virtual `[`PDF_PAGE_FORM`](#_r_d_p_d_f_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](#interface_r_d_p_d_f_doc_form_1a75bc5a59f3839be3fc886ca4eb593d9e)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * form)` {#interface_r_d_p_d_f_doc_form_1a75bc5a59f3839be3fc886ca4eb593d9e}

add sub-form as resource of form.

a premium license is required for this method. 
#### Parameters
* `form` destination form 

#### Returns
resource handle

#### `public virtual void `[`setContent:x:y:w:h:`](#interface_r_d_p_d_f_doc_form_1a2124a64954b851a3e3d196f900ce06c4)`(float,float,float,float,`[`RDPDFPageContent`](#interface_r_d_p_d_f_page_content)` * content)` {#interface_r_d_p_d_f_doc_form_1a2124a64954b851a3e3d196f900ce06c4}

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

#### `protected `[`PDF_DOC_FORM`](#_r_d_p_d_f_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`m_handle`](#interface_r_d_p_d_f_doc_form_1a809c664ff824066c3f64cbdde370bdcd) {#interface_r_d_p_d_f_doc_form_1a809c664ff824066c3f64cbdde370bdcd}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_form_1abd78a698a925b43355f0ab237f557bb3) {#interface_r_d_p_d_f_doc_form_1abd78a698a925b43355f0ab237f557bb3}

# class `RDPDFDocGState` {#interface_r_d_p_d_f_doc_g_state}

```
class RDPDFDocGState
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC_GSTATE`](#_r_d_p_d_f_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`handle`](#interface_r_d_p_d_f_doc_g_state_1a50d7699214a7cd9e07be1efa048d484b) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_g_state_1a8b4c2f6b12a264d4c0d0219d2bc14a5f)`(PDF_DOC,`[`PDF_DOC_GSTATE`](#_r_d_p_d_f_8h_1a46099e332c61032dddcb3c585cc9371c)` handle)` | create an Graphic State object.
`public virtual bool `[`setStrokeAlpha:`](#interface_r_d_p_d_f_doc_g_state_1a9bbef20bb6523a81e450120308a43312)`(int alpha)` | set alpha value for stroke.
`public virtual bool `[`setFillAlpha:`](#interface_r_d_p_d_f_doc_g_state_1abd45cd29309c9794fbfd0d75d2393be9)`(int alpha)` | set alpha value for fill.
`public virtual bool `[`setStrokeDash:dash:dash_cnt:`](#interface_r_d_p_d_f_doc_g_state_1a12d4bb532adc12b0cb8d26c90d249372)`(const float *,int,float phase)` | set dash for stroke operation.
`public virtual bool `[`setBlendMode:`](#interface_r_d_p_d_f_doc_g_state_1a38788b50e3dfb8386a313c2be52244e2)`(int bmode)` | set blend mode to graphic state.
`protected `[`PDF_DOC_GSTATE`](#_r_d_p_d_f_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`m_handle`](#interface_r_d_p_d_f_doc_g_state_1ae411875b97b2a5f70dc3e02eab437b58) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_g_state_1a41045badfcb70bd86090cb4009927b6f) | 

## Members

#### `{property} `[`PDF_DOC_GSTATE`](#_r_d_p_d_f_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`handle`](#interface_r_d_p_d_f_doc_g_state_1a50d7699214a7cd9e07be1efa048d484b) {#interface_r_d_p_d_f_doc_g_state_1a50d7699214a7cd9e07be1efa048d484b}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_g_state_1a8b4c2f6b12a264d4c0d0219d2bc14a5f)`(PDF_DOC,`[`PDF_DOC_GSTATE`](#_r_d_p_d_f_8h_1a46099e332c61032dddcb3c585cc9371c)` handle)` {#interface_r_d_p_d_f_doc_g_state_1a8b4c2f6b12a264d4c0d0219d2bc14a5f}

create an Graphic State object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` GState handle.

#### `public virtual bool `[`setStrokeAlpha:`](#interface_r_d_p_d_f_doc_g_state_1a9bbef20bb6523a81e450120308a43312)`(int alpha)` {#interface_r_d_p_d_f_doc_g_state_1a9bbef20bb6523a81e450120308a43312}

set alpha value for stroke.

#### Parameters
* `alpha` alpha value in range [0, 255].

#### Returns
true or false.

#### `public virtual bool `[`setFillAlpha:`](#interface_r_d_p_d_f_doc_g_state_1abd45cd29309c9794fbfd0d75d2393be9)`(int alpha)` {#interface_r_d_p_d_f_doc_g_state_1abd45cd29309c9794fbfd0d75d2393be9}

set alpha value for fill.

#### Parameters
* `alpha` alpha value in range [0, 255].

#### Returns
true or false.

#### `public virtual bool `[`setStrokeDash:dash:dash_cnt:`](#interface_r_d_p_d_f_doc_g_state_1a12d4bb532adc12b0cb8d26c90d249372)`(const float *,int,float phase)` {#interface_r_d_p_d_f_doc_g_state_1a12d4bb532adc12b0cb8d26c90d249372}

set dash for stroke operation.

#### Parameters
* `dash` dash array, if null, means set to solid. 

* `dash_cnt` dash array length 

* `phase` phase value, mostly, it is 0. 

#### Returns
true or false. eaxmple: [2, 1], 0 means 2 on, 1 off, 2 on, 1 off, … [2, 1], 0.5 means 1.5 on, 1 off, 2 on 1 off, … for more details, plz see PDF-Reference 1.7 (4.3.2) Line Dash Pattern.

#### `public virtual bool `[`setBlendMode:`](#interface_r_d_p_d_f_doc_g_state_1a38788b50e3dfb8386a313c2be52244e2)`(int bmode)` {#interface_r_d_p_d_f_doc_g_state_1a38788b50e3dfb8386a313c2be52244e2}

set blend mode to graphic state.

#### Parameters
* `bmode` 2:Multipy 3:Screen 4:Overlay 5:Darken 6:Lighten 7:ColorDodge 8:ColorBurn 9:Difference 10:Exclusion 11:Hue 12:Saturation 13:Color 14:Luminosity others:Normal 

#### Returns
true or false.

#### `protected `[`PDF_DOC_GSTATE`](#_r_d_p_d_f_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`m_handle`](#interface_r_d_p_d_f_doc_g_state_1ae411875b97b2a5f70dc3e02eab437b58) {#interface_r_d_p_d_f_doc_g_state_1ae411875b97b2a5f70dc3e02eab437b58}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_g_state_1a41045badfcb70bd86090cb4009927b6f) {#interface_r_d_p_d_f_doc_g_state_1a41045badfcb70bd86090cb4009927b6f}

# class `RDPDFDocImage` {#interface_r_d_p_d_f_doc_image}

```
class RDPDFDocImage
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC_IMAGE`](#_r_d_p_d_f_8h_1aa27f91a69e47c2d2f6e9c3a7e7d4c212)` `[`handle`](#interface_r_d_p_d_f_doc_image_1a4483f784134c157c7fce9936056906a5) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_image_1ac5ef43c45d6ae4e8a406e4e827abb773)`(PDF_DOC,`[`PDF_DOC_IMAGE`](#_r_d_p_d_f_8h_1aa27f91a69e47c2d2f6e9c3a7e7d4c212)` handle)` | create an Image object.
`protected `[`PDF_DOC_IMAGE`](#_r_d_p_d_f_8h_1aa27f91a69e47c2d2f6e9c3a7e7d4c212)` `[`m_handle`](#interface_r_d_p_d_f_doc_image_1ad6c637682c2666ac38cc39820890505a) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_image_1ae0696bb48d496f20a37ad105c422802d) | 

## Members

#### `{property} `[`PDF_DOC_IMAGE`](#_r_d_p_d_f_8h_1aa27f91a69e47c2d2f6e9c3a7e7d4c212)` `[`handle`](#interface_r_d_p_d_f_doc_image_1a4483f784134c157c7fce9936056906a5) {#interface_r_d_p_d_f_doc_image_1a4483f784134c157c7fce9936056906a5}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_doc_image_1ac5ef43c45d6ae4e8a406e4e827abb773)`(PDF_DOC,`[`PDF_DOC_IMAGE`](#_r_d_p_d_f_8h_1aa27f91a69e47c2d2f6e9c3a7e7d4c212)` handle)` {#interface_r_d_p_d_f_doc_image_1ac5ef43c45d6ae4e8a406e4e827abb773}

create an Image object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` IMAGE handle.

#### `protected `[`PDF_DOC_IMAGE`](#_r_d_p_d_f_8h_1aa27f91a69e47c2d2f6e9c3a7e7d4c212)` `[`m_handle`](#interface_r_d_p_d_f_doc_image_1ad6c637682c2666ac38cc39820890505a) {#interface_r_d_p_d_f_doc_image_1ad6c637682c2666ac38cc39820890505a}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_image_1ae0696bb48d496f20a37ad105c422802d) {#interface_r_d_p_d_f_doc_image_1ae0696bb48d496f20a37ad105c422802d}

# class `RDPDFEditNode` {#interface_r_d_p_d_f_edit_node}

```
class RDPDFEditNode
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_EDITNODE`](#_r_d_p_d_f_8h_1a4d73e3b3a88f092a777360903d169b00)` `[`handle`](#interface_r_d_p_d_f_edit_node_1af603cfe145a7142dbc0c4795a34583f6) | 
`public virtual id `[`init:`](#interface_r_d_p_d_f_edit_node_1affad4d3c1ea549c9abea75327f6e60cc)`(`[`PDF_EDITNODE`](#_r_d_p_d_f_8h_1a4d73e3b3a88f092a777360903d169b00)` node)` | 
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
`protected `[`PDF_EDITNODE`](#_r_d_p_d_f_8h_1a4d73e3b3a88f092a777360903d169b00)` `[`m_node`](#interface_r_d_p_d_f_edit_node_1a74d06d3f0c6f2e37a8e63cb63886a1eb) | 

## Members

#### `{property} `[`PDF_EDITNODE`](#_r_d_p_d_f_8h_1a4d73e3b3a88f092a777360903d169b00)` `[`handle`](#interface_r_d_p_d_f_edit_node_1af603cfe145a7142dbc0c4795a34583f6) {#interface_r_d_p_d_f_edit_node_1af603cfe145a7142dbc0c4795a34583f6}

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_edit_node_1affad4d3c1ea549c9abea75327f6e60cc)`(`[`PDF_EDITNODE`](#_r_d_p_d_f_8h_1a4d73e3b3a88f092a777360903d169b00)` node)` {#interface_r_d_p_d_f_edit_node_1affad4d3c1ea549c9abea75327f6e60cc}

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

#### `protected `[`PDF_EDITNODE`](#_r_d_p_d_f_8h_1a4d73e3b3a88f092a777360903d169b00)` `[`m_node`](#interface_r_d_p_d_f_edit_node_1a74d06d3f0c6f2e37a8e63cb63886a1eb) {#interface_r_d_p_d_f_edit_node_1a74d06d3f0c6f2e37a8e63cb63886a1eb}

# class `RDPDFFinder` {#interface_r_d_p_d_f_finder}

```
class RDPDFFinder
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual id `[`init:`](#interface_r_d_p_d_f_finder_1a5948e3c3e3c5175895f9dfebb7ad3af8)`(`[`PDF_FINDER`](#_r_d_p_d_f_8h_1ab49459772f8513b601a0fe2cdc4786cf)` handle)` | create an finder object.
`public virtual int `[`count`](#interface_r_d_p_d_f_finder_1a185867290cd0136386a7f3b7f097df63)`()` | get found count.
`public virtual int `[`objsIndex:`](#interface_r_d_p_d_f_finder_1aa7919575d937ae96655b81f59a088041)`(int find_index)` | get char index in page, by find index.
`public virtual int `[`objsEnd:`](#interface_r_d_p_d_f_finder_1a3576591e901494e2b132cbb0f6945cf6)`(int find_index)` | get char end index in page, by find index.
`protected `[`PDF_FINDER`](#_r_d_p_d_f_8h_1ab49459772f8513b601a0fe2cdc4786cf)` `[`m_handle`](#interface_r_d_p_d_f_finder_1a617a948cee75d4bc38fd926a378bbc05) | 

## Members

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_finder_1a5948e3c3e3c5175895f9dfebb7ad3af8)`(`[`PDF_FINDER`](#_r_d_p_d_f_8h_1ab49459772f8513b601a0fe2cdc4786cf)` handle)` {#interface_r_d_p_d_f_finder_1a5948e3c3e3c5175895f9dfebb7ad3af8}

create an finder object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `handle` FINDER handle.

#### `public virtual int `[`count`](#interface_r_d_p_d_f_finder_1a185867290cd0136386a7f3b7f097df63)`()` {#interface_r_d_p_d_f_finder_1a185867290cd0136386a7f3b7f097df63}

get found count.

#### Returns
how many times found for special key string.

#### `public virtual int `[`objsIndex:`](#interface_r_d_p_d_f_finder_1aa7919575d937ae96655b81f59a088041)`(int find_index)` {#interface_r_d_p_d_f_finder_1aa7919575d937ae96655b81f59a088041}

get char index in page, by find index.

to invoke this function, developers should call Page_objsStart before. 
#### Parameters
* `find_index` find index, range: [0, [count](#interface_r_d_p_d_f_finder_1a185867290cd0136386a7f3b7f097df63) - 1]. 

#### Returns
char index in page, range: [0, [objsCount (RDPDFPage)](#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7) - 1].

#### `public virtual int `[`objsEnd:`](#interface_r_d_p_d_f_finder_1a3576591e901494e2b132cbb0f6945cf6)`(int find_index)` {#interface_r_d_p_d_f_finder_1a3576591e901494e2b132cbb0f6945cf6}

get char end index in page, by find index.

#### Parameters
* `find_index` find index, range: [0, [count](#interface_r_d_p_d_f_finder_1a185867290cd0136386a7f3b7f097df63) - 1]. 

#### Returns
char index in page, range: [0, [objsCount (RDPDFPage)](#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7) - 1].

#### `protected `[`PDF_FINDER`](#_r_d_p_d_f_8h_1ab49459772f8513b601a0fe2cdc4786cf)` `[`m_handle`](#interface_r_d_p_d_f_finder_1a617a948cee75d4bc38fd926a378bbc05) {#interface_r_d_p_d_f_finder_1a617a948cee75d4bc38fd926a378bbc05}

# class `RDPDFImportCtx` {#interface_r_d_p_d_f_import_ctx}

```
class RDPDFImportCtx
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_import_ctx_1ad7cc669950fdadce86e8d91797fd4e66)`(PDF_DOC,`[`PDF_IMPORTCTX`](#_r_d_p_d_f_8h_1a472ad99465f3968d78b743fa1c359d48)` handle)` | 
`public virtual bool `[`import:src_no:`](#interface_r_d_p_d_f_import_ctx_1a26cae94b38c31b9482182df314cadbcc)`(int,int dst_no)` | import a page to dest document.
`public virtual bool `[`import2Page:src_no:dst_no:`](#interface_r_d_p_d_f_import_ctx_1ae56dc922000ea5d8c266da0372eb674a)`(int,int,const PDF_RECT * rect)` | import a page to dest page.
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_import_ctx_1a8195eb9cbeea8b3fb6dd06d6979c74ce) | 
`protected `[`PDF_IMPORTCTX`](#_r_d_p_d_f_8h_1a472ad99465f3968d78b743fa1c359d48)` `[`m_handle`](#interface_r_d_p_d_f_import_ctx_1afd7fc8cf42c233eef3d33029fb4bde05) | 

## Members

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_import_ctx_1ad7cc669950fdadce86e8d91797fd4e66)`(PDF_DOC,`[`PDF_IMPORTCTX`](#_r_d_p_d_f_8h_1a472ad99465f3968d78b743fa1c359d48)` handle)` {#interface_r_d_p_d_f_import_ctx_1ad7cc669950fdadce86e8d91797fd4e66}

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

#### `protected `[`PDF_IMPORTCTX`](#_r_d_p_d_f_8h_1a472ad99465f3968d78b743fa1c359d48)` `[`m_handle`](#interface_r_d_p_d_f_import_ctx_1afd7fc8cf42c233eef3d33029fb4bde05) {#interface_r_d_p_d_f_import_ctx_1afd7fc8cf42c233eef3d33029fb4bde05}

# class `RDPDFInk` {#interface_r_d_p_d_f_ink}

```
class RDPDFInk
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} PDF_INK `[`handle`](#interface_r_d_p_d_f_ink_1a5d1932d51a280dbfdb37910506d1842e) | 
`public virtual id `[`init:line_width:`](#interface_r_d_p_d_f_ink_1a66798cad203174408729ff9256cd9ade)`(float,int color)` | create an ink object.
`public virtual void `[`onDown:x:`](#interface_r_d_p_d_f_ink_1a547ac8a47a26316bb1da5c97ad6c87a4)`(float,float y)` | invoked when touch down.
`public virtual void `[`onMove:x:`](#interface_r_d_p_d_f_ink_1a93aa658000002c28a0aa4e93e4584075)`(float,float y)` | invoked when moving.
`public virtual void `[`onUp:x:`](#interface_r_d_p_d_f_ink_1ad5bf14b78ef6a5a3f0c2dc8e45c7b87d)`(float,float y)` | invoked when touch up.
`public virtual int `[`nodesCount`](#interface_r_d_p_d_f_ink_1a67e972599881455b9ffa658eb1f9c8ac)`()` | get node count for ink.
`public virtual int `[`node:index:`](#interface_r_d_p_d_f_ink_1a89fed55e39b0e7799ec7f0e0f365562e)`(int,PDF_POINT * pt)` | get each node, by index example: PDF_POINT pt; int node_type = [[RDPDFInk](#interface_r_d_p_d_f_ink) node:index:&pt];
`protected PDF_INK `[`m_handle`](#interface_r_d_p_d_f_ink_1ae048bfce7f942a3498599a0bba5edc0e) | 

## Members

#### `{property} PDF_INK `[`handle`](#interface_r_d_p_d_f_ink_1a5d1932d51a280dbfdb37910506d1842e) {#interface_r_d_p_d_f_ink_1a5d1932d51a280dbfdb37910506d1842e}

#### `public virtual id `[`init:line_width:`](#interface_r_d_p_d_f_ink_1a66798cad203174408729ff9256cd9ade)`(float,int color)` {#interface_r_d_p_d_f_ink_1a66798cad203174408729ff9256cd9ade}

create an ink object.

#### Parameters
* `line_width` ink width. 

* `color` ink color in format: 0xAARRGGBB, AA is alpha, RR is Red, GG is Green, BB is Blue.

#### `public virtual void `[`onDown:x:`](#interface_r_d_p_d_f_ink_1a547ac8a47a26316bb1da5c97ad6c87a4)`(float,float y)` {#interface_r_d_p_d_f_ink_1a547ac8a47a26316bb1da5c97ad6c87a4}

invoked when touch down.

#### `public virtual void `[`onMove:x:`](#interface_r_d_p_d_f_ink_1a93aa658000002c28a0aa4e93e4584075)`(float,float y)` {#interface_r_d_p_d_f_ink_1a93aa658000002c28a0aa4e93e4584075}

invoked when moving.

#### `public virtual void `[`onUp:x:`](#interface_r_d_p_d_f_ink_1ad5bf14b78ef6a5a3f0c2dc8e45c7b87d)`(float,float y)` {#interface_r_d_p_d_f_ink_1ad5bf14b78ef6a5a3f0c2dc8e45c7b87d}

invoked when touch up.

#### `public virtual int `[`nodesCount`](#interface_r_d_p_d_f_ink_1a67e972599881455b9ffa658eb1f9c8ac)`()` {#interface_r_d_p_d_f_ink_1a67e972599881455b9ffa658eb1f9c8ac}

get node count for ink.

#### Returns
nodes count

#### `public virtual int `[`node:index:`](#interface_r_d_p_d_f_ink_1a89fed55e39b0e7799ec7f0e0f365562e)`(int,PDF_POINT * pt)` {#interface_r_d_p_d_f_ink_1a89fed55e39b0e7799ec7f0e0f365562e}

get each node, by index example: PDF_POINT pt; int node_type = [[RDPDFInk](#interface_r_d_p_d_f_ink) node:index:&pt];

#### Parameters
* `index` range [0, [nodesCount](#interface_r_d_p_d_f_ink_1a67e972599881455b9ffa658eb1f9c8ac) - 1] 

* `pt` an output value.

#### Returns
node type: 0: move to 1: line to 2: quad to, index, index + 1 are points for this operation. 3: curve to, index, index + 1, index + 2 are points for this operation. 4: close operation

#### `protected PDF_INK `[`m_handle`](#interface_r_d_p_d_f_ink_1ae048bfce7f942a3498599a0bba5edc0e) {#interface_r_d_p_d_f_ink_1ae048bfce7f942a3498599a0bba5edc0e}

# class `RDPDFMatrix` {#interface_r_d_p_d_f_matrix}

```
class RDPDFMatrix
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} PDF_MATRIX `[`handle`](#interface_r_d_p_d_f_matrix_1a60519fd3fa4f0c47eb69c1ce3cb9d0f3) | 
`public virtual id `[`init:scalex:scaley:orgx:`](#interface_r_d_p_d_f_matrix_1acb26bb9fa850669c09cb8b16d8dcd245)`(float,float,float,float orgy)` | create a Matrix object.
`public virtual id `[`init:xx:yx:xy:yy:x0:`](#interface_r_d_p_d_f_matrix_1accb7432458abccc89b3ecd2caa9ec38d)`(float,float,float,float,float,float y0)` | create a Matrix object.
`public virtual void `[`invert`](#interface_r_d_p_d_f_matrix_1a899d4d0e361eecd9ec5f999e83f4ce5f)`()` | 
`public virtual void `[`transformPath:`](#interface_r_d_p_d_f_matrix_1abc59d7e17b2085d10f8e56865fe4b9c2)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` | 
`public virtual void `[`transformInk:`](#interface_r_d_p_d_f_matrix_1a531be7ad6de9fa535ddf697e8a16c5fe)`(`[`RDPDFInk`](#interface_r_d_p_d_f_ink)` * ink)` | 
`public virtual void `[`transformRect:`](#interface_r_d_p_d_f_matrix_1a6227bf27bce556e273a177ef1bf1d112)`(PDF_RECT * rect)` | 
`public virtual void `[`transformPoint:`](#interface_r_d_p_d_f_matrix_1a820ac8697497ec4c8713a98806faf2e6)`(PDF_POINT * point)` | 
`protected PDF_MATRIX `[`m_mat`](#interface_r_d_p_d_f_matrix_1a0539f5db7a6297c9081697f6ba8c9b83) | 

## Members

#### `{property} PDF_MATRIX `[`handle`](#interface_r_d_p_d_f_matrix_1a60519fd3fa4f0c47eb69c1ce3cb9d0f3) {#interface_r_d_p_d_f_matrix_1a60519fd3fa4f0c47eb69c1ce3cb9d0f3}

#### `public virtual id `[`init:scalex:scaley:orgx:`](#interface_r_d_p_d_f_matrix_1acb26bb9fa850669c09cb8b16d8dcd245)`(float,float,float,float orgy)` {#interface_r_d_p_d_f_matrix_1acb26bb9fa850669c09cb8b16d8dcd245}

create a Matrix object.

formula like: x1 = x * sacalex + orgx; y1 = y * sacaley + orgy;

#### Parameters
* `scalex` scale value in x direction. 

* `scaley` scale value in y direction. 

* `orgx` orgin x. 

* `orgy` orgin y.

#### `public virtual id `[`init:xx:yx:xy:yy:x0:`](#interface_r_d_p_d_f_matrix_1accb7432458abccc89b3ecd2caa9ec38d)`(float,float,float,float,float,float y0)` {#interface_r_d_p_d_f_matrix_1accb7432458abccc89b3ecd2caa9ec38d}

create a Matrix object.

formula like:
    x1 = x * xx + y * xy + x0;
    y1 = y * yy + x * yx + y0;

#### `public virtual void `[`invert`](#interface_r_d_p_d_f_matrix_1a899d4d0e361eecd9ec5f999e83f4ce5f)`()` {#interface_r_d_p_d_f_matrix_1a899d4d0e361eecd9ec5f999e83f4ce5f}

#### `public virtual void `[`transformPath:`](#interface_r_d_p_d_f_matrix_1abc59d7e17b2085d10f8e56865fe4b9c2)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` {#interface_r_d_p_d_f_matrix_1abc59d7e17b2085d10f8e56865fe4b9c2}

#### `public virtual void `[`transformInk:`](#interface_r_d_p_d_f_matrix_1a531be7ad6de9fa535ddf697e8a16c5fe)`(`[`RDPDFInk`](#interface_r_d_p_d_f_ink)` * ink)` {#interface_r_d_p_d_f_matrix_1a531be7ad6de9fa535ddf697e8a16c5fe}

#### `public virtual void `[`transformRect:`](#interface_r_d_p_d_f_matrix_1a6227bf27bce556e273a177ef1bf1d112)`(PDF_RECT * rect)` {#interface_r_d_p_d_f_matrix_1a6227bf27bce556e273a177ef1bf1d112}

#### `public virtual void `[`transformPoint:`](#interface_r_d_p_d_f_matrix_1a820ac8697497ec4c8713a98806faf2e6)`(PDF_POINT * point)` {#interface_r_d_p_d_f_matrix_1a820ac8697497ec4c8713a98806faf2e6}

#### `protected PDF_MATRIX `[`m_mat`](#interface_r_d_p_d_f_matrix_1a0539f5db7a6297c9081697f6ba8c9b83) {#interface_r_d_p_d_f_matrix_1a0539f5db7a6297c9081697f6ba8c9b83}

# class `RDPDFObj` {#interface_r_d_p_d_f_obj}

```
class RDPDFObj
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_OBJ`](#_r_d_p_d_f_8h_1acbe1bfad5df45c608e6356efacf1b425)` `[`handle`](#interface_r_d_p_d_f_obj_1a80ab45b915a5129dce3ed473744c426c) | 
`public virtual id `[`init:`](#interface_r_d_p_d_f_obj_1ad994f9a5912ab4e3c8d666f40e13d000)`(`[`PDF_OBJ`](#_r_d_p_d_f_8h_1acbe1bfad5df45c608e6356efacf1b425)` obj)` | 
`public virtual id `[`init`](#interface_r_d_p_d_f_obj_1a81f6f1c2ccdf4bcef06c02c54d11295f)`()` | 
`public virtual int `[`getType`](#interface_r_d_p_d_f_obj_1a33e0ae4e7c1cff21c7dca1b84709b305)`()` | get type of object
`public virtual int `[`getIntVal`](#interface_r_d_p_d_f_obj_1ad43cfac75a2798450678fde1f0d12bca)`()` | get int value from object.
`public virtual bool `[`getBoolVal`](#interface_r_d_p_d_f_obj_1aa708a6abad57c453d81385dc5ab29da0)`()` | get boolean value from object.
`public virtual float `[`getRealVal`](#interface_r_d_p_d_f_obj_1aa70d181ab554251b1567aafd9da286fe)`()` | get float value from object.
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`getReferenceVal`](#interface_r_d_p_d_f_obj_1af26f5d4e54dbb2ce95e8586451ec576b)`()` | get cross reference from object.
`public virtual NSString * `[`getNameVal`](#interface_r_d_p_d_f_obj_1a3305f45306dddb537617c09ecf716ba9)`()` | get name value from object.
`public virtual NSString * `[`getAsciiStringVal`](#interface_r_d_p_d_f_obj_1a240241194d1fe21994e6460014105237)`()` | get string value from object.
`public virtual NSString * `[`getTextStringVal`](#interface_r_d_p_d_f_obj_1aebca67ba170c3db5b31b3b820b8857ad)`()` | get string value from object.
`public virtual const unsigned char * `[`getHexStrngVal:`](#interface_r_d_p_d_f_obj_1a3771f058ee5fa6cac3705dbbc2fec68a)`(int * plen)` | get string value from object.
`public virtual void `[`setIntVal:`](#interface_r_d_p_d_f_obj_1aafe2e54cc8d5ca5db098df37afe9e01a)`(int v)` | set int value to object, and set object type to int.
`public virtual void `[`setBoolVal:`](#interface_r_d_p_d_f_obj_1a25e5c567da2024f4a9aa88c8b7e15de0)`(bool v)` | set boolean value to object, and set object type to boolean.
`public virtual void `[`setRealVal:`](#interface_r_d_p_d_f_obj_1a7e6acd11ea9924bf23266ff316d8e117)`(float v)` | set float value to object, and set object type to float.
`public virtual void `[`setReferenceVal:`](#interface_r_d_p_d_f_obj_1a06785f27097dccc9e6f251829c6f703c)`(`[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` v)` | set cross reference to object, and set object type to reference.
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
`protected `[`PDF_OBJ`](#_r_d_p_d_f_8h_1acbe1bfad5df45c608e6356efacf1b425)` `[`m_obj`](#interface_r_d_p_d_f_obj_1ae3c41005b62ae9d47b97b31c8e9b6737) | 
`protected bool `[`m_ref`](#interface_r_d_p_d_f_obj_1af3ae1a1be378605191a15d1217f2fe0b) | 

## Members

#### `{property} `[`PDF_OBJ`](#_r_d_p_d_f_8h_1acbe1bfad5df45c608e6356efacf1b425)` `[`handle`](#interface_r_d_p_d_f_obj_1a80ab45b915a5129dce3ed473744c426c) {#interface_r_d_p_d_f_obj_1a80ab45b915a5129dce3ed473744c426c}

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_obj_1ad994f9a5912ab4e3c8d666f40e13d000)`(`[`PDF_OBJ`](#_r_d_p_d_f_8h_1acbe1bfad5df45c608e6356efacf1b425)` obj)` {#interface_r_d_p_d_f_obj_1ad994f9a5912ab4e3c8d666f40e13d000}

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

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`getReferenceVal`](#interface_r_d_p_d_f_obj_1af26f5d4e54dbb2ce95e8586451ec576b)`()` {#interface_r_d_p_d_f_obj_1af26f5d4e54dbb2ce95e8586451ec576b}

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

#### `public virtual void `[`setReferenceVal:`](#interface_r_d_p_d_f_obj_1a06785f27097dccc9e6f251829c6f703c)`(`[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` v)` {#interface_r_d_p_d_f_obj_1a06785f27097dccc9e6f251829c6f703c}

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

#### `protected `[`PDF_OBJ`](#_r_d_p_d_f_8h_1acbe1bfad5df45c608e6356efacf1b425)` `[`m_obj`](#interface_r_d_p_d_f_obj_1ae3c41005b62ae9d47b97b31c8e9b6737) {#interface_r_d_p_d_f_obj_1ae3c41005b62ae9d47b97b31c8e9b6737}

#### `protected bool `[`m_ref`](#interface_r_d_p_d_f_obj_1af3ae1a1be378605191a15d1217f2fe0b) {#interface_r_d_p_d_f_obj_1af3ae1a1be378605191a15d1217f2fe0b}

# class `RDPDFOutline` {#interface_r_d_p_d_f_outline}

```
class RDPDFOutline
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_OUTLINE`](#_r_d_p_d_f_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` `[`handle`](#interface_r_d_p_d_f_outline_1a66e977fbd5a852d87de200f8b137bc59) | 
`public virtual id `[`init:doc:`](#interface_r_d_p_d_f_outline_1ae9586b596a413a6b80546752f8459cd0)`(PDF_DOC,`[`PDF_OUTLINE`](#_r_d_p_d_f_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` handle)` | create an Outline object.
`public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`next`](#interface_r_d_p_d_f_outline_1a720eb71761bce4dc578044b8658da4f2)`()` | get next sibling outline.
`public virtual `[`RDPDFOutline`](#interface_r_d_p_d_f_outline)` * `[`child`](#interface_r_d_p_d_f_outline_1a217b8ccea1928926f1a1d73141c5f8a4)`()` | get first child outline.
`public virtual int `[`dest`](#interface_r_d_p_d_f_outline_1a20382cc62a9ee365a66a71e8bcaab38b)`()` | get dest pageno.
`public virtual NSString * `[`label`](#interface_r_d_p_d_f_outline_1a939000b22a11bfa427203b8fd2b841fa)`()` | get title of this outline.
`public virtual NSString * `[`fileLink`](#interface_r_d_p_d_f_outline_1a6503f1bb2965d26bc49e1b8e94817b83)`()` | get file link path of Outline
`public virtual NSString * `[`url`](#interface_r_d_p_d_f_outline_1aca43200d8a38b37d07d434222cb07075)`()` | get url string of Outline
`public virtual bool `[`removeFromDoc`](#interface_r_d_p_d_f_outline_1a18622b5d499f0944f7401031b43604b7)`()` | remove this outline from PDF Document.
`public virtual bool `[`addNext:label:pageno:`](#interface_r_d_p_d_f_outline_1a1aa0015a27494fcba297a1efc3052d1c)`(NSString *,int,float top)` | insert outline after of this Outline.
`public virtual bool `[`addChild:label:pageno:`](#interface_r_d_p_d_f_outline_1a19664985ba5bcb706648625530084110)`(NSString *,int,float top)` | insert outline as first child of this Outline.
`protected `[`PDF_OUTLINE`](#_r_d_p_d_f_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` `[`m_handle`](#interface_r_d_p_d_f_outline_1a2fe01ece63a7911d32d4e80fbd079668) | 
`protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_outline_1a80c882ba5edc71f5ea73b1ce114c489d) | 

## Members

#### `{property} `[`PDF_OUTLINE`](#_r_d_p_d_f_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` `[`handle`](#interface_r_d_p_d_f_outline_1a66e977fbd5a852d87de200f8b137bc59) {#interface_r_d_p_d_f_outline_1a66e977fbd5a852d87de200f8b137bc59}

#### `public virtual id `[`init:doc:`](#interface_r_d_p_d_f_outline_1ae9586b596a413a6b80546752f8459cd0)`(PDF_DOC,`[`PDF_OUTLINE`](#_r_d_p_d_f_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` handle)` {#interface_r_d_p_d_f_outline_1ae9586b596a413a6b80546752f8459cd0}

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

#### `protected `[`PDF_OUTLINE`](#_r_d_p_d_f_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` `[`m_handle`](#interface_r_d_p_d_f_outline_1a2fe01ece63a7911d32d4e80fbd079668) {#interface_r_d_p_d_f_outline_1a2fe01ece63a7911d32d4e80fbd079668}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_outline_1a80c882ba5edc71f5ea73b1ce114c489d) {#interface_r_d_p_d_f_outline_1a80c882ba5edc71f5ea73b1ce114c489d}

# class `RDPDFPage` {#interface_r_d_p_d_f_page}

```
class RDPDFPage
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`handle`](#interface_r_d_p_d_f_page_1a9ec9af15524c4cf909a50acad26825fa) | 
`public virtual id `[`init:`](#interface_r_d_p_d_f_page_1abe2acc1417b69d57a0814d4841f426ae)`(`[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` hand)` | create [RDPDFPage](#interface_r_d_p_d_f_page) object, this method is not supplied for developers, but invoked inner.
`public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](#interface_r_d_p_d_f_page_1ad2bb5c69dd6c92520186f4baeadbf5ed)`()` | advanced function to get reference of annotation object.
`public virtual void `[`advanceReload`](#interface_r_d_p_d_f_page_1abfbe4f816f341f1289e5e581c23a0a32)`()` | advanced function to reload annotation object, after advanced methods update annotation object data.
`public virtual bool `[`importAnnot:rect:dat:`](#interface_r_d_p_d_f_page_1a232c257806928f0a840babe7c5449b0c)`(const PDF_RECT *,const unsigned char *,int dat_len)` | annotation from memory(byte array) a premium license is required for this method.
`public virtual bool `[`renderThumb:`](#interface_r_d_p_d_f_page_1a41ad56e81c854dae7411c886668820d5)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` * dib)` | render thumb image to dib object.
`public virtual void `[`renderPrepare:`](#interface_r_d_p_d_f_page_1a722d47843bd4a8d1253df320690bb85f)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` * dib)` | prepare to render, this method just erase DIB to white.
`public virtual bool `[`render:dib:mat:`](#interface_r_d_p_d_f_page_1a7f07904968c724c31797565a45c20b52)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` *,int quality)` | render page to dib object.
`public virtual void `[`renderCancel`](#interface_r_d_p_d_f_page_1adbe96f2929d904398355d7aa71eb2445)`()` | set page status to cancelled and cancel render function.
`public virtual bool `[`renderIsFinished`](#interface_r_d_p_d_f_page_1ae627b70274636802f75f94d7f822e724)`()` | check if page rendering is finished.
`public virtual float `[`reflowPrepare:width:`](#interface_r_d_p_d_f_page_1ab4b7c79d4a8aa69289774e38231c2c22)`(float,float scale)` | Start Reflow.
`public virtual bool `[`reflow:dib:orgx:`](#interface_r_d_p_d_f_page_1a90661cc2305e1b110c59624081fcffb4)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,float,float orgy)` | Reflow to Bitmap object.
`public virtual int `[`getRotate`](#interface_r_d_p_d_f_page_1a9d948828abfc4eecf41404606f404b42)`()` | get rotate degree for page, example: 0 or 90
`public virtual bool `[`flatAnnots`](#interface_r_d_p_d_f_page_1a4e27faf526e594a7d5d818aa77307067)`()` | remove all annotations and display it as normal content on page.
`public virtual int `[`sign:appearence:box:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_page_1abe4a1fb6a288762171d0cba2daae51b1)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,const PDF_RECT *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` | Sign and save the PDF file.
`public virtual void `[`objsStart:`](#interface_r_d_p_d_f_page_1a6bfb24aeda9f425198807c75e28d5306)`(bool rtol)` | get text objects to memory.
`public virtual int `[`objsCount`](#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7)`()` | get chars count in this page.
`public virtual NSString * `[`objsString:from:`](#interface_r_d_p_d_f_page_1a7cd17fbc15ea45c8ad98b785aa0557bb)`(int,int to)` | get string from range.
`public virtual int `[`objsGetCharUnicode:`](#interface_r_d_p_d_f_page_1a29d2de1d38d88f5e59372132fbb8f7d6)`(int index)` | return unicode from char index
`public virtual int `[`objsAlignWord:index:`](#interface_r_d_p_d_f_page_1a4db9671562265f98231b91e2b2eaa969)`(int,int dir)` | get index aligned by word.
`public virtual void `[`objsCharRect:index:`](#interface_r_d_p_d_f_page_1a27d208bc6dad10ace0e5836932bbe690)`(int,PDF_RECT * rect)` | get char's box in PDF coordinate system, this can be invoked after ObjsStart
`public virtual int `[`objsGetCharIndex:x:`](#interface_r_d_p_d_f_page_1adb3fa5cca76e775c3b81b9640a7f6243)`(float,float y)` | get char index nearest to point
`public virtual bool `[`objsGetImageInfo:index:`](#interface_r_d_p_d_f_page_1a637e0c10db13219f7a23350ebc02adfe)`(int,int * info)` | get image information
`public virtual bool `[`objsGetImageData:index:`](#interface_r_d_p_d_f_page_1a787882f2546e2ceac992f9f6309f3b06)`(int,`[`PDF_IMAGE_DATA`](#struct_p_d_f___i_m_a_g_e___d_a_t_a)` * data)` | get image pixels and palettes
`public virtual bool `[`objsSetImageJPEGByMem:index:data:len:`](#interface_r_d_p_d_f_page_1aa627acf30106846877f84665638f3cb9)`(int,const unsigned char *,int,bool interpolate)` | set image from jpeg byte array.
`public virtual bool `[`objsRemove:range:range_cnt:`](#interface_r_d_p_d_f_page_1a281bb458d7bda8a45dd4dcef32e235aa)`(const int *,int,bool reload)` | 
`public virtual bool `[`objsSetImageData:index:pixels:w:h:stride:has_alpha:`](#interface_r_d_p_d_f_page_1acac350e72b324f2526c9afffcc6ea024)`(int,unsigned char *,int,int,int,bool,bool interpolate)` | set image data
`public virtual bool `[`objsSetImageJPEG:index:path:`](#interface_r_d_p_d_f_page_1af88e90865960fdff59a8f793e6369876)`(int,NSString *,bool interpolate)` | set image from jpeg file.
`public virtual bool `[`objsSetImageJPX:index:path:`](#interface_r_d_p_d_f_page_1a48ea7c1990bb40603bd73285dfa75907)`(int,NSString *,bool interpolate)` | set image from jpx file.
`public virtual `[`RDPDFFinder`](#interface_r_d_p_d_f_finder)` * `[`find:key:match_case:`](#interface_r_d_p_d_f_page_1a5337ad1070e23a54837af89bdcb425d3)`(NSString *,bool,bool whole_word)` | create a find session.
`public virtual `[`RDPDFFinder`](#interface_r_d_p_d_f_finder)` * `[`find2:key:match_case:whole_word:`](#interface_r_d_p_d_f_page_1a521143ab50f6a1558f08ea70dc6d1b36)`(NSString *,bool,bool,bool skip_blanks)` | create a find session.
`public virtual int `[`annotCount`](#interface_r_d_p_d_f_page_1a80f2f50c0b79b002c7506c2e62317f29)`()` | get annotations count in this page.
`public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`annotAtIndex:`](#interface_r_d_p_d_f_page_1a55b0ae14816bb092c8de9139d84c0e23)`(int index)` | get annotations by index.
`public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`annotAtPoint:x:`](#interface_r_d_p_d_f_page_1a63a59a55d07ce9bc7b11d06d6a080fac)`(float,float y)` | get annotations by PDF point.
`public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`annotByName:`](#interface_r_d_p_d_f_page_1abf2a64c72ca008f5115ea1566836db3b)`(NSString * name)` | get annotation by name.
`public virtual bool `[`copyAnnot:annot:`](#interface_r_d_p_d_f_page_1a2331ea92d6a00af6073a602e0beb227a)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` *,const PDF_RECT * rect)` | clone an annotation object to this page.
`public virtual bool `[`addAnnot:ref:`](#interface_r_d_p_d_f_page_1af3a56708dc1eb3983894b9fede88fa57)`(`[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)`,int index)` | 
`public virtual bool `[`addAnnotPopup:parent:rect:`](#interface_r_d_p_d_f_page_1ada30bb563d2fda98b0b7a9a4f735dcf3)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` *,const PDF_RECT *,bool open)` | 
`public virtual bool `[`addAnnotMarkup:index1:index2:type:`](#interface_r_d_p_d_f_page_1a58d623b7eb40920d071281cabb263b11)`(int,int,int,int color)` | add a text-markup annotation to page.
`public virtual bool `[`addAnnotInk:`](#interface_r_d_p_d_f_page_1a6b17611f35b91362481635943abca465)`(`[`RDPDFInk`](#interface_r_d_p_d_f_ink)` * ink)` | add hand-writing to page.
`public virtual bool `[`addAnnotGoto:rect:dest:`](#interface_r_d_p_d_f_page_1a440631ab2ffae00bbc5830a543f49f1d)`(const PDF_RECT *,int,float top)` | add goto-page link to page.
`public virtual bool `[`addAnnotURI:uri:`](#interface_r_d_p_d_f_page_1a88db18f9f9723bc4411a7e0e9463344f)`(NSString *,const PDF_RECT * rect)` | add URL link to page.
`public virtual bool `[`addAnnotLine:pt1:pt2:style1:style2:width:color:`](#interface_r_d_p_d_f_page_1a0a6d4b77b518a09bc7254256ea1afa74)`(const PDF_POINT *,const PDF_POINT *,int,int,float,int,int icolor)` | add line to page.
`public virtual bool `[`addAnnotRect:rect:width:color:`](#interface_r_d_p_d_f_page_1a1f7cea3d94bcb1fba3e8915df65f5d1c)`(const PDF_RECT *,float,int,int icolor)` | add rectangle to page.
`public virtual bool `[`addAnnotEllipse:rect:width:color:`](#interface_r_d_p_d_f_page_1a188220f4f93523256bcab3cf5ed76cfa)`(const PDF_RECT *,float,int,int icolor)` | add ellipse to page.
`public virtual bool `[`addAnnotPolygon:path:color:fill_color:`](#interface_r_d_p_d_f_page_1a74c661a69b2ac2d5e05a6b45290cf239)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,int,int,float width)` | add polygon to page.
`public virtual bool `[`addAnnotPolyline:path:style1:style2:color:fill_color:`](#interface_r_d_p_d_f_page_1a0aeaa7840be313a8c0de4f072fd44075)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,int,int,int,int,float width)` | add polyline to page.
`public virtual bool `[`addAnnotNote:`](#interface_r_d_p_d_f_page_1a90490ee610321f780d446983bcccd677)`(const PDF_POINT * pt)` | add a sticky text annotation to page.
`public virtual bool `[`addAnnotStamp:icon:`](#interface_r_d_p_d_f_page_1a9738d9d83204fd6c788d13530e53603a)`(int,const PDF_RECT * rect)` | add an Rubber Stamp to page.
`public virtual bool `[`addAnnotBitmap0:mat:dimage:`](#interface_r_d_p_d_f_page_1ac5b49ccd964e21df74133cc1666c08ab)`(`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` *,`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` *,const PDF_RECT * rect)` | add bitmap annotation to page to invoke this function, developers should call RDPDFPage.objsStart or RDPDFPage.render before.
`public virtual bool `[`addAnnotBitmap:dimage:`](#interface_r_d_p_d_f_page_1a39439b231b5264d8ec62088be071e344)`(`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` *,const PDF_RECT * rect)` | 
`public virtual bool `[`addAnnotRichMedia:path_player:path_content:type:dimage:`](#interface_r_d_p_d_f_page_1a6880779501b1097a94b7a2ad3bce1d5c)`(NSString *,NSString *,int,`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` *,const PDF_RECT * rect)` | add a RichMedia annotation to page.
`public virtual bool `[`addAnnotAttachment:att:icon:`](#interface_r_d_p_d_f_page_1a0a5ba3a92e887eac5031efd5bd035930)`(NSString *,int,const PDF_RECT * rect)` | add a file as an attachment to page.
`public virtual `[`PDF_PAGE_FONT`](#_r_d_p_d_f_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](#interface_r_d_p_d_f_page_1a70fe87b5e2d300adc60890c5a193d62b)`(`[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * font)` | add a font as resource of this page.
`public virtual `[`PDF_PAGE_IMAGE`](#_r_d_p_d_f_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](#interface_r_d_p_d_f_page_1a5be25fc435291068340b7757fe30be29)`(`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * image)` | add an image as resource of this page.
`public virtual `[`PDF_PAGE_GSTATE`](#_r_d_p_d_f_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](#interface_r_d_p_d_f_page_1ab759f627b1291233b24183ee226a3547)`(`[`RDPDFDocGState`](#interface_r_d_p_d_f_doc_g_state)` * gstate)` | add GraphicState as resource of this page.
`public virtual `[`PDF_PAGE_FORM`](#_r_d_p_d_f_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](#interface_r_d_p_d_f_page_1ab8535ff10f0dd93c342dfff7c0278e92)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * form)` | add sub-form as resource of form.
`public virtual bool `[`addContent:content:`](#interface_r_d_p_d_f_page_1aef019e62c22e51554fbe14397c5d4696)`(`[`RDPDFPageContent`](#interface_r_d_p_d_f_page_content)` *,bool flush)` | add content stream to this page.
`public virtual bool `[`addAnnotEditText:`](#interface_r_d_p_d_f_page_1ab013d05c2ad2ea025ef36664fa6482c4)`(const PDF_RECT * rect)` | add an edit-box.
`public virtual int `[`getPGEditorNodeCount`](#interface_r_d_p_d_f_page_1a1dc5824eb8175d7bd5f2c1f419b4c467)`()` | 
`public virtual void `[`setPGEditorNodeModified:`](#interface_r_d_p_d_f_page_1a4e8f2afbef73a172238c5873c7bf2d11)`(bool modified)` | 
`public virtual `[`RDPDFEditNode`](#interface_r_d_p_d_f_edit_node)` * `[`getPGEditorNode:`](#interface_r_d_p_d_f_page_1af8fcca1426f7eb9067c1b5136f8f9a0d)`(int index)` | 
`public virtual `[`RDPDFEditNode`](#interface_r_d_p_d_f_edit_node)` * `[`getPGEditorNode:pdfx:`](#interface_r_d_p_d_f_page_1a8d35403fbbbedcb464051c1dfbed89a9)`(float,float pdfy)` | 
`public virtual bool `[`renderWithPGEditor:dib:mat:`](#interface_r_d_p_d_f_page_1a9ecd6c065c0e7124d13e37d1b4938a9d)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` *,int quality)` | 
`public virtual bool `[`updateWithPGEditor`](#interface_r_d_p_d_f_page_1aebb7f5a739dc39e9fdc19c7e48174906)`()` | 
`public virtual bool `[`cancelWithPGEditor`](#interface_r_d_p_d_f_page_1a502b806cb49092826c163ebd0da3cdc9)`()` | 
`public virtual bool `[`addFieldButton:rect:name:label:`](#interface_r_d_p_d_f_page_1a16eaf2941a3e757afe54783e2c72092c)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * app)` | add a button field.
`public virtual bool `[`addFieldCheck:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a37560885dd4dcca35f41865a01d8c982)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * app_off)` | add a checkbox field.
`public virtual bool `[`addFieldRadio:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a38e78b94b0d089806cd08fb1f72e4172)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * app_off)` | add an radiobox field.
`public virtual bool `[`addFieldCombo:rect:name:`](#interface_r_d_p_d_f_page_1a0eca38e5527ef6f94aa51cd16ebbf8b3)`(const PDF_RECT *,NSString *,NSArray * opts)` | add a Combo field.
`public virtual bool `[`addFieldList:rect:name:opts:`](#interface_r_d_p_d_f_page_1a2c0986ac42b4744384af08f96b6f2591)`(const PDF_RECT *,NSString *,NSArray *,bool multi_sel)` | add a list field.
`public virtual bool `[`addFieldEditbox:rect:name:multi_line:`](#interface_r_d_p_d_f_page_1a8f78fdf71d89a5ace42df28f7ab006f4)`(const PDF_RECT *,NSString *,bool,bool password)` | add an editbox field.
`public virtual bool `[`addFieldSign:rect:`](#interface_r_d_p_d_f_page_1a441cf41bedebc21848c47abd8ec0cffe)`(const PDF_RECT *,NSString * name)` | add a empty signature field.
`protected `[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#interface_r_d_p_d_f_page_1a20ffda236f3b9191bf6ae45b9726147b) | 

## Members

#### `{property} `[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`handle`](#interface_r_d_p_d_f_page_1a9ec9af15524c4cf909a50acad26825fa) {#interface_r_d_p_d_f_page_1a9ec9af15524c4cf909a50acad26825fa}

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_page_1abe2acc1417b69d57a0814d4841f426ae)`(`[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` hand)` {#interface_r_d_p_d_f_page_1abe2acc1417b69d57a0814d4841f426ae}

create [RDPDFPage](#interface_r_d_p_d_f_page) object, this method is not supplied for developers, but invoked inner.

#### `public virtual `[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](#interface_r_d_p_d_f_page_1ad2bb5c69dd6c92520186f4baeadbf5ed)`()` {#interface_r_d_p_d_f_page_1ad2bb5c69dd6c92520186f4baeadbf5ed}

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

#### `public virtual bool `[`renderThumb:`](#interface_r_d_p_d_f_page_1a41ad56e81c854dae7411c886668820d5)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` * dib)` {#interface_r_d_p_d_f_page_1a41ad56e81c854dae7411c886668820d5}

render thumb image to dib object.

the image always scale and displayed in center of dib. 
#### Parameters
* `dib` DIB to render 

#### Returns
true if the page has thumb image, or false.

#### `public virtual void `[`renderPrepare:`](#interface_r_d_p_d_f_page_1a722d47843bd4a8d1253df320690bb85f)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` * dib)` {#interface_r_d_p_d_f_page_1a722d47843bd4a8d1253df320690bb85f}

prepare to render, this method just erase DIB to white.

#### `public virtual bool `[`render:dib:mat:`](#interface_r_d_p_d_f_page_1a7f07904968c724c31797565a45c20b52)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` *,int quality)` {#interface_r_d_p_d_f_page_1a7f07904968c724c31797565a45c20b52}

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

#### `public virtual bool `[`reflow:dib:orgx:`](#interface_r_d_p_d_f_page_1a90661cc2305e1b110c59624081fcffb4)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,float,float orgy)` {#interface_r_d_p_d_f_page_1a90661cc2305e1b110c59624081fcffb4}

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

#### `public virtual int `[`sign:appearence:box:cert_file:pswd:name:reason:location:`](#interface_r_d_p_d_f_page_1abe4a1fb6a288762171d0cba2daae51b1)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,const PDF_RECT *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` {#interface_r_d_p_d_f_page_1abe4a1fb6a288762171d0cba2daae51b1}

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

#### `public virtual bool `[`objsGetImageData:index:`](#interface_r_d_p_d_f_page_1a787882f2546e2ceac992f9f6309f3b06)`(int,`[`PDF_IMAGE_DATA`](#struct_p_d_f___i_m_a_g_e___d_a_t_a)` * data)` {#interface_r_d_p_d_f_page_1a787882f2546e2ceac992f9f6309f3b06}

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

#### `public virtual `[`RDPDFFinder`](#interface_r_d_p_d_f_finder)` * `[`find:key:match_case:`](#interface_r_d_p_d_f_page_1a5337ad1070e23a54837af89bdcb425d3)`(NSString *,bool,bool whole_word)` {#interface_r_d_p_d_f_page_1a5337ad1070e23a54837af89bdcb425d3}

create a find session.

this can be invoked after ObjsStart 
#### Parameters
* `key` key string to find. 

* `match_case` match case? 

* `whole_word` match whole word? 

#### Returns
handle of find session, or 0 if no found.

#### `public virtual `[`RDPDFFinder`](#interface_r_d_p_d_f_finder)` * `[`find2:key:match_case:whole_word:`](#interface_r_d_p_d_f_page_1a521143ab50f6a1558f08ea70dc6d1b36)`(NSString *,bool,bool,bool skip_blanks)` {#interface_r_d_p_d_f_page_1a521143ab50f6a1558f08ea70dc6d1b36}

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

#### `public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`annotAtIndex:`](#interface_r_d_p_d_f_page_1a55b0ae14816bb092c8de9139d84c0e23)`(int index)` {#interface_r_d_p_d_f_page_1a55b0ae14816bb092c8de9139d84c0e23}

get annotations by index.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `index` 0 based index value. range:[0, GetAnnotCount()-1] 

#### Returns
handle of annotation, valid until Close invoked.

#### `public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`annotAtPoint:x:`](#interface_r_d_p_d_f_page_1a63a59a55d07ce9bc7b11d06d6a080fac)`(float,float y)` {#interface_r_d_p_d_f_page_1a63a59a55d07ce9bc7b11d06d6a080fac}

get annotations by PDF point.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `x` x value in PDF coordinate system. 

* `y` y value in PDF coordinate system. 

#### Returns
handle of annotation, valid until Close invoked.

#### `public virtual `[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` * `[`annotByName:`](#interface_r_d_p_d_f_page_1abf2a64c72ca008f5115ea1566836db3b)`(NSString * name)` {#interface_r_d_p_d_f_page_1abf2a64c72ca008f5115ea1566836db3b}

get annotation by name.

this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `name` name string in "NM" entry of annotation. 

#### Returns
Annotation object, valid until Page.Close invoked.

#### `public virtual bool `[`copyAnnot:annot:`](#interface_r_d_p_d_f_page_1a2331ea92d6a00af6073a602e0beb227a)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a2331ea92d6a00af6073a602e0beb227a}

clone an annotation object to this page.

this method need a professional or premium license. 
#### Parameters
* `annot` annotation object returned from RDPDFPage.annotAtIndex or RDPDFPage.annotAtPoint Annotation object must be in this document. 

* `rect` [left, top, right, bottom] in PDF coordinate. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnot:ref:`](#interface_r_d_p_d_f_page_1af3a56708dc1eb3983894b9fede88fa57)`(`[`PDF_OBJ_REF`](#_r_d_p_d_f_8h_1a88c94539333ee32c7cca4529a59fe64e)`,int index)` {#interface_r_d_p_d_f_page_1af3a56708dc1eb3983894b9fede88fa57}

#### `public virtual bool `[`addAnnotPopup:parent:rect:`](#interface_r_d_p_d_f_page_1ada30bb563d2fda98b0b7a9a4f735dcf3)`(`[`RDPDFAnnot`](#interface_r_d_p_d_f_annot)` *,const PDF_RECT *,bool open)` {#interface_r_d_p_d_f_page_1ada30bb563d2fda98b0b7a9a4f735dcf3}

#### `public virtual bool `[`addAnnotMarkup:index1:index2:type:`](#interface_r_d_p_d_f_page_1a58d623b7eb40920d071281cabb263b11)`(int,int,int,int color)` {#interface_r_d_p_d_f_page_1a58d623b7eb40920d071281cabb263b11}

add a text-markup annotation to page.

you should re-render page to display modified data. this can be only invoked after ObjsStart. this method valid in professional or premium version 
#### Parameters
* `index1` first char index 

* `index2` second char index 

* `type` type as following: 0: Highlight 1: Underline 2: StrikeOut 3: Highlight without round corner 4: Squiggly underline. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotInk:`](#interface_r_d_p_d_f_page_1a6b17611f35b91362481635943abca465)`(`[`RDPDFInk`](#interface_r_d_p_d_f_ink)` * ink)` {#interface_r_d_p_d_f_page_1a6b17611f35b91362481635943abca465}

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

#### `public virtual bool `[`addAnnotPolygon:path:color:fill_color:`](#interface_r_d_p_d_f_page_1a74c661a69b2ac2d5e05a6b45290cf239)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,int,int,float width)` {#interface_r_d_p_d_f_page_1a74c661a69b2ac2d5e05a6b45290cf239}

add polygon to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `path` must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 

* `color` stroke color formated as 0xAARRGGBB. 

* `fill_color` fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 

* `width` stroke width in PDF coordinate 

#### Returns
true or false. the added annotation can be obtained by RDPDFPage.annotAtIndex([annotCount](#interface_r_d_p_d_f_page_1a80f2f50c0b79b002c7506c2e62317f29)- 1), if this method return true.

#### `public virtual bool `[`addAnnotPolyline:path:style1:style2:color:fill_color:`](#interface_r_d_p_d_f_page_1a0aeaa7840be313a8c0de4f072fd44075)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,int,int,int,int,float width)` {#interface_r_d_p_d_f_page_1a0aeaa7840be313a8c0de4f072fd44075}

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

#### `public virtual bool `[`addAnnotBitmap0:mat:dimage:`](#interface_r_d_p_d_f_page_1ac5b49ccd964e21df74133cc1666c08ab)`(`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` *,`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1ac5b49ccd964e21df74133cc1666c08ab}

add bitmap annotation to page to invoke this function, developers should call RDPDFPage.objsStart or RDPDFPage.render before.

this function valid in professional or premium license. you should re-render page to display modified data. 
#### Parameters
* `matrix` Matrix object passed to RDPDFPage.render 

* `dimg` bitmap data, must be in RGBA color space. 

* `rect` rect in PDF coordinate. 

#### Returns
true or false

#### `public virtual bool `[`addAnnotBitmap:dimage:`](#interface_r_d_p_d_f_page_1a39439b231b5264d8ec62088be071e344)`(`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a39439b231b5264d8ec62088be071e344}

#### `public virtual bool `[`addAnnotRichMedia:path_player:path_content:type:dimage:`](#interface_r_d_p_d_f_page_1a6880779501b1097a94b7a2ad3bce1d5c)`(NSString *,NSString *,int,`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` *,const PDF_RECT * rect)` {#interface_r_d_p_d_f_page_1a6880779501b1097a94b7a2ad3bce1d5c}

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

#### `public virtual `[`PDF_PAGE_FONT`](#_r_d_p_d_f_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](#interface_r_d_p_d_f_page_1a70fe87b5e2d300adc60890c5a193d62b)`(`[`RDPDFDocFont`](#interface_r_d_p_d_f_doc_font)` * font)` {#interface_r_d_p_d_f_page_1a70fe87b5e2d300adc60890c5a193d62b}

add a font as resource of this page.

a premium license is required for this method. 
#### Parameters
* `font` font object created by RDPDFDoc.newFontCID 

#### Returns
ResFont or null.

#### `public virtual `[`PDF_PAGE_IMAGE`](#_r_d_p_d_f_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](#interface_r_d_p_d_f_page_1a5be25fc435291068340b7757fe30be29)`(`[`RDPDFDocImage`](#interface_r_d_p_d_f_doc_image)` * image)` {#interface_r_d_p_d_f_page_1a5be25fc435291068340b7757fe30be29}

add an image as resource of this page.

a premium license is required for this method. 
#### Parameters
* `image` image object created by RDPDFDoc.newImageXXX 

#### Returns
null means failed.

#### `public virtual `[`PDF_PAGE_GSTATE`](#_r_d_p_d_f_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](#interface_r_d_p_d_f_page_1ab759f627b1291233b24183ee226a3547)`(`[`RDPDFDocGState`](#interface_r_d_p_d_f_doc_g_state)` * gstate)` {#interface_r_d_p_d_f_page_1ab759f627b1291233b24183ee226a3547}

add GraphicState as resource of this page.

a premium license is required for this method. 
#### Parameters
* `gstate` ExtGraphicState created by [newGState (RDPDFDoc)](#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25); 

#### Returns
null means failed.

#### `public virtual `[`PDF_PAGE_FORM`](#_r_d_p_d_f_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](#interface_r_d_p_d_f_page_1ab8535ff10f0dd93c342dfff7c0278e92)`(`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * form)` {#interface_r_d_p_d_f_page_1ab8535ff10f0dd93c342dfff7c0278e92}

add sub-form as resource of form.

a premium license is required for this method. 
#### Parameters
* `dform` destination form 

#### Returns
resource handle

#### `public virtual bool `[`addContent:content:`](#interface_r_d_p_d_f_page_1aef019e62c22e51554fbe14397c5d4696)`(`[`RDPDFPageContent`](#interface_r_d_p_d_f_page_content)` *,bool flush)` {#interface_r_d_p_d_f_page_1aef019e62c22e51554fbe14397c5d4696}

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

#### `public virtual `[`RDPDFEditNode`](#interface_r_d_p_d_f_edit_node)` * `[`getPGEditorNode:`](#interface_r_d_p_d_f_page_1af8fcca1426f7eb9067c1b5136f8f9a0d)`(int index)` {#interface_r_d_p_d_f_page_1af8fcca1426f7eb9067c1b5136f8f9a0d}

#### `public virtual `[`RDPDFEditNode`](#interface_r_d_p_d_f_edit_node)` * `[`getPGEditorNode:pdfx:`](#interface_r_d_p_d_f_page_1a8d35403fbbbedcb464051c1dfbed89a9)`(float,float pdfy)` {#interface_r_d_p_d_f_page_1a8d35403fbbbedcb464051c1dfbed89a9}

#### `public virtual bool `[`renderWithPGEditor:dib:mat:`](#interface_r_d_p_d_f_page_1a9ecd6c065c0e7124d13e37d1b4938a9d)`(`[`RDPDFDIB`](#interface_r_d_p_d_f_d_i_b)` *,`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` *,int quality)` {#interface_r_d_p_d_f_page_1a9ecd6c065c0e7124d13e37d1b4938a9d}

#### `public virtual bool `[`updateWithPGEditor`](#interface_r_d_p_d_f_page_1aebb7f5a739dc39e9fdc19c7e48174906)`()` {#interface_r_d_p_d_f_page_1aebb7f5a739dc39e9fdc19c7e48174906}

#### `public virtual bool `[`cancelWithPGEditor`](#interface_r_d_p_d_f_page_1a502b806cb49092826c163ebd0da3cdc9)`()` {#interface_r_d_p_d_f_page_1a502b806cb49092826c163ebd0da3cdc9}

#### `public virtual bool `[`addFieldButton:rect:name:label:`](#interface_r_d_p_d_f_page_1a16eaf2941a3e757afe54783e2c72092c)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * app)` {#interface_r_d_p_d_f_page_1a16eaf2941a3e757afe54783e2c72092c}

add a button field.

this method require premium license. 
#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate system. 

* `name` part field name, example "fld1" 

* `label` 

* `app` appearence of the button, if it is null, a transparency layer will displayed. 

#### Returns
true or false.

#### `public virtual bool `[`addFieldCheck:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a37560885dd4dcca35f41865a01d8c982)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * app_off)` {#interface_r_d_p_d_f_page_1a37560885dd4dcca35f41865a01d8c982}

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

#### `public virtual bool `[`addFieldRadio:rect:name:val:app_on:`](#interface_r_d_p_d_f_page_1a38e78b94b0d089806cd08fb1f72e4172)`(const PDF_RECT *,NSString *,NSString *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` *,`[`RDPDFDocForm`](#interface_r_d_p_d_f_doc_form)` * app_off)` {#interface_r_d_p_d_f_page_1a38e78b94b0d089806cd08fb1f72e4172}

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

#### `protected `[`PDF_PAGE`](#_r_d_p_d_f_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#interface_r_d_p_d_f_page_1a20ffda236f3b9191bf6ae45b9726147b) {#interface_r_d_p_d_f_page_1a20ffda236f3b9191bf6ae45b9726147b}

# class `RDPDFPageContent` {#interface_r_d_p_d_f_page_content}

```
class RDPDFPageContent
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_PAGECONTENT`](#_r_d_p_d_f_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`handle`](#interface_r_d_p_d_f_page_content_1a634c80df1d855fcee9d72faff227c73d) | 
`public virtual id `[`init`](#interface_r_d_p_d_f_page_content_1a063aefe01a049939b56797f64da688b7)`()` | create page content object
`public virtual void `[`gsSave`](#interface_r_d_p_d_f_page_content_1acab29219546cc15c492a2db43e59815b)`()` | save current graphic state
`public virtual void `[`gsRestore`](#interface_r_d_p_d_f_page_content_1ae5be584f3696e811eb9a6f84107983b0)`()` | restore graphic state
`public virtual void `[`gsSet:`](#interface_r_d_p_d_f_page_content_1a4064a309f395c5b8e26ef2511bfd4f72)`(`[`PDF_PAGE_GSTATE`](#_r_d_p_d_f_8h_1ac134312291cce8f04c3f1557fe69017b)` gs)` | set graphic state, like alpha values.
`public virtual void `[`gsCatMatrix:`](#interface_r_d_p_d_f_page_content_1aced1170948a66ab054253215b9796d8f)`(`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` * mat)` | concat current matrix
`public virtual void `[`textBegin`](#interface_r_d_p_d_f_page_content_1ab345686df18c6db7d606362825be2991)`()` | text section begin
`public virtual void `[`textEnd`](#interface_r_d_p_d_f_page_content_1a806faedc21ad9ab32556213a7acc0f1f)`()` | text section end
`public virtual void `[`drawImage:`](#interface_r_d_p_d_f_page_content_1a8f27b25d05d3116ba810a70422e6e826)`(`[`PDF_PAGE_IMAGE`](#_r_d_p_d_f_8h_1a9968933247f14d1118f3918c60fc5f39)` img)` | draw an image
`public virtual void `[`drawForm:`](#interface_r_d_p_d_f_page_content_1a133a7c3033f81e96279e7add2b5bb464)`(`[`PDF_PAGE_FORM`](#_r_d_p_d_f_8h_1afa77239988edb4636c10c0e3b7043a6e)` form)` | PDF operator: show form.
`public virtual void `[`drawText:`](#interface_r_d_p_d_f_page_content_1a2824a0328f5102f04492d1a7db4f1328)`(NSString * text)` | draw text
`public virtual int `[`drawText:text:align:`](#interface_r_d_p_d_f_page_content_1a4fd588d1e04b97dd3f3d9383162aaf42)`(NSString *,int,float width)` | show text with special width
`public virtual `[`PDF_TEXT_RET`](#_p_d_f_objc_8h_1af313d53c207a6f21070e1e52e8c8f732)` `[`drawText:text:align:width:`](#interface_r_d_p_d_f_page_content_1a1560051f209763b397b43b84d57b7d6e)`(NSString *,int,float,int max_lines)` | show text with special width and max line count.
`public virtual void `[`strokePath:`](#interface_r_d_p_d_f_page_content_1a5cea645ac987dd958f955288ac1f27c1)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` | stroke the path
`public virtual void `[`fillPath:path:`](#interface_r_d_p_d_f_page_content_1a874fdb3cbe44e937a5397c54f67a5282)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,bool winding)` | fill the path
`public virtual void `[`clipPath:path:`](#interface_r_d_p_d_f_page_content_1a561485326be6ff07408de83a2fd8056b)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,bool winding)` | set the path to clip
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
`public virtual void `[`textSetFont:font:`](#interface_r_d_p_d_f_page_content_1a5e0bc88477f2e0a5769b3cd3d169fb0f)`(`[`PDF_PAGE_FONT`](#_r_d_p_d_f_8h_1a6b7a0c68465fa16be729a34c59036832)`,float size)` | set text font
`public virtual void `[`textSetRenderMode:`](#interface_r_d_p_d_f_page_content_1afa3d75218c9f7b4fb1dfd691d830e113)`(int mode)` | PDF operator: set text render mode.
`protected `[`PDF_PAGECONTENT`](#_r_d_p_d_f_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`m_handle`](#interface_r_d_p_d_f_page_content_1aeb479e7214a0fbb7c221a93e8222c820) | 

## Members

#### `{property} `[`PDF_PAGECONTENT`](#_r_d_p_d_f_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`handle`](#interface_r_d_p_d_f_page_content_1a634c80df1d855fcee9d72faff227c73d) {#interface_r_d_p_d_f_page_content_1a634c80df1d855fcee9d72faff227c73d}

#### `public virtual id `[`init`](#interface_r_d_p_d_f_page_content_1a063aefe01a049939b56797f64da688b7)`()` {#interface_r_d_p_d_f_page_content_1a063aefe01a049939b56797f64da688b7}

create page content object

#### `public virtual void `[`gsSave`](#interface_r_d_p_d_f_page_content_1acab29219546cc15c492a2db43e59815b)`()` {#interface_r_d_p_d_f_page_content_1acab29219546cc15c492a2db43e59815b}

save current graphic state

#### `public virtual void `[`gsRestore`](#interface_r_d_p_d_f_page_content_1ae5be584f3696e811eb9a6f84107983b0)`()` {#interface_r_d_p_d_f_page_content_1ae5be584f3696e811eb9a6f84107983b0}

restore graphic state

#### `public virtual void `[`gsSet:`](#interface_r_d_p_d_f_page_content_1a4064a309f395c5b8e26ef2511bfd4f72)`(`[`PDF_PAGE_GSTATE`](#_r_d_p_d_f_8h_1ac134312291cce8f04c3f1557fe69017b)` gs)` {#interface_r_d_p_d_f_page_content_1a4064a309f395c5b8e26ef2511bfd4f72}

set graphic state, like alpha values.

#### `public virtual void `[`gsCatMatrix:`](#interface_r_d_p_d_f_page_content_1aced1170948a66ab054253215b9796d8f)`(`[`RDPDFMatrix`](#interface_r_d_p_d_f_matrix)` * mat)` {#interface_r_d_p_d_f_page_content_1aced1170948a66ab054253215b9796d8f}

concat current matrix

#### `public virtual void `[`textBegin`](#interface_r_d_p_d_f_page_content_1ab345686df18c6db7d606362825be2991)`()` {#interface_r_d_p_d_f_page_content_1ab345686df18c6db7d606362825be2991}

text section begin

#### `public virtual void `[`textEnd`](#interface_r_d_p_d_f_page_content_1a806faedc21ad9ab32556213a7acc0f1f)`()` {#interface_r_d_p_d_f_page_content_1a806faedc21ad9ab32556213a7acc0f1f}

text section end

#### `public virtual void `[`drawImage:`](#interface_r_d_p_d_f_page_content_1a8f27b25d05d3116ba810a70422e6e826)`(`[`PDF_PAGE_IMAGE`](#_r_d_p_d_f_8h_1a9968933247f14d1118f3918c60fc5f39)` img)` {#interface_r_d_p_d_f_page_content_1a8f27b25d05d3116ba810a70422e6e826}

draw an image

#### Parameters
* `img` image object returned from RDPDFPage.newImageXXX.

#### `public virtual void `[`drawForm:`](#interface_r_d_p_d_f_page_content_1a133a7c3033f81e96279e7add2b5bb464)`(`[`PDF_PAGE_FORM`](#_r_d_p_d_f_8h_1afa77239988edb4636c10c0e3b7043a6e)` form)` {#interface_r_d_p_d_f_page_content_1a133a7c3033f81e96279e7add2b5bb464}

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

#### `public virtual `[`PDF_TEXT_RET`](#_p_d_f_objc_8h_1af313d53c207a6f21070e1e52e8c8f732)` `[`drawText:text:align:width:`](#interface_r_d_p_d_f_page_content_1a1560051f209763b397b43b84d57b7d6e)`(NSString *,int,float,int max_lines)` {#interface_r_d_p_d_f_page_content_1a1560051f209763b397b43b84d57b7d6e}

show text with special width and max line count.

#### Parameters
* `text` text to show. 

* `align` 0:left, 1: middle, 2:right 

* `width` bounding width to draw text 

* `max_lines` max line count of this drawing 

#### Returns
2 element as [count of unicodes have drawn, line count have drawn].

#### `public virtual void `[`strokePath:`](#interface_r_d_p_d_f_page_content_1a5cea645ac987dd958f955288ac1f27c1)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` * path)` {#interface_r_d_p_d_f_page_content_1a5cea645ac987dd958f955288ac1f27c1}

stroke the path

#### Parameters
* `path` path to stroke

#### `public virtual void `[`fillPath:path:`](#interface_r_d_p_d_f_page_content_1a874fdb3cbe44e937a5397c54f67a5282)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,bool winding)` {#interface_r_d_p_d_f_page_content_1a874fdb3cbe44e937a5397c54f67a5282}

fill the path

#### Parameters
* `path` path to fill 

* `winding` true if use winding rule, or even-odd rule.

#### `public virtual void `[`clipPath:path:`](#interface_r_d_p_d_f_page_content_1a561485326be6ff07408de83a2fd8056b)`(`[`RDPDFPath`](#interface_r_d_p_d_f_path)` *,bool winding)` {#interface_r_d_p_d_f_page_content_1a561485326be6ff07408de83a2fd8056b}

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

#### `public virtual void `[`textSetFont:font:`](#interface_r_d_p_d_f_page_content_1a5e0bc88477f2e0a5769b3cd3d169fb0f)`(`[`PDF_PAGE_FONT`](#_r_d_p_d_f_8h_1a6b7a0c68465fa16be729a34c59036832)`,float size)` {#interface_r_d_p_d_f_page_content_1a5e0bc88477f2e0a5769b3cd3d169fb0f}

set text font

#### Parameters
* `font` ResFont object created by Page.AddResFont() 

* `size` text size in PDF coordinate.

#### `public virtual void `[`textSetRenderMode:`](#interface_r_d_p_d_f_page_content_1afa3d75218c9f7b4fb1dfd691d830e113)`(int mode)` {#interface_r_d_p_d_f_page_content_1afa3d75218c9f7b4fb1dfd691d830e113}

PDF operator: set text render mode.

#### Parameters
* `mode` values as below: 0: filling 1: stroke 2: fill and stroke 3: do nothing 4: fill and set clip path 5: stroke and set clip path 6: fill/stroke/clip 7: set clip path.

#### `protected `[`PDF_PAGECONTENT`](#_r_d_p_d_f_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`m_handle`](#interface_r_d_p_d_f_page_content_1aeb479e7214a0fbb7c221a93e8222c820) {#interface_r_d_p_d_f_page_content_1aeb479e7214a0fbb7c221a93e8222c820}

# class `RDPDFPath` {#interface_r_d_p_d_f_path}

```
class RDPDFPath
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} PDF_PATH `[`handle`](#interface_r_d_p_d_f_path_1aed079ccfd48e2808284aebb75b99897c) | 
`public virtual id `[`init`](#interface_r_d_p_d_f_path_1a0368b4866bc8ac547606ec6cf07dd468)`()` | create a path object may includes some contours.
`public virtual void `[`moveTo:x:`](#interface_r_d_p_d_f_path_1ab2dfd7899dfa8c93835c162cb2297805)`(float,float y)` | move to operation
`public virtual void `[`lineTo:x:`](#interface_r_d_p_d_f_path_1a4e09cdc0c3aa38b8939b5792fdce57b9)`(float,float y)` | move to operation
`public virtual void `[`CurveTo:x1:y1:x2:y2:x3:`](#interface_r_d_p_d_f_path_1a5478af1314c87678c132d4b44f934894)`(float,float,float,float,float,float y3)` | append cubic curve line to path
`public virtual void `[`closePath`](#interface_r_d_p_d_f_path_1a0bcb6473b5cd76bbd7b8d16f4c6b4b40)`()` | close current contour.
`public virtual int `[`nodesCount`](#interface_r_d_p_d_f_path_1a825e5a6828af1e800c0c0cb3e8e6c393)`()` | get node count
`public virtual int `[`node:index:`](#interface_r_d_p_d_f_path_1a534ace7a89a67ecef5130711919efea6)`(int,PDF_POINT * pt)` | get each node, by index example: PDF_POINT pt; int type = [[RDPDFPath](#interface_r_d_p_d_f_path) node:index:&pt];
`protected PDF_PATH `[`m_handle`](#interface_r_d_p_d_f_path_1a0ac5d744aad824ac07e31f87d1ad0ad9) | 

## Members

#### `{property} PDF_PATH `[`handle`](#interface_r_d_p_d_f_path_1aed079ccfd48e2808284aebb75b99897c) {#interface_r_d_p_d_f_path_1aed079ccfd48e2808284aebb75b99897c}

#### `public virtual id `[`init`](#interface_r_d_p_d_f_path_1a0368b4866bc8ac547606ec6cf07dd468)`()` {#interface_r_d_p_d_f_path_1a0368b4866bc8ac547606ec6cf07dd468}

create a path object may includes some contours.

#### `public virtual void `[`moveTo:x:`](#interface_r_d_p_d_f_path_1ab2dfd7899dfa8c93835c162cb2297805)`(float,float y)` {#interface_r_d_p_d_f_path_1ab2dfd7899dfa8c93835c162cb2297805}

move to operation

#### Parameters
* `x` x value 

* `y` y value

#### `public virtual void `[`lineTo:x:`](#interface_r_d_p_d_f_path_1a4e09cdc0c3aa38b8939b5792fdce57b9)`(float,float y)` {#interface_r_d_p_d_f_path_1a4e09cdc0c3aa38b8939b5792fdce57b9}

move to operation

#### Parameters
* `x` x value 

* `y` y value

#### `public virtual void `[`CurveTo:x1:y1:x2:y2:x3:`](#interface_r_d_p_d_f_path_1a5478af1314c87678c132d4b44f934894)`(float,float,float,float,float,float y3)` {#interface_r_d_p_d_f_path_1a5478af1314c87678c132d4b44f934894}

append cubic curve line to path

#### `public virtual void `[`closePath`](#interface_r_d_p_d_f_path_1a0bcb6473b5cd76bbd7b8d16f4c6b4b40)`()` {#interface_r_d_p_d_f_path_1a0bcb6473b5cd76bbd7b8d16f4c6b4b40}

close current contour.

#### `public virtual int `[`nodesCount`](#interface_r_d_p_d_f_path_1a825e5a6828af1e800c0c0cb3e8e6c393)`()` {#interface_r_d_p_d_f_path_1a825e5a6828af1e800c0c0cb3e8e6c393}

get node count

#### Returns
node count

#### `public virtual int `[`node:index:`](#interface_r_d_p_d_f_path_1a534ace7a89a67ecef5130711919efea6)`(int,PDF_POINT * pt)` {#interface_r_d_p_d_f_path_1a534ace7a89a67ecef5130711919efea6}

get each node, by index example: PDF_POINT pt; int type = [[RDPDFPath](#interface_r_d_p_d_f_path) node:index:&pt];

#### Parameters
* `index` range [0, [nodesCount](#interface_r_d_p_d_f_path_1a825e5a6828af1e800c0c0cb3e8e6c393) - 1] 

* `pt` an output value.

#### Returns
node type: 0: move to 1: line to 3: curve to, index, index + 1, index + 2 are points for this operation. 4: close operation

#### `protected PDF_PATH `[`m_handle`](#interface_r_d_p_d_f_path_1a0ac5d744aad824ac07e31f87d1ad0ad9) {#interface_r_d_p_d_f_path_1a0ac5d744aad824ac07e31f87d1ad0ad9}

# class `RDPDFSign` {#interface_r_d_p_d_f_sign}

```
class RDPDFSign
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_SIGN`](#_r_d_p_d_f_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`handle`](#interface_r_d_p_d_f_sign_1add29d68d043f62d76f933a8727367bd4) | 
`public virtual id `[`init:`](#interface_r_d_p_d_f_sign_1a6762a1b1f12ba9d62a9623e24497dfde)`(`[`PDF_SIGN`](#_r_d_p_d_f_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` sign)` | 
`public virtual NSString * `[`issue`](#interface_r_d_p_d_f_sign_1a59a3b7438ad066c2a68f5f6347101fdf)`()` | 
`public virtual NSString * `[`subject`](#interface_r_d_p_d_f_sign_1a7037dae1483f621b7a8f59fbb7d3a388)`()` | 
`public virtual long `[`version`](#interface_r_d_p_d_f_sign_1aad97b3dce39a1fee015649ecf4d79fa7)`()` | 
`public virtual NSString * `[`name`](#interface_r_d_p_d_f_sign_1a8a07a52aecb7d4fedd5ead0599103e53)`()` | 
`public virtual NSString * `[`reason`](#interface_r_d_p_d_f_sign_1a35c97c98a937dbbbeb1d8da0b14ea34d)`()` | 
`public virtual NSString * `[`location`](#interface_r_d_p_d_f_sign_1a1b268c0069ab9ec5e9530269b5e7a1e6)`()` | 
`public virtual NSString * `[`contact`](#interface_r_d_p_d_f_sign_1a4e8eb1d11d6aba1f1e3a2aa9d0e78b57)`()` | 
`public virtual NSString * `[`modTime`](#interface_r_d_p_d_f_sign_1a157f3e6d56854bdd96b62f60ef41e2a1)`()` | 
`public virtual const void * `[`content:`](#interface_r_d_p_d_f_sign_1ae35edfddc623452b34b4fe5fd02bd391)`(int * len)` | 
`protected `[`PDF_SIGN`](#_r_d_p_d_f_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`m_sign`](#interface_r_d_p_d_f_sign_1a9a8a9bbb372b656ca56fcb44a7832226) | 

## Members

#### `{property} `[`PDF_SIGN`](#_r_d_p_d_f_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`handle`](#interface_r_d_p_d_f_sign_1add29d68d043f62d76f933a8727367bd4) {#interface_r_d_p_d_f_sign_1add29d68d043f62d76f933a8727367bd4}

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_sign_1a6762a1b1f12ba9d62a9623e24497dfde)`(`[`PDF_SIGN`](#_r_d_p_d_f_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` sign)` {#interface_r_d_p_d_f_sign_1a6762a1b1f12ba9d62a9623e24497dfde}

#### `public virtual NSString * `[`issue`](#interface_r_d_p_d_f_sign_1a59a3b7438ad066c2a68f5f6347101fdf)`()` {#interface_r_d_p_d_f_sign_1a59a3b7438ad066c2a68f5f6347101fdf}

#### `public virtual NSString * `[`subject`](#interface_r_d_p_d_f_sign_1a7037dae1483f621b7a8f59fbb7d3a388)`()` {#interface_r_d_p_d_f_sign_1a7037dae1483f621b7a8f59fbb7d3a388}

#### `public virtual long `[`version`](#interface_r_d_p_d_f_sign_1aad97b3dce39a1fee015649ecf4d79fa7)`()` {#interface_r_d_p_d_f_sign_1aad97b3dce39a1fee015649ecf4d79fa7}

#### `public virtual NSString * `[`name`](#interface_r_d_p_d_f_sign_1a8a07a52aecb7d4fedd5ead0599103e53)`()` {#interface_r_d_p_d_f_sign_1a8a07a52aecb7d4fedd5ead0599103e53}

#### `public virtual NSString * `[`reason`](#interface_r_d_p_d_f_sign_1a35c97c98a937dbbbeb1d8da0b14ea34d)`()` {#interface_r_d_p_d_f_sign_1a35c97c98a937dbbbeb1d8da0b14ea34d}

#### `public virtual NSString * `[`location`](#interface_r_d_p_d_f_sign_1a1b268c0069ab9ec5e9530269b5e7a1e6)`()` {#interface_r_d_p_d_f_sign_1a1b268c0069ab9ec5e9530269b5e7a1e6}

#### `public virtual NSString * `[`contact`](#interface_r_d_p_d_f_sign_1a4e8eb1d11d6aba1f1e3a2aa9d0e78b57)`()` {#interface_r_d_p_d_f_sign_1a4e8eb1d11d6aba1f1e3a2aa9d0e78b57}

#### `public virtual NSString * `[`modTime`](#interface_r_d_p_d_f_sign_1a157f3e6d56854bdd96b62f60ef41e2a1)`()` {#interface_r_d_p_d_f_sign_1a157f3e6d56854bdd96b62f60ef41e2a1}

#### `public virtual const void * `[`content:`](#interface_r_d_p_d_f_sign_1ae35edfddc623452b34b4fe5fd02bd391)`(int * len)` {#interface_r_d_p_d_f_sign_1ae35edfddc623452b34b4fe5fd02bd391}

#### `protected `[`PDF_SIGN`](#_r_d_p_d_f_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`m_sign`](#interface_r_d_p_d_f_sign_1a9a8a9bbb372b656ca56fcb44a7832226) {#interface_r_d_p_d_f_sign_1a9a8a9bbb372b656ca56fcb44a7832226}

# class `RDPDFThumb` {#interface_r_d_p_d_f_thumb}

```
class RDPDFThumb
  : public RDPDFView
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `RDPDFView` {#interface_r_d_p_d_f_view}

```
class RDPDFView
  : public UIView
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual id `[`initWithFrame:`](#interface_r_d_p_d_f_view_1a095ba12025291582923e9ae7ba907378)`(CGRect frame)` | 
`public virtual id `[`initWithCoder:`](#interface_r_d_p_d_f_view_1a82e3eb0baba38203776f14f61a5ca954)`(NSCoder * aDecoder)` | 
`public virtual `[`PDFLayoutView`](#interface_p_d_f_layout_view)` * `[`view`](#interface_r_d_p_d_f_view_1acbe6ddb3cbdb2d003915f953dccb1c3a)`()` | 
`public virtual `[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` * `[`canvas`](#interface_r_d_p_d_f_view_1a8dae0a3317faa6026c54e14822cf495b)`()` | 
`protected `[`PDFLayoutView`](#interface_p_d_f_layout_view)` * `[`m_view`](#interface_r_d_p_d_f_view_1a6b8c1aa932fdc066cc85ce1013d11381) | 
`protected `[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` * `[`m_canvas`](#interface_r_d_p_d_f_view_1a008b763d0cb253d910b347d3f2572af8) | 

## Members

#### `public virtual id `[`initWithFrame:`](#interface_r_d_p_d_f_view_1a095ba12025291582923e9ae7ba907378)`(CGRect frame)` {#interface_r_d_p_d_f_view_1a095ba12025291582923e9ae7ba907378}

#### `public virtual id `[`initWithCoder:`](#interface_r_d_p_d_f_view_1a82e3eb0baba38203776f14f61a5ca954)`(NSCoder * aDecoder)` {#interface_r_d_p_d_f_view_1a82e3eb0baba38203776f14f61a5ca954}

#### `public virtual `[`PDFLayoutView`](#interface_p_d_f_layout_view)` * `[`view`](#interface_r_d_p_d_f_view_1acbe6ddb3cbdb2d003915f953dccb1c3a)`()` {#interface_r_d_p_d_f_view_1acbe6ddb3cbdb2d003915f953dccb1c3a}

#### `public virtual `[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` * `[`canvas`](#interface_r_d_p_d_f_view_1a8dae0a3317faa6026c54e14822cf495b)`()` {#interface_r_d_p_d_f_view_1a8dae0a3317faa6026c54e14822cf495b}

#### `protected `[`PDFLayoutView`](#interface_p_d_f_layout_view)` * `[`m_view`](#interface_r_d_p_d_f_view_1a6b8c1aa932fdc066cc85ce1013d11381) {#interface_r_d_p_d_f_view_1a6b8c1aa932fdc066cc85ce1013d11381}

#### `protected `[`RDPDFCanvas`](#interface_r_d_p_d_f_canvas)` * `[`m_canvas`](#interface_r_d_p_d_f_view_1a008b763d0cb253d910b347d3f2572af8) {#interface_r_d_p_d_f_view_1a008b763d0cb253d910b347d3f2572af8}

# struct `_PDF_TEXT_RET_` {#struct___p_d_f___t_e_x_t___r_e_t__}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`num_unicodes`](#struct___p_d_f___t_e_x_t___r_e_t___1a3ed40ec6471dc8b9a888ad29176f1b63) | 
`public int `[`num_lines`](#struct___p_d_f___t_e_x_t___r_e_t___1a472e023683dd4ab5026e0cea5e75b6ed) | 

## Members

#### `public int `[`num_unicodes`](#struct___p_d_f___t_e_x_t___r_e_t___1a3ed40ec6471dc8b9a888ad29176f1b63) {#struct___p_d_f___t_e_x_t___r_e_t___1a3ed40ec6471dc8b9a888ad29176f1b63}

#### `public int `[`num_lines`](#struct___p_d_f___t_e_x_t___r_e_t___1a472e023683dd4ab5026e0cea5e75b6ed) {#struct___p_d_f___t_e_x_t___r_e_t___1a472e023683dd4ab5026e0cea5e75b6ed}

# struct `PDF_DEST` {#struct_p_d_f___d_e_s_t}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`pageno`](#struct_p_d_f___d_e_s_t_1a52be988a7ff8e70cf97422bcd6166fff) | 
`public int `[`fit`](#struct_p_d_f___d_e_s_t_1ab466229318ec16cfa1375d4acc072b9c) | 
`public float `[`left`](#struct_p_d_f___d_e_s_t_1a092c184df26dfa7509414ba1ec2bb3b6) | 
`public float `[`top`](#struct_p_d_f___d_e_s_t_1a654a54c95c71b498ecbdf81911f07da9) | 
`public float `[`right`](#struct_p_d_f___d_e_s_t_1a12fbdf4106bba5f6df3b42c78bb1b765) | 
`public float `[`bottom`](#struct_p_d_f___d_e_s_t_1a3e698d39c4b1c5bb7377aa36ae17aa69) | 
`public float `[`zoom`](#struct_p_d_f___d_e_s_t_1a6637ce5fa0f9b1e8f235921d8ac69337) | 

## Members

#### `public int `[`pageno`](#struct_p_d_f___d_e_s_t_1a52be988a7ff8e70cf97422bcd6166fff) {#struct_p_d_f___d_e_s_t_1a52be988a7ff8e70cf97422bcd6166fff}

#### `public int `[`fit`](#struct_p_d_f___d_e_s_t_1ab466229318ec16cfa1375d4acc072b9c) {#struct_p_d_f___d_e_s_t_1ab466229318ec16cfa1375d4acc072b9c}

#### `public float `[`left`](#struct_p_d_f___d_e_s_t_1a092c184df26dfa7509414ba1ec2bb3b6) {#struct_p_d_f___d_e_s_t_1a092c184df26dfa7509414ba1ec2bb3b6}

#### `public float `[`top`](#struct_p_d_f___d_e_s_t_1a654a54c95c71b498ecbdf81911f07da9) {#struct_p_d_f___d_e_s_t_1a654a54c95c71b498ecbdf81911f07da9}

#### `public float `[`right`](#struct_p_d_f___d_e_s_t_1a12fbdf4106bba5f6df3b42c78bb1b765) {#struct_p_d_f___d_e_s_t_1a12fbdf4106bba5f6df3b42c78bb1b765}

#### `public float `[`bottom`](#struct_p_d_f___d_e_s_t_1a3e698d39c4b1c5bb7377aa36ae17aa69) {#struct_p_d_f___d_e_s_t_1a3e698d39c4b1c5bb7377aa36ae17aa69}

#### `public float `[`zoom`](#struct_p_d_f___d_e_s_t_1a6637ce5fa0f9b1e8f235921d8ac69337) {#struct_p_d_f___d_e_s_t_1a6637ce5fa0f9b1e8f235921d8ac69337}

# struct `PDF_IMAGE_DATA` {#struct_p_d_f___i_m_a_g_e___d_a_t_a}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public unsigned short `[`num_pals`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a9450602f617880db57b7733a6857656f) | 
`public unsigned short `[`num_bits`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a934ef8ac9be19c9069aa98aaaaae7162) | 
`public int `[`stride`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1ad7611f0729fbbc89188e16c07ab42973) | 
`public int `[`width`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a8f1e73fb89c88ed0c7c8a0d72d7c980b) | 
`public int `[`height`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a0c60b168aaadcff19e82786dca5a8ebc) | 
`public int * `[`palette`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1af7394cf71050aeb23becedc8c3faf234) | 
`public unsigned char * `[`pixels`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a4ee43abed3198aad77f08b0da438ec74) | 

## Members

#### `public unsigned short `[`num_pals`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a9450602f617880db57b7733a6857656f) {#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a9450602f617880db57b7733a6857656f}

#### `public unsigned short `[`num_bits`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a934ef8ac9be19c9069aa98aaaaae7162) {#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a934ef8ac9be19c9069aa98aaaaae7162}

#### `public int `[`stride`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1ad7611f0729fbbc89188e16c07ab42973) {#struct_p_d_f___i_m_a_g_e___d_a_t_a_1ad7611f0729fbbc89188e16c07ab42973}

#### `public int `[`width`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a8f1e73fb89c88ed0c7c8a0d72d7c980b) {#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a8f1e73fb89c88ed0c7c8a0d72d7c980b}

#### `public int `[`height`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a0c60b168aaadcff19e82786dca5a8ebc) {#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a0c60b168aaadcff19e82786dca5a8ebc}

#### `public int * `[`palette`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1af7394cf71050aeb23becedc8c3faf234) {#struct_p_d_f___i_m_a_g_e___d_a_t_a_1af7394cf71050aeb23becedc8c3faf234}

#### `public unsigned char * `[`pixels`](#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a4ee43abed3198aad77f08b0da438ec74) {#struct_p_d_f___i_m_a_g_e___d_a_t_a_1a4ee43abed3198aad77f08b0da438ec74}

Generated by [Moxygen](https://sourcey.com/moxygen)
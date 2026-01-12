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
`public virtual ``PDF_OBJ_REF`` `[`advanceGetRef`](#interface_r_d_p_d_f_doc_1af6d04e13c0e551031421d4979402867b)`()` | advanced function to get reference of catalog object(root object of PDF).
`public virtual void `[`advanceReload`](#interface_r_d_p_d_f_doc_1a5591210b350fa8d29b7258a2bdd0624b)`()` | advanced function to reload document objects.
`public virtual ``PDF_OBJ_REF`` `[`advanceNewFlateStream:source:`](#interface_r_d_p_d_f_doc_1a0bb1293175d3eeb8a278bb61db3b20e7)`(const unsigned char *,int len)` | advanced function to create a stream using zflate compression(zlib).
`public virtual ``PDF_OBJ_REF`` `[`advanceNewRawStream:source:`](#interface_r_d_p_d_f_doc_1a7807f27a5a25ce9fd816c5d3ca32dce2)`(const unsigned char *,int len)` | advanced function to create a stream using raw data.
`public virtual ``PDF_OBJ_REF`` `[`advanceNewIndirectObj`](#interface_r_d_p_d_f_doc_1aa7ac492b4735651e6825c0d4a10e8f56)`()` | advanced function to create an empty indirect object to edit.
`public virtual ``PDF_OBJ_REF`` `[`advanceNewIndirectObjAndCopy:`](#interface_r_d_p_d_f_doc_1ae7fed90c494232b887c38cf742d4aba7)`(`[`RDPDFObj`](RDPDFObj)` * obj)` | advanced function to create an indirect object, and then copy source object to this indirect object.
`public virtual `[`RDPDFObj`](RDPDFObj)` * `[`advanceGetObj:`](#interface_r_d_p_d_f_doc_1a4cededbafa0b37e028a51f5a84afc39a)`(``PDF_OBJ_REF`` ref)` | advanced function to get object from Document to edit.
`public virtual bool `[`setCache:`](#interface_r_d_p_d_f_doc_1af2685a6bf37a5fda4fdf9433e288db10)`(NSString * path)` | set cache file to PDF.
`public virtual bool `[`setPageRotate:pageno:`](#interface_r_d_p_d_f_doc_1a580567efffa04da6bede9e81c683bd85)`(int,int degree)` | set page rotate.
`public virtual bool `[`runJS:js:`](#interface_r_d_p_d_f_doc_1ab2bb3a72afb64df853e2bdc9791c0650)`(NSString *,id< ``PDFJSDelegate`` > del)` | run javascript, NOTICE:considering some complex js, this method is not thread-safe.
`public virtual void `[`setGenPDFA:`](#interface_r_d_p_d_f_doc_1a290a87569ede0769d9d1bdccf2893e77)`(bool gen)` | set flag to generate PDFA header when PDF_Document_Save(), PDF_Document_Save() or PDF_Document_encryptAs() invoking.
`public virtual int `[`verifySign:`](#interface_r_d_p_d_f_doc_1a483e3777f2c67ac560a78794dcad0482)`(`[`RDPDFSign`](RDPDFSign)` * sign)` | verify the signature a premium license is required for this method.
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
`public virtual `[`RDPDFPage`](RDPDFPage)` * `[`page:`](#interface_r_d_p_d_f_doc_1a76ff07ec5014e14637308c70ce9f46d6)`(int pageno)` | get a Page object for page NO.
`public virtual float `[`pageWidth:`](#interface_r_d_p_d_f_doc_1ad4d9a1409605e4fb5ff44d12d0a40f84)`(int pageno)` | get page width by page NO.
`public virtual float `[`pageHeight:`](#interface_r_d_p_d_f_doc_1a8c200499b20a4c53dbce51874fd406c7)`(int pageno)` | get page height by page NO.
`public virtual NSString * `[`pageLabel:`](#interface_r_d_p_d_f_doc_1a982cccbac1305bc9c5fd653d749db9e1)`(int pageno)` | get label of page
`public virtual `[`RDPDFOutline`](RDPDFOutline)` * `[`rootOutline`](#interface_r_d_p_d_f_doc_1a61dda66ecf40f75576a9f44e9be14fc4)`()` | get first root outline item.
`public virtual bool `[`newRootOutline:label:pageno:`](#interface_r_d_p_d_f_doc_1adab0450c68378c18b85b1a8e0e6a07cd)`(NSString *,int,float top)` | new a root outline to document, it insert first root outline to Document.
`public virtual `[`RDPDFDocFont`](RDPDFDocFont)` * `[`newFontCID:name:`](#interface_r_d_p_d_f_doc_1a0cbe8f03109eb10a30cf12a28e017638)`(NSString *,int style)` | create a font object, used to write texts.
`public virtual `[`RDPDFDocGState`](RDPDFDocGState)` * `[`newGState`](#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25)`()` | create a ExtGraphicState object, used to set alpha values.
`public virtual `[`RDPDFDocForm`](RDPDFDocForm)` * `[`newForm`](#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)`()` | new a form from Document level.
`public virtual `[`RDPDFPage`](RDPDFPage)` * `[`newPage:pageno:w:`](#interface_r_d_p_d_f_doc_1a92a2c9c2baeb424ddc5e5dc4fbad379e)`(int,float,float h)` | insert a page to Document if pagheno >= page_count, it do same as append.
`public virtual `[`RDPDFImportCtx`](RDPDFImportCtx)` * `[`newImportCtx:`](#interface_r_d_p_d_f_doc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d)`(`[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` * src_doc)` | Start import operations, import page from src a premium license is required for this method.
`public virtual bool `[`movePage:pageno1:`](#interface_r_d_p_d_f_doc_1a42c5b378b35fde744c15d9b84d8587e0)`(int,int pageno2)` | move the page to other position.
`public virtual bool `[`removePage:`](#interface_r_d_p_d_f_doc_1a713d3d0e3122c1c4badd998c082229ac)`(int pageno)` | remove page by page NO.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImage:img:has_alpha:`](#interface_r_d_p_d_f_doc_1ab37658702d03eb128590e83ba3703cf8)`(CGImageRef,bool,bool interpolate)` | create an image from CGImageRef Bitmap object.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImage2:img:matte:`](#interface_r_d_p_d_f_doc_1a27e17d81bdb05e71493943a44f29845a)`(CGImageRef,unsigned int,bool interpolate)` | create an image from CGImageRef Bitmap object.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImageJPEG:path:`](#interface_r_d_p_d_f_doc_1ac7e28ab8243aa5880e40f48ae3e72a43)`(NSString *,bool interpolate)` | create an image from JPEG/JPG file.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImageJPX:path:`](#interface_r_d_p_d_f_doc_1a64b1c6bae8000f0830bc1810bdc2ee66)`(NSString *,bool interpolate)` | create an image from JPX/JPEG 2k file.
`public virtual ``PDF_HTML_EXPORTER`` `[`thmExpStart:`](#interface_r_d_p_d_f_doc_1a34b4045256e32fd9d6c18de05a50b65a)`(NSString * path)` | create HTML exporter.
`public virtual bool `[`htmExpPage:exp:`](#interface_r_d_p_d_f_doc_1aca915c9ae0fc14153026c4787218e880)`(``PDF_HTML_EXPORTER``,int pageno)` | 
`public virtual void `[`htmExpEnd:`](#interface_r_d_p_d_f_doc_1ac11c35b4a373cb518492154dc4c54f52)`(``PDF_HTML_EXPORTER`` exp)` | 
`public virtual void `[`htmExpBinEnd:`](#interface_r_d_p_d_f_doc_1a51851561876c0e5ab3913b2e73584ccf)`(``PDF_HTML_EXPORTER`` exp)` | 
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

#### `public virtual ``PDF_OBJ_REF`` `[`advanceGetRef`](#interface_r_d_p_d_f_doc_1af6d04e13c0e551031421d4979402867b)`()` {#interface_r_d_p_d_f_doc_1af6d04e13c0e551031421d4979402867b}

advanced function to get reference of catalog object(root object of PDF).

this method require premium license. 
#### Returns
PDF cross reference to new object, using RDPDFDoc.advanceGetObj to get Object data.

#### `public virtual void `[`advanceReload`](#interface_r_d_p_d_f_doc_1a5591210b350fa8d29b7258a2bdd0624b)`()` {#interface_r_d_p_d_f_doc_1a5591210b350fa8d29b7258a2bdd0624b}

advanced function to reload document objects.

this method require premium license. all pages object return from RDPDFDoc.Page() shall not available, after this method invoked.

#### `public virtual ``PDF_OBJ_REF`` `[`advanceNewFlateStream:source:`](#interface_r_d_p_d_f_doc_1a0bb1293175d3eeb8a278bb61db3b20e7)`(const unsigned char *,int len)` {#interface_r_d_p_d_f_doc_1a0bb1293175d3eeb8a278bb61db3b20e7}

advanced function to create a stream using zflate compression(zlib).

stream byte contents can't modified, once created. the byte contents shall auto compress and encrypt by native library. this method require premium license, and need RDPDFDoc.setCache() invoked. 
#### Parameters
* `source` source data 

* `len` source length 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual ``PDF_OBJ_REF`` `[`advanceNewRawStream:source:`](#interface_r_d_p_d_f_doc_1a7807f27a5a25ce9fd816c5d3ca32dce2)`(const unsigned char *,int len)` {#interface_r_d_p_d_f_doc_1a7807f27a5a25ce9fd816c5d3ca32dce2}

advanced function to create a stream using raw data.

if u pass compressed data to this method, u shall modify dictionary of this stream. like "Filter" and other item from dictionary. the byte contents shall auto encrypt by native library, if document if encrypted. this method require premium license, and need RDPDFDoc.setCache() invoked. 
#### Parameters
* `source` source data 

* `len` source length 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual ``PDF_OBJ_REF`` `[`advanceNewIndirectObj`](#interface_r_d_p_d_f_doc_1aa7ac492b4735651e6825c0d4a10e8f56)`()` {#interface_r_d_p_d_f_doc_1aa7ac492b4735651e6825c0d4a10e8f56}

advanced function to create an empty indirect object to edit.

this method require premium license. 
#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual ``PDF_OBJ_REF`` `[`advanceNewIndirectObjAndCopy:`](#interface_r_d_p_d_f_doc_1ae7fed90c494232b887c38cf742d4aba7)`(`[`RDPDFObj`](RDPDFObj)` * obj)` {#interface_r_d_p_d_f_doc_1ae7fed90c494232b887c38cf742d4aba7}

advanced function to create an indirect object, and then copy source object to this indirect object.

this method require premium license. 
#### Parameters
* `obj` source object to be copied. 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`RDPDFObj`](RDPDFObj)` * `[`advanceGetObj:`](#interface_r_d_p_d_f_doc_1a4cededbafa0b37e028a51f5a84afc39a)`(``PDF_OBJ_REF`` ref)` {#interface_r_d_p_d_f_doc_1a4cededbafa0b37e028a51f5a84afc39a}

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

#### `public virtual bool `[`runJS:js:`](#interface_r_d_p_d_f_doc_1ab2bb3a72afb64df853e2bdc9791c0650)`(NSString *,id< ``PDFJSDelegate`` > del)` {#interface_r_d_p_d_f_doc_1ab2bb3a72afb64df853e2bdc9791c0650}

run javascript, NOTICE:considering some complex js, this method is not thread-safe.

this method require premium license, it always return false if using other license type. 
#### Parameters
* `js` javascript string, can't be null. 

* `del` delegate for javascript running, can't be null. 

#### Returns
if js or del is null, or no premium license actived, return false. if success running, return true. otherwise, an exception shall throw to java.

#### `public virtual void `[`setGenPDFA:`](#interface_r_d_p_d_f_doc_1a290a87569ede0769d9d1bdccf2893e77)`(bool gen)` {#interface_r_d_p_d_f_doc_1a290a87569ede0769d9d1bdccf2893e77}

set flag to generate PDFA header when PDF_Document_Save(), PDF_Document_Save() or PDF_Document_encryptAs() invoking.

#### Parameters
* `gen` flag to set to generate PDFA header

#### `public virtual int `[`verifySign:`](#interface_r_d_p_d_f_doc_1a483e3777f2c67ac560a78794dcad0482)`(`[`RDPDFSign`](RDPDFSign)` * sign)` {#interface_r_d_p_d_f_doc_1a483e3777f2c67ac560a78794dcad0482}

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

* `index` range in 0, [PDF_Document_getEFCount()) 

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

#### `public virtual `[`RDPDFPage`](RDPDFPage)` * `[`page:`](#interface_r_d_p_d_f_doc_1a76ff07ec5014e14637308c70ce9f46d6)`(int pageno)` {#interface_r_d_p_d_f_doc_1a76ff07ec5014e14637308c70ce9f46d6}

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

#### `public virtual `[`RDPDFOutline`](RDPDFOutline)` * `[`rootOutline`](#interface_r_d_p_d_f_doc_1a61dda66ecf40f75576a9f44e9be14fc4)`()` {#interface_r_d_p_d_f_doc_1a61dda66ecf40f75576a9f44e9be14fc4}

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

#### `public virtual `[`RDPDFDocFont`](RDPDFDocFont)` * `[`newFontCID:name:`](#interface_r_d_p_d_f_doc_1a0cbe8f03109eb10a30cf12a28e017638)`(NSString *,int style)` {#interface_r_d_p_d_f_doc_1a0cbe8f03109eb10a30cf12a28e017638}

create a font object, used to write texts.

a premium license is required for this method. 
#### Parameters
* `name` font name exists in font list. using Global.getFaceCount(), Global.getFaceName() to enumerate fonts. 

* `style` (style&1) means bold (style&2) means Italic (style&8) means embed (style&16) means vertical writing, mostly used in Asia fonts. 

#### Returns
DocFont object or null is failed.

#### `public virtual `[`RDPDFDocGState`](RDPDFDocGState)` * `[`newGState`](#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25)`()` {#interface_r_d_p_d_f_doc_1ad7331d2257980bb8177ff63ef61b3e25}

create a ExtGraphicState object, used to set alpha values.

a premium license is required for this method. 
#### Returns
DocGState object or null.

#### `public virtual `[`RDPDFDocForm`](RDPDFDocForm)` * `[`newForm`](#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c)`()` {#interface_r_d_p_d_f_doc_1a710a3961b19ae39936d840bf704b9f1c}

new a form from Document level.

this method require RDPDFDoc.setCache invoked. 
#### Returns
DocForm object or null.

#### `public virtual `[`RDPDFPage`](RDPDFPage)` * `[`newPage:pageno:w:`](#interface_r_d_p_d_f_doc_1a92a2c9c2baeb424ddc5e5dc4fbad379e)`(int,float,float h)` {#interface_r_d_p_d_f_doc_1a92a2c9c2baeb424ddc5e5dc4fbad379e}

insert a page to Document if pagheno >= page_count, it do same as append.

otherwise, insert to pageno. a premium license is required for this method. 
#### Parameters
* `pageno` 0 based page NO. 

* `w` page width in PDF coordinate 

* `h` page height in PDF coordinate 

#### Returns
Page object or null means failed.

#### `public virtual `[`RDPDFImportCtx`](RDPDFImportCtx)` * `[`newImportCtx:`](#interface_r_d_p_d_f_doc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d)`(`[`RDPDFDoc`](#interface_r_d_p_d_f_doc)` * src_doc)` {#interface_r_d_p_d_f_doc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d}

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

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImage:img:has_alpha:`](#interface_r_d_p_d_f_doc_1ab37658702d03eb128590e83ba3703cf8)`(CGImageRef,bool,bool interpolate)` {#interface_r_d_p_d_f_doc_1ab37658702d03eb128590e83ba3703cf8}

create an image from CGImageRef Bitmap object.

#### Parameters
* `img` CGImageRef Bitmap object 

* `has_alpha` generate alpha channel information? 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
[RDPDFDocImage](RDPDFDocImage) object or null.

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImage2:img:matte:`](#interface_r_d_p_d_f_doc_1a27e17d81bdb05e71493943a44f29845a)`(CGImageRef,unsigned int,bool interpolate)` {#interface_r_d_p_d_f_doc_1a27e17d81bdb05e71493943a44f29845a}

create an image from CGImageRef Bitmap object.

this method will generate an image with alpha channel. 
#### Parameters
* `img` CGImageRef Bitmap object 

* `matte` matte value. 

* `interpolate` interpolate pixels when rendering image scale large than origin image size. 

#### Returns
[RDPDFDocImage](RDPDFDocImage) object or null.

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImageJPEG:path:`](#interface_r_d_p_d_f_doc_1ac7e28ab8243aa5880e40f48ae3e72a43)`(NSString *,bool interpolate)` {#interface_r_d_p_d_f_doc_1ac7e28ab8243aa5880e40f48ae3e72a43}

create an image from JPEG/JPG file.

supported image color space: GRAY RGB CMYK a professional or premium license is required for this method. 
#### Parameters
* `path` path to JPEG file. 

#### Returns
DocImage object or null.

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage)` * `[`newImageJPX:path:`](#interface_r_d_p_d_f_doc_1a64b1c6bae8000f0830bc1810bdc2ee66)`(NSString *,bool interpolate)` {#interface_r_d_p_d_f_doc_1a64b1c6bae8000f0830bc1810bdc2ee66}

create an image from JPX/JPEG 2k file.

a professional or premium license is required for this method. 
#### Parameters
* `path` path to JPX file. 

#### Returns
DocImage object or null.

#### `public virtual ``PDF_HTML_EXPORTER`` `[`thmExpStart:`](#interface_r_d_p_d_f_doc_1a34b4045256e32fd9d6c18de05a50b65a)`(NSString * path)` {#interface_r_d_p_d_f_doc_1a34b4045256e32fd9d6c18de05a50b65a}

create HTML exporter.

#### Parameters
* `path` base path for html directory, if path = "/sdcard/exp", then the html, javascript file, and css file shall generate to this directory.

#### Returns
html exporter object

#### `public virtual bool `[`htmExpPage:exp:`](#interface_r_d_p_d_f_doc_1aca915c9ae0fc14153026c4787218e880)`(``PDF_HTML_EXPORTER``,int pageno)` {#interface_r_d_p_d_f_doc_1aca915c9ae0fc14153026c4787218e880}

#### `public virtual void `[`htmExpEnd:`](#interface_r_d_p_d_f_doc_1ac11c35b4a373cb518492154dc4c54f52)`(``PDF_HTML_EXPORTER`` exp)` {#interface_r_d_p_d_f_doc_1ac11c35b4a373cb518492154dc4c54f52}

#### `public virtual void `[`htmExpBinEnd:`](#interface_r_d_p_d_f_doc_1a51851561876c0e5ab3913b2e73584ccf)`(``PDF_HTML_EXPORTER`` exp)` {#interface_r_d_p_d_f_doc_1a51851561876c0e5ab3913b2e73584ccf}

#### `protected PDF_DOC `[`m_doc`](#interface_r_d_p_d_f_doc_1a8738d684647465862ac2081b9be11e91) {#interface_r_d_p_d_f_doc_1a8738d684647465862ac2081b9be11e91}


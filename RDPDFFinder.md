# class `RDPDFFinder` {#interface_r_d_p_d_f_finder}

```
class RDPDFFinder
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual id `[`init:`](#interface_r_d_p_d_f_finder_1a5948e3c3e3c5175895f9dfebb7ad3af8)`(``PDF_FINDER`` handle)` | create an finder object.
`public virtual int `[`count`](#interface_r_d_p_d_f_finder_1a185867290cd0136386a7f3b7f097df63)`()` | get found count.
`public virtual int `[`objsIndex:`](#interface_r_d_p_d_f_finder_1aa7919575d937ae96655b81f59a088041)`(int find_index)` | get char index in page, by find index.
`public virtual int `[`objsEnd:`](#interface_r_d_p_d_f_finder_1a3576591e901494e2b132cbb0f6945cf6)`(int find_index)` | get char end index in page, by find index.
`protected ``PDF_FINDER`` `[`m_handle`](#interface_r_d_p_d_f_finder_1a617a948cee75d4bc38fd926a378bbc05) | 

## Members

#### `public virtual id `[`init:`](#interface_r_d_p_d_f_finder_1a5948e3c3e3c5175895f9dfebb7ad3af8)`(``PDF_FINDER`` handle)` {#interface_r_d_p_d_f_finder_1a5948e3c3e3c5175895f9dfebb7ad3af8}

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
char index in page, range: [0, [objsCount (RDPDFPage)](RDPDFPage#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7) - 1].

#### `public virtual int `[`objsEnd:`](#interface_r_d_p_d_f_finder_1a3576591e901494e2b132cbb0f6945cf6)`(int find_index)` {#interface_r_d_p_d_f_finder_1a3576591e901494e2b132cbb0f6945cf6}

get char end index in page, by find index.

#### Parameters
* `find_index` find index, range: [0, [count](#interface_r_d_p_d_f_finder_1a185867290cd0136386a7f3b7f097df63) - 1]. 

#### Returns
char index in page, range: [0, [objsCount (RDPDFPage)](RDPDFPage#interface_r_d_p_d_f_page_1a422bb3db7e4e35dc1bdf933890f568b7) - 1].

#### `protected ``PDF_FINDER`` `[`m_handle`](#interface_r_d_p_d_f_finder_1a617a948cee75d4bc38fd926a378bbc05) {#interface_r_d_p_d_f_finder_1a617a948cee75d4bc38fd926a378bbc05}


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
`public virtual void `[`transformPath:`](#interface_r_d_p_d_f_matrix_1abc59d7e17b2085d10f8e56865fe4b9c2)`(`[`RDPDFPath`](RDPDFPath)` * path)` | 
`public virtual void `[`transformInk:`](#interface_r_d_p_d_f_matrix_1a531be7ad6de9fa535ddf697e8a16c5fe)`(`[`RDPDFInk`](RDPDFInk)` * ink)` | 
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

#### `public virtual void `[`transformPath:`](#interface_r_d_p_d_f_matrix_1abc59d7e17b2085d10f8e56865fe4b9c2)`(`[`RDPDFPath`](RDPDFPath)` * path)` {#interface_r_d_p_d_f_matrix_1abc59d7e17b2085d10f8e56865fe4b9c2}

#### `public virtual void `[`transformInk:`](#interface_r_d_p_d_f_matrix_1a531be7ad6de9fa535ddf697e8a16c5fe)`(`[`RDPDFInk`](RDPDFInk)` * ink)` {#interface_r_d_p_d_f_matrix_1a531be7ad6de9fa535ddf697e8a16c5fe}

#### `public virtual void `[`transformRect:`](#interface_r_d_p_d_f_matrix_1a6227bf27bce556e273a177ef1bf1d112)`(PDF_RECT * rect)` {#interface_r_d_p_d_f_matrix_1a6227bf27bce556e273a177ef1bf1d112}

#### `public virtual void `[`transformPoint:`](#interface_r_d_p_d_f_matrix_1a820ac8697497ec4c8713a98806faf2e6)`(PDF_POINT * point)` {#interface_r_d_p_d_f_matrix_1a820ac8697497ec4c8713a98806faf2e6}

#### `protected PDF_MATRIX `[`m_mat`](#interface_r_d_p_d_f_matrix_1a0539f5db7a6297c9081697f6ba8c9b83) {#interface_r_d_p_d_f_matrix_1a0539f5db7a6297c9081697f6ba8c9b83}


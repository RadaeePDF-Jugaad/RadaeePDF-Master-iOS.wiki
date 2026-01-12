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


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


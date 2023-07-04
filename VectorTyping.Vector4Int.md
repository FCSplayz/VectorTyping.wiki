<table>
  <tbody>
    <tr>
      <td align="center">
        <hr>
        &nbsp;<code><kbd>🚧</kbd></code>&ensp;<b><i><a href="https://github.com/FCSplayz/VectorTyping/wiki/VTSWiki:WIP"><sup>_</sup>&thinsp;<u>This article is a work in&nbsp;progress.</u>&thinsp;<sup>_</sup></a></b></i>&nbsp;
        <hr>
        <p> </p>
      </td>
    </tr>
  </tbody>
</table>
<br/>

<blockquote>
  <samp>struct</samp> in <kbd><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping">VectorTyping</a></kbd></blockquote>
<p> </p>

## Description
<i>Representation of 4D vectors and points using integers.</i><br/>

This structure can be used to do 4D vector calculations and manipulations that don't require a floating-point result.


## Static Properties
<table>
  <tbody>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.zero"><u><samp>zero</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(0,&nbsp;0,&nbsp;0,&nbsp;0)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.one"><u><samp>one</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(1,&nbsp;1,&nbsp;1,&nbsp;1)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.up"><u><samp>up</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(0,&nbsp;1,&nbsp;0,&nbsp;0)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.down"><u><samp>down</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(0,&nbsp;-1,&nbsp;0,&nbsp;0)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.left"><u><samp>left</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(-1,&nbsp;0,&nbsp;0,&nbsp;0)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.right"><u><samp>right</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(1,&nbsp;0,&nbsp;0,&nbsp;0)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.forward"><u><samp>forward</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(0,&nbsp;0,&nbsp;1,&nbsp;0)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.back"><u><samp>back</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(0,&nbsp;0,&nbsp;-1,&nbsp;0)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.outward"><u><samp>outward</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(0,&nbsp;0,&nbsp;0,&nbsp;-1)</samp>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.inward"><u><samp>inward</samp></u></a></td>
      <td>Shorthand for writing <samp>Vector4Int(0,&nbsp;0,&nbsp;0,&nbsp;1)</samp>.</td>
    </tr>
  </tbody>
</table>


## Properties
<table>
  <tbody>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.x"><u><samp>x</samp></u></a></td>
      <td>X component of the vector.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.y"><u><samp>y</samp></u></a></td>
      <td>Y component of the vector.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.z"><u><samp>z</samp></u></a></td>
      <td>Z component of the vector.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.w"><u><samp>w</samp></u></a></td>
      <td>W component of the vector.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.Index_operator"><u><samp>this[int]</samp></u></a></td>
      <td>Access the <samp>x</samp>, <samp>y</samp>, <samp>z</samp> or <samp>w</samp> components using [0], [1], [2] or [3] respectively.</td>
    </tr>
  </tbody>
</table>


## Constructors
<table>
  <tbody>
    <tr>
      <td><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int.Constructors"><u><samp>Vector4Int</samp></u></a></td>
      <td>Constructs a new <samp>Vector4Int</samp>.</td>
    </tr>
  </tbody>
</table>

##
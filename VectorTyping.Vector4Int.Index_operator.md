<blockquote>
  <samp>int</samp> in <kbd><a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping">VectorTyping</a>.<a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int">Vector4Int</a></kbd></blockquote>
<p> </p>

<samp>public int</samp>&ensp;<var><b>this[int]</b></var><samp>;</samp>

## Description
Access the <samp>x</samp>, <samp>y</samp>, <samp>z</samp> or <samp>w</samp> components using [0], [1], [2] or [3] respectively.<br/>
<br/>

<blockquote><b>{</b><code><kbd>  c<i>sharp</i>  </kbd></code><b>}</b>
<table><tbody><tr><td><pre>
<code><kbd> <i>1</i></kbd> using UnityEngine;                                                    </code>
<code><kbd> <i>2</i></kbd>                                                                       </code>
<code><kbd> <i>3</i></kbd> public class Example : <a href="https://docs.unity3d.com/ScriptReference/MonoBehaviour.html"><u>MonoBehaviour</u></a>                                  </code>
<code><kbd> <i>4</i></kbd> {                                                                     </code>
<code><kbd> <i>5</i></kbd>     private void <a href="https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html"><u>Start</u></a>()                                              </code>
<code><kbd> <i>6</i></kbd>     {                                                                 </code>
<code><kbd> <i>7</i></kbd>         <a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping"><u>VectorTyping</u></a>.<a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int"><u>Vector4Int</u></a> vec = new <a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping"><u>VectorTyping</u></a>.<a href="https://github.com/FCSplayz/VectorTyping/wiki/VectorTyping.Vector4Int"><u>Vector4Int</u></a>();  </code>
<code><kbd> <i>8</i></kbd>         vec[3] = 5; // The same as vec.w = 5                          </code>
<code><kbd> <i>9</i></kbd>     }                                                                 </code>
<code><kbd><i>10</i></kbd> }                                                                     </code>
</pre></td></tr></tbody></table></blockquote>

##
# A Better UTF-8 Automaton

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [birdculture](https://news.ycombinator.com/user?id=birdculture) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50693106) |
| **Posted** | Sun, 29 Nov 2026 22:38:38 GMT |

## Link
https://orlp.net/blog/utf8-dfa/

## Article Preview
A Better UTF-8 Automaton | orlp.net orlp .net Blog Tags Github A Better UTF-8 Automaton 2026-11-29 Without wasting your time, here it is: Any edge not shown goes to an error state. If you can start in ACC , follow the edges for each byte in your input and end up back in ACC , your string is valid UTF-8. Some C code implementing the above DFA is as follows. It highlights some of the neat features that our new automaton supports, namely quick branchless transitions as a shift-DFA , trivial parallel evaluation, and instant error recovery. #include &lt;stddef.h&gt; #include &lt;stdint.h&gt; enum { DFA_ACCEPT = 2 , DFA_SYNC = 16 }; static const uint32_t DFA[ 256 ] = { [ 0x 00 ... 0x 7f ] = 0x cae2bb8a , [ 0x 80 ... 0x 8f ] = 0x aef05f22 , [ 0x 90 ... 0x 9f ] = 0x bff05f22 , [ 0x a0 ... 0x bf ] = 0x bf905f22 , [ 0x c0 ... 0x c1 ] = 0x c6318cbb , [ 0x c2 ... 0x df ] = 0x cb8dc637 , [ 0x e0 ] = 0x c6565dd9 , [ 0x e1 ... 0x ec ] = 0x c8c7771d , [ 0x ed ] = 0x c63318cc , [ 0x ee ... 0x ef ] = 0x

---
_Auto-generated · Sun, 29 Nov 2026 22:51:40 GMT_

With the experience required to develop .NET applications, I want to explore extensions to RePy in order to understand threads and locks deeper and with the security needed in place to develop a web framework on the basis of encryption as opposed to encoding. 

The following command is taken into consideration. 

```
python repy.py encasement.py security_layer.r2py attack_case.r2py
```

Then the following is developed.

Inherently secure CRUD application through redevelopment of RePy.
Dynamic user variable meaning users enter and leave the system.


Given the six variables of the following:
Write, w.
Read, r.
String, s.
Encrypt, e.
Decrypt, d.
File, f.

$$ w
 ⸰
 e
 ⸰
 s
 →
 d
 ⸰
 r
 ⸰
 f $$

The string, s, forms a topology under the composite function $ d ⸰ r ⸰ f $ giving the following form.

$$ w
 ⸰
 e
 ⸰
 s
_i
 →
 s
_i
 ⸦
 d
 ⸰
 r
 ⸰
 S_j $$

The equation above develops itself into an ordered sequence 

$$ s_i \in [1, m] $$ 

and 

$$ S_j \in [1, n]. $$ 

This lends the pair of composite functions RePy into mathematical formulation.

Threading. Writeat, w, and encryption, e, pair.

$$ f_i^x = w ⸰ e $$

Threading. Readat, r, and decrypt, d, pair.

$$ g_i^y = d ⸰ r $$
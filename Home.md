Welcome to the pyhf wiki!

## Implementation notes

The main call is:

hfpdf.pdf(pars, data)

```
  data (real and implied)             parameters
[ | | | | | | | | |x|x|x|x|x]    [ | | | | | | | | | ]

|
|  Computational Graph
|
v

[ ] single float pdf value

```
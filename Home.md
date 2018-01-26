Welcome to the pyhf wiki!

## Implementation notes

The main call is:

hfpdf.pdf(pars, data)

which transforms a pair of data (the observed counts in the channels + the implied observations of the auxiliary measurements) and parameters (parameters of interest nuisance parameters) into a single float

```
  data (real and implied)             parameters
[ | | | | | | | | |x|x|x|x|x]    [ | | | | | | | | | ]

|
|  Computational Graph
|
v

[ ] single float pdf value

```
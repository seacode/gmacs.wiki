Model Variables

| Variable | Symbol | Type   | Description |
| -------- |:------:|:------:| ----------- |
| styr     | t      | int    | start year  |
| endyr    | t      | int    | end year    |
| tstep    | NA     | double | time step   |
| ndata    |        | int    | number of data groups |
| nsex     | s      | int    | number of sexes |
| nshell   | v      | int    | number of shell conditions |
| nmature  | m      | int    | number of maturity states |
| nclass   | l      | int    | number of size classes in the model |
| ncol     |        | int    | number of columns in N-matrix |


# Indexing

# Model parameters

![equation](http://latex.codecogs.com/gif.latex?%5Ctheta%3D%5C%7BM_0%2C%5Clog%28R%29%2C%5Clog%28%5Chat%7BR%7D%29%2CR_%5Calpha%2CR_%5Cbeta%2C%5Calpha_h%2C%5Cbeta_h%2Cb_h%2C%5Cboldsymbol%5Cnu%2C%5Cboldsymbol%5Cvarepsilon%5C%7D)


The numbers-at-size in the first year are initialized using an initial mean recruitment R,
natural mortality, the size transition matrix, and a vector of deviations for each size class
that represents recruitment variability prior to the initial start year of the model.

Use this web page to develop equations http://www.codecogs.com/latex/eqneditor.php
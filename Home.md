Welcome to the toposhop wiki!

## Find duplicated segments

Polygonal rings with shared edges explicitly duplicate line segments, usually in one direction and then the other for either side. Identifying these is useful for determining arc-node topology (TopoJSON) and trimming the segments used in a PSLG (does that make triangulating it faster?). 

Here's one way to do it, on the matrix of integer pairs. 

```R
bad <- duplicated(cbind(pmin(segments[, 1], segments[, 2]), pmax(segments[, 1], segments[, 2])))
```

Another way, used here: http://rpubs.com/cyclemumner/spatial-normal-forms

```R
  mutate(uu = paste(pmin(V1, V2), pmax(V1, V2), sep = "_")) %>% distinct(uu, .keep_all = TRUE)
```


## Fast polygon creation

Drop the use of st_polygon

Used in spex and graticule. 

```R
  ## split the mesh and construct simple features POLYGONS (without checking them)
  l <- lapply(split(t(qm$vb[1:2, qm$ib]), rep(seq_len(ncol(qm$ib)), each = 4)), function(x) structure(list(matrix(x, ncol = 2)[c(1, 2, 3, 4, 1), ]),
```
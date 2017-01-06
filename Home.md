Welcome to the toposhop wiki!

## Find duplicated segments

Here's one way, on the matrix of integer pairs. 

```R
bad <- duplicated(cbind(pmin(segments[, 1], segments[, 2]), pmax(segments[, 1], segments[, 2])))
```

Another way, used here: http://rpubs.com/cyclemumner/spatial-normal-forms

```R
  mutate(uu = paste(pmin(V1, V2), pmax(V1, V2), sep = "_")) %>% distinct(uu, .keep_all = TRUE)
```

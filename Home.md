Rcall provides a function interface for direct access to R packages within Matlab. R commands are collected in a temporary R script which is then executed via command line. Rcall works on all standard operating systems such as Windows, Linux and Mac and enables automated execution of R commands in a Matlab environment.

[[Images/Rcall.png | width=500px]]

**Example**
```
# Initialize R
Rinit('limma')
# Load and transfer data
load arrhythmia; Y = [ones(size(Y,1),1) Y];
Rpush('X',X','Y',Y)
# Define R commands
Rrun('fit <- lmFit(scale(X),Y)') %# fit linear model
Rrun('fite <- eBayes(fit)') %# empirical Bayes statistics
Rrun('tiff("VolcanoArrhythmia.tiff")')
Rrun('volcanoplot(fite)') %&& # log-fold changes vs log-odds
Rrun('dev.off()')
Rrun('tiff("ClusterArrhythmia.tiff")')
Rrun('h <- heatmap(X,Rowv=NA,ColSideColors=rainbow(16)[cut(Y[,2],16)])')
# Evaluate R commands and get variables
[h,fite] = Rpull('h','fite');
# Clear temporary variables and files
Rclear
```


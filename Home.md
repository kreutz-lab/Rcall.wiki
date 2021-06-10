Rcall provides a function interface for direct access to R packages within Matlab. R commands are collected in a temporary R script which is then executed via command line. Rcall works on all standard operating systems such as Windows, Linux and Mac and enables automated execution of R commands in a Matlab environment.

# Implementation

Once the Rcall folder is added to the Matlab path, Rcall can be used in any Matlab script. The usual application of Rcall is to prefer performing the analysis in R or to compare the results of both programming languages. Using Rcall involves passing all necessary data to R, performing computations according to the user input, and sending the results back to Matlab for further use. In total, the Rcall application consists of five main steps, which are shown in more detail in the following Figure.

[[Images/Rcall.png | width=600px]]

# Examples

To illustrate the use of Rcall, a differential expression and clustering analysis is performed on an example data set. Log-normally distributed data is simulated with 10000 genes in 2 groups with 3 replicates in which 10% are differentially expressed:
```
1 rng(1)
2 grp = [0; 0; 0; 1; 1; 1];
3 dat = lognrnd(0,1,10000,6);
4 dat(1:1000,4:6) = dat(1:1000,4:6)+3;
```
First, R is initialized and the R packages are set to 'R.matlab' (Bengtsson and Jacobson. 2018) and 'limma' (Ritchie et al. 2015). 
```
5 Rinit('limma')
```
Then, the R commands are defined (line 6-11). The input strings have the same effect as typing the R commands directly in R. In this example, a linear model is fitted. The results of the linear fit and the empirical Bayes statistics are stored in the MArrayLM object 'fitBay'. However, just the p-value 'p' of the differential expression analysis is passed to Matlab.
```
6 Rrun('fit <- lmFit(dat,design=model.matrix(~1+grp))')       		
7 Rrun('fitBay <- eBayes(fit)')											
8 Rrun('p <- fitBay$p.value')
9 Rrun('tiff("Volcano.tiff")')
10 Rrun('volcanoplot(fitBay,coef=2,highlight=3)')							
11 Rrun('dev.off()')
12 p = Rpull('p');
```
With the Rpull function in line 12 the R script is evaluated and the results are stored and transferred back to Matlab.

As a second example, a clustering analysis is performed on the same data:
```
13 Rrun('tiff("ClusterArrhythmia.tiff")')
14 Rrun('h <- heatmap(dat,row=NA)')
15 Rrun('cl <- h$colInd')
16 Rrun('dev.off()')
17 cl = Rpull('cl');
```
The index permutations and dendograms of the patient clustering are stored in the list 'h'. But just the column indices 'cl' of the clutering analysis are passed back to Matlab.

In the end, all temporary variables and R scripts are cleared.
```
18 Rclear
```


# Limitations
Rcall does not support R functions which require user input. Graphical visualizations can be forwarded to a file, however support of graphics dependens on the user's system.

# References
Ritchie, M. E., Phipson, B., Wu, D., Hu, Y., Law, C. W., Shi, W., and Smyth, G. K. (2015). limma powers differential expression analyses for RNA-sequencing and microarray studies. Nucleic Acids Research, 43(7), e47. 

Bengtsson, H. and Jacobson, A. (2018). R.matlab: Read and Write MAT Files and Call MATLAB from Within R. R package version 3.6.2.
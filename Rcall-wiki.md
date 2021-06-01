Rcall provides a function interface for direct access to R packages within Matlab. R commands are collected in a temporary R script which is then executed via command line. Rcall works on all standard operating systems such as Windows, Linux and Mac and enables automated execution of R commands in a Matlab environment.

# Implementation

Once the Rcall folder is added to the Matlab path, Rcall can be used in any Matlab script. The usual application of Rcall is to prefer performing the analysis in R or to compare the results of both programming languages. Using Rcall involves passing all necessary data to R, performing computations according to the user input, and sending the results back to Matlab for further use. In total, the Rcall application consists of five main steps, which are shown in more detail in the following Figure.

[[Images/Rcall.png | width=600px]]

# Example

To illustrate the use of Rcall, a differential expression and clustering analysis is performed on an example data set. The data set comprises the occurrence and types of cardiac arrhythmia depending on patient-specific predictor variables (Guvenir et al. 1998).
In the first line, R is initialized and the R packages are set to 'R.matlab' (Bengtsson and Jacobson. 2018) and 'limma' (Ritchie et al. 2015). 
```
1 Rinit('limma')
```
In the second and third line, the example data with the response vector 'Y' and the design matrix 'X' is loaded. With the Rpush command the numeric variables are saved in a Matlab binary file. The variables are automatically converted into R type arrays with the same variable names. In cases where no native R type for the variables exists, Rcall assigns the corresponding data type. 
```
2 load arrhythmia; Y = [ones(size(Y,1),1) Y];
3 Rpush('X',X','Y',Y) 
```
Once the variables are set, the R commands are defined (line 4-10). The input strings have the same effect as typing the R commands directly in R. In this example, a linear model is fitted. The results of the linear fit and the empirical Bayes statistics are stored in the MArrayLM object 'fite'; the index permutations and dendograms of the patient clustering are stored in the list 'h'. 
```
4 Rrun('fit <- lmFit(scale(X),Y)') 
5 Rrun('fite <- eBayes(fit)') 
6 Rrun('tiff("VolcanoArrhythmia.tiff")')
7 Rrun('volcanoplot(fite)') 
8 Rrun('dev.off()')
9 Rrun('tiff("ClusterArrhythmia.tiff")')
10 Rrun('h <- heatmap(X,Rowv=NA)')
```
With the Rpull function in line 11 the R script is evaluated and the results are stored in a binary Matlab file. This file includes any objects received from R. In Matlab, the MArrayLM object 'fite' is converted to an array and the list 'h' is converted to a structure.
```
11 [h,fite] = Rpull('h','fite');
```
In the end, all temporary R scripts are cleared.
```
12 Rclear
```

To run the above code took 2.3 seconds system cpu time in Matlab and 0.89 seconds in R.

# Limitations
Rcall does not support R functions which require user input. Graphical visualizations can be forwarded to a file, however support of graphics dependens on the user's system.

# References
Guvenir, H. A., Acar, B., Demiroz, G., and Cekin, A. (1998). A Supervised Machine Learning Algorithm for Arrhythmia Analysis. In Proc. Computers in Cardiology Conference, pages 433–436.

Ritchie, M. E., Phipson, B., Wu, D., Hu, Y., Law, C. W., Shi, W., and Smyth, G. K. (2015). limma powers differential expression analyses for RNA-sequencing and microarray studies. Nucleic Acids Research, 43(7), e47. 

Bengtsson, H. and Jacobson, A. (2018). R.matlab: Read and Write MAT Files and Call MATLAB from Within R. R package version 3.6.2.
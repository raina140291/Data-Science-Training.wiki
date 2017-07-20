CLUSTERING  
 
 Multidimensional Scaling in R 
- RStudio |  
?eurodist 
Eurodist 
Msr <- cmdscale(eurodist) //perform multi dimensional scaling using cmdscale (for matrices) 
Plot(msr[,1],msr[,2]) 
 
plot(d$index, axes=F, ylim=c(0,150), typ='l', ann=F) 
 
axes=F 
don’t draw axes 
ann=F 
don’t draw annotations, by which they mean the titles for the plot and the axes 
typ=’l’ 
draw a line plot 
ylim 
set limits on y axis 
 
https://www.r-bloggers.com/how-to-plot-a-graph-in-r/  
http://rstudio-pubs-static.s3.amazonaws.com/7953_4e3efd5b9415444ca065b1167862c349.html  
 
> plot(msr[,1],msr[,2]) 
 
-2000 
-1000 
msr[, 1] 
1000 
2000 
 
 
> msr 
                        [,1]        [,2] 
Athens           2290.274680  1798.80293 
Barcelona        -825.382790   546.81148 
Brussels           59.183341  -367.08135 
Calais            -82.845973  -429.91466 
Cherbourg        -352.499435  -290.90843 
Cologne           293.689633  -405.31194 
Copenhagen        681.931545 -1108.64478 
Geneva             -9.423364   240.40600 
Gibraltar       -2048.449113   642.45854 
Hamburg           561.108970  -773.36929 
Hook of Holland   164.921799  -549.36704 
Lisbon          -1935.040811    49.12514 
Lyons            -226.423236   187.08779 
Madrid          -1423.353697   305.87513 
Marseilles       -299.498710   388.80726 
Milan             260.878046   416.67381 
Munich            587.675679    81.18224 
Paris            -156.836257  -211.13911 
Rome              709.413282  1109.36665 
Stockholm         839.445911 -1836.79055 
Vienna            911.230500   205.93020 
 
> plot(msr[,1],msr[,2], type="n") 
> text(msr[,1],msr[,2], rownames(msr)) 
 
Athens 
Rome 
Vienna 
Munich 
Gibraltar 
Lisbon 
-2000 
Madrid 
Barcelona 
Marseilles 
Geneva 
Lyons 
Milan 
Cherbourg 
Calhessel$ologne 
Hook of Holland 
Hamburg 
Copenhagen 
Stockholm 
2000 
1000 
-1000 
msr(, Il 
 
 
 
> plot(msr[,1],-msr[,2], type="n") 
> text(msr[,1],-msr[,2], rownames(msr)) 
 
Stockholm 
Copenhagen 
Hamburg 
Hook of Holland 
CalßisselQ010gne 
Lisbon 
Gibraltar 
-2000 
Madrid 
Barcelona 
-1000 
Cherboura 
Paris 
Lyons 
Geneva 
Marseilles 
Milan 
msr[, 1] 
Munich 
Vienna 
Rome 
1000 
Athens 
2000 
 
 
Hierarchical clustering 
 
Clustering based on a metric or a measure of distance 
Plotted using a dendogram 
 
In built function --> hclust() 
Default is Euclidian  (Others are Manhattan and absolute) 
 
 
> ?mtcars 
> head(mtcars) 
> distmtcars <- dist(mtcars) 
> hcmtcars <- hclust(distmtcars) 
> plot(hcmtcars) 
 
100 
Maserati Bora 
200 
300 
400 
Chrysler Imperial 
Cadil ac Fleebvood 
Lincoln Continental 
Ford Pantera L 
Duster 360 
Carnaro Z28 
Hornet Sportabout 
Pontiac Firebird 
Hornet4 Drive 
Valiant 
Merc 450SLC 
Merc 450SE 
Merc 450SL 
Dodge Challenger 
AMC Javelin 
Honda Civic 
Toyota Corolla 
Fiat 128 
FiatX1-g 
Ferrari Dino 
Lotus Europa 
Merc 230 
Volvo 142E 
Datsun 710 
Toyota Corona 
Porsche 914-2 
Merc 240D 
Mazda RX4 
Mazda RX4 Wag 
Merc 280 
Merc 280C 
 
 
> plot(hcmtcars, hang = -1) 
 
Height 
100 
200 
300 
400 
Maserati Bora 
Chrysler Imperial 
Cadil ac FleehN00d 
Lincoln Continental 
Ford Pantera L 
Duster 360 
Camaro Z28 
Hornet Sportabout 
Pontiac Firebird 
Hornet 4 Drive 
Valiant 
Merc 450SLC 
Merc 450SE 
Merc 450SL 
Dodge Challenger 
AMC Javelin 
Honda Civic 
Toyota Corolla 
Fiat 128 
FiatX1-g 
Ferrari Dino 
Lotus Europa 
Merc 230 
Volvo 142E 
Datsun 710 
Toyota Corona 
Porsche 914-2 
Merc 240D 
Mazda RX4 
Mazda RX4 Wag 
Merc 280 
Merc 280C 
 
 
 
Now we want a 2D chart of the clusters so we specify the number and then cut the tree 
 
> nclusters <- 4  
> clust <- cutree(hcmtcars, k=nclusters) 
 
 
Next to plot we frame the data 
 
> p <- data.frame(cmdscale(distmtcars),factor(clust),size=nclusters) 
> library(ggplot2) //I had to install it install.packages("ggplot2") 
 
> str(p) 
'data.frame': 32 obs. of  4 variables: 
 $ X1           : num  -79.6 -79.6 -133.89 8.52 128.69 ... 
 $ X2           : num  2.13 2.15 -5.06 44.99 30.82 ... 
 $ factor.clust.: Factor w/ 4 levels "1","2","3","4": 1 1 1 2 3 2 3 1 1 1 ... 
 $ size         : num  4 4 4 4 4 4 4 4 4 4 ... 
 
> ggplot(p, aes(X1, X2)) + geom_point(aes(colour=factor.clust.)) 
 
factor_clust_ 
 
 
Hierarchical clustering with corclust  
 
 
This is to see how well correlated the points are in the dendrogram – so we use the corclust function to label the dendrogram with the least correlated clusters 
 
 
>?iris 
> head(iris) 
  Sepal.Length Sepal.Width Petal.Length Petal.Width Species 
1          5.1         3.5          1.4         0.2  setosa 
2          4.9         3.0          1.4         0.2  setosa 
3          4.7         3.2          1.3         0.2  setosa 
4          4.6         3.1          1.5         0.2  setosa 
5          5.0         3.6          1.4         0.2  setosa 
6          5.4         3.9          1.7         0.4  setosa 
 
>install.packages("klaR")  //if needed 
>library(klaR) 
>corclust(iris[,-5],iris[,5],mincor=0.5,prnt=TRUE,method="complete")  //this will pass the first 4 columns and the last column 
 
             Sepal.Length Sepal.Width Petal.Length Petal.Width 
Sepal.Length    0.0000000   0.5427722    0.1357753   0.7188923 
Sepal.Width     0.5427722   0.0000000    0.5989554   0.4622720 
Petal.Length    0.1357753   0.5989554    0.0000000   0.6778918 
Petal.Width     0.7188923   0.4622720    0.6778918   0.0000000 
$min.abs.cor 
             Sepal.Length Sepal.Width Petal.Length Petal.Width 
Sepal.Length    0.0000000   0.5427722    0.1357753   0.7188923 
Sepal.Width     0.5427722   0.0000000    0.5989554   0.4622720 
Petal.Length    0.1357753   0.5989554    0.0000000   0.6778918 
Petal.Width     0.7188923   0.4622720    0.6778918   0.0000000 
 
 
$clustering 
 
 
Call: 
hclust(d = variables, method = method) 
 
 
Cluster method   : complete  
Number of objects: 4  
 
1 - minimum absolute correlation within cluster 
0.1 
Sepal Length 
Petal Length 
0.2 
0.3 
Sepal Wi dth 
Petal Wi dth 
0.4 
0.5 
0.6 
0.7 
 
 
 
K means (Data Mining) 
 
We will use the same Iris DB but assuming that we don't know the last column of Species – we come up with our own cluster 
 
> r <- kmeans(iris[,1:4],3) //another way to write this would be r <- kmeans[iris[,-5],3] 
> r 
K-means clustering with 3 clusters of sizes 38, 50, 62 
 
 
Cluster means: 
  Sepal.Length Sepal.Width Petal.Length Petal.Width 
1     6.850000    3.073684     5.742105    2.071053 
2     5.006000    3.428000     1.462000    0.246000 
3     5.901613    2.748387     4.393548    1.433871 
 
 
Clustering vector: 
  [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 
 [51] 3 3 1 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 1 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 
[101] 1 3 1 1 1 1 3 1 1 1 1 1 1 3 3 1 1 1 1 3 1 3 1 3 1 1 3 3 1 1 1 1 1 3 1 1 1 1 3 1 1 1 3 1 1 1 3 1 1 3 
 
 
Within cluster sum of squares by cluster: 
[1] 23.87947 15.15100 39.82097 
 (between_SS / total_SS =  88.4 %) 
 
 
Available components: 
 
 
[1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss" "betweenss"    
[7] "size"         "iter"         "ifault"       
 
> r$cluster 
  [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 
 [51] 3 3 1 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 1 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 
[101] 1 3 1 1 1 1 3 1 1 1 1 1 1 3 3 1 1 1 1 3 1 3 1 3 1 1 3 3 1 1 1 1 1 3 1 1 1 1 3 1 1 1 3 1 1 1 3 1 1 3 
 
 
> plot(iris[,1], iris[,2], col=r$cluster) 
 
45 
50 
70 
80 
iris[, 1] 
 
> plot(iris[,1], iris[,2], col=iris[,5]) //the actual clustering for comparison  
 
о 
о 
о 
о 
45 
о 
о 
о 
50 
о 
о 
70 
80 
iris[, 1] 
 
Selecting K for K means – using Ksearch 
 
> install.packages("kselection") 
> library(kselection) 
> k <- kselection(iris[,-5], parallel=TRUE, k_threshold = 0.9, max_centers = 12)  
 
//we can do parallel or sequential //to install parallel - install.packages(doParallel) and then registerDoParallel(cores=4) //running in parallel executes quicker 
 
>k 
f(k) finds 2 clusters 
 
//This is because two of the species are very close together so it couldn't differentiate but this is not a bad first guess 
 
 
> plot (iris[,3],iris[,4],col=r$cluster) //previous kmeans 
 
iris[, 3] 
> plot (iris[,3],iris[,4],col=iris[,5]) //actual data 
 

 
Clustering Large Applications (Clara) 
 
Then PAM method is restricted to a few 100 or maybe a few 1000s but nothing larger 
 
> install.packages("cluster") 
> library(cluster) 
> xds <- rbind(cbind(rnorm(5000,0,8), rnorm(5000,0,8)), cbind(rnorm(5000, 50, 8), rnorm(5000, 50, 8)))    //this generates two clusters of random numbers one set of 5000 centered around 0 with std deviation of 8 and the other centered around 50 
 
> xcl <- clara(xds,2,sample=100) 
> clusplot(xcl) 
 
clusplot(clara(x = xds, k = 2, samples = 100)) 
Component 1 
These buo components explain 100 % of the point variability. 
 
 
//for comparison....this will take longer  
> xpm <- pam(xds, 2) 
> clusplot(xpm) 
 
//the result after plotting is hardly any different 
 
 
Fuzzy C-Means Clustering 
 
> install.packages("e1071") 
> library(e1071) 
> xi <- cmeans(iris[,-5],3) 
> plot(iris[,3], iris[,4], col=xi$cluster) 
 
iris[, 3] 
 
 
 
//plot the actual data 
 
 
> plot(iris[,3], iris[,4], col=iris[,5]) 
 

 
 
//colors don't exactly line up 
 
You can shift the cmeans points by a space or two to adjust 
 
> plot(iris[,3], iris[,4], col=iris[,5]) 
> r <- (xi$cluster + 1) %% 3 + 1 
> plot(iris[,3], iris[,4], col=r) 
> r <- (xi$cluster + 2) %% 3 + 1 
> plot(iris[,3], iris[,4], col=r) 
 
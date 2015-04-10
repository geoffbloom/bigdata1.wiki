##Notes from the second meeting (Casey and Geoff)

We successfully ran a principle components analysis using standardized variables, with both the ‘PCA’ and ‘princomp’ functions.  Three variables had to be excluded because there was no variability in these variables, so correlation between these variables and others were undefined

Maybe we can get some background science knowledge from the physics department so that we’re not totally ignorant about the real subject matter.  We emailed an astronomy instructor to see if he would be willing to talk to us.

We considered some possible ‘data-driven’ questions  

*Could we reduce the dimension of the data by removing the variables that do not load onto the first k principle components?  (Or is there a better way to do this while still preserving most of the structure – multidimensional scaling??)
* Can we interpret the principal components in terms of intelligible subsets of the features?
* If we used hierarchical clustering on the train data, would we recover the star taxonomy shown in figure 2 of Richards et al?  Following question 1 suggested in the project description, can a qualitatively similar tree structure be found on the test data (at least the low noise data)?  Does this match the ‘possible labels’?
* Are some star classes easier to identify than others?  Richards et al suggests yes in the train data…this is a fuzzy question.  Clarify.

### To do – 
* follow up on relationship between hierarchical clustering (which works without labels) and random forests (which uses labels, and was the method employed in Richards et al).
* What should we do about missing data??  Just omit?
* Figure out how to implement hierarchical clustering
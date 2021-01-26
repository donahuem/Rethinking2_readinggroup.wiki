Chapter 1
* p.11 - The nature of uncertainty.  Frequentists presume that parameters and models are fixed and data is random -- the imaginary resampling of data (repeating of an experiment) results in a distribution of outcomes because the *data* is random.  Often, we assume that this resampling results in a normal distribution of possible outcomes.  In contrast, Bayesian considers the parameter (or model) to have a probability distribution, and the measurement itself is deterministic.  This means that there is, in fact, a real value to the thing measured, but the uncertainty can be attributed to measurement error, to variation in the underlying parameter, or to the underlying model. "Presumably, if we had more information, we could exactly predict everything". 

* p.16 - "Predictions may actually improve when we use a model that is causally misleading"  Is it ever useful to have a predictive but causally incorrect model?  

Chapter 2  
* p.28 - Data Story:  will someone share the "data story" from one of their projects?
* p.29 - Relationship between Bayesian priors and Bayesian updating
* Rain and Mondays:  I find it a bit more intuitive to think about data and models
> P(model|data) = P(data|model)*P(model)/P(data)
> * P(model|data):  this is what we want to know!  how likely is our model of the world given the data we have
> * P(data|model):  this is what we can actually calculate.  We are doing just this when we do a grid approximation in this chapter.  If the different models are represented by the values of p = proportion of earth that is water, then P(data|model) is the likelihood statement for the probability of getting the observed data for each value of p.
> * P(model):  this is the prior probability of each value of p
> * P(data):  this is the sum of P(data|model 1)*P(model 1) + P(data|model 2)*P(model 2) + ... + P(data|model n)*P(model n).  i.e., we sum the likelihood times the prior for each level of p.




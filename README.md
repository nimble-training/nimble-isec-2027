RE# nimble-isec-2027
Materials for the NIMBLE workshop at 2027 ISEC

To prepare for the workshop:

 - Install NIMBLE (see below)
 - Install additional packages (see below)
 - Download these materials (and check back before the workshop on Monday for updates)

All materials for the workshop will be in this GitHub repository. If you're familiar with Git/GitHub, you already know how to get all the materials on your computer. If you're not, simply click [here](https://github.com/nimble-training/nimble-isec-2027/archive/main.zip).

There is some overview information [here (https://htmlpreview.github.io/?https://github.com/nimble-training/nimble-isec-2027/blob/main/overview.html), including links to the content modules in order.

Time: 9:00 am - 5:00 pm 

## Tentative Schedule

1. (9:00 am - 9:45 am) Introduction to NIMBLE: Basic concepts and workflows
2. (9:55 am - 10:55 am) Programming in and extending NIMBLE
3. (11:05 am - 12:30 pm) Ecological models (including nimbleEcology and nimbleSCR)
4. (12:30 pm - 1:30 pm) Lunch 
5. (1:30 pm - 3:00 pm) Improving MCMC (including nimbleHMC)
6. (3:10 pm - 4:05 pm) Laplace and nested approximation (including nimbleQuad)
7. (4:15 pm - 5:00 pm) NIMBLE version 2 and writing packages with NIMBLE


## Help with NIMBLE

Our user manual is [here](https://r-nimble.org/html_manual/cha-welcome-nimble.html).

We have a 'cheatsheet' and a guide to converting from JAGS or WinBUGS to NIMBLE [here](https://r-nimble.org/documentation).

For the small number of you who are not already familiar with writing models in WinBUGS, JAGS, or NIMBLE, you may want to look through the first module (Introduction to NIMBLE) or Section 5.2 of our user manual in advance.

We're happy to answer questions about writing models as we proceed through the workshop, but if you have no experience with it, reviewing in advance will greatly lessen the odds you feel lost right at the beginning.

## Installing NIMBLE

NIMBLE is an R package on CRAN, so in general it will be straightforward to install as with any R package, but you do need a compiler and related tools on your system.  

In summary, here are the steps.

1. Install compiler tools on your system. [https://r-nimble.org/download](https://r-nimble.org/download) has more details on how to install *Rtools* on Windows and how to install the command line tools of *Xcode* on a Mac. Note that if you have packages requiring a compiler (e.g., *Rcpp*) on your computer, you should already have the compiler tools installed.

2. Install the *nimble* package from CRAN in the usual fashion for an R package. More details (including troubleshooting tips) can also be found in Section 4 of the [NIMBLE manual](https://r-nimble.org/html_manual/cha-installing-nimble.html).

3) To test that things are working please run the following code in R:

```
library(nimble)
code <- nimbleCode({
  y ~ dnorm(0,1)
})
model <- nimbleModel(code)
cModel <- compileNimble(model)
```


If that runs without error, you're all set. If not, please see the troubleshooting tips and email nimble.stats@gmail.com directly if you can't get things going.  

In general we encourage you to update to the most recent version of NIMBLE (>=1.4.0).


## Installing additional packages

Some of the packages we will use (beyond those automatically installed with `nimble`) can be installed as follows:

```
install.packages(c("compareMCMCs", "mcmcplots", "coda", "lme4", "mvtnorm", "nimbleEcology", "nimbleSCR", "nimbleQuad", "nimbleHMC", "nimbleMacros"))
```


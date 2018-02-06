### Coding

* [mlxtend Python library](http://rasbt.github.io/mlxtend/)

### Statistical Significance of Association Rules

[Assessing the statistical significance of association rules, 2008](https://arxiv.org/pdf/1405.1360.pdf)

The frequency-confidence framework says that a rule is significant if it has frequency and confidence greater than the given thresholds. However, this framework doesn't produce statistically significant rules. It results in both Type 1 and Type 2 errors.

Using p-values to test significance: The null hypothesis is that P(X,Y) = P(X)P(Y). Typically, p < 0.05 is taken as significant. However, we test many rules and so we have a multiple testing problem - if you test 10,000 rules and use a p-value threshold of 0.05, you can expect to get 500 spurious rules. This can be handled with a Bonferroni correction (dividing the threshold p by the number of tests performed), but it makes the threshold unnecessarily strict and therefore we lose some significant rules.

Frequency-dependence is an alternative to the frequency-confidence framework. (Dependence = P(X,Y) / (P(X)P(Y)), aka lift) This paper suggests the following function of frequency and dependence as a measure of statistical significance:

<p align="center">
<img src="http://mathurl.com/y98933bc.png">
</p>

where gamma represents dependence. With this, significance increases when both frequency and dependence of the rule increase. They suggest a minimum thresholf of 2 for this function in order to find significant rules. They also give an equation for determining an appropriate minimum frequency threshold for the apriori algorithm, but it's more complex than what I want to use right now.

Analyzing chi-squared as a measure of statistical significance for association rules: It is more difficult to apply as a threshold because it isn't monotonic. The order of rules according to their chi-squared value doesn't reflect their order in terms of significance.

[Discovering Significant Patterns, 2007](https://link.springer.com/content/pdf/10.1007%2Fs10994-007-5006-x.pdf)

Two suggested methods:
1. Apply Bonferroni correction
2. Using experimental and holdout tests. Find rules from the experimental set, then see if they pass statistical significance test (p-value with Bonferroni correction, or other test of your choice) on the holdout set.

[Easily Add Significance Testing to your Market Basket Analysis in
SAS® Enterprise Miner™, 2012](https://support.sas.com/resources/papers/proceedings12/204-2012.pdf)

They use chi-squared.





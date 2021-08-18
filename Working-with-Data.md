There are two key principles for organizing and working with data:

-   Store cleaned data in tables with unique, non-missing keys.

-   Keep data normalized as far into your code pipeline as you can.

[Gentzkow and Shapiro, Chapter 5
(“Keys”)](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf)
describe these principles in detail. I will not repeat their excellent
discussion here.

For our [task-based approach](https://github.com/johanneswieland/RA-Manual/wiki/Tasks) these principles implies that the merging task will occur just prior to the main analysis. Any variables you want to use in the analysis should be created prior to merging while data is still normalized.

From experience, most data processing errors occur either during the merging
process or in creating variables after merging. Hence it is a good idea to delay merging as far into the
pipeline as possible. When you do merge, you should check that the merge
performs as expected. For example, you can check that the number of
observations before the merge and after the merge is the same using [an
`assert` test](https://github.com/johanneswieland/Research-Manual/wiki/Coding-Style).
# Background

The [_bdverse_](https://bd-r.github.io/The-bdverse/index.html) is an ensemble of R packages which allow users to conveniently employ R, for biodiversity data exploration, quality assessment (QA), data cleaning, and standardization. It comprised of six unique packages in a hierarchical structure - representing different functionality levels. The _bdverse_ was designed to support different user needs and programming capabilities. To help enable the longevity of the _bdverse_, care needs to be taken to ensure that best-practices with software engineering are followed. 

# Related work

Recently, [rOpenSci](https://ropensci.org/) organization published its [gitbook](https://ropensci.github.io/dev_guide/) on recommendations for R packages development and maintenance. We plan to submit the released _bdverse_ packages to rOpenSci software review as soon as the packages meet core requirements. Nonetheless, we plan to develop a robust QA infrastructure, tailored to address most of _bdverse_ vulnerabilities. 
The _bdverse_ packages system is envisaged as a comprehensive and long-term solution to issues related to biodiversity data. As such, its QA framework must also address the unique aspects of biodiversity data (e.g. [DwC data standard](https://bd-r.github.io/bdDwC-guide/learn-more-about-darwin-core.html); [different taxonomic, spatial and temporal properties](https://bd-r.github.io/bdchecks-guide/learn-more.html); [techniques for biodiversity data cleaning](https://bd-r.github.io/bdchecks-guide/learn-more.html)). 

# Details of your coding project

We identified five key elements that need to be developed and integrated into the _bdverse_ packages:
* Unit testing: The best way to ensure all functions work as expected is to use a unit testing framework to assist with writing testing functions, specifying inputs and checkout outputs. In R, the most widely used testing framework is [testthat](https://testthat.r-lib.org/), which comes with great documentation and is integrated with R studio and many other downstream testing frameworks. One approach that can be helpful is [Test-driven development](https://github.com/dwyl/learn-tdd) whereby the expected inputs and outputs of a given function are determined before any of the function logic is actually coded up. This forces you to think ahead of time about the interface to the logic, what data will be needed as well as ensuring that a unit test is written for the new code. 
Testing R shiny packages is a little bit more difficult than regular functions, given they typically rely on running as part of a web-app. The [shinytest](https://rstudio.github.io/shinytest/index.html) package has been developed to test this functionality and may be beneficial in this instance given some key functionality (e.g. user questionnaires) is integrated as part of the R Shiny apps.
* Continuous integration (CI): CI enables an alert system, running all unit tests whenever code is committed to a repository and hence indicating whether the code we are going to push onto our master branch of repository contains any possible bugs that can break the system. It can also provide services such as estimating the amount of code that is actually covered by unit tests, to make sure that all functionality is being tested and ensuring that code style is maintained by new commits. We plan to implement [rOpenSci CI best practices](https://ropensci.github.io/dev_guide/ci.html).
*  Defensive programming: Defensive programming is a practice where you add supporting code to detect, isolate, and in some cases recover from anticipated failures in your code. Such failures can occur due to malformed inputs or from bugs within the code. Defensive programming is about letting the user know when an error has occurred and providing some context about what caused the error. One of the main tools is Assertions, which assert that a given statement is true at a given point in the code, are a common tool in this regard. A common example is checking input parameters to a function. In R this is often implemented using the stopifnot() function, though packages such as [assertthat](https://github.com/hadley/assertthat) also exist. 
* Reduce dependencies: heavy dependencies on other packages have been described as “an invitation for other people to break your code”. Although, this risk can be minimized when implementing CI with high code coverage, reduce dependencies is especially important for difficult to install packages.
* Documentation and comments: developing high-quality package documentation and ensuring that code comments are sufficient and clear. 

# Skills Required
R, shiny, QA best practices, testthat, [covr](https://github.com/r-lib/covr), Travis CI, R + AppVeyor, [tic](https://github.com/ropenscilabs/tic), bookdown.

Advantage: experience in working with biodiversity big-data. 

# Expected impact

Developing the _bdverse_ is like building a ‘house of cards’, in a sense, our biggest challenge is how to safeguard this house of cards. Developing and implementing a robust QA infrastructure, as challenging as it may be, is not a prerogative but a necessity. This developed framework will ensure that the _bdverse_ features are held to a high standard, thus, retaining its evolutionary potential.

# Mentors

Students, please contact mentors below after completing at least one of the tests below.
* Tomer Gueta <tomer.gu@gmail.com> is leading the _bdverse_ project. He is a postdoctoral fellow at the Faculty of Civil and Environmental Engineering at the Technion, working with Prof. Yohay Carmel. His research deals with developing tools and methodologies for data-intensive biodiversity research. During the last two years, Tomer served as a GSoC mentor with the R project organization. 
* Thiloshon Nagarajah <thiloshon@gmail.com> is a key member in _bdverse_ development team. He was past GSoC and GCI student for Fedora Project, Sahana Foundation and R Language.
* Vijay Barve <vijay.barve@gmail.com> is the author and maintainer of bdvis and a key member in _bdverse_ development team. Vijay is a biodiversity data scientist who has been a GSoC student and mentor since 2012 with the R project organization. Vijay has contributed to several packages on CRAN.

Join our Slack Channel for immediate clarifications: [bd-r-group.slack.com](https://bd-r-group.slack.com)

# Tests

Students, please do one or more of the following tests before contacting the mentors above.
* Easy: review rOpenSci gitbook (chapters 1 and 2) and please find at least 5 instances _bdchecks_ doesn't obey standards in gitbook.
* Easy: Fork the [_bdchecks_](https://bd-r.github.io/The-bdverse/bdchecks.html) package (latest version) and develop unit tests for at least two data checks.
* Medium: Review the _bdchecks_ package (latest version) and suggest a unit testing mechanism for all data checks.
* Medium: Review _bdchecks_ shiny app (latest version) and develop two unit tests using shinytest.
*  Hard: Formulate an R markdown report on QA best practices relevant to the _bdverse_, try to give suggestions on how to enforce them.
* Hard: Fork _bdchecks_ (latest version) and implement the suggested mechanism you developed in the second test (hint: the YAML file is in bdchecks/inst/extdata). 

# Solutions of tests

Students, please post here a github link to your test solutions  in the format, 
1. Name - Email - University - Link to solutions


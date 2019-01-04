## Background

Most R packages that implement neural networks of perceptron type (one input layer, one normalized layer, one hidden layer with nonlinear activation function usually tanh, one normalized layer, one output output layer) for regression purpose (i.e. NN(X1, ..., Xn) = E[Y], as opposite to classification) use very poor learning algorithm(s) and never find the global minimum of the objective function in the parameter space. Most of the time, a first order algorithm is used when neural networks, as any nonlinear function, require a second order algorithm. 

In 2015, I conducted a private benchmark on more than 20 R packages with a few datasets that I know well. The result was a disaster. More than 18 packages did not converge correctly and only 2 packages found the right values. I feel that an updated and more formal evaluation should be useful for the whole R community and would like to invite a student to conduct new tests under my guidance and publish the results in one task view and in the R-Journal.


## Related work

Such a benchmark has never been conducted so far (on R packages). This work is supported by 
[[https://www.psiweb.org/sigs-special-interest-groups/aims][AIM]] who received some funding from the R-Consortium 
[[https://www.r-consortium.org/projects/awarded-projects][R-Consortium]]. 




** Details of your coding project

We expect a student with a sound knowledge of nonlinear regression algorithms (BFGS, Levenberg-Marquardt). The purpose of this work is to benchmark 20 to 30 R packages with 3 to 5 simple datasets and write a comprehensive report on the performance of each package.

A simple code to call each package, test them against the datasets and collect the results is to be written. This can lead to a meta-package. The biggest effort will be on writing the results in a nice report, for instance directly in the R-Journal format (which can be easily accessed through the "rticles" package).


** Expected impact

With this work, we wish to alert R users about the varying performance of neural network packages. We expect a bigger impact on package authors and maintainer and wish that such a benchmark will convince them to shift to better algorithms.

** Mentors

Students, please contact mentors below after completing at least one
of the tests below.

MENTORS: fill in this part. each project needs 2 mentors. One should be an expert R programmer with previous package development experience, and the other can be a domain expert in some other field or application area (optimization, bioinformatics, machine learning, data viz, etc). Ideally one of the two mentors should have previous experience with GSOC (either as a student or mentor). Please provide contact info for each mentor, along with qualifications. Example:
- Toby Hocking <toby.hocking@r-project.org> is the author of R packages X and Y.
- Other Dev <other.dev@gmail.com> is an expert in machine learning, and has previous GSOC experience with NAME_OF_OPEN_SOURCE_ORGANIZATION in 2015-2016.

** Tests

Students, please do one or more of the following tests before
contacting the mentors above.

MENTORS: write several tests that potential students can do to demonstrate their capabilities for this particular project.
Ask some hard questions that will give you insight about how the students write code to solve problems. You'll see that the harder the questions that you ask, the easier it will be for you to choose between the students that apply for your project!
 Please modify the suggestions below to make them specific for your project.
- Easy: something that any useR should be able to do, e.g. download some existing package listed in the Related Work, and run it on some example data.
- Medium: something a bit more complicated. You can encourage students to write a script or some functions that show their R coding abilities.
- Hard: Can the student write a package with Rd files, tests, and vigettes? If your package interfaces with non-R code, can the student write in that other language?

** Solutions of tests

Students, please post a link to your test results here.

## Quiz 0

* Create a [Github](http://github.com) account if you don't already have one.
* Fork this repository by clicking the `Fork` button at the right-upper corner.
* Import the forked repository to the IDE (e.g., [Eclipse](http://eclipse.org), [IntelliJ](https://www.jetbrains.com/idea/)) as a Java project on your local machine.
* Compile the project with either a command line or your IDE.
```
mvn compile
```
* Run the [MavenTest](../blob/master/src/test/java/edu/emory/mathcs/nlp/bin/MavenTest.java).
* Take the [screenshot](../blob/master/src/test/resources/edu/emory/mathcs/nlp/img/jinho_choi.png) showing the success of your unit test and rename it with your full name (e.g., `jinho_choi.png`).
* Put the screenshot under your [img](../blob/master/src/test/resources/edu/emory/mathcs/nlp/img) folder.
* Commit and push your change to your Github repository.

## Quiz 1

* Read the post on [POSTagger](../blob/master/src/main/resources/md/POSTagger.md).
* Download the training, development, and evaluation data: [wsj-pos.tgz](http://mathcs.emory.edu/~choi/courses/cs571/dat/wsj-pos.tgz).
* Run [POSDevelop](../blob/master/src/test/java/edu/emory/mathcs/nlp/component/pos/POSDevelop.java) and show the difference between:
 * Perceptron vs. AdaGrad.
 * Averaging vs. non-averaging.
 * L2-regularization (extra credit).
* Create a wiki page `Part-of-Speech Tagging Results` under your repository and report your findings.

## Quiz 2

* Run the [POSTrain](../blob/master/src/main/java/edu/emory/mathcs/nlp/bin/POSTrain.java) using the following parameters:

   ```
   -c src/main/resources/configuration/config_train_pos.xml -t wsj/pos/trn -d wsj/pos/dev -te pos -de pos
   ```

* Try to build the most accurate model by applying:
 * Different [learning algorithms](../blob/master/src/main/java/edu/emory/mathcs/nlp/learn/optimization) using different hyper-parameters.
 * Different [feature extractors](../blob/master/src/main/java/edu/emory/mathcs/nlp/component/pos/POSFeatureTemplate.java).
* Create a wiki page `Part-of-Speech Tagging on WSJ` page under your repository and report your findings.
* The top scorers win extra credits.

## Quiz 3

* Create unit tests for [`DEPNode`](../blob/master/src/main/java/edu/emory/mathcs/nlp/component/dep/DEPNode.java) under [`DEPNodeTest`](../blob/master/src/test/java/edu/emory/mathcs/nlp/component/dep/DEPNodeTest.java).
 * Fill the `test` method that assesses important methods in `DEPNode`.
* The objective of this quiz is to be familiarized with the APIs in `DEPNode`, which is important for the homework #1.  There are many functionalities already built into this class so please take a close look at this class.

## Quiz 4

* Create a wiki called `Word2Vec Explained`.
* Explain how the negative sampling and hierarchical softmax algorithms work in terms of our codes in:
 * [Word2Vec](../blob/master/src/main/java/edu/emory/mathcs/nlp/vsm/Word2Vec.java).
 * [NegativeSampling](../blob/master/src/main/java/edu/emory/mathcs/nlp/vsm/optimizer/NegativeSampling.java).
 * [HierarchicalSoftmax](../blob/master/src/main/java/edu/emory/mathcs/nlp/vsm/optimizer/HierarchicalSoftmax.java).
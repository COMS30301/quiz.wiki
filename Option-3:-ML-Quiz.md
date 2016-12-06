## Option 3: ML Quiz ##

The goal of this assignment is to come up with a set of varied quiz questions and answers to test someone's knowledge of machine learning. This assignment has the benefit that you revise the material while you're doing the assignment, so you'll be well-prepared for the January exam.

We have developed a simple authoring environment in Python, which can be downloaded [here](https://github.com/So-Cool/quick-quiz/archive/v2.0.3.zip). Notice that you may need to install `Python 2.x` on your machine to work with the authoring environment, but otherwise no Python programming is required.  
Detailed description of the authoring environment is available [here](https://github.com/So-Cool/quick-quiz/wiki#quick-quiz-generator). In short, you are required to write your question in `JSON` format - pure text file - and compile it to an HTML web-page with the provided tool.

A small demo of the kinds of question you can produce with the tool can be found [here](http://so-cool.github.io/quick-quiz/my_quiz.html). Notice that each question needs to be tagged with the relevant section from the book (chapter.section i.e. 2.4) and the level of difficulty (1 (easy) to 5 (hard)). You will primarily be marked on the extent to which your questions test someone's understanding of the material, and on the variety of question styles, difficulty levels, and material covered. 

The minimum requirements for people working in pairs are as follows:

* In order to pass at 40% you need to have produced 12 questions, one for each of the 12 chapters in the book (this includes chapters 4 and 10 which are not part of the examinable material) and two for each of the 6 question types (parameter `answer_type`). Each question should be at difficulty level 2 or higher, and all fields in the `JSON` format should be populated (explanations, hints, workings, etc.). 
* In order to pass at 70% you need to have produced 24 questions, each covering a different section in the book. Your questions should have an average difficulty level of at least 3, all fields in the `JSON` format should be populated, and the conditions for a pass at 40% should be satisfied. 
* Each question at difficulty level 5 will score an additional 5%. 

People working on their own can submit 6 questions for a pass at 40% and 12 questions for a pass at 70% (in the latter case you still need to cover all 12 chapters in the book: i.e., one question per chapter). 

In marking we will review, and if necessary adjust, the reported difficulty level; any downward adjustment will lose marks proportionally. Similarly, we will judge the quality of the questions, explanations, hints, workings etc. and subtract marks proportionally if there is room for improvement. 

The best submitted questions are eligible to be used on the book's web site, with an acknowledgement of your contribution! (By choosing this coursework option you agree to any of your submitted questions to be used or adapted for this purpose.)

You should submit a single `tarball` archive (created with `-t` option) to SAFE before the deadline.  
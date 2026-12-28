# learning-related-to-machine-learning
4. Machine learning basics
What is the difference between normal programming and machine learning?

In normal programming, I write the rules. In machine learning, I give examples and the model finds the patterns.

Why not write the rules by hand for this project?

People describe the same topic in many different ways. I could never list every word and every exception, but a model can learn from many examples.

What are features and labels?
Features are what the model reads. Here, that is the title and description.
The label is the correct answer. Here, that is the category.
What is the difference between supervised and unsupervised learning?
	Supervised	Unsupervised
Data	Has correct answers	Has no answers
Goal	Predict the answer for new data	Find groups or patterns
Human role	Provide the labels before training	Interpret the groups afterwards
Which one is my project, and why?

Why look at the data before training?

A model learns whatever is in the data, including its mistakes. Bad data often gives no error message. The model just gives poor answers, and the cause is hard to find later.

Why pandas?

It lets me load, check and change a whole table with short instructions, instead of handling each row myself.

Why did I join the title and description?

Both contain clues. A title such as "My first project" says nothing about the topic, but the description might mention finding cats in photos. Together they give the model more to learn from.


It is supervised, because every project in my data already has a category. It is classification, because the answer is a category. If the answer were a number, such as a price, it would be regression.

#Red/Green Spec driven development

The idea behind Specification driven development (or Behaviour Driven Development, BDD) is that you:

1. write a test spec for a feature before you write the code in your app, 
1. run the spec and it will, of course fail (the "red" state),
1. add the code to your app so that it should work,
1. run the spec again and you hopefully get a pass (the "green" state),
1. fix the code until you DO get a pass,
1. go to the top of this loop and start with another feature, and so on.

This is the so called "red-green" development process.

When you are starting with GluJS I advise that you put your attention on learning GluJS first. Otherwise, it is really hard to write the test spec if you dont know what it is you are testing against. ie the syntax of the test spec requies you to know the GluJS architecture and "language" first.

You can use GluJS without writing any specs. Not a good idea in the long run of course, but there is no technical reason to overload your learning by trying to get your head around both GluJS and the Spec language too.

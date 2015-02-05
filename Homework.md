This page of the Wiki contains homework assignments from CMSI 402. This project was implemented in tandem with these assignments, which enhanced my knowledge of software engineering overall.

# Homework 1

## Problem 1.9
#### When implementing a control program for a dishwasher that has fewer than 10 different washing cycles, what paradigm would you use? Why?

I would use iterative techniques to create the control program. My reasoning for this is to account for a few things. While the diswasher may have fewer than ten cycles now, if the client who hired you to create this program changes their mind then you must return to the software design and requirements anyways. While a waterfall approach would work, the iterative paradigm was designed to address volatility of requirements. While they do seem clear here, they may not be as clear a few months into a project.

In addition, an iterative paradigm is a smart approach because of the volatility of technologies being used to implement the control program. If certain APIs become deprecated mid-development that are essential for the control program, then it could lead to a return to software design from implementation steps midway into the project. The advantage of the iterative paradigm is its ability to manage change well and still produce a great software product in the end.

## Problem 1.10
#### When implementing a website with 10 different pages for a medium-size business, what paradigm would you use? Why?

While similar to my previous answer, I would continue with using the iterative approach. In this specific case, one of the advantages to using an iterative approach is if the client is happy with the work, and wants more pages and more functionality added to the site. You also address the volatility of working with web frameworks and web server technologies. If you begin implementation with Angular 1.0 and realize that Angular 2.0 will be coming out soon with many breaking API changes, it may be smarter to return to design and come back to implementation with a less volatile web framework. This is where the advantage of the iterative paradigm shows: it provides software developers with a model that allows them to react to change and produce an excellent product for the client.

## Problem 2.8
####Why is the term life cycle misleading? Which term is more commonly used: life span model or life cycle?

The term "life cycle" for software is misleading because the word cycle assumes it will return to the initial step, which is initial development. If one product or program comes to an end in its software development and use, this does not necessarily mean that one will take its place. However, life cycle is still the more commonly used term today, which is why the author emphasizes the importance of this in his chapter so we are not misled. All software, in reality, has a life span model, and this does not mean anything will necessarily replace that which has ended.

## Problem 2.9
####In what situation can the V-model of the software life span be used?
Since the V-model is very similar to the waterfall paradigm, one thing that needs to be certain is the client's confidence in the requirements from the beginning. If the requirements are clearly defined and fixed, the V-model works well because testing is a consideration in the design and problems with the product can be found much quicker.

## Problem 2.10
####What are the advantages and disadvantages of the prototyping model?
The advantage of the prototyping model is that the client can see a first version of the software they want in requirements, but if they say they want something different it is more easily correctable. The requirements volatility is lessened because the prototyping model reacts to change. However, the prototyping model does not address volatility that comes in design and implementation later, and the amount of time and effort required to build a prototype may make it take longer to bring a software product to market.

## Problem 3.13
#### What is inheritance in object-oriented technology? Give an example.

Inheritance stems out of the IS-A relationship, but it is the object-oriented representation of this relationship. The superclass, or base class, of an object is inherited and a subclass is created. Therefore, the subclass inherits the properties of the superclass. An example of inheritance would be in a software application for a school district: a person object being the superclass, and students and teachers being subclasses of this person superclass.

## Problem 3.14
####What is the difference between an object and a class in OO technology?

Classes are modules that allow for the definition of properties of several objects. Objects are a subset of classes: they qre individual representation of the properties of data in the real world. For example, a book has pages, which would be an example of a possible property of a Book object. Classes allow for the main definition of the object, and there could be multiple objects using a class to define their attributes.

## Problem 3.15
#### Describe the role of polymorphism in object-oriented technology. Give an example.

Polymorphism is used to derive something from a base type. The book provides a few different methods of doing this, but commonly this is done with variable declaration or a function parameter. One example of polymorphism would be the base class of a book deriving its Title from taking in a parameter into its constructor function.

## Problem 3.16
#### Describe the role of "information hiding" in program comprehension.

Information hiding is where objects present themselves to the outside world as being simpler than they truly are. This is helpful in program comprehension in a few ways. Information hiding allows for complicated functions and attributes to be hidden away inside the object. It makes interactions simpler without having to manage multiple functions for multiple objects, and it makes it easier to understand the software functionality.

## Problem 4.1
#### Draw a class diagram of a small banking system showing the associations between three classes: the bank, the customer, and the account.

![Problem 4.1 UML](http://i.imgur.com/4gwjZ1I.jpg)

## Problem 4.9
#### Explain the meaning of the activity diagram in Figure 4.15 in the textbook.

Figure 4.15 is demonstrating the activity of using version control. You first checkout your code from some source, and then you begin adding your changes to the codebase. If there are no other people working with you on this Git project, then you can go ahead and commit your changes without worry of conflicts. However, if there are other members of the Git repository, then you must first update your code and check for conflicts in the codebase. If there are none, commit; if there are, resolve the conflict and then commit.

This activity diagram allows for the application checking functionality to be seen, and how to prototype the workflow of an application.
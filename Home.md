Welcome to the Advanced Robotics With Javascript wiki!

# Conditions for the course:

## Schedule
This course will be 4 weeks long, and later classes will build very quickly on classes early in the course. Missing even one day will be devastating, but you can always make up the material by following the directions here. 

We will work 3 hours each day, from 12:30 to 3:30 pm with a short break after 1.5 hours.

Session I: 6/24/19 to 6/28/19 1 week<BR>
Session II: 7/1/19 to 7/3/19 (*3 days)<BR>
Session III: 7/8/19 to 7/12/19 1 week<BR>
Session IV: 7/15/19 to 7/19/19 1 week<BR>

## Eligibility
Students should probably be high school age, able to understand the speak English (unless translators are available) and having prior experience with programming would be very recommended. This is an ADVANCED course, and will be difficult for students who do not have at least some experience with some form of programming, even if that isn't Javascript.

If you have questions or problems, please do not hesitate to [raise an issue](Questions-Help)

Most of the class content will be available online, here. However, in class your instructor will add notes, answer questions, and guide your work. 

Because the class will have up to 15 or even 20 students, it will be very important that you raise your hand if you have questions, and wait for the instructor or an assistant. But also, collaboration is normal and critical in the world of programming, so if you notice that your neighbor has their hand up, and you see that they are having an issue that you understand how to solve, as long as you are doing ok on time, please DO help them!

# TODO / Questions we need to resolve:
- Is there some "certificate" at the end?
- Is there some validation of a student as to how they get the certificate?

# Week 1
## Day 1: Introductions:
- Robots, Automation, and Jobs. 
> - The word Robot comes from the Czech word "robota" meaning: Forced labor. Robots do jobs. But robots don't need to look like humans. A dishwasher is a robot because it does the job of washing the dishes. A car is a robot horse. A factory that makes lasagna is a robot cook. We call robots that don't look like humans "Automation". 

- Impact on Economy ["Humans Need Not Apply"](https://www.youtube.com/watch?v=7Pq-S557XQU) (video 15 min) (discuss 15 min)
> - Automation will replace human jobs at an increasing rate. At a low rate, humans compensate, moving into jobs that require more smarts than the machines can provide. At a faster rate, moving humans into higher IQ jobs becomes harder; education takes time and costs money. At some point, humans won't be smarter.
> - But thinking that robots are taking our jobs is wrong. It's not robots; it's robot owners. The robots don't care; they aren't human and don't suffer human motivations. They don't want to live, or have money, or do work unless they are programmed to want those things. 

- Impact on Government ["Rules for Rulers"](https://www.youtube.com/watch?v=rStL7niR7gs) (video 20 min) (discuss 15 min)
> - "Basic Income" could theoretically redistribute wealth, but is politically (and even morally for some) unpopular. 
> - When the "means of production" (the robots) are held in the hands of a few, ["democracy"](Defining-Democracy) or any form of government that is good for the governed, is improbable. If everyone owns a robot, people are freer to pursue their dreams and the pressure is off of government to redistribute wealth.

- Dexter and [Ending Scarcity](https://youtu.be/JAiHGA_I-P4) (video 3 min) (discussion 15 min)
> - Putting a robot in the hands of every person could resolve this mechanized malediction. 
> - Do you want to be a person with a robot making things for yourself, to sell or trade, or [John Henry](https://www.youtube.com/watch?v=VoRnce4nUAo)?

- The Dexter Robot Arm. [Demos](https://youtu.be/t5glGbEb8d4) [Painting](https://www.facebook.com/ZSparkyThoughts/videos/214948589158880/) (video 8 min) (Live demo 10 min)

Making the things needed for a comfortable lifestyle is complex. To manage that
complexity and the uncertainties of diverse manufacturing environments, we need
to give our personal manufacturing robots the smarts to make small decisions.
This is best done by writing programs to control the robots.

- Let's start learning to program a robot using [The Dexter Development Environment](https://drive.google.com/file/d/0B6PCkmO9RJLJNnZRdkNkTDBoWTg/view). (video 35 min)
- [How to think like a computer](https://youtu.be/_cje_ELEeR0) (video instruction, 1 hour)

## Day 2: Javascript crash course, types / variables, and conditionals:
The nice thing about Udacity is that it's setup just like a real college course and you can actually get a "nanoDegree" for a LOT less than a full college costs. And a lot faster. We will just do one class but if you like it, you can go on. Sign up for an account using your gmail / google account, then start the Intro to Javascript course before. If you get done with it, go on to the object oriented course listed under "See also". 
- https://www.udacity.com/course/intro-to-javascript--ud803
This course is supposed to take 2 weeks, but I know from experience that you can complete it in a couple of days in a classroom environment. 

> - Today, we need to complete lessons 1, 2, and 3.

## Day 3: Javascript Loops and functions
- https://www.udacity.com/course/intro-to-javascript--ud803
> - Lessons 4 and 5.

## Day 4: Javascript Arrays and Objects
- https://www.udacity.com/course/intro-to-javascript--ud803
> - Lessons 6 and 7.

## Day 5: Javascript in DDE
The key point about Javascript as applied to robotics, is that Javascript can't _pause_. There is no way to get a Javascript program to stop and wait for something to happen, then continue. All Javascript programs run straight through, then just end. Obviously, that's a problem when you need a program to send a message out to some other device (such as a web site or a motor on a robot arm) and wait for a response (data, or a signal that the motor has moved to the desired angle) but it's also maybe a good thing (this can be argued, every language makes choices). Javascript was designed to run in a browser, and if the program has stopped running, because it's waiting for something, the browser is frozen. Humans don't like programs that freeze. And that applies to DDE as well. We don't want it to stop working, just because it's waiting for the robot to finish doing something. We don't want input / output operations to _block_ the operation of our programs. Javascript is a _non-blocking_ language and modern languages on moderns computers are blazingly fast. But input / output operations DO take time; lot of time compared to the speed of a program and a gob of time compared to the speed of a robot arm. 

So how do we get around that? With callbacks. Callbacks are named or unnamed functions that are passed into a request that might take time. The request doesn't stop and wait, it just makes the request, and passes in the function, saying "Hey, [minion](https://medium.freecodecamp.org/javascript-callbacks-explained-using-minions-da272f4d9bcd), go do this and when you get done, run this function." Then the main program just goes on, or maybe that is the end of the function. 

This is a really different way of writing programs, and it can feel really strange if you aren't used to it. Most programs are "synchronous" meaning they execute instructions one after the other, in sequence. Javascript is "asynchronous" meaning that callbacks can _fire_ whenever the IO operation is finished. And this can also be confusing because there is no way to know in what order the callbacks will happen. You have to be a little smarter about how you code things to account for all this. So if you set x to 1 write a function to add 10 to x, and another function to multiply x time 20, then you call both of them you can't really know if the result will be 220 or 30. ( (1 + 10) * 20 or 1 * 20 + 10 ). To see how that might be useful, think about having two Dexters working together, and DDE is controlling both of them. Sometimes Robot A can be working on something at the same time that Robot B is working to get more work done faster. Sometimes they can work separately, sometimes they have to cooperate.

So is there a way to just write a simple program in DDE that just tells the robot to carry out a sequence of operations, one after the other, while waiting for each to complete before going on to the next? Yes! It's called a Job. But to understand what a Job is, let's first think about how to do this list of blocking IO instructions, in sequence. You can seperate each instruction into a seperate function so they each operate without stopping and only dispatch one IO request. But you still need to stop and wait between instructions. We can build an array of instruction functions, where each entry in the array is a function with a single non-blocking procedure. Then we can dispatch one function from the array, and pass in the next function in the array as the callback to be executed when the first function finishes. Basically, we make a chain, and each link in the chain calls the next link when it's done. This is how we connect a really fast thing, to a really slow thing.

That's what a Job is in DDE. The DoList is a language in DDE for controlling robots, and that DoList language was written in Javascript. The instructions are collected in a "do list" in the job, and are executed one at a time. They also show up in DDE as a button, that we can press to start the Job The color of the button indicates its status. 

- [Making a Job for a Robot](https://drive.google.com/open?id=0B6PCkmO9RJLJUzZJbGJZVGtHb3c) (video 35 min) 

- Your first DDE program (self-paced study 30 min) At this point, you should have all the tools we need to write jobs, but this is a chance for you to see that you can write a job, and run it on the simulator, and even on the real robot. Tomorrow we will start learning Javascript, as it relates to general programming (vs it's more common use in web pages) and that will give you the tools to really develop your own useful jobs. _TODO: Write a simple starting job that can be easily entered by students and run, then modified and used. Note: This is coming at the end of the day, and if we don't get to it, it's not a great loss._

Let's define "Robot": A machine that can perform the instructions in its instruction set. Different robots have different instruction sets. E.g. a light switch has two instructions. A sewing machine has many complex instructions.

We can think of people as "robots" under this definition as people too have "instruction sets" that they are capable of. BUT people have very large instruction sets, with quite complex instructions AND each person has at least slightly different things that they can and can't do. And human instruction sets are very fuzzy and hard to follow.

- [Human Instructions](https://drive.google.com/open?id=0B6PCkmO9RJLJdjBIQWUzRWVXbk0) (video instruction, 1 hour)
- [Show window, Human Interaction](https://drive.google.com/open?id=0B6PCkmO9RJLJdnRQM2Q2b1F6Wm8) (video instruction, 40 min)
_Fry: "Show window is more fundamental but nothing really to do with Jobs. Teach it first?" Newton: "Good question. Maybe skip it to use available time on more important ideas?"_

**Units:** Note that Dexter uses the metric system of measurement. So all units of distance are in meters. A meter is about 3 feet which is about Dexters full reach. A tenth of a meter (e.g. 0.1) is about 4 inches which is about the length of your finger. A hundredth of a meter (e.g. 0.01) called a "centimeter"  is a about a half inch (actually closer to 0.4 inches) or about the width of your little finger. And a thousandth of a meter (e.g. 0.001) called a "millimeter" is tiny, about a half of a tenth of an inch or about the thickness of a fingernail.

So if you change the first digit to the right of the decimal point, you are moving about a finger length. The next digit, 2nd to the right, moves you about a finger width, and the 3rd moves you about the thickness of a fingernail.

# Week 2 _Note: This is a 3 day week._
## Day 1: Debugging
- Debugging Javascript _TODO: Short tutorial, (45 min)_
- Writing Jobs _TODO: Find good sample jobs that are simple and easy for students to modify, challenge them to modify those jobs in specific ways, then challenge them to write a job from scratch. (45 min)_
- [Debugging Jobs in DDE](https://drive.google.com/file/d/0B6PCkmO9RJLJTDFfYTNqYS1PdHM/view) (video instruction, 50 min)

## Day 2: Writing a Job and Running it on Dexter
- [Advanced Jobs](https://drive.google.com/file/d/0B6PCkmO9RJLJZ2RLN3VVWGdaakE/view) (video instruction, 55 min)

## Day 3: Finding a Problem Dexter can Solve
_TODO: What can Dexter NOT do and what are the main limiting factors? Putting bounds on Dexter's current usefulness vs future usefulness._

# Week 3
## End Effectors
_TODO: How end effectors help a robot get work done. How Dexter accepts end effectors. How new end effectors can be made from existing templates._ 

## CAD
- http://www.OpenJSCAD.org Leveraging our understanding of Javascript to build new end effectors in the browser. Approved student designs can be 3D printed at the library or by instructor / staff.

## Machine Vision

# Week 4
Student Projects 
  Leveraging what students learned about 
   - moving the robot
   - manipulating end effectors
   - machine vision (and perhaps other sensing techniques)
   - conditional "decision making" by the robot
   - User Interface/Human Instructions

to make a Job that accomplishes an automation goal.
End up with a "demo" that they can show family and friends.
   

## See also:
- https://github.com/getify/You-Dont-Know-JS Complete set of very good books on Javascript, free online.
- https://www.udacity.com/course/object-oriented-javascript--ud711
- https://www.pluralsight.com/guides/introduction-to-asynchronous-javascript More about Javascript being non-blocking or asynchronous.

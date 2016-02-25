## Agenda
* Opening Discussion on [Hedy Lamarr](https://www.youtube.com/watch?v=n-TE8PNt07c)
* Finish Codecademy - Ruby Unit 2 (through "Thith Meanth War!")
* Start coding a Ruby Version of Rock, Scissors

## Recap: Ruby Unit 2, Rock, Paper Scissors Game
* Today, we learned about Hedy Lamarr and how she overcame general perceptions of her that valued her only for her beauty as big screen Hollywood actress in the 1940s to collaborate on an invention that would go on to be the technology that makes all cellular, bluetooth and wifi technologies possible. 
* Next we spent time working on Unit 2 of the Ruby Unit of Codecademy. IF YOU DID NOT FINISH, PLEASE TRY TO FINISH BEFORE THE NEXT CLASS. If you have questions while working on your own, please post them to our Google Group. In fact, the first student create a thread in our forum or reply to a thread in our forum will get a $5 Starbucks gift card.
* Next we got started building our program in [Cloud 9](https://c9.io) that allows a user to compete with the computer in a game of Rock, Paper, Scissors. I've included our work together so far with helpful comments here. 
  * Some of you at this point have missed some work from previous weeks. If you're not sure where you are, post a question to the Google group. In order to write your file, you're going to need to use both the text editor and console in Cloud 9. [Here](https://github.com/storycoder/Drive_RoR/wiki/Week-2#now-for-the-recap) is the info you need to get to that point so you start writing your program. If have an issue or simply don't understand a concept, don't stop. Don't give. ASK for help in the forum.
* **The Future:** We used two unfamiliar concepts that you'll learn about in your future work in Codecademy: 
  * The first thing we did was store an [array](http://rubylearning.com/satishtalim/ruby_arrays.html) inside a variable (```comp_choices = ["rock", "paper", "scissors"]. If you want more information on array now, go [here](http://rubylearning.com/satishtalim/ruby_arrays.html) 
  * The other concept we used that you've not yet seen involved applying the ```.sample``` method to the ```comp_choices``` array to create the effect of the computer storing a random choice from the array to create the computer's answer (i.e ```comp_answer = comp_choices.sample```). If you're interested in learning more about the ```.sample``` method, please go [here](http://ruby-doc.org/core-2.2.0/Array.html#method-i-sample).

##Homework
* Finish your Unit 2 of Ruby in Codecademy. (If you don't know your login, please message me and I'll get it to you).
* Go to Cloud 9 and review your 'Rock, Paper, Scissors' game. Specifically, make sure your [test line of code](https://github.com/storycoder/Drive_RoR/blob/master/class_rps.rb#L20) functions properly. If it does not work, debug your code (ensure named variables match and the methods like ```.capitalize!``` are spelled correctly).

##Extra Credit
Don't think about actual code for this. Instead just try to conceptualize the steps in order we'll need to make our game a good experience for our users. You don't have to try and list everything, but I'd love for you to consider two or three of these steps. (If you want to try the whole list, that's awesome! By all means have at it!!)
* Example: _We need to create a way for the user to win or lose against the computer._
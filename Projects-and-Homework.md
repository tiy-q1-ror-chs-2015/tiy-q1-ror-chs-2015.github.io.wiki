### Day 1 - January 5th 2015

- Explore the variable types we learned today and write code that uses five methods from each of these variable types.
   - example: http://ruby-doc.org/core-2.2.0/String.html#method-i-size
   - String
   - Fixnum
   - Float
   - Boolean (TrueClass FalseClass)
- [Try Git](https://try.github.io/levels/1/challenges/1)

<code>

      # String
      # Size 
      name = "Nick"
      name.size
      # => 4
      text = "Dude sup"
      text.size
      # => 8
      # .to_i
      number = "4232"
      number.to_i
      # => 4232
</code>

## Day 2 - January 6th 2015

You are creating a module that can be used to take quizzes!

    example_questionnaire = [
      {
        question: "Why did the chicken cross the road?",
        answer: "B",
        answer_choices: [
          "To see it's mom",
          "To get to the other side",
          "Because he felt like it",
          "I don't know"
        ]
      },
      {...},
      {...}
    ]

After I'm done taking the quiz, you will tell me how many questions I got right. (Percentage is fine)

- Minimum of 10 questions
- Maximum of 20 questions

#### Extra work for those of you who finish the above

- Create a BMI calculator
- [Ruby Koans](http://rubykoans.com/)

## Day 3 - January 7th 2015

Choose one!

#### Assignment 1:

Create a number guessing game. Game should pick a random number between 1 and 100 and ask you for a guess. If the guess is less than the number, inform the user and let them guess again. If the guess is greater than the number, inform the user and let them guess again. If the guess is correct, inform the user and quit.

Bonus: write the opposite program: you, the user, pick a number between 1 and 100. The computer has to guess the number. You tell it whether it's too high, too low, or right on after each guess. The computer gets five guesses.

#### Assignment 2:

Create Blackjack. Use numbers 1-11 for cards instead of creating an entire deck! I want to be able to split on double cards and play both hands.

Bonus: create a dealer for the blackjack game. He doesn't have to split.

#### Assignment 3:

Finish tic tac toe. Check for wins. Tell the user to move again if they choose a spot that is already taken.

#### Extra bonus.

Do all of the above - Will buy someone a beer on Friday if they do all of the above.

# Day 4 - Jan 8th 2015

## Assignment 1

Horse racing game. (More complicated because they have Friday and the whole weekend)

Rules:

- Must use at least two classes
- Must have at least 4 horses (All horses can NOT be different classes!
- User input must affect at least one horse's speed
- Must out put the horses' paths (even as simple as "---'horse 1'") as race progresses
- Goals: classes, methods, passing arguments to methods, thinking about the design and how classes interface with each other, DRYness, making a complete & interesting & good program

## Assignment 2

Create a restaurant.

- Give me a menu of all of the foods you offer.
- Allow me to order food via typing in the name.
- It should keep a running count of food I have ordered as well as the costs associated with each item (like a receipt
- It should also keep a total cost
- There should be some way to add or remove items from the menu

# Day 6 - January 12th 2015

Using your HTML and CSS knowledge, create a website about anything you would like.

- Minimum of 3 pages (index, 2 others)
- Research, learn and document how to use 5 CSS tags and/or special properties
- Be ready to talk about them tomorrow during class!

# Day 7 - January 13th 2015

Replicate as much of the website as you can 

https://github.com/nbucciarelli?tab=repositories

You can use your own GitHub if you'd like.

Robert's assignment: Explore HTML5 tags.

### Tips:

- Work from the TOP down
   - Don't do too much at once or you will be overwhelmed.
- Outline your outlier boxes before working on the internal ones
   - Feel free to use arbitrary colors to outline/color the boxes temporarily


### Day 8 - January 14th 2015

You will be creating me a website! Be creative. It's easier if you create a website about something you're interested in.

- Use sinatra
- Figure out how to include CSS into your sinatra project
- Have a layout
- Use multiple pages (minimum of 3)
- Use the 'Faker' gem for at least one of the pages content - https://github.com/stympy/faker
- All of your content must be inside the server
- Organize your githubs (Make a readme and describe how you organize it)
- MUST LOOK DECENT!

### Day 9 - January 15th 2014

- Create a blog website
- no css required
- need each CRUD
- after edit, repopulate all the fields and then redirect
- front page- list of posts
- text area - research this and use it for content

#### each post has a 

- title
- content
- research twitter bootstrap if you would like! http://getbootstrap.com/

### Day 11 - January 20th 2015

- Create a rails application that has basic CRUD. 
- Any type of application is fine. 
- 1 model
- 1 controller required
- Strongly suggest doing more than 1!

Tomorrow:
- CRUD review
- Error handling/Validation

### Day 12 - January 21st 2015 -  (Hospital v1)

We are creating a tracking system for a patient as he/she goes through a hospital. Today you will create the basic CRUD.

- First name (Text field)
- Last name (Text field)
- Date of Birth (date selector field - Only dates 10 years or earlier)
- Description (text field - Will be a description of why the patient is at the hospital) 
- Gender (Radio button)
- Blood Type (Select box)

All of these fields are required!

### Day 13 - January 22nd 2015 - (Hospital v2)

Change your relationships up a bit. You need to add Hospitals/Facilities and Medications. Your patients should live under your facilities and your medications should live under your patients. You should be able to create multiple facilities and have many patients there. Your medications should also be related to your patients. You should be able to have many medications.

#### Research

- Join tables
- Has Many Through relationships

### Day 14 - January 26th 2015 - (Hospital v3)

I want you to create a new entity called "Doctors" that live inside of hospitals and/or patients. The Doctors should have a polymorphic relationship between patients and Hospitals. They should not belong to both. Think of these doctors as independent physicians who work wherever they want, consulting for the patients who go to the hospital.

I also want you to change the relationship between patients and medications. Make them go through a join table

Please use HAML.

### Day 17 - January 29th - Group Projects!

- Mark Lohr, Jesse Robinson, John Saady
- Jacqueline Tremblay, Matt Gallo, Ryan Mitchell
- Robbi Kenney, Kimokeo Rabang, Travis Nesland
- Jon Courtney, William Holt, Stephanie Lauziere
- Malachi Gray, William Griffin, Lindsay Williams
- Zach Roof, Troy Lima, Adam Kelsey

Group project assignment:

- Main repository will exist on: https://github.com/tiy-q1-ror-chs-2015/
- You can come up with a team name if you want.
- Each member must contribute to the main repository.
- Each member's work will be on a fork and submitted to the main repo via a pull request
- You are not allowed to merge your own pull request, another member on the team needs to do a code review and make comments. If changes are needed another member will perform the merge
- All work contributing to the main repo will be in a feature/fix branch, meaning your main repository will be working at all times
- The group project can be anything. It must not only have some design to it, but will be a fully functioning application
- We will be performing stand up meetings on Friday. I will be leading the meeting. Answer the following:
  - What did you do yesterday?
  - What will you do today?
  - What gave you issues?
- Keep track of what you do and how long it took you to do things (This will benefit you greatly!)

### Day 20 - February 2nd - Hospital v4

- Use the Workflow gem we used today to control patient statuses.
- The patient will be transferred from the waiting room, to doctor checkup, to xrays, to surgery, to paying bills, to leaving.
- The patients should be able to jump directly from the waiting room to every status except paying bills
- This will involve multiple events for each state!
- Certain states you shouldn't enter into from other states.

### Day 21 - February 3rd - Hospital v5

- Create search for Doctors, Patients, Medications and Hospitals.
- Try to consolidate all of the searches into 1 view/controller.

### Day 22 - February 4th - Hospital v6

Let's add some more stuff because we just learned some jQuery.

I want you to add validation on the hospital name, patient name, and the medication name in Rails.

For jQuery, I want you to validate the forms in real-time. If the name isn't filled out, you need to disable the form and display a message somewhere on the page telling the user that the names are required. If the name is filled out, you need to remove the verbiage, and enable the button.

I also want you to have your flash messages fade out over time. For example, when you save a patient, hospital, or medication you should have a flash message. So, when this message is displayed, you need to fade it out over a few seconds.

I want you to paginate your pages as well. Group your patients/hospitals/medications up in groups of 10. Anything more then 10, create a new group. If you have 3 groups of patients, you should have 3 links at the bottom for each page: 1 | 2 | 3. Pagination! (Check out the each_slice method in Ruby). You may want to use your seed file/rake task to populate your database. (db/seeds.rb)
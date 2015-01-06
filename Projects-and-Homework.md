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

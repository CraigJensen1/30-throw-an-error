# Lesson: 30: Throw an Error

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# method that throws an exception for an impossible age, and catch it in Main.

## Concepts

throw, ArgumentException, a method with a parameter, try and catch, the Message of an exception, and ||.

## Instructions (step by step)

Lesson: Throw an Error. The student writes a C# method that throws an exception for an impossible age, and catch it in Main.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Raise the alarm. New idea: your own method can throw an exception when it gets a value that makes no sense. Show the ticket example. throw stops the method right there.
3. The method. The student writes CheckAge with one int parameter. For an age below 0 or over 120 it throws an ArgumentException with the message from the assignment. Recap ||: each side needs a full comparison.
4. Call it safely. In Main the student asks for the age and calls CheckAge inside a try block. A yellow warning about a possible null value after Console.ReadLine is fine for now.
5. Catch it. New idea: the caught exception has a name, usually ex, and ex.Message holds the text given to throw. The student shows it. When the age is fine, the program says so.
6. Test it. Have the student try -5, 0, 25, 120 and 121. Typing a word throws a different exception: a second catch for it is welcome but not needed.
7. Explain it. Ask the student, in their own words, the way the exception travels from throw in CheckAge to catch in Main.

Common mistakes: && where || is needed so nothing is ever thrown, forgetting new after throw, printing in CheckAge and not throwing, calling CheckAge outside the try block, showing ex and not ex.Message.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Write error messages that tell a user what was wrong without technical words. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Throw for an impossible age**
   Student must show: CheckAge takes an int and throws an ArgumentException with a message when the age is below 0 or over 120.
3. **Call it in a try block**
   Student must show: Main asks for an age and calls CheckAge inside a try block.
4. **Catch and show the message**
   Student must show: The catch block shows the Message of the exception, and a valid age gets a normal message.
5. **Test the limits**
   Student must show: The student ran ages below, at and above both limits, and only the impossible ones were caught.
6. **Explain it**
   Student must show: The student explains in their own words the way the exception travels from throw in CheckAge to catch in Main.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 35 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A method that throws

```csharp
static void BuyTickets(int count)
{
    if (count == 0)
        throw new ArgumentException("Choose at least one ticket");
    Console.WriteLine("Bought " + count);
}
```

### Reading the message

```csharp
try
{
    BuyTickets(0);
}
catch (ArgumentException ex)
{
    Console.WriteLine("Problem: " + ex.Message);
}
```

### Either side can be true

```csharp
int hour = 23;
bool quiet = hour < 7 || hour > 21;
Console.WriteLine(quiet);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3

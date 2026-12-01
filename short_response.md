# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):

- [ ] Addresses all parts of the prompt
- [ ] Accurately uses relevant technical terminology
- [ ] Is free of grammar and spelling mistakes (double check with Grammarly!)
- [ ] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [ ] Is easy to comprehend

Write your response in the space provided. Make sure to preview your markdown to check how it is rendered before submitting.

## Question 1

Red Hook Ferry runs boats across New York Harbor. For safety, a ferry may not leave the pier unless at least two crew members are aboard.

```py
def requires_crew(method):
    def wrapper(self):
        if self.crew_on_board < 2:
            raise ValueError(f'{self.name} needs at least 2 crew to {method.__name__}.')
        return method(self)
    return wrapper


class Ferry:
    def __init__(self, name, crew_on_board):
        self.name = name
        self.crew_on_board = crew_on_board
        self.at_sea = False

    @requires_crew
    def depart(self):
        self.at_sea = True
        return f'{self.name} departed'

    @requires_crew
    def dock(self):
        self.at_sea = False
        return f'{self.name} docked'


liberty = Ferry('Liberty', crew_on_board=3)
print(liberty.depart())    # Liberty departed
print(liberty.dock())      # Liberty docked

liberty.crew_on_board = 1
liberty.depart()
# ValueError: Liberty needs at least 2 crew to depart.
```

`requires_crew` defines `wrapper` in only one place, yet the methods that use the wrapper `liberty.depart()` and `liberty.dock()` run different code. Explain which function(s) Python actually runs for each call, and how each one still runs the code of the right method. Use the terms **wrapper** and **closure** in your response.

### Your Response

[Write your response here]

## Question 2

A ferry needs more fuel for a long run than for a short one. Red Hook Ferry replaces its guards with a **decorator factory**, so that each method can name the fuel it needs:

```py
def requires_fuel(minimum):
    def decorator(method):
        def wrapper(self):
            if self.fuel < minimum:
                raise ValueError(f'{self.name} needs at least {minimum}% fuel to {method.__name__}.')
            return method(self)
        return wrapper
    return decorator


class Ferry:
    def __init__(self, name, fuel):
        self.name = name
        self.fuel = fuel

    @requires_fuel(20)
    def cross_harbor(self):
        return f'{self.name} crossed the harbor'

    @requires_fuel(60)
    def run_to_rockaway(self):
        return f'{self.name} reached Rockaway'


liberty = Ferry('Liberty', fuel=40)
print(liberty.cross_harbor())      # Liberty crossed the harbor
print(liberty.run_to_rockaway())
```

Name the **two steps** Python performs when it reaches `@requires_fuel(60)` above `run_to_rockaway`. For each step, say what is called and what comes back. Then predict what the last line does, and explain why the same ferry can cross the harbor but cannot run to Rockaway. Name the variable each wrapper compares `self.fuel` with, and the function that variable belongs to.

### Your Response

[Write your response here]

## Question 3

A passenger may board a ferry only after paying for a ticket. The code below has two parts: the `Ticket` class holds the rules about tickets, and `boarding_screen()` controls what is shown on the screen where passengers board. In Version 1, `board()` refuses an unpaid ticket by printing a message and returning `None`:

```py
# Version 1

# The ticket rules
class Ticket:
    def __init__(self, passenger):
        self.passenger = passenger
        self.status = 'booked'

    def pay(self):
        self.status = 'paid'

    def board(self):
        if self.status != 'paid':
            print(f'{self.passenger} has not paid.')
            return None
        self.status = 'boarded'


# The screen where passengers board
def boarding_screen(ticket, manifest):
    ticket.board()
    manifest.append(ticket.passenger)
    print(f'Welcome aboard, {ticket.passenger}!')


manifest = []
dana = Ticket('Dana')
boarding_screen(dana, manifest)
print(manifest)
```

In Version 2, `board()` refuses an unpaid ticket by raising a `ValueError` instead, and `boarding_screen()` catches the error. Only these two pieces change:

```py
# Version 2

    def board(self):
        if self.status != 'paid':
            raise ValueError(f'{self.passenger} has not paid.')
        self.status = 'boarded'


def boarding_screen(ticket, manifest):
    try:
        ticket.board()
    except ValueError as error:
        print(error)
        return
    manifest.append(ticket.passenger)
    print(f'Welcome aboard, {ticket.passenger}!')
```

**Part 1**

Predict what Version 1 prints. Then explain why Dana is added to the manifest even though `board()` refused her.

**Part 2**

Predict what Version 2 prints, and say which lines of `boarding_screen()` run.

**Part 3**

Red Hook Ferry is adding a phone app that also boards passengers. The app cannot use `print()`: it shows each refusal in a pop-up window. Which version lets the app use the `Ticket` class without changing it? Explain why, and say what the app's code would have to do with a refused ticket. Use the term **caller** in your response.

### Your Response

[Write your response here]

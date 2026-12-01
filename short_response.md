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
        if self.crew < 2:
            raise ValueError(f'{self.name} needs at least 2 crew to {method.__name__}.')
        return method(self)
    return wrapper


class Ferry:
    def __init__(self, name, crew):
        self.name = name
        self.crew = crew
        self.at_sea = False

    @requires_crew
    def depart(self):
        self.at_sea = True
        return f'{self.name} departed'


liberty = Ferry('Liberty', crew=3)
print(liberty.depart())    # Liberty departed
print(liberty.at_sea)      # True
```

**Part 1**

By the time `liberty.depart()` runs, `requires_crew` finished running long ago. It ran once, when Python reached `@requires_crew` while it was defining the class. Name the variable that `wrapper` uses but does not define, and the function that variable belongs to. Then explain how `wrapper` can still use that variable after `requires_crew` has returned, and trace where its value came from, starting at the line that gave it that value. Use the term **closure** in your response.

**Part 2**

The ferry company adds a second guarded method, so that a ferry with too few crew cannot dock either:

```py
    @requires_crew
    def dock(self):
        self.at_sea = False
        return f'{self.name} docked'
```

Say how many wrappers now exist, and what `method` refers to inside each one.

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

A passenger may board a ferry only after paying for a ticket. Here are two versions of the code that boards a passenger. In Version 1, `board()` refuses an unpaid ticket by printing a message and returning `None`:

```py
# Version 1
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


def board_passenger(ticket, manifest):
    ticket.board()
    manifest.append(ticket.passenger)
    return f'{ticket.passenger} is aboard.'


manifest = []
dana = Ticket('Dana')
print(board_passenger(dana, manifest))
print(manifest)
```

In Version 2, `board()` refuses an unpaid ticket by raising a `ValueError` instead. Nothing else changes:

```py
# Version 2
    def board(self):
        if self.status != 'paid':
            raise ValueError(f'{self.passenger} has not paid.')
        self.status = 'boarded'
```

**Part 1**

Predict what the last three lines print with Version 1. Then explain why `board_passenger()` adds Dana to the manifest even though `board()` refused her.

**Part 2**

Predict what happens with Version 2, and say which lines of `board_passenger()` run. Then say what you would change in `board_passenger()` so that it returns the refusal's message instead of stopping the program.

**Part 3** Explain why that change belongs in `board_passenger()`, which is the "caller" of `board()`, rather than inside `board()` itself.

### Your Response

[Write your response here]

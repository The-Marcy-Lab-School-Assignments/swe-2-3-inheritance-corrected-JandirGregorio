# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):

- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1

In object-oriented programming, **inheritance** refers to when a **Subclass** (child class) inherits properties and methods from a **Superclass** class (parent class). This can be beneficial as programmers can reuse methods and properties from a **Superclass** without needing to declare them in the **Subclass**. It prevents repetition and improves code organization. Without **inheritance**, programmers would have to create methods that do the same thing over and over.

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() {
    return "eating";
  }
}

class Dog extends Animal {
  bark() {
    return "woof";
  }
}

class Puppy extends Dog {
  play() {
    return "playing";
  }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 2

When `rex.eat()` is called, **JavaScript** checks if the method `eat()` exists in the `rex` instance, then in `Puppy.prototype`. Since `Puppy` doesn't have that method, it checks for **inheretance**, following the **subclasses**' prototypes up the **prototype chain** until it finds that `eat()` is defined in `Animal.prototype`.

This relationship is shown below:

`rex` -> `Puppy.prototype` -> `Dog.prototype` -> `Animal.prototype` -> `Object.prototype` -> `null`.

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    // YOUR CODE HERE
    super(name, salary);
    this.department = department;
  }
  getDetails() {
    // YOUR CODE HERE - should include both the Employee details
    // AND the department info
    return `${super.getDetails()} in ${this.department}`;
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3

We need to use `super(name, salary)` to call the `Employee`'s constructor. It will then initialize `this.name` and `this.salary` in the parent class. The same happens when you call `super.getDetails()`. It allows the **Subclass** to reuse **Superclass**' method logic. If `super()` wasn't used in the `Manager`, then a **ReferenceError** would occur because `this` can't be initialized until the parent constructor is called. If `super` wasn't used in `getDetails()`, we would have to implement all the logic that was used in the `Employee` class.

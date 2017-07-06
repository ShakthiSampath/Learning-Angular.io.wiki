# *Dependency Injection*

#### _Introduction_

- What is Dependency Injection?
- Dependency and Injection
- Requirement of the pattern and intent - Decouple Objects
- _Inversion_ of _control_

***

#### _Problems Solved using Dependency Injection_
- problems due to dependencies and they being reduced
- testing easy

***

#### _Code Snippet_

- *Without DI*

   ` public engine: Engine;`
    `public tires: Tires;`
    `public description = 'No DI';`

    `constructor() {`
     `this.engine = new Engine();`
     `this.tires = new Tires();`
    `}`

- *With DI*

    `public description = 'DI';`
    `constructor(public engine: Engine, public tires: Tires) { }`

***

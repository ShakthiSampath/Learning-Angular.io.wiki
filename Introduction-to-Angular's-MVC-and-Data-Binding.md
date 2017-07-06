# *Data-Binding*

#### Angular uses MVC 
    1. what is Model - View - Controller
         - MVC - An Architectural Pattern 
         - Model:
                 - Main Component - application behaviour
                 - Manages data,logic and rules 
         - View:
                 - User Interface
         - Controller:
                 - converts for Model and View - Interpreter
 
#### Data Binding Introduction
    1. What is Data Binding
         - Automatic Synchronization of model and view components
         - Angular's implementation shows it as a single source
         - Whenever model changes view changes 

    2. Types of Data Binding
         - [One Way Binding](http://tutlane.com/images/angularjs/angularjs-one-way-data-binding.png)
               - How is it done?
               - Disadvantage 
         - [Two Way Binding - Angular's way](http://tutlane.com/images/angularjs/angularjs-two-way-data-binding.png)
               - How is it done?
               - Advantages

#### Code Snippet

    <li>{{hero.name}}</li>
    <hero-detail [hero]="selectedHero"></hero-detail>
    <li (click)="selectHero(hero)"></li>

   - Interpolation
   - Property Binding
   - Event Binding
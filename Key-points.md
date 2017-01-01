### Form
* Internally Angular creates FormControls and registers them with an NgForm directive that Angular attached to the **form** tag. Each FormControl is registered under the name we assigned to the name attribute.

### Inside [(ngModel)]
* This section is an optional deep dive into [(ngModel)]. Not interested? Skip ahead!

* The punctuation in the binding syntax, [()], is a good clue to what's going on.

* In a Property Binding, a value flows from the model to a target property on screen. We identify that target property by surrounding its name in brackets, []. This is a one-way data binding from the model to the view.

* In an Event Binding, we flow the value from the target property on screen to the model. We identify that target property by surrounding its name in parentheses, (). This is a one-way data binding in the opposite direction from the view to the model.

* No wonder Angular chose to combine the punctuation as [()] to signify a two-way data binding and a flow of data in both directions.
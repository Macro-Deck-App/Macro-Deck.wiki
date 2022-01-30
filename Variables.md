States, numbers and text can be stored in variables

But you have to distinguish between:
- User created variables (can be edited by the user)
- Plugin created variables (read only)

### Types
| Type | Description | Example |
| --- | --- | --- |
| Integer | A integer number | 2 |
| Float | A floating point number | 5.4 |
| String | Text | Hello |
| Bool | A boolean has 2 states, true and false | True/False |

### Using variables in labels
All variables can be used in labels can be added to labels

![Screenshot_5](https://user-images.githubusercontent.com/45011179/151705789-e5c4b73f-0a5b-4ca9-9900-485463edfe16.png)


### Using variables as state binding
Both, user created and plugin created variables of the type Bool can be used as a state binding for the buttons. That means the button state is "On" when the variable is "True" and "Off" when the variable is "False".

![Screenshot_3](https://user-images.githubusercontent.com/45011179/151705662-b8f7f50d-6051-42d1-968b-4e401b25d8b2.png)

### Using variables in conditions
All variables can be used in conditions to run different actions, based on the value of the variable.

![Screenshot_6](https://user-images.githubusercontent.com/45011179/151705921-7259c5a3-6eaf-40af-b60b-5900c2e7fa9e.png)

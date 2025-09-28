Classes let you target specific parts of your Markdown to apply unique styles or behaviors. This makes your documents flexible and reusable.


1. Defining and Applying Classes
To apply a class to a piece of text, use this syntax:
`^clsm-classname^Your text here.^`

clsm-classname is the class name you want to apply.
Replace classname with your custom class identifier.
The text between the carets (^) will get the styles defined for that class.

2. Using Classes with Other Styles
You can combine classes with other styles like text color or size.
Example:
`^clsm-highlight^ ^tclr-00FF00^This text is green and highlighted.^`

Here, the text gets both the highlight class styles and the green color.

3. Custom Classes for Interactive Elements
You can use classes with interactive styles, too!
Example:
`^clsm-clickable^ ^inv-mybutton-button-link(https://example.com)^Click me!^`

This text is styled with clickable class and becomes a clickable button linking to the website.Text & Element Alignment in SIME

Quick Recap:

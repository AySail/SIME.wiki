### Creating Clickable Buttons in SIME
### SIME makes it easy to add interactive buttons in your markdown.
Syntax: 
`^inv-elementname-button-link(https://example.com)^Button Text^`

elementname: Your custom name for the button (used for styling and identification).
https://example.com: Replace with the URL the button should link to.
Button Text: The clickable text shown on the button.
Example:
`^inv-visit-button-link(https://openai.com)^Visit My Website^`

This creates a button labeled Visit OpenAI that links to the OpenAI website.

Adding Hover Effects to Buttons
Add a hover effect level from 1 (low) to 5 (high):
`^inv-visit-button-hover(3)^Visit My Website^`

This adds a medium hover effect to the button.

Adding Fade-In Animation to Buttons
Make the button fade in over a set number of seconds:
`^inv-visit-button-fade(2)^Visit My Website^`

This button will fade in over 2 seconds when it appears.

Combining Button Features
You can combine these features for a button that’s clickable, has a hover effect, and fades in:
`^inv-visit-button-link(https://website.com) ^inv-visit-button-hover(4) ^inv-visit-button-fade(1)^Visit my website^`
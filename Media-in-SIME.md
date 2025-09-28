### **Notice!**
### **Not Markdown Viewers might not have this feature for all the elements,double check your markdown viewer.**

** SIME lets you easily embed images, audio, and video directly inside your markdown — making your docs more engaging and interactive!**


1. Adding Images
Use this syntax to insert an image:
`^element-elementname-img(filename.png)^`

Replace elementname with a name you want to give this element (used for styling).
Replace filename.png with your image file name.
Example:
`element-logo-img(logo.svg)`

This inserts the logo.svg image and styles it with the logo class.

2. Adding Videos
Similar to images, just replace img with vid:
`element-video-vid(filename.mp4)`

This will embed a playable video inside your markdown viewer.

3. Adding Audio
Replace img with aud:
`element-audio-aud(filename.mp3)`

This embeds an audio player for your .mp3 or other audio files.

Notes:
Your media files should be in the same folder or accessible path.
You can style these elements by targeting the elementname class in your CSS.
Classes & Custom Styling in SIME
Classes let you target specific parts of your Markdown to a Supported formats depend on your markdown viewer but common ones like .png, .jpg, .mp4, .mp3 usually work fine.

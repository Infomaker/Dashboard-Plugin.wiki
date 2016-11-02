## Get a reference to the GUI object
The Dashboard object exposes a GUI class. You can access it like this:

```js
const GUI = Dashboard.components().GUI
```

## Available GUI components

### Button
```js
<GUI.Button text="My button" onClick={() => {}} />
```
**onClick:** On click callback function.  
**click:** ~~On click callback function.~~ Decprecated, will be removed.  Use OnClick instead.  
**text:** Icon text. Will render a span text for the icon if declared.  
**className:** Custom class.  
**disabled:** Boolean if button should be disabled, defaults to false.  
**size:** "small" | "normal" | "large" - defaults to normal.  
**submit:** Boolean - will render a submit button if set to true or just declared on the button tag.  
**reset:** Boolean - will render a reset button if set to true or just declared on the button tag.  

If none of submit or reset is declared button will render as a normal button. If both submit and reset is declared button will be rendered as a submit button.  

### Checkbox
```js
<GUI.Checkbox className="custom class" onChange={checked => {}} />
```
**onChange:** On change callback function. Returns checked boolean.  
**className:** Custom class.   

### Title
```js
<GUI.Title text="My h1 title" />
```
**text:** Your header title text.  
**className:** Custom class.  
**direction:** ltr | rtl - defaults to ltr. 

### Heading
```js
<GUI.Heading level="3" text="My h3 title" />
```
**level:** 2 | 3 | 4 | 5 | 6 - What kind of heading that will be rendered, defaults to h2.  
**text:** Your heading text.  
**className:** Custom class.  
**direction:** ltr | rtl - defaults to ltr. 

### Icon
```js
<GUI.Icon iconClass="star" onClick={e => {}} text="My icon text" />
```
**iconClass:** Name of icon. Link to all available icons is listed below.  
**onClick:** On click callback function. Returns react wrapped event.    
**text:** Icon text. Will render a span text for the icon if declared.  
**className:** Custom class.  
**disabled:** Boolean if icon should be disabled, defaults to false.  
**size:** "small" | "normal" | "large" - defaults to normal.  

Dashboard leverage the awesome font set Dripicons by [Amit Jakhu](http://www.amitjakhu.com/). View all available icons [here](http://demo.amitjakhu.com/dripicons/).

### Input
```js
<GUI.Input placeholder="My input placeholder text" onChange={value => {}} />
```
**placeholder:** Input placeholder text.  
**onChange:** On change callback function. Returns current value.  
**className:** Custom class.  
**disabled:** Boolean if input should be disabled, defaults to false.  
**autoFocus:** Boolean if input should have focus, defaults to false.    

### Paragraph
```js
<GUI.Paragraph text="My paragraph text" />
```
**text:** Your paragraph text. Will use children content if text attribute is omitted.  
**className:** Custom class.  
**direction:** ltr | rtl - defaults to ltr.  

### List
```js
GUI.List({
    items: [] // Array of list items
})
```

### ListItem
```js
GUI.ListItem({
    headline: "My headline",
    leading: "My Leadin",
    image: "my-image.png"
})
```

### Full List example
```js
const listItems = [{
    headline: "Headline 1",
    leadin: "Leading 2",
    image: "my-image.png"
}, {
    headline: "Headline 2",
    leadin: "Leading 3",
    image: "my-image.png"
}]

const myList = GUI.List({
    items: listItems.map(item => GUI.ListItem(item))
})
```

## GUI Helpers

### Clear
Ye' old reliable clearfix
```js
<GUI.Helpers.Clear />
```
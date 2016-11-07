## Get a reference to the GUI object
The Dashboard object exposes a GUI class. You can access it like this:

```js
const GUI = Dashboard.GUI
```

## Wrapped GUI components
A wrapped GUI component is a component that is wrapped by an extra element. This is to support components to render for example Icons or other children content inside of them. A wrapped component is marked with (wrapped) in the following documentation.

## Available GUI components

### Button (wrapped)
```js
<GUI.Button text="My button" onClick={() => {}} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onClick` | function | null | On click callback function |  
| `click` |function|null | ~~On click callback function~~ Decprecated, will be removed  Use OnClick instead |   
| `text` | string | null | Icon text, will render a span text for the icon if declared |  
| `className` | string | null | Custom class |  
| `disabled` | boolean | false | If button should be disabled |  
| `size` | string | "normal" | Size of button, can be "small", "normal", "large" |  
| `submit` | boolean | false |  Will render a submit button if set to true or just declared on the button tag |  
| `reset` | boolean | false | Will render a reset button if set to true or just declared on the button tag  |    

*If none of submit or reset is declared button will render as a normal button. If both submit and reset is declared button will be rendered as a submit button.*  

### Checkbox
```js
<GUI.Checkbox className="custom class" onChange={checked => {}} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onChange` | function | null | On change callback function. Returns checked boolean | 
| `className` | string | null | Custom class | 

### Title
```js
<GUI.Title text="My h1 title" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `text` | string | null | Title text | 
| `className` | string | null | Custom class | 
| `direction` | string | "ltr" | Text direction, can be "ltr", "rtl" | 

### Heading
```js
<GUI.Heading level="3" text="My h3 title" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `level` | integer | 2 | What kind of heading that will be rendered. Can be 2, 3, 4, 5, 6 | 
| `text` | string | null | Heading text | 
| `className` | string | null | Custom class | 
| `direction` | string | "ltr" | Text direction, can be "ltr", "rtl" | 

### Icon
```js
<GUI.Icon iconClass="star" onClick={e => {}} text="My icon text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- | 
| `iconClass` | function | null | Name of icon. Dashboard leverage the awesome font set Dripicons by [Amit Jakhu](http://www.amitjakhu.com/). View all available icons [here](http://demo.amitjakhu.com/dripicons/). |   
| `onClick` | function | null | On click callback function, returns react wrapped event | 
| `text` | string | null | Icon text, will render a span text for the icon if declared |  
| `className` | string | null | Custom class |  
| `disabled` | boolean | false | If icon should be disabled |  
| `size` | string | "normal" | Size of button, can be small", "normal", "large" | 

### Input
```js
<GUI.Input placeholder="My input placeholder text" onChange={value => {}} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onChange` | function | null | On change callback function. Returns current value | 
| `change` | boolean | false | Will trigger onChange once on first render if set to true |
| `onEnter` | function | null | Callback function for enter keypress. Returns current value |  
| `placeholder` | string | null | Input placeholder text | 
| `className` | string | null | Custom class | 
| `disabled` | boolean | false | If input should be disabled |  
| `autoFocus` | boolean | false | Boolean if input should get focus on render | 

### Paragraph
```js
<GUI.Paragraph text="My paragraph text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `text` | string | null | Paragraph text, Will try to use children content if text attribute is omitted. Children content should only contain text and no html | 
| `className` | string | null | Custom class | 
| `direction` | string | "ltr" | Text direction, can be "ltr", "rtl" | 

### Wrapper
```js
<GUI.Wrapper>
    // content
</GUI.Wrapper>
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `style` | object | null | Style that will be applied to the wrapper. 

Use Wrapper to wrap your content when your return multiple children in a render return statement. It is also possible to pass a style object to style the wrapper with, and by this way affect the children.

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
| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `space` | integer | 0 | Optional you can add a space value that will be used as a margin bottom on the clearfix |  
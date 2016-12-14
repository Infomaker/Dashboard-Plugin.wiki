## Get a reference to the GUI object
The Dashboard object exposes a GUI class. You can access it like this:

```js
const GUI = Dashboard.GUI
```

## Wrapped GUI components
A wrapped GUI component is a component that is wrapped by an extra element. This is to support components to render for example Icons or other children content inside of them. A wrapped component is marked with (wrapped) in the following documentation.

## GUI components  

* [button](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#button-wrapped)
* [checkbox](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#checkbox)
* [config checkbox](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#configcheckbox-wrapped)
* [config input](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#configinput-wrapped)
* [config password](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#configpassword-wrapped)
* [config textarea](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#configtextarea-wrapped)
* [confirm](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#confirm-wrapped)
* [data list](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#datalist)
* [drop menu](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#dropmenu-wrapped)
* [form](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#form-wrapped)
* [gallery](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#gallery-wrapped)
* [header](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#header)
* [heading](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#heading)
* [html](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#html)
* [icon](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#icon)
* [iframe](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#iframe)
* [img](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#img)
* [input](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#input)
* [label](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#label)
* [list](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#list)
* [menu](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#menu-wrapped)
* [paragraph](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#paragraph)
* [search](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#search)
* [section](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#section)
* [small cursive text](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#smallcursivetext)
* [span](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#span)
* [switch button](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#switchbutton-wrapped)
* [textarea](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#textarea)
* [time picker](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#timepicker)
* [title](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#title)
* [widget button](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#widgetbutton-wrapped)
* [wrapper](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#wrapper)

## GUI helpers

* [clear](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#clear) 


### Button (wrapped)
```js
<GUI.Button text="My button" onClick={() => {}} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onClick` | function | null | On click callback function |  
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
| `label` | string | null | Will render a label component |   


### ConfigCheckbox (wrapped)
```js
<GUI.ConfigCheckbox ref="configRef" name="config text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `ref` | string | null | Reference to config checkbox Key |  
| `label` | string | null | Config name text |  
 
 ### Full ConfigCheckbox example
```js
constructor(props) {
	super(props)
	this.state = {
		myConfig: props.config.myCheckboxConfig
	}
}

<GUI.ConfigCheckbox ref="myCheckboxConfig" name="My Checkbox Config" />
```

### ConfigInput (wrapped)
```js
<GUI.ConfigInput ref="configRef" name="config text" /> 
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `ref` | string | null | Reference to config Key |  
| `name` | string | null | Config name text |  
| `validation` | array | null | Config validation can be : 'required', 'alpha', 'numerical', 'alphanumerical', 'email'|  
 
 ### Full ConfigInput example
```js
constructor(props) {
	super(props)
	this.state = {
		myConfig: props.config.myConfig
	}
}

<GUI.ConfigInput ref="myConfig" name="My Config" validation={['required']} />
```

### ConfigPassword (wrapped)
```js
<GUI.ConfigPassword ref="configRef" name="config text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `ref` | string | null | Reference to config password Key |  
| `name` | string | null | Config name text |  
| `validation` | array | null | Config validation can be : 'required', 'alpha', 'numerical', 'alphanumerical', 'email'|  
 
 ### Full ConfigPassword example
```js
constructor(props) {
	super(props)
	this.state = {
		myConfig: props.config.myPasswordConfig
	}
}

<GUI.ConfigPassword ref="myPasswordConfig" name="My Password Config" validation={['required']} />
```

### ConfigTextarea (wrapped)
```js
<GUI.ConfigTextarea ref="configRef" name="config text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `ref` | string | null | Reference to config textarea Key |  
| `name` | string | null | Config name text |  
| `validation` | array | null | Config validation can be : 'required', 'alpha', 'numerical', 'alphanumerical', 'email'|  
| `className` | string | null | Custom class |  
 
 ### Full ConfigTextarea example
```js
constructor(props) {
	super(props)
	this.state = {
		myConfig: props.config.myTextareaConfig
	}
}

<GUI.ConfigTextarea ref="myTextareaConfig" name="My Textarea Config" validation={['required']} />
```

### Confirm (wrapped)
```js
<GUI.Confirm  onConfirm={confirmFunction()} onCancel={cancelFunction()}/>
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `message` | string | null | Confirm Message  |  
| `width` | string | 500 | Confirm width  |  
| `onConfirm` | function | null | OnConfirm callback function on confirm |  
| `onCancel` | function | null | OnCancel callback function on cancel |  
| `buttonTexts` | array | [0] = 'cancel' , [1] = 'ok' | Button text in confirm message |  
 
 ### Full Confirm example
```js
<GUI.Confirm buttonTexts={['Accept', 'Cancel']} onConfirm={confirmFunction()} onCancel={cancelFunction()} />
```

### Datalist 
```js
<GUI.Datalist id={} options={}/>
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `id` | string | null | Id to use it in GUI.Input won't render with out an id |  
| `options` | array | null | An array with option item objects to display|  
| `className` | string | null | Custom class |  

#### Datalist Options item structure
```js
{
    value: 'my option1',
    id: '999-222-3344'
}
```

### DropMenu (wrapped)
```js           
<GUI.DropMenu items={[]} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `items` | array | null | Array of DropMenu items. |  


#### DropMenu item structure
```js
{
    iconClass: "icon class name",
    content: "dropmenu item content",
    onClick: () => {
	//Do Something.		    	
    }
}
```

| Prop | Type | Default | Description |      
| --- | --- | --- | --- |    
| `iconClass` | string | null | Name of icon. Dashboard leverage the awesome font set Dripicons by [Amit Jakhu](http://www.amitjakhu.com/). View all available icons [here](http://demo.amitjakhu.com/dripicons/). |  
| `content` | string or element | null | Can be a string or a element. Pass an element to override the default class |   
| `onClick` | function | null | On click callback function for click on the whole item, returns react wrapped event | 

### Full dropmenu example
```js
const items = [
    {
      iconClass: 'rocket',
      content: <MyCustomTitle text="title 1" />,
      onClick: () => {
        //Do Something 
      }
    },
    {
      iconClass: 'star',
      content: 'My title',
    }
]

<GUI.DropMenu items={items} />
```

We create a dropmenu with two items. First item defines a custom component for it's title and an on click callback for the whole item. The second item defines a normal text content.

### Form (wrapped)
```js
<GUI.Form  belongsTo=''form 1' text={myText} placeholder='type here' />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `belongsTo` | string | null | Belongs To htmlFor value |  
| `text` | string | null | Text in label |  
| `placeholder` | string | null | Input placeholder text |  
| `onClick` | function | null | OnClick callback function  |  
 
 
### Gallery (wrapped)
```js
<GUI.Gallery items={items} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `items` | array | null | An array with images or videos urls objects to display |  
| `width` | string | 100% | The width for the gallery |  
| `className` | string | null | Custom class |  

#### Gallery item structure
```js
{
	original: 'http://lorempixel.com/1000/600/nature/1/',
	thumbnail: 'http://lorempixel.com/250/150/nature/1/',
	description: 'Optional description...',
	sizes: { width: '200px', height: '150px'}
},
```

| Prop | Type | Default | Description |      
| --- | --- | --- | --- |    
| `original` | string | null | The url for the original image to display it in the gallery |  
| `thumbnail` | string | null | The url for the thumbnail image to display it in the gallery bar , support youtube thumbnail images |   
| `description` | string | null | An optional description to display it beside the image |   
| `sizes` | object | null | An optional size to display the image with specific size|   
| `video` | boolean | false | If the url was a video should be " true " |   
| `embedUrl` | string | null | The url for the video to display it in the gallery |   

### Full Gallery example
```js
const items = [
    {
		original: 'http://lorempixel.com/1000/600/nature/1/',
		thumbnail: 'http://lorempixel.com/250/150/nature/1/',
		sizes: { width: '150px', height: '200px'},
		description: 'IMAGE NUMBER 1',
	},
	{
		original: 'http://lorempixel.com/1000/600/nature/2/',
		thumbnail: 'http://lorempixel.com/250/150/nature/2/',
		description: 'IMAGE NUMBER 2',
	},
	{
		embedUrl: 'https://www.youtube.com/embed/iNJdPyoqt8U?autoplay=0&showinfo=0',
		description: 'VIDEO NUMBER 1',
		video: true
	},
	{
		embedUrl: 'https://www.youtube.com/embed/4pSzhZ76GdM?autoplay=0&showinfo=0',
		description: 'VIDEO NUMBER 2',
		video: true
	}
]

<GUI.Gallery items={items} />
```

We create a gallery with two pictures and two videos. First two items display a nature pic, And the secound two item a nature videos from youtube.

### Header
```js
<GUI.Header text="My header title" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `text` | string | null | Header text | 
| `className` | string | null | Custom class | 
| `direction` | string | "ltr" | Text direction, can be "ltr", "rtl" | 
| `onClick` | function | null | OnClick callback function | 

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
| `onClick` | function | null | OnClick callback function | 

### HTML 
```js
<GUI.HTML  htmlValue={__html} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `htmlValue` | string | null | Dangerously Set InnerHTML value |  
| `className` | string | null | Custom class |  

### Icon
```js
<GUI.Icon iconClass="star" onClick={e => {}} text="My icon text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- | 
| `iconClass` | string | null | Name of icon. Dashboard leverage the awesome font set Dripicons by [Amit Jakhu](http://www.amitjakhu.com/). View all available icons [here](http://demo.amitjakhu.com/dripicons/). |   
| `onClick` | function | null | On click callback function, returns react wrapped event | 
| `text` | string | null | Icon text, will render a span text for the icon if declared |  
| `className` | string | null | Custom class |  
| `disabled` | boolean | false | If icon should be disabled |  
| `size` | string | "normal" | Size of button, can be small", "normal", "large" | 
| `color` | string | "white" | Color of icon and text, can be "black", "#333" | 

### Iframe
```js
<GUI.Iframe src={'my url src'} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `frameBorder` | integer | 0 | The border for the frame |  
| `width` | string | 100% | The width for iframe |  
| `height` | string | 100% | The height for iframe |  
| `className` | string | null | Custom class |  

### Img
```js
<GUI.Img src={'my url img'} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `width` | string | 100% | The width for image |  
| `height` | string | 100% | The height for image |  
| `className` | string | null | Custom class |  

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
| `list` | string | null | Input list for GUI.Datalist | 
| `className` | string | null | Custom class | 
| `disabled` | boolean | false | If input should be disabled |  
| `autoFocus` | boolean | false | Boolean if input should get focus on render | 

### Label
```js
<GUI.Label className="custom class" htmlFor={htmlForValue} text={myText} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `text` | string | null | Label text | 
| `htmlFor` | string | null | HtmlFor value |   
| `className` | string | null | Custom class | 

### List
```js
<GUI.List items={[]} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `items` | array | null | Array of list items. |  

#### List item structure
```js
{
    id: "9348984",
    title: "list item title",
    content: "list item content",
    image: { src: "list-item-image.png" },
    author: "list item author"
}
```

| Prop | Type | Default | Description |      
| --- | --- | --- | --- |    
| `id` | string or integer | null | Id for list item. An item without an id will **not** be rendered. If your objects don't have an id just call Dashboard.createUUID() |  
| `title` | string or element | null | Can be a string or a element. Pass an element to override the default class |  
| `content` | string or element | null | Can be a string or a element. Pass an element to override the default class |  
| `image` | object | null | Object with a src property representing the image |  
| `author` | string or element | null | Can be a string or a element. Pass an element to override the default class |  
| `onClick` | function | null | On click callback function for click on the whole item, returns react wrapped event | 

### Full list example
```js
const items = [{
    id: "9348984",
    title: <MyCustomTitle text="title 1" />,
    content: "content 1",
    image: { src: "list-item-image.png" }
}, {
    id: Dashboard.createUUID()
    title: "title 2",
    content: <MyCustomContent text="content 2" onClick={() => {}} />,
    image: { src: "list-item-image.png" }
}]

<GUI.List items={items} />
```

We create a list with two items. First item defines a custom component for it's title and an on click callback for the whole item. The second item defines a custom content component with it's own on click callback. Second item misses an id, so we create a new uuid and assign that as an id.

### Menu (wrapped)
```js
<GUI.Menu items={myItems} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `items` | array | null | List items to render inside menu |  
| `iconClass` | string | null | Custom icon class | 
| `showText` | boolean | false | Show or hide text prop |  
| `link` | string | null | Link url text |  
| `className` | string | null | Custom class |  

#### Menu item structure
```js
{
    iconClass: 'rocket',
    text: 'My title text',
    showText: true
}
```
### Full menu example
```js
const items = [
    {
        iconClass: 'rocket',
        text: 'My title text',
        link: 'www.google.com',
        showText: true
    },
    {
        iconClass: 'star',
        text: 'Title 2',
        showText: false,
    }
]

<GUI.Menu items={items} />
```

### Paragraph
```js
<GUI.Paragraph text="My paragraph text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `text` | string | null | Paragraph text, Will try to use children content if text attribute is omitted. Children content should only contain text and no html | 
| `className` | string | null | Custom class | 
| `direction` | string | "ltr" | Text direction, can be "ltr", "rtl" | 

### Paragraph example with children content instead of text attribute
```js
<GUI.Paragraph>
   My paragraph <strong>text</strong>
<GUI.Paragraph>
```

### Search
```js
<GUI.Search className'my-class' placeholder='search here' />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `placeholder` | string | null | Paragraph text, Will try to use children content if text attribute is omitted | 
| `list` | string | null | Input list for GUI.Datalist | 
| `className` | string | null | Custom class | 

### Section
```js
<GUI.Section title="my-section" buttons={[]} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `title` | string | null | Section title. |  
| `className` | string | null | Custom class | 
| `buttons` | array | null | Array of GUI.Button rendered in the upper right of the section header. Requires the title prop to be set |  

### Section buttons example
```js
<GUI.Section title="my-title" buttons={[
    <GUI.Button text="first button" />,
    <GUI.Button text="second button" />
]}>
    // Section content
</GUI.Section>
```

### SmallCursiveText
```js
<GUI.SmallCursiveText text="my-text" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `text` | string | null | Small cursive text |  
| `className` | string | null | Custom class | 

### Span
```js
<GUI.Span text="my-span" />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `text` | string | null | Span text |  
| `className` | string | null | Custom class | 

### SwitchButton (wrapped)
```js
<GUI.SwitchButton onChange={checked => {}} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onChange` | function | null | On change callback function |  
| `className` | string | null | Custom class |  

### Textarea 
```js
<GUI.Textarea onChange={myFunction()} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onChange` | function | null | OnChange callback function |  
| `className` | string | null | Custom class |  

### TimePicker
```js
<GUI.TimePicker onChange={myFunction()} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onChange` | function | null | OnChange callback function |  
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

### WidgetButton (wrapped)
```js
<GUI.WidgetButton text="My button" onClick={() => {}} />
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onClick` | function | null | On click callback function |   
| `text` | string | null | Icon text, will render a span text for the icon if declared |  
| `className` | string | null | Custom class |  
| `disabled` | boolean | false | If button should be disabled | 

### Wrapper
```js
<GUI.Wrapper>
    // content
</GUI.Wrapper>
```

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `onClick` | function | null | On click callback function |
| `style` | object | null | Style that will be applied to the wrapper.

Use Wrapper to wrap your content when your return multiple children in a render return statement. It is also possible to pass a style object to style the wrapper with, and by this way affect the children.

## GUI Helpers

### Clear
Ye' old reliable clearfix
```js
<GUI.Helpers.Clear />
```
| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `space` | integer | 0 | Optional you can add a space value that will be used as a margin bottom on the clearfix |  


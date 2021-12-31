# Table of content

- [Create a component](#create-a-component)
- [Lifecycle](#lifecycle)



## Create a component

the naming convention of the files in script type is in lowercase and the words separated by a dot so to name a component it would be " name.component.ts " 

then, once your component is created, create your class with the export statement and extend the ViewModel subclass to make the component work

| :exclamation: the import declaration must have the .js at the end if your "ide" performs an automatic import without the .js add it manually, I work to improve it
|---

```ts
import ViewModel from "../component/view.model.js"; 

export default class NameComponent extends ViewModel { }
```
default statement allow you to import the class without the braces '{' 

Well done you have created your first component


## Lifecycle

// todo

these methods are empty in the parent so you don't have to call super

## Structure

the file structure for the components is the following : 

```
src
 |
 ├── app
 |   ├── components
 |   |   └── website 
 |   |       ├── website.component.ts 
 |   |       └── website.html
 |   ├── app.component.ts
 |   └── app.html
 |
 └── core
```

AppComponent is the main component, it is loaded independently of the router so he must be present at the root of src/app/ 
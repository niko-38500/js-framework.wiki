# Table of content

- [Create a component](#create-a-component)
- [Lifecycle](#lifecycle)
- [Structure](#structure)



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

* onInit
  * This method is started before loading the view, it is used to load data from an API for example
* onLoaded
  * This method is run after the view is loaded, it's useful to update or get something from the view
* onDestroy
  * This method is launched when a component is destroy when you navigate between the pages

All the events bound to the components by the view are automatically destroyed when you destroy a component even if you don't use the onDestroy event

these methods are empty in the parent so you don't have to call super

```ts
export default class MyComponent extends ViewModel {
  myString: string = '';
  element!: HTMLElement;
  onInit() {
    this.myString = 'value'
  }

  private myEvent(event: Event) {
    event.currentTarget.classList.toggle('custom-class', 'value' === this.myString);
  } 

  onLoaded() {
    this.element = document.querySelector('#elementId') as HTMLElement;
    this.element.addEventListener('click', this.myEvent);
  }

  onDestroy() {
    this.element.removeEventListener('click', this.myEvent);
  }

}
```

isn't all this syntax boring to attache and destroy the event listener ? With the [template engine](https://github.com/niko-38500/js-framework/wiki/Template) it would be more efficient and simple :wink:  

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
# Table of contents
- [Two way data binding](#two-way-data-binding)
- [Text handler](#text-handler)
- [Value handler](#value-handler)
- [If handler](#if-handler)
- [For handler](#for-handler)
- [Event binding](#event-binding)
- [Navigation binding](#navigation-binding)


# Two way data binding 

to pass the data from the component to the view and vice versa, you have the 'bind' attribute that allows you to bind in different ways through handlers

***

## Text handler 

This handler allow you to pass data from the component to the view through a tag : 

```html
<p bind="text: name"></p>
```
in the component:

```ts
export default class MyComponent extends ViewModel {
  name = 'John';
}
```

when the values in the components linked to the html change, the view is automatically modified only for this field

you have another way to display component data like this: {{ variable }} but this data is static and will not be refreshed like with the previous method

## Value handler

The value handler allow you to pass data from the view to the view model : 
in the component :

```ts
export default class MyComponent extends ViewModel {
  name = 'John';
  isAdult = true;
}
```

```html
<input type="text" bind="value: name" />
```

in this case the entry will be pre-filled with the value already present in your component, currently 'John' and modify the input mody the value into the component too so if you pass a text binder the value will change too, try this : 

```html
<p bind="text: name"></p>
<input type="text" bind="value: name" />
```

## If handler

with this handler you can toggle visibility of an element with a condition : 

```html
<input type="text" bind="value: name" />
<div bind="if: name === 'John'">
 <p>visible<p>
</div>
```

Now if the name is different from John the div will be hidden

you have an alternative way to make an if statement you can do : 
```html
<p class="{% if name === 'John' %}active{% endif %}">John</p>
```
but with this syntax the instruction is not dynamic so it is no longer affected after the initialization of the view, I work on a solution that the binding with this syntax

## For handler

The for handler allow you to loop through an array in your component : 

```ts
export default class MyComponent extends ViewModel {
  Items: Item[] = [
    item1,
    item2,
    item3,
  ]
}
```

```html
<div lb-for="item in items">
  <p bind="item.attrA"></p>
  <p bind="item.attrB"></p>
</div>
```
the syntax is a little different from the others it's not 'bind' but 'lb-for' as attribute

This handler repeat the elements inside the element with the lb-for attr
if you add something to your array, the new entries will be automatically displayed in the view, to add something you have to go through the [typescript setter](https://www.typescriptlang.org/docs/handbook/2/classes.html#getters--setters) (it's generated automatically)

An alternate way exist you can do : 

```html
{% for item in items %}
  <p>{{ item.a }}</p>
{% endfor %}
```

## Event binding

You can pass events through HTML very simply like this : 
```html
<button (click)="customEvent">Button</button>
```
here into the brackets you can pass all the [js event listener](https://developer.mozilla.org/en-US/docs/Web/Events)

```ts
export default class MyComponent extends ViewModel {
  customEvent(event: Event) {
    alert("clicked");
  }
}
```

the event will be automatically removed on destroy when you navigate

## Navigation binding

you can define the navigation link in html with the name of the route on which you want to navigate

```html
<a navigate="route_name">
```





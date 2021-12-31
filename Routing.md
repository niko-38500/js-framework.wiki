# Init Routing

First of all you need to place the `<router></router>` tag in your html to place where the view is rendered

And to init the routing go to index.ts at the root of "src" and instantiate the Router class with a list of Route, like this:

```ts
import HomeComponent from "./app/components/home/home.component.js";

const router = Router.getInstance([
    new Route("/", "home", new HomeComponent(), 'components/home/home.html'),
    new Route("/documentation", "documentation", new DocumentationComponent(), 'components/documentation/documentation.html'),
]);
```

after that you can copy this code to handle the url init

```ts
const url = window.location.pathname;

router!.navigate(url);

window.addEventListener('popstate', () => {
    const url = window.location.pathname;
    router!.navigate(url);
})
```

When the Router class is instantiated a first time with all the routes you want to use you can call it back later just by call 
```ts
Router.getInstance();
```

the only usable method of Router is navigate(routeName or URL) that allow you to switch between components.


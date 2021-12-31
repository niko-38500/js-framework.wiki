# Table of content

- [start the project](#start-the-project)
- [components](#components)
- [routing](#routing)
- [template](#template)

## start the project

Open your console to the path you want to clone the repo and type these commands

```shell
git clone git@github.com:niko-38500/js-framework.git

cd js-framework

npm i
```

if you are linux user you can tape this command from main path in your console

```bash
git clone git@github.com:niko-38500/js-framework.git Documents/js-framework/ && cd $_ && npm i
```

and then run `npm run dev` to launch the hot-reload server

## Components

this framework is based on an MVVM architecture therefore the views are managed by components classes this means that all the data is managed by view owner the "viewModel", if a data change in this model the view is automatically refreshed with the fresh data.

the components have their own life cycle events : 
* onInit
  * this method is started before loading the view, it is used to load data from an API for example
* onLoaded
  * this method is run after the view is loaded, it's useful to update or get something from the view 
* onDestroy
  * this method is launched when a component is destroy when you navigate between the pages

All the events bound to the components by the view are automaticlly destroyed when you destroy a component even if you don't use the onDestroy event 

| :exclamation: To be used the components need to be extended with the ViewModel class
|---

## Routing

The routing is defined by two classes, Router and Route 
- Route is the model of the routes and need to be instanced with the following property
  - url: string (the url that appear in the search bar)
  - htmlPath: string (the path of the html file from the src/app folder)
  - name: string (the name of the route to retrieve them to navigate)
  - viewModel: ViewModel (the components that you want to bound)
- Routing is the class that handle the routing it work with html 5 history, the class is a custom singleton pattern and need to be instanced the first time with an array of Route and after it can be instanced without constructor parameters
 
## Template

The template engine allow you to make a two way binding from the HTML with custom attributes and also bound event to the components

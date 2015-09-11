Feel free to add middleware you create to this page.

##Bundled Middleware##
Importing bundled middleware is easy:

`import {Find} from 'legit-tests/middleware'`

###Find 
Finds dom nodes and adds them to the helpers array
- `.use(Find, 'div')` finds all divs
- `.use(Find, '.test')` finds all elements with the class test

Inside the test method it is accessible via `this.helpers.elements.tagName`

~~~js
.use(Find, 'div')
.test(function() {
  //this.helpers.elements.div array of divs, or a single element if there's only one
})
~~~
###SetState 
changes the component's state

~~~js
.use(SetState, {test: 'changed!'})
.test(function() {
  expect(this.component.state.test).to.be.equal('changed!')
})
~~~
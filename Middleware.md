Feel free to add middleware you create to this page.

##Bundled Middleware##
Importing bundled middleware is easy:

`import {Find} from 'legit-tests/middleware'`

###Find 
finds dom nodes and adds them to the helpers array
- `.use(Find, 'div')` finds all divs
- `.use(Find, '.test')` finds all elements with the class test
Inside the test method it is accessible via `this.helpers.elements.tagName`

###SetState 
changes the component's state

**example**
~~~js
.use(SetState, {test: 'changed!'})
.test(function() {
  expect(this.component.state.test).to.be.equal('changed!')
})
~~~
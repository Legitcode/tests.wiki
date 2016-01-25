1. [TestMethod](https://github.com/Legitcode/tests/wiki/Community-Middleware#testmethod)

Setting up your legit tests to always use certain middleware is easy:

~~~js
import TestUtils from 'legit-tests/no-dom';

import {TestMethod} from '../custom/middleware';

function Test(component, options={}){
    return TestUtils(component, options)
    .mixin({
        TestMethod
    });
}

export default Test;
export { Test };
~~~

###TestMethod 
Call and test React methods
- `.testMethod(ComponentThing, 'myMethod', function(myMethod){ ... })`
- `.testMethod(ComponentThing, 'getInitialState', function(getInitialState){ ... })`

The method is passed to the callback already bound to the component instance.

~~~js
// ComponentThing is a React class
.testMethod(ComponentThing, 'myMethod', function(myMethod){ 
    expect( myMethod() ).to.be('returned value'); 
})
~~~

src:
~~~js
import _ from 'lodash';
function testMethod(component, methodName, fn){
    var method = methodName;
    var componentName = component.displayName.toLowerCase();
    this.find(component);
    var componentInstance = this.elements[componentName];
    var bound = _.bind(component.prototype[methodName], componentInstance);
    fn(bound);
}
~~~
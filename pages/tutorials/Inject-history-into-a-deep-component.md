Note that currently you must have an attribute with the `@Element()` decorator.

```jsx
import { Component, Element, Prop } from '@stencil/core';
import { RouterHistory, LocationSegments, injectHistory } from '@stencil/router';

@Component({
  tag: 'test-deep-component'
})
export class TestDeepComponent {

  @Element() el: HTMLStencilElement;
  @Prop() history: RouterHistory;
  @Prop() location: LocationSegments;

  @Watch('location')
  locationChanged(newValue: LocationSegments, oldValue: LocationSegments) {
    console.log('The new location info is: ', newValue);
    console.log('The old location info is: ', oldValue);
  }

  render() {
    return (
      <div>
        <button onClick={() => this.history.push('/')}> Back Home</button>
      </div>
    );
  }
}

injectHistory(TestDeepComponent);
```
Ember-clock is an Ember addon that provides a clock service.  The clock synchronises to the local host's system clock and can be used to display the time or can be used to update time sensitive properties.

## ClockService

The clock service is injected into all controllers and components.

To use the clock in a template or in computed properties, bind to the clock's
`hour`, `minute`, or `second` properties.

In templates:

  ```
  {{clock.hour}}
  {{clock.minute}}
  {{clock.second}}
  ```

You can observe the clock in computed properties..

  ```
  property: Ember.computed( 'clock.minute', ... function () {
    // this will update every minute
  })
  ```

For example you might have an event scheduling system where the events need to update their status as the time changes.

  ```
  // this property will update every minute
  status: Ember.computed( 'clock.minute', 'model.status', function () {
    return this.get('model.status');
  })
  ```
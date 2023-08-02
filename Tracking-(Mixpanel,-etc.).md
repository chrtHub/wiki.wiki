# Tracking

* Segment - CDP
* RudderStack - CDP
* Mixpanel - behavioral analytics
* Datadog - Infrastructure monitoring + APM
* [Sentry](https://sentry.io/) - APM, error tracking, and sessions

#### Terms
* CDP - Customer Data Platform)
* APM - Application Performance Monitoring)

### Other
* Snowflake
--- 
### Mixpanel
* [Homepage / Dashboard](https://mixpanel.com/)
* [Mixpanel Docs](https://docs.mixpanel.com/docs/getting-started/what-is-mixpanel)

## Using Mixpanel
* Events - events which get tracked
* Users - determined by distinct id
* Properties - there's event properties and user properties

Track an event:
```js
mixpanel.track('Event Name')
```

With properties:
```js
mixpanel.track('Event Name', {
    'Foo': 'Bar',
    'Baz': 42,
    'Booly': true,
});
```

# Testing
## Courses
* [Testing JavaScript with Kent C. Dodds](https://testingjavascript.com/)
* [Epic React - Testing React](https://epicreact.dev/)

### Framework
* [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
  * [react-hooks-testing-library](https://github.com/testing-library/react-hooks-testing-library)
* [jsdom - simulated DOM in Node.js runtime](https://github.com/jsdom/jsdom)

### End-to-end testing
* [cypress](https://www.cypress.io/)

### npm packages
* [@jackfranklin/test-data-bot](https://www.npmjs.com/package/@jackfranklin/test-data-bot)

### Assertions
* [Jest](https://jestjs.io/) - run tests and assert results, created by Meta <br>
  * [List of assertions](https://jestjs.io/docs/expect)
  * Get suggested query for an HTML via [testing-playground.com](https://testing-playground.com/)

```js
test('the desired word is apple', () => {
  expect(valueOurCodeProduces()).toBe('apple'); // toBe() is our matcher function
});
```

### Other
* [Mock Service Worker](https://mswjs.io/)

### JavaScript Resources
* Comprehensive documentation - [MDN Web Docs](https://developer.mozilla.org/en-US/)
* Comprehensive Book - [JavaScript, The Definitive Guide, 7th Edition (2020)](https://www.amazon.com/JavaScript-Definitive-Most-Used-Programming-Language/dp/1491952024)
* Udemy Course, intermediate/advanced - [JavaScript: Understanding the Weird Parts](https://www.udemy.com/course/understand-javascript/)
* Udemy Course, introductory - [JavaScript - The Complete Guide](https://www.udemy.com/course/javascript-the-complete-guide-2020-beginner-advanced/)
* [javascript.info](https://javascript.info/) - Nice tutorials
  * [Promises](https://javascript.info/promise-basics)

### Notes
* JavaScript Object is an 'object', JSON is a 'string'<br>
  * JSON.stringify() converts JavaScript Object to JSON string<br>
    * when data is on the way out, JSON.stringify() and send the resulting JSON string (outgoing data serialized as a string)<br>
  * JSON.parse() parses JSON string, constructs JavaScript Object<br>
    * when data is received, JSON.parse() and use the resulting JavaScript object (incoming serialized data is turned in an object)<br>

### TypeScript Resources
* Udemy Course, [Understanding TypeScript](https://www.udemy.com/course/understanding-typescript/)
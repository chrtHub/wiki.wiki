## React
### Resources
* `react-error-boundary` - [npm package](https://www.npmjs.com/package/react-error-boundary)
  * catches errors that would trigger React's built-in error boundaries, e.g. component lifecycle errors
  * catches errors that are passed to the `showBoundary()` function provided by the `useErrorBoundary()` hook, e.g. data fetching errors in a try-catch block
* React Router's `errorElement` - [docs](https://reactrouter.com/en/main/route/error-element) 
  * during component rendering, if an error occurs, the nearest `errorElement` is rendered
  * the error details are provided by the `useRouteError()` hook

### Description of Implementation
* `react-error-boundary` is used to bubble both react (e.g. component lifecycle) and non-react (e.g. try-catch) errors into the nearest error boundary, which is based on routes as defined by `react-router` `errorElement` components

### Implementation
1. Wrap React's `root` in an ErrorBoundary
```ts
import { ErrorBoundary } from "react-error-boundary";

ReactDOM.createRoot(document.getElementById("root") as HTMLElement).render(
  <React.StrictMode>
    <ErrorBoundary
      FallbackComponent={() => {
        return <p>ErrorBoundary</p>;
      }}
      // DEV BELOW
      // onError={(error, componentStack) => {
      // logToErrorMonitoring(error, componentStack)
      // }}
      // onReset={(details) => {}}
    >
      <RouterProvider router={router} />
    </ErrorBoundary>
  </React.StrictMode>
);
```

2. Define error elements on routes
```ts
<Route
  path="/settings"
  element={<AuthGuard component={Settings} />}
  errorElement={<Error routeTitle="/settings" />}
/>
```

3. Inside error elements, access the `error` details
```ts
import { useRouteError } from "react-router-dom";

let error = useRouteError();
```
And if desired, reset the error state (e.g. retry functionality for network errors)
```ts
import { useErrorBoundary } from "react-error-boundary";

const { resetBoundary } = useErrorBoundary();
```

4. In application code, call `showBoundary` to bubble non-react errors into the nearest error boundary
```ts
// Error boundary for specific component
// TODO 
```
```ts
// Allow bubbling to nearest route-based error boundary
import { useErrorBoundary } from "react-error-boundary";

const { showBoundary } = useErrorBoundary();

const showErrorHandler = () => {
  try {
    throw new Error("Foo - This is a test error");
  } catch (err) {
    showBoundary(err);
  }
};
5. 

## Express
// TODO 


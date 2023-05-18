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
import RouteProviderErrorBoundary from "./App/Errors/RouteProviderErrorBoundary";

ReactDOM.createRoot(document.getElementById("root") as HTMLElement).render(
  <React.StrictMode>
    <ErrorBoundary
      FallbackComponent={RouteProviderErrorBoundary}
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
  path="gpt/:entity_type?/:conversation_id?"
  element={
    <AuthGuard
      component={GPT}
      // errorElement={<GPTError />}
    />
  }
/>
```

3. Inside error elements, access the `error`, reset the boundary if desired,  
```ts
import { useRouteError } from "react-router-dom";
import { useErrorBoundary } from "react-error-boundary";

let error = useRouteError();
const { resetBoundary } = useErrorBoundary();
```

4. In application code, call `showBoundary`. This shows error boundary for errors that wouldn't cause React's built-in error boundaries.
```ts
import { useErrorBoundary } from "react-error-boundary";

const { showBoundary } = useErrorBoundary();

const showErrorHandler = () => {
  try {
    throw new Error("Foo - This is a test error");
  } catch (err) {
    showBoundary(err);
  }
};
```

## Express
// TODO 


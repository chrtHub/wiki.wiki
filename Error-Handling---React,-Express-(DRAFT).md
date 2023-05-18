## React
### Resources
* `react-error-boundary` - [npm package](https://www.npmjs.com/package/react-error-boundary)
* React Router's `errorElement` - [docs](https://reactrouter.com/en/main/route/error-element) 

### Implementation
* Wrap React's `root` in an ErrorBoundary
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
* Define error elements on routes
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
* Inside error elements, access the `error`, reset the boundary if desired,  
```ts
import { useRouteError } from "react-router-dom";
import { useErrorBoundary } from "react-error-boundary";

let error = useRouteError();
const { resetBoundary } = useErrorBoundary();
```

## Express
## React
### Error Boundaries
* `react-error-boundary` - [npm package](https://www.npmjs.com/package/react-error-boundary)
  * catches errors that would trigger React's built-in error boundaries, e.g. component lifecycle errors
  * catches errors that are passed to the `showBoundary()` function provided by the `useErrorBoundary()` hook, e.g. data fetching errors in a try-catch block
* React Router's `errorElement` - [docs](https://reactrouter.com/en/main/route/error-element) 
  * during component rendering, if an error occurs, the nearest `errorElement` is rendered
  * the error details are provided by the `useRouteError()` hook

#### Description of Implementation
* `react-error-boundary` is used to bubble both react (e.g. component lifecycle) and non-react (e.g. try-catch) errors into the nearest error boundary, which is based on routes as defined by `react-router` `errorElement` components

#### Implementation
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
export default function Settings() {
  //-- Button that causes an error --//
  const ButtonCausingError = () => {
    //-- NOTE - `showBoundary` must be destructed and called within `ButtonCausingError`, not `Settings`, otherwise the error boundary for `Settings` will be called --//
    const { showBoundary } = useErrorBoundary();

    //-- Throw error and pass the error to showBoundary --//
    const throwErrorHandler = () => {
      try {
        throw new Error("Foo - This is a test error");
      } catch (err) {
        showBoundary(err);
      }
    };

    return (
      <button
        type="button"
        onClick={throwErrorHandler}
        className="inline-flex items-center gap-x-1.5 rounded-md bg-orange-100 px-2.5 py-1.5 text-sm font-semibold text-orange-600 shadow-sm hover:bg-orange-200 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-orange-600"
      >
        <ExclamationTriangleIcon
          className="-ml-0.5 h-5 w-5"
          aria-hidden="true"
        />
        Invoke Test Error
      </button>
    );
  };

  //-- Error Fallback Component --//
  const Fallback = () => {
    return (
      <div>
        <p>Error!</p>
      </div>
    );
  };

  return (
    <ErrorBoundary FallbackComponent={Fallback}>
      <div>Settings</div>
      <ButtonCausingError />
    </ErrorBoundary>
  );
}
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
```

### AxiosError (DRAFT)
```ts
try {
  // some axios request here
} catch (err) {
  if (err instanceof AxiosError) {
    const axiosError = err as AxiosError;
    const status = axiosError?.response?.status;
    const message = axiosError?.response?.data?.toString();
    const code = axiosError?.code;
    if (status === 400) {
      throw new Error(message);
    } else if (status === 500) {
      throw new Error("server error, please try again"); // TODO - review this
    } else if (code === "ERR_NETWORK") {
      // what to do here?? retry? alert user?
    }
  } else {
    console.log(err); // what to do here?
  }
}
```

### [react-toastify](https://www.npmjs.com/package/react-toastify)
* `toast()` and `<ToastComponent />`

## Express
* error status? 
* error message? 
  * json? send()? 

# **React-coding-standard**

Create custom hooks for reusable logic:
const useFetchData = (url) => {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    fetch(url).then(response => response.json()).then(setData);
  }, [url]);
  
  return data;
};


Name event handler functions with the handle prefix:
const handleClick = () => {
  // handle click event
};

return <button onClick={handleClick}>Click Me</button>;


Use concise ternary operators or logical && for conditional rendering
// Good
return isLoggedIn ? <Dashboard /> : <Login />;

// Avoid
if (isLoggedIn) {
  return <Dashboard />;
} else {
  return <Login />;
}


Comments:
1. Write comments to explain non-obvious code.
2. Use // TODO: to flag sections needing further work or refactoring.


Use Error Boundaries for critical error handling:
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, info) {
    // log error
  }
  
  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}


Write unit tests with Jest and React Testing Library
import { render, screen } from '@testing-library/react';
import MyComponent from './MyComponent';

test('renders the component', () => {
  render(<MyComponent />);
  const element = screen.getByText(/Hello/);
  expect(element).toBeInTheDocument();
});


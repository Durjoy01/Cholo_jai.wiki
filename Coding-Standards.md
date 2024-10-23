Airbnb JavaScript Style Guide format for coding will be used as Coding standard for the project. [Find the rules here](https://airbnb.io/javascript/react/)

Functional Components: I would prefer function components over class components using React hooks (useState, useEffect, etc.).
// Good
const MyComponent = () => {
  const [count, setCount] = useState(0);
  
  return <div>{count}</div>;
};

// Avoid
class MyComponent extends React.Component {
  state = { count: 0 };
  
  render() {
    return <div>{this.state.count}</div>;
  }
}


Stateless Components: Let's use stateless functional components when there’s no need for state or lifecycle methods.
const Hello = ({ name }) => <h1>Hello, {name}</h1>;


Stateless Components: Let's use stateless functional components when there’s no need for state or lifecycle methods.
const Hello = ({ name }) => <h1>Hello, {name}</h1>;

Self-Closing Tags: Use self-closing tags for elements without children.
// Good
<img src="image.png" />

// Avoid
<img src="image.png"></img>

Component Naming: Use PascalCase for React component names and camelCase for their props.
// Good
const MyComponent = () => <Button color="blue" />;

// Avoid
const myComponent = () => <button color="blue"></button>;

Use PropTypes to validate props and define default values.
import PropTypes from 'prop-types';

const MyComponent = ({ name }) => <h1>Hello, {name}</h1>;

MyComponent.propTypes = {
  name: PropTypes.string.isRequired,
};

MyComponent.defaultProps = {
  name: 'Guest',
};

With TypeScript, prefer interface or type definitions for props.
interface Props {
  name: string;
}
const MyComponent: React.FC<Props> = ({ name }) => <h1>Hello, {name}</h1>;


Destructure props for clarity and brevity.
// Good
const MyComponent = ({ name, age }) => (
  <div>{name} is {age} years old.</div>
);

// Avoid
const MyComponent = (props) => (
  <div>{props.name} is {props.age} years old.</div>
);


Keep hook logic organized.

Always call hooks at the top level of your component.
Don’t use hooks inside loops, conditions, or nested functions.
 // Good
useEffect(() => {
  // side-effect
}, []);

// Avoid
if (condition) {
  useEffect(() => {
    // side-effect
  }, []);
}
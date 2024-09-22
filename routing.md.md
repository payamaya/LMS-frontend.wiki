# Routing in the LMS Frontend

## Overview
Routing is essential for navigating between different components in a React application. In this project, React Router is used to manage the application’s navigation and route handling.

## Key Concepts

### React Router
- **BrowserRouter**: The main component that enables routing in the application.
- **Route**: Defines a path and the component that should render when that path is accessed.
- **Switch**: Renders the first child `<Route>` that matches the location.

## Example Routing Setup

```javascript
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
import Home from './components/Home';
import Login from './components/Login';
import CourseList from './components/CourseList';
import NotFound from './components/NotFound';

function App() {
  return (
    <Router>
      <Switch>
        <Route path="/" exact component={Home} />
        <Route path="/login" component={Login} />
        <Route path="/courses" component={CourseList} />
        <Route component={NotFound} />
      </Switch>
    </Router>
  );
}

export default App;

# Crummy Cookbook App - React Native Setup

## Versions Used


* React-Native-cli: 2.0.1
* React-Native: 0.50.3
* React-Redux: 5.0.7
* Redux: 3.7.2

## Initial setup


In your local, run `npm install -g react-native-cli`. Then to generate the app, run `react-native-init <app-name>`. This generates the initial folder structure for your react native app. You can also use `create-react-native-app` if it's preferred by you.

In the `package.json`, you can find the version for react and react-native used. Suppose your machine is incompatible with the generated react native version, change the version of react-native to a compatible one. For this project, we had to change the react native version from 0.54.3 to 0.50.3.

## App Structure


```
├── README.md
├── android
├── ios
├── app.json
├── index.js
├── package-lock.json
├── package.json
└── src
    ├── Components
    │   ├── Header
    │   │   ├── Header.style.js
    │   │   ├── Header.test.js
    │   │   └── index.js
    ├── Actions
    │   └── index.js
    ├── index.js
    ├── Reducers
    │   ├── counter.js
    │   ├── index.js
    │   └── navigation.js
    └── Routes
        └── index.js
``` 

## Linting Setup


We are using ESLint for managing lint rules. Install locally for a project by running `npm install -D eslint`. Then run `./node_modules/eslint/bin/eslint.js --init` to initialize lint config. Choose json format for this file and paste the following in `.eslintrc.json`

```{
    "env": {
        "browser": true,
        "commonjs": true,
        "es6": true,
        "node": true
    },
    "extends": [
        "eslint:recommended",
        "plugin:react/recommended"
    ],
    "parser": "babel-eslint",
    "parserOptions": {
        "ecmaVersion": 8,
        "ecmaFeatures": {
            "experimentalObjectRestSpread": true,
            "jsx": true
        },
        "sourceType": "module"
    },
    "plugins": [
        "react"
    ],
    "rules": {
        "indent": [
            "error",
            2
        ],
        "linebreak-style": [
            "error",
            "unix"
        ],
        "quotes": [
            "error",
            "single"
        ],
        "semi": [
            "error",
            "always"
        ],
        "no-console": 2,
        "no-unused-vars": 2,
        "no-undef": 2,
        "eol-last": "error",
        "comma-dangle": 0,
        "react/jsx-uses-vars": 1,
        "react/display-name": 1
    },
    "globals": {
        "GLOBAL": false,
        "it": false,
        "expect": false,
        "describe": false
    }
}
```


## Pre-push and Pre-commit setup

We want to check for linting errors before every commit and check for failing tests before every push. To do this, we use husky 0.14.3 and add the following to our package.json scripts:

``` 
"scripts": {
    "start": "node node_modules/react-native/local-cli/cli.js start",
    "test": "jest",
    "lint": "./node_modules/eslint/bin/eslint.js ./src",
    "lint:fix": "./node_modules/eslint/bin/eslint.js --fix ./src",
    "precommit": "npm run lint",
    "prepush": "npm run test"
}
```


## Redux Configuration

To install, run `npm install react-redux redux`. To understand how redux works, refer the following:

* https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367
* https://medium.com/@itsdavidthai/redux-an-explanation-for-beginners-957f268e7382

Now we should always remember that redux and react are 2 different libraries and not a single entity. We need to tell them how to connect. This job is simplified by `react-redux` library. Refer the following article to get a better understanding:

* https://www.sohamkamani.com/blog/2017/03/31/react-redux-connect-explained/

Now that we know how everything works individually, lets wire up redux with react. To do this, we need to wrap our main component around a provider which basically contains the redux store. Following is the minimalistic representation of the above:

```
import React, { Component } from 'react';
import { Provider } from 'react-redux';
import { createStore } from 'redux';
import reducers from './reducers';
import App from './App';

const store = createStore(reducers, {});

export default class App extends Component {
  render() {
    return (
      <Provider store={store}>
        <App />
      </Provider>
    );
  }
}

```

## React Navigation

### With React

* Run `npm install react-navigation`
* Create router file inside `routes/index.js` as:

```
import React, { Component } from 'react';
import PropTypes from 'prop-types';

import Home from '../Components/Home';
import Counter from '../Components/CounterRedux';

const Router = StackNavigator({
  home: {
    screen: Home,
    navigationOptions: {
      header: null
    }
  },
  counter: {
    screen: Counter,
    navigationOptions: {
      title: 'counter'
    }
  },{
    initialRouteName: 'home',
  }
});

export default router;
```

* Access props through `this.props.navigation` in a normal component file.


### With Redux

* Run `npm install react-navigation-redux-helpers` or `yarn add react-navigation-redux-helpers`
* Create Reducer file to maintain routes as states:

```
import { Router } from '../routes';

const router = Router.router;
const homeNavAction = router.getActionForPathAndParams('home');
const initialNavState = router.getStateForAction(homeNavAction);

const navReducer = (state = initialNavState, action) => { 
  const nextState = router.getStateForAction(action, state);
  return nextState || state;
};

export default navReducer;

```

Here, Router.router has the following properties:

```
getActionForPathAndParams:function getActionForPathAndParams(pathToResolve, inputParams)
getComponentForRouteName: function getComponentForRouteName(routeName)
getComponentForState: function getComponentForState(state)
getPathAndParamsForState: function getPathAndParamsForState(state)
getScreenConfig: function ()
getScreenOptions: function (navigation, screenProps)
getStateForAction: function getStateForAction(action, state)
```

Now let's go through the code

1. router.getActionForPathAndParams: This function receives the key defined for a route in Navigator and params and returns an action which is needed to update the navigation state. In redux language, we need to call this action to navigate to a route. 

Output of this statement: `Object {type: "Navigation/NAVIGATE", routeName: "home", action: Object}`

This is the action that we get for the path 'home'. This becomes the initial route of our navigator.

2. router.getStateForAction(homeNavAction): : The above step gives us the action for navigating to the initial route, now we have to update the state of the Navigator to actually navigate to the route. So we pass the action and the current state of the navigator to getStateForAction and it returns the new updated state. 

Output of this statement:

```
Object {key: "StackRouterRoot", isTransitioning: false, index: 0, routes: Array(1)}
index: 0
isTransitioning: false
key: "id-1522736064605-0"
params: undefined
routeName: "home"
routes: Array(1) {
        0: Object
        key: "id-1522736173525-0"
        params: undefined
        routeName: "home"
        }
```



* Add React Navigation Redux Middleware to store

```
import React, { Component } from 'react';
import { Provider } from 'react-redux';
import { createStore, applyMiddleware } from 'redux';
import reducers from './reducers';
import { createReactNavigationReduxMiddleware } from 'react-navigation-redux-helpers';

import RouterWithNavState from './routes';

const middleware = createReactNavigationReduxMiddleware(
  'root',
  state => state.nav,
);

const store = createStore(reducers, {}, applyMiddleware(middleware));

export default class App extends Component {
  render() {
    return (
      <Provider store={store}>
        <RouterWithNavState />
      </Provider>
    );
  }
}
```

* Modify main routes file as follows:

```
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { StackNavigator, addNavigationHelpers } from 'react-navigation';
import { createReduxBoundAddListener } from 'react-navigation-redux-helpers';
import PropTypes from 'prop-types';

import AuthRoutes from './auth.routes';
import Home from '../Components/Home';

export const Router = StackNavigator({
  home: {
    screen: Home,
    navigationOptions: {
      header: null
    }
  },
  auth: {
    screen: AuthRoutes,
    navigationOptions: {
      header: null
    }
  }
});

class RouterWithNavState extends Component {

  render() {
    const addListener = createReduxBoundAddListener('root');
    const { dispatch, nav } = this.props;
    return (
      <Router
        navigation={addNavigationHelpers({ dispatch, state: nav, addListener })}
      />
    );
  }
}


const mapStateToProps = (state) => {
  return ({
    nav: state.nav
  });
};

RouterWithNavState.propTypes = {
  dispatch: PropTypes.func,
  nav: PropTypes.object
};

export default connect(mapStateToProps)(RouterWithNavState);
``` 
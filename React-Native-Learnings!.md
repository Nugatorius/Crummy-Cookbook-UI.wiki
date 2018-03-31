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

* Run `npm install react-navigation-redux-helpers`
* Create Reducer file to maintain routes as states
* Add React Navigation Redux Middleware to store
* Add event listener to root
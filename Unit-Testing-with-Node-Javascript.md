# Frontend Unit Testing with Jest

## Introduction

Jest is a Node-based test runner. With [JSDom](https://github.com/jsdom/jsdom), it provides global browser objects you can use to mimic the DOM, but remember, it is not a real browser; it is just a useful tool that can be used when writing frontend unit tests. It is not 1-to-1 to a browser meaning if you want to test something with a browser event, you will have to mock that event object yourself.

This guide will focus on frontend testing, specifically with a focus on React and Redux as that’s mostly what we will be doing on the frontend.

A Jest test at its simplest looks like this:

```javascript
// The function or Module you want to test.
import { sum } from './sum';

// The test block
it('sums numbers', () => {
  // The assertions
  expect(sum(1, 2)).toEqual(3);
  expect(sum(2, 2)).toEqual(4);
});
```

There is a built-in `expect()` global function for assertions. There are also chainable methods like `toEqual()` above. check the docs for all the methods. It is helpful to get familiar with all the `expect()` methods. They have a slightly different syntax than Sinon/Chai but do similar things.

## Setup

If you are using [create-react-app](https://github.com/facebook/create-react-app), Jest will already be included. If you are not using create-react-app just run this command to add it to your node application:

```
npm install —save-dev jest
```

Since you will not be running tests in production you should always use the `--save-dev` flag. You should now see it under `"devDependencies"` block in your package.json file. I recommend locking the package to the minor version with the `^` character.

You don’t need to import Jest in each test file. Once installed, Jest automatically looks for certain test file conventions and tries to find tests to runs when it finds a match.

For example, it will look for tests in files with a `.js` suffix located in a `__tests__` directory somewhere in your application's file hierarchy. It will also look for files with a `*.test.js` or `*spec.js` suffix.

This means you can use all Jest methods out of the box and the test runner will understand them.

Jest has tons of features built-in so you don’t need to use too many other npm packages for unit tests. It provides the assertion methods, including `expect()`, mock objects and functions, matchers, spies, snapshot testing and a bunch of other things you can use to write unit tests. The one other library that is used frequently to complement Jest is Enzyme, see below for more information when to use that.

## Running tests

To configure a way to run your tests, add a line to your ”scripts” in your package.json file.

```javascript
”test”: “jest”
```

That’s it.  You can then run npm test and Jest will look through all files and directories and run your tests.

You can run your tests from the command line as well if you have Jest installed globally on your machine (To do that run `npm install jest -g`).

Here’s how you would run Jest on files matching my-test using config.json as a configuration file:

```
jest my-test --config=config.json
```

To create a basic configuration file run `jest --init` and follow the prompts. You can add additional configuration so Jest works with your babel or webpack setup as well.

## Setting up tests

### Organizing unit tests

You can use the `it()`, `test()` and `describe()` blocks to logically group your unit tests. `it()` and `test()` are just aliases of each other. Use test() when writing snapshot tests. Use it() for all other tests, like DOM and Smoke tests. This makes it easier to scan the code when you go back to it later.

I would recommend having a top-level describe block for the class being tested, (e.g. `describe(“Region.js Component”, () => {});`), Then maybe one more nested level of `describe()` blocks if there is setup for certain things (e.g. `describe(“snapshot tests”, () => {…});`). Your `it()` and `test()` blocks would be nested under that.

### Setup/Teardown methods

Setup and teardown functions are provided so you can keep your tests reliable and deterministic and also reuse setup code.

The methods are:

`beforeAll()` - runs first before all tests in that context

`afterAll()` - runs after all tests in that context

`beforeEach()` - runs before each of the `it()`/`test()` assertions in that context

`afterEach()` - runs after each of the `it()`/`test()` assertions in that context

These methods are scoped to the describe() block. Note that all describe blocks are run before any tests are run. That’s why you should put setup and teardown code in these methods rather than directly into the describe() block.

You can always add more nested `describe()` blocks if they are needed for separate contexts, etc.

## Writing tests

Now we get to actually writing a unit test. In general, you want to try and test every method in your `/src` directory. First, we will look at 3 different types of tests within your unit test and then we will look at how to test things specific to React to testing React and Redux to testing Redux.

The type of test you need will depend on your code, but this will get you started handling testing your React application and handling most test cases.

### Component tests

First, we'll talk about component testing. This will probably be a large percentage of the tests you write for a frontend application. There are three main types of component testing: smoke testing, DOM testing and snapshot testing.

#### Smoke testing

Smoke testing is sort of different from Unit Testing, but Jest uses the term in conjunction with unit testing. In your unit tests, you want to make sure, at a high-level, that your piece of code works. In terms of React testing, it is mainly used when component testing. You want to make sure your React component renders properly.

##### Example

```javascript

import ReactDOM from ‘react-dom’;
import Category from ‘../components/Category’;

...

  it('renders without crashing', () => {
    // Stub some test props in the setup() method
    const { testProps } = setup();

    // Create a new div to pass to the render method.
    const div = document.createElement('div');

    // Call ReactDOM.render(). Pass the component your testing and the test props to that.
    ReactDOM.render(<Category {…testProps} />, div);
  });

...

```

#### DOM testing

##### [Enzyme](https://airbnb.io/enzyme/)

This is a good time to introduce Enzyme, which will help with DOM testing which is a big part of component testing.

Enzyme is a testing utility from AirBnB that makes it easy to assert, manipulate and traverse React component output.

To setup, first run this command to save the necessary packages to your application:

```
npm install --save-dev enzyme enzyme-adapter-react-16 react-test-renderer
```

Use `--save-dev` since they are for testing

In the test file where you will be using it, add the following code to your imports:

```javascript
// Always import Enzyme, and the named exports that you will be using (more on those in a bit)
import Enzyme, { shallow, mount } from 'enzyme';

// Import Adapter which allows Enzyme to work with React 16.
import Adapter from 'enzyme-adapter-react-16';

All that’s left is configuring the adapter:

```javascript
// Do this after the imports but before any tests
Enzyme.configure({ adapter: new Adapter() });
```

Enzyme provides two useful methods for rendering a component and saving it. So you can traverse your component and make assertions.

`shallow()`

Enzyme's shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components. Because of this, you should try to use this method instead of mount where you can.

Note: As of Enzyme v3, the shallow API does call React's lifecycle methods, such as `componentDidMount()` and `componentDidUpdate()`.

##### Example

```javascript
// Imports and setup

...


	// In this test, we just want to check that when a button in this component is clicked, the event handler is called.
	// Since we are not making any assertions about child components, we can use shallow rendering. 
	it('should call postUserPreferences when button click event handler is triggered', () => {
		// Get the test props from your setup.
		const { newPreferences } = setup();
		
		// Use jest.fn() method to mock the action creator that is called when the event is triggered.
		const { postUserPreferences } = jest.fn();
		
		// Shallow render your component with the test props.
		const wrapper = shallow(
			<PreferenceContainer
				preferences={newPreferences}
				handleClick={postUserPreferences}
      			hasErrored={null}
      			isFetching={false}
			/>
		);
	
		// Traverse your rendered component with the .find() method to get a reference to the button.
		const button = wrapper.find('.button');
		
		// Use Enzyme's simulate() method to simulate a click on the button. 
		button.simulate('click');
		
		// Write an assertion. You can use the mocked function's methods to make sure it was called once.
		expect(postUserPreferences.mock.calls.length).toBe(1);
	});

...

```

`mount()`

Enyzme's mount rendering provides full DOM rendering functionality for inspecting your components. But, at the end of the day it is just cloning your React component so you can traverse it and make assertions. It is ideal for use cases where you have components that may interact with DOM APIs or you need to test components that are wrapped in higher order components.

Because it is a full DOM render, you need to have a full DOM API to available in the global scope to use `mount()`. If you are using create-react-app, jsdom is already included so you don't have to do anything. If not, you will have to include jsdom yourself, use some other headless browser, or run your tests in the browser.

Note: Unlike `shallow()` or static rendering, full rendering with `mount()` actually mounts the component in the DOM, which means that tests can affect each other if they are all using the same DOM. Keep that in mind while writing your tests and, if necessary, use `.unmount()` or something similar as cleanup.

##### Example

```javascript
// Imports and setup

...

	// In this test, we want to make sure a PreferenceContainer component actually renders the Error component if there is an error prop.
	// Since we need to the Error component to actually be mounted to do this, we need to use mount() instead of shallow().
	it('should render the Error component if the error message is not null', () => {
		const { match, postUserPreferences } = setup();
		const wrapper = mount(
			<PreferenceContainer
				preferences={{}}
				fetchUserPreferences={fetchUserPreferences}
				error={'There was an error'}
        		isFetching={false}
			/>,
		);

		// Since you used mount. Now the Error child component will actually be there. You could make other assertions about it,
		// Like that it's message is in the correct format, etc.
		expect(wrapper.find('Error').length).toBe(1);
	});
```

// todo - Add some more examples of when to use shallow and when to use mount. Show how to test a higher-order component.

#### Snapshot testing

The next type of testing for React applications are snapshot tests. They are useful for making sure that your React components don't change unexpectedly. Snapshot tests can really be used for any Javascript object you want to test.

For example here's a test for some user object: 

```javascript

...

it('will check the matchers and pass', () => {
  // Create a mock object of something that you don’t want to change unexpectedly.
  const user = {
    createdAt: new Date(),
    id: Math.floor(Math.random() * 20),
    name: 'LeBron James',
  };

  // Generate your snapshot and make your assertions.
  // This is saying that you want this user object to always have a createdAt property that’s a Date,
  // And an id that's always a number.
  // This lets the snapshot test pass even if the id is dynamic and will change as you run the tests.
  expect(user).toMatchSnapshot({
    createdAt: expect.any(Date),
    id: expect.any(Number),
  });
});

...

```

Generally, though, you can usually just use snapshot tests when unit testing React components. A typical snapshot test case for an application renders a UI component, takes a "screenshot", then compares it to a reference "image" stored alongside the test. This image is generally a JSON object.

The test will fail if the two images do not match: either the change is unexpected, or the screenshot needs to be updated and saved with the new "screenshot" of the UI component

The key things to remember when writing snapshot tests are:

**Treat snapshots as code**. Commit them. When you update some React component, the snapshot test should fail the first time you run the tests again. Look at the difference between snapshots. See if there is any new functionality that should be tested. Add those tests or if the changes look good to you, commit the new snapshot to git so it’s up to date the next time the component changes.

**Tests should be deterministic**. If you need a prop that's a dynamic date for some component to render, in the test do something like this: Date.now = jest.fn(() => 1482363367071); Now, every time the tests run, Date.now() will return 1482363367071. The snapshot will not need to be updated every time you run the tests just because the date isn't the same as the last time you ran your tests. In a similar way, you can also use Jest’s matchers so if there is some dynamic variable in your component, you can pass predictable values to the toMatchSnapshot() function when you call it.
Let's look at a snapshot example:

```javascript

import React from 'react';

// This package is imported so you can render the component before converting to JSON for comparison.
import renderer from 'react-test-renderer';

describe('Category component’, () => {

// DOM and Smoke Tests

...

// Snapshot Tests
test('has a valid snapshot', () => {
// Get some mock props that are needed to render the component.
const { props } = setup();

// Use the renderer.create() method and pass the component you are snapshot testing with your test props.
const component = renderer.create(<Category {...regionalProps} />);

// Call toJSON() to turn that component into a JSON tree.
const tree = component.toJSON();

// Use Jest’s expect method to make an assertion.
// For snapshot testing, we use the toMatchSnapshot() method to compare the new JSON tree with the snapshot that Jest has saved.
expect(tree).toMatchSnapshot();
});

...

}

```

You can do a lot more with snapshot testing. You can look at the React tutorial on Jest's website for a more complex example.

#### Writing component tests

There are many ways to unit test React components. But I generally like to use the following guidelines:

Write a snapshot test. See Snapshot section above.

Test that the component renders correctly. This is a smoke test. You should have this test as well as the snapshot test. You use ReactDOM’s render() method to do this, which is what your Component uses to render the HTML. It should comfort you to know that no matter what updates your component can render correctly if this test is passing. In summary, when making changes to your application, your smoke test makes sure that the component still renders and the snapshot test makes sure the UI does not change unintentionally.


Test different states of the UI based on props. If your Component has a prop called isFetching that is a boolean, and the HTML will change based on that value, you should pass a testProp for both cases and write an assertion to make sure the HTML is correct.

##### Example

```javascript

...

	it('should have a loading state before the initial data fetch’, () => {
		// Get your test value for isFetching, which will be true,	
    	// And the rest of the props your component needs to render.
	    // Shallow render your component and pass in the props
	    const { isFetching, props } = setup();
	    const wrapper = shallow(<PreferenceContainer
			isFetching={true}
			{…props}
	      />,
	    );

	    // Write an assertion with expect and make sure there is a loading container element present.
	    expect(wrapper.find('.loading-container’).length).toBe(1);
	  });

...

```

Or if your component has child components based on one of its props, test that there are the correct number of child components. Leave testing what's inside of the child components their respective unit tests. So, say you are writing tests for a RegionContainer component, and it has a prop called regions which is an array of strings with region names. And RegionContainer renders a Region component for every region in the array. In the test you could create test props with, say, 3 regions, shallow render the component, passing in your test props. Then write an assertion and verify that the correct number child Region components were rendered with the shallow method.

##### Example

``` javascript

...

	it('should set the selected prop for a Region component to true when in the array of a Category component’s regions prop’, () => {
	    // Setup mock props with a regions array and the selected prop will be true
	    const { props } = setup();

	    // Use mount to create a wrapper of the component you are testing and pass the props.
	    const wrapper = mount(<RegionsDropdownContainer {...props} />);

		// Write an assertion on the test component and make sure that selected is true for one of the child components.
	    expect(wrapper.find({ selected: true }).length).toBe(1);
	  });

...

```

Test each case of every React component method. It could be a functional stateless component or a Javascript class that extends React.Component().  For example, if your component has an `onClick()` method that toggles the elements disabled state, then makes an AJAX call using an action creator function that's passed in as a prop, toggles the disabled state when the request gets a response, and finally displays some HTML on success or some other HTML on error, you would want to test all those scenarios.

##### Example

```javascript

...	

	it('should call clickHandler when the button is clicked’, () => {
		// Mock the user data that you are trying to post,
		// And a stub of the click handler that is passed in as a prop and will be called.
		const { newPreferences, clickHandler } = setup();
		
		// Use mount instead of shallow this time so you can check the state of a child component.
		const wrapper = mount(<PreferenceContainer
			preferences={newPreferences}
			hasErrored={false}
			isSuccess={null}
			isPosting={false}
			handleClick={clickHandler}
		/>);
		
		// Find the element in your rendered component that is supposed to trigger the event handler call and save it.
		const button = wrapper.find('.button');
		
		// Use simulate to simulate a click.
		button.simulate('click');
		
		// Make sure the clickHandler is called once.
		expect(clickHandler.mock.calls.length).toBe(1);
		
		// If you mocked clickHandler to return a success message you can check that a child component was rendered.
		expect(wrapper.find('Success').length).toBe(1);
	});

...

```

// todo - Add more examples and ways of testing components.

### Reducer tests

Reducers are used in Redux to change the state of the store. So the tests will call the reducer functions and pass test data and make sure the new state of the Redux store is correct.

The testing philosophy is similar. Write a test case for each action creator that can dispatch an action to the reducer you are testing. Mock an initial state. Call your reducer and pass it an action with some test data then write assertions to make sure your store’s new state is correct.

#### Example

```javascript

// Import your reducer
import regions from '../../reducers/regions’;

// Import your action types.
import { types } from '../../actions/actionCreators';

/**
 * Setup function to define state and actions for the categories reducer tests
 *
 * @returns {Object} - The data to be used in the categories reducer tests
 */
const setup = () => {
	// Some initial state of your store.
	const initialState = {
		regions: [ 
			{ name: "NYC", selected:  false },
			{ name: "Southern California", selected: false },
		],
	};

	// Some expected state of the store after an action is dispatched to the reducer.
	const expectedState = {
		regions: [
			{ name: "NYC", selected:  false },
			{ name: "Southern California", selected: true },
		],
	};
	
	// Mock your Redux action creator so you can stub what data will be passed to the reducer when it is called
	const actions = {
		[types.UPDATE_REGION_STATE]: {
			type: types.UPDATE_REGION_STATE,
			regions: { name: “NYC”, selected: true},
		},
	};

	return {
		actions,
		initialState,
		expectedState
	};
};

// Create the describe block for the regions reducer.
describe(‘Regions reducer', () => {
	it('should return the regions initial state when there is no action type', () => {
		expect(regions(undefined, {})).toEqual({});
	});
	
	it('should handle a change of selected state for a region’, () => {
		const { actions, initialState, expectedState } = setup();
	
		// Pass the state and action the the reducer call and make sure the reducer updates the store.
		expect(regions(initialState, actions[types.UPDATE_REGION_STATE])).toEqual(expectedState);
	});
});

...

```

### Action creator tests

The last type of tests are the action creator tests. Action creators are functions which return plain objects. They are synchronous, however with Redux Thunk or some other middleware, you can make them asynchronous.

We'll look quickly at testing both types of action creators:

#### Synchronous action creators

As stated above, a basic action creator is synchronous and returns a plain object. So in our tests, we want to test whether the correct action creator was called and also whether the right action was returned.

The steps would be:

1. Import your action and action type.
2. Create some mock data and a mock action you expect to be dispatched.
3. Call the action creator you are testing and write an assertion that it will be the same as your expected action.

##### Example

```javascript

// Import statements
...

// Make sure to import your synchronous action cretors and action type constants.
import { actions, types } from '../actions/actionCreators';

...

const setup = () => {
	
	...

	// Inside your setup function, mock all the actions with test data that the action creators you want to test will be dispatching. 
	const expectedActions = {
		[types.RECEIVE_CATEGORIES]: {
			type: types.RECEIVE_CATEGORIES,
			testCategoryData,
		},
	};

	...
	
	// After all setup stuff return an object with the mock data needed for your tests.
	return {
		testCategoryData,
		expectedActions,
	};
};

...

// Synchronous Action creator tests.
describe('actions', () => {

	...

	it('should dispatch an action to receive categories', () => {
		// Grab the test category data and expected action for the test.
		const { testCategoryData, expectedActions } = setup();

		// Here we call the synchronous action creator we are testing, receiveCategories,
		// And write an assertion that the dispatched action is equal to the expected action given the data we passed to the function call.
		expect(actions.receiveCategories(categories)).toEqual(expectedActions[types.RECEIVE_CATEGORIES]);
	});

	// The rest of the synchronous action creator tests.

	...
});

...

// Async action creator tests

...

```

#### Asynchronous action creators

Async action creators are a little trickier, but still the same basic idea. For discussing async tests, we'll use the Redux Thunk async action creator middleware to do that. When writing async action creator tests, it's best to completely mock the Redux store. You can apply the middleware to a mock store using redux-mock-store. You can also use fetch-mock to mock the HTTP requests or mock window.fetch() so it returns a mock response. This helps make your test deterministic.

Here are the steps to follow to test an async action creator:

1. Import configureMockStore from 'redux-mock-store' so you can create a mock store.
2. Import your async middleware.
3. Import the synchronous actions that are used in your async action creators and the async action creators you want to test.
4. In your setup, stub some data that you can return in the mock response from your async request.
5. Create an array of your middlewares and create your mock store, passing it the array. Then return all these things.
6. Create a mockResponse function with jest.fn() that, when called, takes a status and response and returns a HTTP response object.
7. Mock the browser's window object so we can mock window's fetch() method or use some library like fetch-mock to do it.
8. In the actual test, first call setup() and grab your stubbed response data and mockStore function.
9. Create your mock store and add an initial state.
10. Call and dispatch the async action creator you are testing
11. Chain a then() on to that dispatch call. Inside the then() block is where you will make your assertions.
12. Use the mock store's getActions() method to get an array of all the actions that were dispatched so far.
13. Make assertions against it to make sure the correct number and type of actions were dispatched with the correct data.

##### Example

```javascript

// Import configure mock store to setup the mock store for your tests correctly.
import configureMockStore from 'redux-mock-store';

// Import your async middleware in this case redux-thunk.
import thunk from 'redux-thunk';

// Import the async action creator you are testing plus the actions and action types that your async action creator calls.
import {
  actions,
  types,
  fetchUserPreferences,
} from '../../actions/actionCreators';

/**
 * Setup function for action creator tests
 * @returns {Object} - Defines then returns data to be used in action creator tests
 */
const setup = () => {
	...

	// Stub an expected Redux store "state".
	const testPreferences = {
		'39cke-33-idkd3': {
			subscribed: false,
			fullName: 'Johnny MyGuy',
      		description: 'This is a description of some preferences',
		},
		'dkd121kd922': {
			subscribed: true,
			fullName: 'Devin MyDude',
			description: 'This is a description of some preferences',
		},
	};
	
	// Get the middleware for your store, in this case just your async action creator middleware, redux-thunk.
	const middlewares = [thunk];
	
	// Pass your middlewares to configureMockStore to create your mock redux store.
	const mockStore = configureMockStore(middlewares);

	...
	
	// At the end of your setup function return all the data.
	return {
		testPreferences,
		mockStore,
	};
};

// Create a mock response that will be returned from your Async function.
// In this case, the async function is an Ajax call to fetchUserPreferences. 
const mockResponse = (status, statusText, response) => {
	return new window.Response(response, {
		status,
		statusText,
		headers: {
			'Content-type': 'application/json',
		},
	});
};

// All of the synchronous action creator tests.

...

// Asynchronous action creator tests.
describe('async actions', () => {
	beforeEach(() => {
		// First, we mock window object so we can mock window's async fetch method.
		// We are doing this manually, but you could use a library like 'fetch-mock'
		window.APP = { config: {} };

		// Not used in this example, but if you want to run the expects within a setTimeout() call, a fake timer must be used; This is mocking elapsed time.
		jest.useFakeTimers();
	});

	// We finally get to the actual tests for the 'fetchUserPreferences' async action creator
	it('calls the correct actions when the async request in fetchUserPreferences was successful', () => {
		// First we get our test data from the setup() function.
		const { mockStore, testPreferences } = setup();

		// Then we use the mockStore function we created to create our mock store with an initial state that is empty.
		const store = mockStore({ isFetching: true, preferences: {} });

		// Now we will use jest.fn().mockImplementation() to replace window.fetch with a mock that will return a promise that resolves.
		// It resolves successfully with a 200 status and some stubbed user preferences data that was fetched.
		window.fetch = jest.fn().mockImplementation(() =>
			Promise.resolve(mockResponse(200, null, JSON.stringify(testPreferences)))
		);
		
		// Finally we use the mockStore and call it's dispatch() method.
		// We pass dispatch a call to the async action creator we are testing.
		// We wait for the async action creator promise to resolve and then we make our assertions in a chained then() block.
		store.dispatch(fetchUserPreferences())
			.then(() => {
				// First, use the mockStore's getActions() method to get an array of all actions that were dispatched.
        		const calledActions = store.getActions();

				// Check that after parsing the body as JSON, the correct number of actions were for a successful response.
				expect(calledActions.length).toBe(3);

				// Then that they were actually the correct actions.
				expect(calledActions).toContainEqual({ type: types.REQUESTING_PREFERENCES });
				expect(calledActions).toContainEqual({ type: types.RECEIVING_PREFERENCES, testPreferences });
        		expect(calledActions).toContainEqual({ type: types.RECEIVED_PREFERENCES });
		});
	});

	// This test case makes sure that the correct actions are called when there is a failure
	it('calls the correct actions if the async request in fetchUserPreferences was not successful', () => {
		// First get the mock store function
		const { mockStore } = setup();
	
		// Use it to create a mock store with your initialState
		const store = mockStore({ isFetching: false, preferences: {} });

		// Mock the window.fetch function so it resolves with a 500 error and some error message.
		window.fetch = jest.fn().mockImplementation(() =>
			Promise.resolve(mockResponse(500, null, JSON.stringify({ error: 'Server error' })))
		);

		// Now we call the function we are testing and pass it to the mock store's dispatch.
		// We make our assertions in the then block
		store.dispatch(fetchUserPreferences())
			.then(() => {
				// Check that isFetching prop was set to true before the ajax fetch,
				// And that it dispatches failure action when a 500 error comes back from API call
				// Get all the actions that were called after the dispatched action creator resolves.
				const calledActions = store.getActions();
				
				// Make sure the correct number of actions were dispatched.
				expect(calledActions.length).toBe(2);

				// And that they were the correct actions for a failed request.
				expect(calledActions).toContainEqual({ type: types.REQUESTING_PREFERENCES });
				expect(calledActions).toContainEqual({
					type: types.RECEIVING_PREFERENCES_FAILURE,
					hasErrored: 'There was an error with your request.',
				});
			});
	});
});

...

```

## Unit test file structure

Let's look at an example unit test’s file setup. Let’s say we are testing a React component called Region, which is an HTML element a user can select and deselect, and it updates a list or UI in some other component.

We’d have a top-level describe() block called Region, and that could have some setup code that runs before all tests, maybe setting up some default props that are immutable and used throughout the test. We could also have a sub level describe() block for snapshot tests, so we could have some setup and teardown functionality for those tests specifically.  Finally, we could have one other describe block for DOM tests.

### Example

```javascript

// Import stuff

...

// Setup stuff

...

describe("Region component", () => {
	// Code you don’t mind getting run when the describe blocks are called before the tests.
	// I'm run first before any tests are run.
	console.log('1. Starting region component tests. In Region component describe block. I'm run first before all the tests.');

	beforeAll(() => {
		// I’m run once before all the tests in the Region component describe block.
		console.log('4. In beforeAll() in Region component describe block.')
	});

	beforeEach(() => {
		// 6./10. I’m run before each test in the Region component describe block
		console.log('In beforeEach() in the Region component describe block');
	});

	afterEach(() => {
		// I’m run after each test in the Region component describe block
		console.log('9./14. In afterEach() of Region component describe block.');
	});

	afterAll(() => {
		// I’m run once after all the tests in the Region component describe block.
		console.log('16. In afterAll() of the Region component describe block');
	});

	describe("Snapshot tests", () => {
		// I’m also run before all the tests in this file
		console.log('2. In Snapshot tests describe block.');

		beforeAll(() => {
			// I'm run once before all the tests in the Snapshot tests describe() block.
			console.log('5. Inside the beforeAll() of the Snapshot tests describe block.');
		});

		beforeEach(() => {
			// I'm run before each test in only the Snapshot tests describe block.
			console.log('7. Inside the beforeEach() of the Snapshot tests describe block');
		});

		it("does something", () => {
			// I'm a test and I run after the applicable beforeAll()s and beforeEach()s
			console.log('8. Inside a test in the Snapshot tests describe block.');
	
			...
                });
    	});

	...

	describe("DOM tests", () => {
		beforeEach(() => {
			// I'm run before each test in only the DOM tests describe block
			console.log('11. Inside a test in the DOM tests describe block.');
		});

		afterEach(() => {
			// I'm run after each test in only the DOM tests describe block.
			console.log('13. Inside the afterEach() of the DOM tests describe block');
		});
	
		afterAll(() => {
			// I'm run once after every test in only the DOM tests describe block.
			console.log('15. Inside the afterAll() of the DOM tests describe block');
		});
	
		// All your DOM test it blocks.
		it('does something', () => {
			// I'm an actual test and run after the applicable beforeAll()s and beforeEach()s
			console.log('12. Inside a test in the DOM tests describe block.');
	
			...
		});

		...

		// Even though I'm after ever test in the file. I'm inside a describe block, so I, too, am run before all tests in this file.
		console.log('3. At the end, inside of the DOM tests describe block');
	});
});
```

## Best Practices

### Spies and Mock Functions

When testing, a best practice is to mock the functions that will be called so your tests are deterministic. This is similar to spies in Sinon. In Jest, you use mock functions.

### Snapshot Testing

The minimum snapshot testing your React components should probably be one snapshot per React components.

## Additional Resources

### [Jest website](https://jestjs.io/)
This guide is just some Jest testing best practices, and examples to help you get started writing unit tests for React applications with Jest. You can use Jest for a lot of other things, like testing other JS libraries that go with React, other JS frameworks and libraries, or vanilla JS code.

Helpful topics you can find in these docs:

* Mocking functions (deterministic)
* Using matchers - (deterministic)
* More Examples of testing async code.
* ES6 Class Mocks (useful for all other classes that are not components, reducers and action creators)
* Using with web pack (we do a lot of web pack)
* Bypassing module mocks (sometimes you don’t want to mock one method of a mocked object)
* DOM manipulation (the frontend uses a lot of DOM)
* React Framework guide 
* Testing Redux functionality

On the Redux site, there are a lot more Redux test examples for things like higher-order connected components, etc.

// @todo - Add other great resources and examples for Jest.


# Backend Unit Testing with Mocha/Sinon/Chai

##Introduction

// @todo - Fill this in

## Setup

// @todo - Fill this in

## Running tests

// @todo - Fill this in

## Setting up tests

// @todo - Fill this in

## Organizing Unit Tests

// @todo - Fill this in
## Setup/Teardown methods

`before()` - // @todo - Fill this in

`beforeEach()` - // @todo - Fill this in

`after()` - // @todo - Fill this in

`afterEach()` - // @todo - Fill this in

## Writing tests

// @todo - Fill this in

## Unit test file structure

// @todo - Fill this in

## Best Practices

Best practices for spies, stubs and mocks: https://semaphoreci.com/community/tutorials/best-practices-for-spies-stubs-and-mocks-in-sinon-js

Best practice list: https://medium.com/building-ibotta/excelling-with-sinon-js-be35b974b75e

// @todo - Add more best practices

## Additional Resources

[Sinon website](https://sinonjs.org/) - Has some guides and a lot of great how-to's like how to use with proxyquire, fetch-mock and promises.

[Chai website](https://www.chaijs.com/) - works with any JS framework for node and the browser - assertion library, can be used with lots of plugins

[Sinon-chai website](https://www.chaijs.com/plugins/sinon-chai/) - This is a set of chai methods to be used specifically with Sinon spies.

[Sinon-chai cheatsheat](https://devhints.io/sinon-chai)

// @todo - Add additional resources
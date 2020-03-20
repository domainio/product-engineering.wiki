This doc described conventions how do we write our code

## General

1. Defensive code
2. Efficient
3. Smart

## 3rd Party Component

- Each 3rd party package used in our project wrapped with its own file/component
- it mean that if you insert a new `npm` package to `package.json` then you should wrap it
- place the 3rd-party in the project according to its purpose, for instance: if its an `infra` kind package then should placed inside `./infra` directory

### How to wrap a package?

1. Create a file with a dedicated name for the package -  mostly we name the file on the name of the package. BUT! we avoid branded names. for example: `react-native-firebase` named as `./infra/Cloud.js` because **firebase** is a branded name which could be replaced to **amazon** or else.
2.  

## React-Native Core Components

Each **react-native** core component, as `<Text>, <View>`and even `StyleSheet` wrapped inside the project.

Why? - 2 reasons

1. Prevent breaking changes during **react-native** versions.
For example: 
2. Full ability to customise component behaviour.

### How to wrap React-Native core component?

1. Create a file inside `./src/components/core` give it a name as the React-Native component, example: `./src/components/core/TextInput.js`
2. `import` the component from `react-native` lib, and `export default` it right after.
3. You can add any customisation logic to the component before export it.

## Components

1. Written with **React Hooks - do not use `extends Component`**
2. Locate the component file inside `./src/components` with the additional associated business unit, example: if it's an **Inbox** related component so locate it inside `./src/components/inbox`
3. Component filename and name should be with Capital camel-case, example: `./src/components/inbox/Bubble.js` 

        const Bubble = () => {
        	...
        };
        export default Bubble;

4. Add **Analytics** measurements to all user interactions with the component (press, swipe, open, close, etc...).
5. Component **should not** contain any BL (Business Logic), all data should received processed.
6. 

## Functions

1. **Function** inside a **function** must be written with `const`, DO NOT write a function free without any variable declaration

        // **Right**
        const ParentFunc = () => {
        	**const** childFunc = () => {...}; // child functions should written with `const`
        	...
        };
        
        // **Wrong**
        const ParentFunc = () => {
        	~~childFunc = () => { ... };~~ // no `const` decleration fro child func
        	...
        };

2. Function inside **Service**
    1. Exported function should be written with lower camel-case, example: 

            const fooBar = () => {...}; // exported function
            export default {
            	fooBar
            }; 

    2. Private (**NOT exported**) function will added `dash` **_** prefix, example: 

            const fooBar = () => {...};
            const _doStuff = () => {...}; // not exported function = private function
            export default {
            	fooBar
            };

    3. Better to use **pure functions** 
        1. With **no** side effects - no unexpected extra logic.
        2. Single purpose - if more then 1 so should be split to more.
        3. Deterministic - the function logic should be reliable it behaves the same on all cases.
3. 

## <Text>

1. Condition with `<Text>` must used with **falsy condition**

    // WRONG!!
    render() {
    	const name = "";
    	return (
    		~~{name && <Text>{name}</Text>}~~ // ==> the result is runtinme exception error
    	)
    }
    
    // RIGHT
    render() {
    	const name = "";
    	return (
    		{!!name && <Text>{name}</Text>}
    	)
    }

## Conditions

1. `if` statements
2. Condition with `<Text>` must used with **falsy condition**
3. Do **not** use function parameter as a condition inside the function, because then the flow is not clear what would happen on runtime and also hard to debug and find bugs cause. 

    Example:

        // **Right**
        const whatToDo = (name, age) => {
        	if (age < 13) {
        		return foo(name, age);
        	}
        	return doExtraFoo(name, age);
        };
        
        const doExtraFoo = (name, age) => { // each function fill its purpose
        	return fetchData(name, age);
        };
        
        const foo = (name, age) => { // each function fill its purpose
        	return fetchDataExtra(name, age);
        };
        
        // **Wrong**
        const whatToDo = (name, age) => {
        		return foo(name, age);
        };
        
        const foo = (name, age, doExtra = null) => { // DO NOT use parameter as condition
        	let data = fetchData(name, age);
        	if (doExtra) {
        		const extraData = fetchDataExtra(name, age);
        		data = { ...data, ...extraData };
        	}
        	return data;
        };

4. Condition on a `string` type variable - must use **falsy** condition, otherwise the result would be in unexpected type

        // **Right** - with falsy condition
        (!!'' && true) > result: false
        
        // **Wrong** - without falsy condition
        ('' && true) > result: ""

5. 

## Touchables

In general we use `TouchableNativFeedback` as our **touch** component because it has **native** effect upon other touchables.

IMPORTANT: `TouchableNativeFeedback` afford only 1 root child component, example:

    // **Right**
    <TouchableNativeFeedback>
    	<RootChild> ...	</RootChild>
    </TouchableNativeFeedback>
    
    // **Wrong**
    <TouchableNativeFeedback>
    	<Child1> ...	</Child1>
    	<Child2> ...	</Child2>
    </TouchableNativeFeedback>

## moment.js

- 

## Objects

### enum - the right way

1. DO **NOT** export directly inline object - because its creating new instance each time.
2. DO create a static object and then export it

    // Right
    const MyObj = { 
    	name: 'koko', 
    	age: 13 
    };
    export default MyObj;
    
    
    // **Wrong**
    export default {
    	name: 'koko', 
    	age: 13
    };

## Assets

### Assets Filenames

Image or Svg source files  should be  with underscore

    // WRONG!!
    export Essentials from './amenities/carbonMonoxideDetector.svg';
    // WRONG!!
    export Essentials from './amenities/carbon-monoxide-detector.svg'; 
    
    // RIGHT
    export CarbonMonoxideDetector from './amenities/carbon_monoxide_detector.svg'; 

### Icons

- Icon component **name** should be post-fixed with "**Icon**", i.e: `ContactSupportIcon`
- Icon file-name may remain as it received from Designer

    (because if Designer will change it then it would be easily traced).

    **// RIGHT**
    export ContactSupportIcon from '../assets/contact_support.svg';
    
    **// WRONG!!**
    export ContactSupport from '../assets/contact_support.svg'; // no `icon` post-fix
    export IconContactSupport from '../assets/contact_support.svg'; // `icon` post-fix is before name

### Images

Image component name should be post-fixed with **Img**

example: `<EmptyStateImage>`

    // RIGHT
    render() {
    	const name = "";
    	return (
    		<EmptyStateImg width={240} height={240} />
    	)
    }
    
    // WRONG!!
    renderIcon() {
    	const name = "";
    	return (
    		<EmptyState width={240} height={240} /> // no img postfix to component name
    	)
    }

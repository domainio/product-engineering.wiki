This doc described conventions how do we write our code

## Filenames

Filenames should be with leading Capital letter and Camel-cased, for example: `ReservationDetails.js`

1. Screen file names - to each screen file we add `Screen` postfix, to distinguish between screen to a component, for example: `GuestDetailsScreen.js`
2. Component list file name - 
3. Component list item file name - 
4. 

## Directory names

- Directory names should be with lower case dash separated, for example: `./3rd-parties`
- Screen components directory - a screen file is unique single and placed inside `./screens` directory. But where to place all its additional components? - they would placed inside `./components/[screen-name]`, in that way they would be easy to find and may be re-used. For example: `./components/inbox` contains Inbox components as `MessageInput.js`

## CONSTANTS

1. Single constants - standalone value should written with all Capital and underscore separated, for example: `MAX_HEIGHT = 50;`
2. `enum` constants - should be placed in a dedicated file inside `./constants` directory, its values should be written with Capital letter Camel-cased, for example: 

        const Routes = {
        	Conversation: 'conversation',
        	Settings: 'settings',
        	Profile: 'profile',
          MultiCalendar: 'multi_calendar',
        };

3. Infra global constants - 
4. Value convention is with underscore `multi_calendar`, see an example

## Variable names

1. list
2. list item
3. screens
4.

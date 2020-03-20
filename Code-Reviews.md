This template documents how to review code. Helpful for new and remote employees to get and stay aligned.

1. Read feature doc - understand its meaning, ask for description from the developer.
2. Review Unit-tests - **run** & verify they are answering the plan.
3. Review Automation-tests - **run** & verify they are answering the plan.
4. Review Storybook components
    1. Components are generic enough for re-use in other places.
    2. Components are UX responsive on **both** platforms (iOS/Android).
    3. Components are **not** contains any BL (Business Logic).
    4. Components code standards.
5. Review flow
6. API calls
7. Service actions
    1. Fetched data from Server must be Parsed.
    2. Fallbacks - 
    3. Error handling - must have error handling if any thing 
8. Code review
    1. Defensive code - the code should be **defensive** to know how to deal with edge cases:
        1. Schema errors - missing property, not part of enum list
        2. API call errors - failed, 403, 404, 502, 503
        3. Empty data - null, undefined, NaN, [ ], { }, 0, " ", false
        4. BL corners - in case a business logic goes wrong there must be a fallback.
    2. CONSTANTS
        1. Should be located outside a function it serves.
        2. Single value - should be all in CAPITAL + dash separated: `MY_CONST_VAL`
        3. enum
            1. Should be with First Capital: 
            `const Routes = { Reservation: 'scr_1', Inbox: 'scr_2' ... };`
            2. Should be **created** & **exported** separately
            `const MyEnum = { ... };`

                `export default MyEnum;` 

                **Wrong**: `export default { ... }` because it's creating a new object each time.

        Performance

        renders

        1. Verify there is not wasted renders occurring, use **Chrome Profiler**
        2. Verify use of `useSelector` in case of using data from `redux`
        3. 

        curing

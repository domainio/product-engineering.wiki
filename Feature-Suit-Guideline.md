# Description

Add the feature description

# Requirement list

Break down the requirements to list of ToDo's, for instance:
what changes to be done, 
how to handle data, 
components to add/change


# Diagram (optional)

Include a code flow diagram, and/or components diagram.


# Product questions

Ask all questions that weren't answered in spec doc

**Get all answers before deliver feature to QA**
> Example questions:
> - Q: What is the length limit of the yellow note?
>    - 18 chars
> - What to do if too long?
>    - add ellipses


# POC

If this feature require new packages/technologies, feasibility research, so define a POC stage to fulfil.

# Open Issues

Found any issue which was not taken into consider? - write it down
- Technical boundaries
- Limitations
- Not answered Questions
- Unknowns


# Permissions
Roles and permissions that this feature involved.  

# Animations

Which animations required.


# Offline mode

Data/actions which available in offline mode.  


# Analytics events
Analytics event should be measured (request Product insights).

# Tests
- Automation:   Add 1 happy/ 1 unhappy scenario. 
- Unit tests : Test functionality of functions/services.
- Component test: Snapshot testing.
- API test


# Feature flag
Feature should be detachable easily if needed.
**Important: The best practice feature should be detached by a single line, and not more.**


# Storybook components
Add every new components that you implementing into Storybook.

# Performance
- Monitoring
   - API's - add to Firebase
   - Processes to trace
- Development time
  - Use [why-did-you-render](https://github.com/welldone-software/why-did-you-render)
- Load performance - data size limitations?

# Monitoring (Logger)

Add Logger logs in places that would indicate that your feature is working.  


# Recovery scenario

Think what could break your feature and how to recover it?

# Rollout
What would be the rollout strategy to this feature: expose to everyone or just limited audience

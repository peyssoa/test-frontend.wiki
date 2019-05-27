## Structure
Single file components were used to maintain modularity. The child components can be found in src/components, while the Parent component `App.vue` and `main.js` can be find in the main /src directory

Otherwise, each child component was built to follow this structure:
```
Header(Navigation)

Main
  - Table Filter
    - Search Filter (dropdown component)
    - Search Keywords (input field)
  - Table
    - Table Header
    - Table Body
      - Table Row
        - Collapsable Row (State -> Distract -> Township)
          - State Level (Show by default)
            - District Level (Hide by default, show by clicking the button in state level)
              - Township Level (Hide by default, show by clicking the button in district level)
```



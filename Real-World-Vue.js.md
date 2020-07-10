## 1. Intro to Real World Vue
### Notes
* None noted. Just pure introduction. 

## 2. Vue CLI 3 - Creating our Project
### Notes
* Feels like Ruby on Rails scaffolding but I like it as it standardises baseline structure of the app 
* 1st time I heard of Webpack but it appears to be a deployment tool (ie. distributing optimised/minified codebase). Creation of 'dist' through the app build process 
* 1st time I heard of HMR (Hot Module Replacement) appears real time update to Live
* 1st time as well on Yarn vs NPM 
* I feel Vue CLI is easier to use than Vue UI but I guess Vue UI will come in handy when inspecting some areas of your codebase/plugins/extensions. 

## 3. Optimizing your Editor
### Notes
* Installed Vetur for code syntax highlighting
* Vetur also has 'Snippets', sort of auto-complete. 'scaffold' seems deprecated and replaced by 'vue'. Interestingly scaffold prepares template, script and style in one shot unlike its replacement
* Vetur also has 'Emmet', auto-complete for HTML
* ESLint is installed and edited VS Code user settings accordingly 
* Prettier is installed and edited VS Code user settings accordingly
* 'Copy Relative Path' also comes in handy
* 'Bracket Pair Colorizer' is installed as suggested by Kevin
* 'FiraCode' fonts installed as suggested by Qj
* Also installed 'Night Owl' theme
* Deprecated "vetur.completion.useScaffoldSnippets": false, and replaces by <br/>
"vetur.completion.scaffoldSnippetSources": {  <br/>
  "workspace": "",<br/>
  "user": "",<br/>
  "vetur": ""<br/>
},<br/>


## 4. Vue Router Basics
### Notes
* SSR (Serve- Side Routing) / CSR (Client-Side Routing)
* Vue Router is best used in SPA
* Views folders contain ‘components’
* If using Vue Router, it is best practice to put components in /src/views/ and  Modular/reusable components in /src/components/.
* Benefit of only doing changes for Routes names in one place (ie./src/router/index.js)
* Talked about Redirect path but using Alias is better
![Capture](https://user-images.githubusercontent.com/7553347/86128133-522b2f00-bb24-11ea-88ef-f9c24fc2fb4c.PNG)


## 5. Dynamic Routing & History Mode 
### Notes
* Using props: true sends $route.params into our components as props
* mode: 'history' in production, it appears extra configuration is required always server index.html and as such, HTTP 404 except may need to be manually handled
![image](https://user-images.githubusercontent.com/7553347/86499791-65622700-bdd0-11ea-87db-54f2a7d52ee3.png)


## 6. Single File Vue Components
### Notes
* Anatomy of a single file component (Template/Script/Style)
* Nested Components (Locally registering another component as a child component)
* Discussed Global and Scoped Styles <br/>
_Shared by Kevin: [Best Practices for Writing Vue Apps - Component Naming and Organization](https://medium.com/swlh/best-practices-for-writing-vue-apps-component-naming-and-organization-6c1593a251a0)_
![26](https://user-images.githubusercontent.com/7553347/86587544-277e2200-bfcd-11ea-9242-632869827974.png)


## 7. Global Components
### Notes
* Why and When to use Global Components
* Automatic Global Registration of Base Components
![Capture](https://user-images.githubusercontent.com/7553347/86783887-34ba1000-c0a4-11ea-92e4-253647bd0d88.PNG)


## 8. Slots
### Notes
* Slots appear to fall under DRY (Don't Repeat Yourself) principle
* Using slots for dynamic template code
* Setting default slot content 
* Using multiple named slots
![image](https://user-images.githubusercontent.com/7553347/87148942-af786a80-c2f2-11ea-976a-6bd56ebe4da2.png)

## 9. API Calls with Axios
### Notes
* Axios calls are run asynchronously (ie. does not wait for API response). Sort of send-and-forget. I wonder if the response gets delayed or encountered exception along the way. 
* I like how Creating an API test stub using json-server. Pretty handy.
* API calls are made at 'Created' instance life cycle hook of the component life cycle. I have yet to read more on this one.
* EventService.js centralised all API calls
![image](https://user-images.githubusercontent.com/7553347/87211410-b3d96d80-c35c-11ea-919b-260787f241f2.png)

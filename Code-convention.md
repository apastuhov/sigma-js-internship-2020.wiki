* Use Eslint
* Use Prettier 
* Use PascalCase for filenames  
    PostsList.jsx
* Use Enums for status code
   
* Alligments 
<Foo
  superLongParam="bar"
  anotherSuperLongParam="baz"
/>


* Use double quotes (") for JSX attributes, but single quotes (') for all other JS.
<Foo bar="bar" />  

<Foo style={{ left: '20px' }} />

* Space in tags
<Foo />

* CamelCase for props,functions and variables
<Foo
  userName="hello"
  phoneNumber={12345678}
/>
function functionName(){}
let variableName = ""

* Must be filled alt in images
<... src="test.jpg" alt="Test" />

* {todos.map((todo, id) =>
  <Todo
    {...todo}
    key={todo.id}
  />
)}

* Always self-close tags that have no children
<Foo variant="stuff" />  

* Use tabs not spaces
    
* For CSS className use kebab-case
className = "class_name"

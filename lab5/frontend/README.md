# Creating a react Sample App
- run the command npm create vite@latest
- change the title of the index.html, the whole page resets
- inside the main.jsx->createRoot(document.getElementById('root')).render(   
    <App />
)

# React Components

1. js function that must return html contents
2. file must be saved with .jsx
3. filename must start with capital letter eg. App,
Book, User, Product, ProductList
4. component must be render as html tags 
eg <App/> </Book>, <User/> <Product/> <ProductList/>
5. must be closed during rendering

## Hooks 
UseState- it will return two state 
1. variable
2. function
The function can be used to update the variable value.
It is a function that is available in react and it takes default value of variable.

## useState()
It is a function of react package that will manage page state.State means update on page(html) of any thing like button click, validation error, variable value change etc.
It returns two things-
- A variable 
- A function 
example -
 `const[isLogin,setLogin]=useState(false);`

`const [count,setCount]=useState(0)`

`const[products,setProducts]=useState([])`
`const[error,setError]=useState;`
`const[loading,setLoading]=useState(false)`

- app->productList->product

## useEffect
It is a function in react package that will automatically execute some codes after page load. It also contains a dependency array that will tell how many times use effect will execute, if it is blank then it executes only once 
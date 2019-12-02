In a typical React application, data is passed top-down (parent to child) via props, but this can be cumbersome for certain types of props (e.g. locale preference, UI theme) that are required by many components within an application. Context provides a way to share values like these between components without having to explicitly pass a prop through every level of the tree.

When to Use Context
Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language. For example, in the code below we manually thread through a “theme” prop in order to style the Button component:

     class App extends React.Component {
       render() {
         return <Toolbar theme="dark" />;
       }
     }

     function Toolbar(props) {
       // The Toolbar component must take an extra "theme" prop
       // and pass it to the ThemedButton. This can become painful
       // if every single button in the app needs to know the theme
       // because it would have to be passed through all components.
       return (
         <div>
           <ThemedButton theme={props.theme} />
         </div>
       );
     }

     class ThemedButton extends React.Component {
       render() {
         return <Button theme={this.props.theme} />;
       }
     }
Using context, we can avoid passing props through intermediate elements:

// Context lets us pass a value deep into the component tree
// without explicitly threading it through every component.
// Create a context for the current theme (with "light" as the default).
     const ThemeContext = React.createContext('light');

     class App extends React.Component {
       render() {
    // Use a Provider to pass the current theme to the tree below.
    // Any component can read it, no matter how deep it is.
    // In this example, we're passing "dark" as the current value.
         return (
           <ThemeContext.Provider value="dark">
             <Toolbar />
           </ThemeContext.Provider>
         );
       }
     }

// A component in the middle doesn't have to
// pass the theme down explicitly anymore.
     function Toolbar(props) {
       return (
         <div>
           <ThemedButton />
         </div>
       );
     }

     class ThemedButton extends React.Component {
  // Assign a contextType to read the current theme context.
  // React will find the closest theme Provider above and use its value.
  // In this example, the current theme is "dark".
       static contextType = ThemeContext;
       render() {
         return <Button theme={this.context} />;
       }
     }

Before You Use Context
Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparingly because it makes component reuse more difficult.

If you only want to avoid passing some props through many levels, component composition is often a simpler solution than context.

For example, consider a Page component that passes a user and avatarSize prop several levels down so that deeply nested Link and Avatar components can read it:

<Page user={user} avatarSize={avatarSize} />
// ... which renders ...
<PageLayout user={user} avatarSize={avatarSize} />
// ... which renders ...
<NavigationBar user={user} avatarSize={avatarSize} />
// ... which renders ...
<Link href={user.permalink}>
  <Avatar user={user} size={avatarSize} />
</Link>
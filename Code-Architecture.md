## Creating Components

### 1. Naming Conventions

Component Names: Use PascalCase for component names (including their file name). Each word starts with an uppercase letter.

```tsx
// Correct
const MyComponent = () => { ... };

// Incorrect
const myComponent = () => { ... };
```

The exception to this is nextJS files such as `layout.tsx` and `page.tsx` etc which are required to be formatted like that to be read correctly.

### 2. Exporting components (export default vs just export)

**Export default**

Use `export default` when it is a section or page. Or when you know you're only going to be exporting one thing from that file e.g

```tsx
import React from 'react';

const test = () => {
  return <section className="h-screen w-full">pog</section>;
};

export default test;
```

This was generated from using `RAFCE` from the react snippet plugin.

**Export**

Use `export` when making components or a file that will contain multiple exports like a data file or const file e.g.

```tsx
import React from 'react';

export const testcomponent = () => {
  return <div>pog</div>;
};

export const testcomponent2 = () => {
  return <div>wow</div>;
};

export const testcomponent3 = () => {
  return <div>hello</div>;
};
```

This was generated from using `RAFC` from the react snippet plugin.

### 3. File Structure

Check [file structure](./STRUCTURE.md)

### 4. Git Practicies

After developing please check out our [Git Practicies!](./GIT.md)

# Questions

If you have any further questions feel free to ping Anton for technical questions or Tony for non-technical questions!
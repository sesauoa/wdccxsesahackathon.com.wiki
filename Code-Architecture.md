

# **Code Architecture**

This document outlines the best practices and conventions for building and maintaining the codebase for the **WDCC x SESA Hackathon Website**. Adhering to these standards ensures a consistent, maintainable, and scalable project.


## **Creating Components**

### **Naming Conventions**
- **Component Names:** Use PascalCase for component names and their corresponding file names.  
  Each word starts with an uppercase letter.

  ```tsx
  // Correct
  const MyComponent = () => { ... };

  // Incorrect
  const myComponent = () => { ... };
  ```

- **Next.js Exceptions:** Files such as `layout.tsx`, `page.tsx`, and others required by Next.js should follow Next.js conventions (lowercase filenames).

---

### **Exporting Components**
#### **Export Default**
Use `export default` when:
- The file represents a section or page.
- Only one entity (e.g., a single component) is being exported.

```tsx
import React from 'react';

const Test = () => {
  return <section className="h-screen w-full">Example</section>;
};

export default Test;
```

> This format is typically generated using the `RAFCE` snippet from the React Snippet Plugin.

#### **Named Export**
Use `export` for:
- Utility files containing multiple exports.
- Components that are meant to be imported alongside other exports.

```tsx
import React from 'react';

export const TestComponent = () => {
  return <div>Example 1</div>;
};

export const TestComponent2 = () => {
  return <div>Example 2</div>;
};

export const TestComponent3 = () => {
  return <div>Example 3</div>;
};
```

> This format is typically generated using the `RAFC` snippet from the React Snippet Plugin.

---

## **File Structure**

Refer to the [[File Structure|File-Structure]] for an overview of the directory organization, including where to place components, assets, and utilities.

---

## **Styling**

### **DaisyUI**
- Use DaisyUI components wherever possible to maintain design consistency and reduce custom CSS.
### **Reusable Components with CLSX & Tailwind merge**
- This section outlines how we can make reusable components & how we overcome not being able to make custom instances of components. An example is given down below.

- In the components/typography.ts file, we define reusable components for common typography elements such as H1, H2, and P. A frequent challenge with reusable components is the need to customize or override styles for specific instances without modifying every instance of that component.

- For example, you might want to add a bottom margin to one instance of an H2 while keeping other H2 components unchanged. Traditionally, this would require creating a unique component for that specific use case, leading to redundancy and clutter.

- To address this, we leverage the power of CLSX and Tailwind Merge. These tools allow us to dynamically merge and override Tailwind CSS classes, enabling customization of individual instances while retaining the benefits of reusable components. This approach ensures flexibility, scalability, and cleaner code.

```tsx
import React from 'react';
import { cn } from '@/lib/clsx';

interface TypograpgyProps {
  children: React.ReactNode;
  className?: string;
}

export const H1: React.FC<TypograpgyProps> = ({ children, className }) => {
  return <div className={cn('text-5xl font-bold', className)}>{children}</div>;
};

export const H2: React.FC<TypograpgyProps> = ({ children, className }) => {
  return <div className={cn('text-4xl font-bold', className)}>{children}</div>;
};

export const H3: React.FC<TypograpgyProps> = ({ children, className }) => {
  return <div className={cn('text-3xl font-bold', className)}>{children}</div>;
};

//feel free to add more common styles here. - Anton

```

We are using CSLX & Tailwind merge to allow usto overwrite / merge new classes onto these components as shown below.

```tsx
<H2 className="mb-4">
        {place} - {teamName}
</H2>
```
This will inherit the H2 classes as well as applying mb-4 without affecting every H2.


## **Animations**

Use **Framer Motion** for animations:
- Define animations in the component where they're used for clarity.
- Reuse animation variants for consistency across the website.

```tsx
import { motion } from 'framer-motion';

const TestComponent = () => {
  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      transition={{ duration: 0.5 }}
    >
      Animated Component
    </motion.div>
  );
};
```

Docs found [[Here|https://motion.dev/docs]]


## **Data**

Since we do not have a backend, all of our data will be stored in the data directory. It's good practice to abstract hardcoded text into an exported const located in separate type script file as it allows us to easily edit the text & allows for easier backend integration later if we do decide to add some sort of CMS. 

## **Git Practices**

Before pushing your code, ensure that:
- Branching and commit messages follow the [[Git-Workflows|Git-Workflows]].
- Changes are formatted with Prettier (`pnpm format`).
- Pull requests include clear descriptions and relevant reviewers.



## **TypeScript**

- Always type your props and state.
- Use interfaces for defining props and shared types.

```tsx
interface TestProps {
  title: string;
}

const TestComponent: React.FC<TestProps> = ({ title }) => {
  return <h1>{title}</h1>;
};
```



## **Questions**

For technical questions, contact **Anton**.  
For non-technical queries, reach out to **Tony**.  


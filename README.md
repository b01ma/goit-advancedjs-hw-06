# TypeScript Advanced Homework - Module 6

## 📋 Project Description

This project is a comprehensive TypeScript homework assignment focused on mastering **basic types** and **generics**. It demonstrates practical implementation of TypeScript's type system, from fundamental concepts to advanced generic programming patterns.

## 🎯 Learning Objectives

The main goal of this assignment is to strengthen skills in working with TypeScript's type system, including:

- **Basic Types**: `number`, `string`, `boolean`, `null`, `undefined`, `unknown`, `any`
- **Advanced Types**: Tuples, Enums, Union types, Literal types
- **Generic Programming**: Type constraints, utility types, and reusable components
- **Type Safety**: Ensuring data integrity and code quality through proper typing

## 🏗️ Project Structure

```
src/
├── baseTypes/          # Basic TypeScript concepts (9 tasks)
│   ├── 1.ts           # Variable type annotations
│   ├── 2.ts           # Any type usage
│   ├── 3.ts           # Unknown type and type assertions
│   ├── 4.ts           # Tuple types
│   ├── 5.ts           # Union and literal types
│   ├── 6.ts           # Function parameter and return types
│   ├── 7.ts           # Enums and enum-based functions
│   ├── 8.ts           # Custom union types
│   └── 9.ts           # Interface creation for objects
└── generic/            # Generic programming concepts (8 tasks)
    ├── 1.ts           # Generic promises
    ├── 2.ts           # Pick utility type with generics
    ├── 3.ts           # Generic function constraints
    ├── 4.ts           # Generic classes and interfaces
    ├── 5.ts           # Generic interfaces
    ├── 6.ts           # Partial utility type
    ├── 7.ts           # Record utility type
    └── 8.ts           # Omit utility type
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/b01ma/goit-advancedjs-hw-06.git
   cd goit-advancedjs-hw-06
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Running Type Checks

To verify that all TypeScript code is properly typed and error-free:

```bash
npx tsc --noEmit
```

## 📚 Task Categories

### Part 1: Basic Types (`/src/baseTypes/`)

1. **Variable Type Annotations** - Converting JavaScript variables to TypeScript with explicit types
2. **Flexible Typing** - Using `any` type for dynamic content
3. **Type Safety with Unknown** - Handling `unknown` types with type assertions
4. **Tuple Types** - Ensuring array element types and positions
5. **Union & Literal Types** - Creating flexible yet constrained type definitions
6. **Function Signatures** - Typing function parameters and return values
7. **Enums & Enum Functions** - Creating and using enumerated values
8. **Custom Union Types** - Building reusable type definitions
9. **Object Interfaces** - Defining object structures with optional properties

### Part 2: Generic Programming (`/src/generic/`)

1. **Generic Promises** - Typing asynchronous operations with generics
2. **Pick Utility Type** - Selecting specific properties from existing types
3. **Generic Constraints** - Creating flexible yet safe generic functions
4. **Generic Classes** - Building reusable component architectures
5. **Generic Interfaces** - Creating flexible data structures
6. **Partial Types** - Working with optional object properties
7. **Record Types** - Mapping keys to values with type safety
8. **Omit Types** - Excluding specific properties from types

## 🛠️ Technologies Used

- **TypeScript 5.1.5** - Main programming language
- **Node.js** - Runtime environment
- **npm** - Package management

## 🎓 Key TypeScript Concepts Demonstrated

### Type Safety Features
- Explicit type annotations
- Type inference
- Type assertions (`as` keyword)
- Type guards and narrowing

### Advanced Type System
- Generic programming with constraints
- Utility types (`Pick`, `Partial`, `Record`, `Omit`)
- Union and intersection types
- Mapped types and conditional types

### Object-Oriented Programming
- Interfaces and type definitions
- Generic classes and inheritance
- Enum types and string literals

## 📖 Learning Outcomes

After completing this project, you will have practical experience with:

- ✅ Converting JavaScript code to TypeScript with proper typing
- ✅ Creating type-safe functions and data structures
- ✅ Using TypeScript's built-in utility types effectively
- ✅ Implementing generic programming patterns
- ✅ Building maintainable and scalable TypeScript applications

## 🤝 Contributing

This is an educational project. Feel free to:
- Review the code for learning purposes
- Suggest improvements or alternative solutions
- Use as a reference for similar TypeScript assignments

## 📝 License

This project is created for educational purposes as part of the GoIT Advanced JavaScript course.

## 📞 Contact

**Author**: [b01ma](https://github.com/b01ma)  
**Course**: GoIT Advanced JavaScript - Module 6  
**Topic**: TypeScript Basic Types and Generics
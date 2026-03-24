# Agent Guidelines for Strategic Board Game

## Project Overview

This is a React 19 + TypeScript web application built with esbuild. It's a single-player strategy board game with a pannable viewport on a 20x51 board.

## Build, Lint, and Test Commands

### Installation
```bash
npm install
```

### Development
```bash
npm run start
```
Starts esbuild in watch mode with live serve. Open http://localhost:8000 to view.

### Production Build
```bash
npm run build
```
Creates minified bundle to `dist/main.js`.

### Testing
- **No test framework is currently configured.** If adding tests, use:
  - Vitest for unit testing (works well with esbuild/TypeScript)
  - Run single test: `npx vitest run --reporter=verbose --testNamePattern="test name"`

### Linting
- No ESLint is configured. Consider adding ESLint + Prettier for larger changes.

## Code Style Guidelines

### General Principles
- Use TypeScript for all new code
- Prefer functional components with hooks over class components
- Keep components small and focused on a single responsibility

### TypeScript Conventions

#### Types
- Use explicit return types for exported functions
- Use `React.FC<Props>` for functional components with typed props
- Use tuple types for coordinates/positions: `[number, number]`
- Use array notation for board state: `boolean[][]` for 2D arrays
- Example:
  ```typescript
  type Position = [number, number];
  const selectedPiece: Position | null = null;
  const board: boolean[][] = [];
  ```

#### Type Annotations
- Always type function parameters
- Use `interface` for component props and complex objects
- Example:
  ```typescript
  interface GameBoardProps {
    initialBoard?: boolean[][];
    onWin?: () => void;
  }
  const GameBoard: React.FC<GameBoardProps> = ({ initialBoard, onWin }) => { ... }
  ```

### Import Order
1. React imports first (for JSX)
2. Third-party library imports
3. Relative imports from the project

```typescript
import React, { useState, useEffect, useRef } from 'react';
import SomeLibrary from 'some-library';
import GameBoard from './components/GameBoard';
import { ROWS, COLS } from './constants';
```

### Naming Conventions
- **Components**: PascalCase (e.g., `GameBoard`, `App`)
- **Variables/functions**: camelCase (e.g., `handleCellClick`, `createInitialBoard`)
- **Constants**: PascalCase for exported constants, SCREAMING_SNAKE_CASE for config values
- **Files**: camelCase for `.ts/.tsx` files, PascalCase for components (e.g., `GameBoard.tsx`)
- **CSS Classes**: kebab-case (Tailwind classes use this)

### React Patterns

#### State Management
- Use `useState` for component-local state
- Use `useRef` for mutable values that don't trigger re-renders
- Use `useEffect` for side effects with proper cleanup
- Example:
  ```typescript
  const notificationTimeoutRef = useRef<number | null>(null);
  
  useEffect(() => {
    if (notificationMessage) {
      notificationTimeoutRef.current = window.setTimeout(() => {
        setNotificationMessage(null);
      }, 4000);
    }
    return () => {
      if (notificationTimeoutRef.current) {
        clearTimeout(notificationTimeoutRef.current);
      }
    };
  }, [notificationMessage]);
  ```

#### Event Handlers
- Prefix event handlers with `handle`: `handleClick`, `handleSubmit`
- Use inline arrow functions for simple clicks or pass the handler directly

#### Conditional Rendering
- Use short-circuit for simple conditions: `{condition && <Component />}`
- Use ternary for conditional with else: `{condition ? <A /> : <B />}`

### Error Handling
- Use `throw new Error()` for fatal initialization errors
- Handle null/undefined with early returns or optional chaining
- Example:
  ```typescript
  const rootElement = document.getElementById('root');
  if (!rootElement) {
    throw new Error("Could not find root element to mount to");
  }
  ```

### CSS/Styling
- This project uses Tailwind CSS classes directly in JSX
- Use responsive prefixes: `sm:`, `md:`, `lg:`
- Use utility classes for common styles
- Example:
  ```tsx
  <div className="flex flex-col items-center justify-center min-h-screen bg-gray-900 text-white p-4 sm:p-6 md:p-8">
  ```

### File Organization
- Entry point: `index.tsx`
- Main app component: `app.tsx`
- Reusable components: `components/` directory
- Constants: `constants.ts`
- Keep related logic together

### Accessibility
- Use `aria-label` for icon-only buttons
- Use `role` and `aria-live` for notifications
- Use semantic HTML elements (`main`, `button`, `div`)
- Example:
  ```tsx
  <button
    onClick={handleUndo}
    aria-label="Undo last move"
  >
    Undo
  </button>
  <div role="alert" aria-live="assertive">Notification</div>
  ```

### Best Practices
1. Always clean up side effects in `useEffect` return
2. Use `useCallback` for event handlers passed to child components if needed
3. Avoid inline object creation in render (define outside or use useMemo)
4. Use TypeScript strict mode
5. Prefer `const` over `let`
6. Use meaningful variable names
7. Add comments for complex logic (but prefer self-documenting code)

### Adding Dependencies
- Check `package.json` before adding new dependencies
- Use minimal dependencies to keep bundle small
- This project uses React 19 and esbuild only

### Git Conventions
- Commit messages should be clear and descriptive
- No pre-commit hooks are configured
- Follow conventional commits if adding hooks later

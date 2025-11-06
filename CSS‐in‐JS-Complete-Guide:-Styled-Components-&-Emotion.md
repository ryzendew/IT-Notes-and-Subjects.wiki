# CSS-in-JS Complete Guide: Styled Components & Emotion

## Table of Contents
- [Introduction to CSS-in-JS](#introduction-to-css-in-js)
- [Styled Components](#styled-components)
  - [Core Concepts](#styled-components-core-concepts)
  - [Basic Usage](#styled-components-basic-usage)
  - [Advanced Patterns](#styled-components-advanced-patterns)
  - [Theming](#styled-components-theming)
  - [Best Practices](#styled-components-best-practices)
- [Emotion](#emotion)
  - [Core Concepts](#emotion-core-concepts)
  - [Basic Usage](#emotion-basic-usage)
  - [Advanced Patterns](#emotion-advanced-patterns)
  - [Theming](#emotion-theming)
  - [Best Practices](#emotion-best-practices)
- [Comparison & Migration](#comparison--migration)
- [Performance Optimization](#performance-optimization)
- [Testing & Debugging](#testing--debugging)
- [Real-World Examples](#real-world-examples)

## Introduction to CSS-in-JS

### What is CSS-in-JS?
CSS-in-JS is a styling approach where CSS is written using JavaScript instead of traditional CSS files. It allows for scoped styles, dynamic styling, and better component encapsulation.

### Why CSS-in-JS?
- **Scoped Styles**: No more class name conflicts
- **Dynamic Styling**: Props-based styling and themes
- **Better Developer Experience**: Auto-prefixing, dead code elimination
- **Type Safety**: TypeScript support
- **Component Co-location**: Styles live with components

### Popular CSS-in-JS Libraries
1. **Styled Components** - Most popular, component-focused
2. **Emotion** - High performance, flexible API
3. **Styled System** - Design system utilities
4. **Theme UI** - Theme-based styling

## Styled Components

### Core Concepts

#### Installation
```bash
# npm
npm install styled-components

# yarn
yarn add styled-components

# TypeScript types
npm install @types/styled-components
```

#### Basic Setup
```javascript
// App.js
import React from 'react';
import styled from 'styled-components';

// Basic styled component
const Button = styled.button`
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s ease;

  &:hover {
    background: #2980b9;
  }
`;

function App() {
  return (
    <div>
      <Button>Click Me</Button>
    </div>
  );
}

export default App;
```

### Basic Usage

#### Creating Styled Components
```javascript
import styled from 'styled-components';

// Basic elements
const Container = styled.div`
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
`;

const Title = styled.h1`
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 1rem;
  text-align: center;
`;

const Paragraph = styled.p`
  font-size: 1.125rem;
  line-height: 1.6;
  color: #7f8c8d;
  margin-bottom: 1rem;
`;

// Extending components
const PrimaryButton = styled.button`
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
`;

const SecondaryButton = styled(PrimaryButton)`
  background: transparent;
  color: #3498db;
  border: 2px solid #3498db;

  &:hover {
    background: #3498db;
    color: white;
  }
`;

// Component usage
function MyComponent() {
  return (
    <Container>
      <Title>Welcome to Styled Components</Title>
      <Paragraph>
        This is a paragraph styled with styled-components.
      </Paragraph>
      <PrimaryButton>Primary</PrimaryButton>
      <SecondaryButton>Secondary</SecondaryButton>
    </Container>
  );
}
```

#### Props-Based Styling
```javascript
import styled from 'styled-components';

// Dynamic styling with props
const Button = styled.button`
  background: ${props => {
    if (props.variant === 'primary') return '#3498db';
    if (props.variant === 'secondary') return '#2ecc71';
    if (props.variant === 'danger') return '#e74c3c';
    return '#95a5a6';
  }};
  color: white;
  padding: ${props => props.size === 'large' ? '16px 32px' : '12px 24px'};
  border: none;
  border-radius: 6px;
  font-size: ${props => props.size === 'large' ? '18px' : '16px'};
  cursor: pointer;
  opacity: ${props => props.disabled ? 0.6 : 1};
  pointer-events: ${props => props.disabled ? 'none' : 'auto'};
  transition: all 0.3s ease;

  &:hover {
    transform: ${props => props.disabled ? 'none' : 'translateY(-2px)'};
    box-shadow: ${props => props.disabled ? 'none' : '0 4px 12px rgba(0,0,0,0.15)'};
  }
`;

// Default props
Button.defaultProps = {
  variant: 'primary',
  size: 'medium',
  disabled: false
};

// Usage
function ButtonGroup() {
  return (
    <div>
      <Button>Default</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="danger" size="large">Large Danger</Button>
      <Button disabled>Disabled</Button>
    </div>
  );
}
```

### Advanced Patterns

#### Theming System
```javascript
// theme.js
export const theme = {
  colors: {
    primary: '#3498db',
    secondary: '#2ecc71',
    danger: '#e74c3c',
    warning: '#f39c12',
    dark: '#2c3e50',
    light: '#ecf0f1',
    gray: {
      100: '#f8f9fa',
      200: '#e9ecef',
      300: '#dee2e6',
      400: '#ced4da',
      500: '#adb5bd',
      600: '#6c757d',
      700: '#495057',
      800: '#343a40',
      900: '#212529'
    }
  },
  spacing: {
    xs: '0.25rem',
    sm: '0.5rem',
    md: '1rem',
    lg: '1.5rem',
    xl: '2rem',
    xxl: '3rem'
  },
  breakpoints: {
    mobile: '576px',
    tablet: '768px',
    desktop: '992px',
    large: '1200px'
  },
  typography: {
    fontSizes: {
      small: '0.875rem',
      base: '1rem',
      large: '1.125rem',
      xl: '1.25rem',
      xxl: '1.5rem',
      xxxl: '2rem'
    },
    fontWeights: {
      light: 300,
      normal: 400,
      medium: 500,
      semibold: 600,
      bold: 700
    }
  },
  shadows: {
    sm: '0 1px 3px rgba(0,0,0,0.12)',
    md: '0 4px 6px rgba(0,0,0,0.1)',
    lg: '0 10px 15px rgba(0,0,0,0.1)',
    xl: '0 20px 25px rgba(0,0,0,0.1)'
  },
  borderRadius: {
    sm: '4px',
    md: '6px',
    lg: '8px',
    xl: '12px',
    full: '50%'
  }
};

// App.js
import React from 'react';
import { ThemeProvider } from 'styled-components';
import { theme } from './theme';

function App() {
  return (
    <ThemeProvider theme={theme}>
      <YourApp />
    </ThemeProvider>
  );
}
```

#### Themed Components
```javascript
import styled from 'styled-components';

// Using theme in components
const Button = styled.button`
  background: ${props => props.theme.colors.primary};
  color: white;
  padding: ${props => props.theme.spacing.md} ${props => props.theme.spacing.lg};
  border: none;
  border-radius: ${props => props.theme.borderRadius.md};
  font-size: ${props => props.theme.typography.fontSizes.base};
  font-weight: ${props => props.theme.typography.fontWeights.semibold};
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: ${props => props.theme.shadows.sm};

  &:hover {
    background: ${props => props.theme.colors.dark};
    box-shadow: ${props => props.theme.shadows.md};
    transform: translateY(-1px);
  }

  &:active {
    transform: translateY(0);
  }

  // Variant styles
  ${props => props.variant === 'secondary' && `
    background: transparent;
    color: ${props.theme.colors.primary};
    border: 2px solid ${props.theme.colors.primary};

    &:hover {
      background: ${props.theme.colors.primary};
      color: white;
    }
  `}

  ${props => props.variant === 'danger' && `
    background: ${props.theme.colors.danger};
    
    &:hover {
      background: #c0392b;
    }
  `}

  // Size variants
  ${props => props.size === 'small' && `
    padding: ${props.theme.spacing.sm} ${props.theme.spacing.md};
    font-size: ${props.theme.typography.fontSizes.small};
  `}

  ${props => props.size === 'large' && `
    padding: ${props.theme.spacing.lg} ${props.theme.spacing.xl};
    font-size: ${props.theme.typography.fontSizes.large};
  `}

  // Disabled state
  ${props => props.disabled && `
    opacity: 0.6;
    cursor: not-allowed;
    pointer-events: none;
    
    &:hover {
      transform: none;
      box-shadow: ${props.theme.shadows.sm};
    }
  `}
`;

// Card component with theme
const Card = styled.div`
  background: white;
  border-radius: ${props => props.theme.borderRadius.lg};
  box-shadow: ${props => props.theme.shadows.md};
  padding: ${props => props.theme.spacing.xl};
  border: 1px solid ${props => props.theme.colors.gray[200]};
  transition: all 0.3s ease;

  &:hover {
    box-shadow: ${props => props.theme.shadows.lg};
    transform: translateY(-2px);
  }

  ${props => props.elevated && `
    box-shadow: ${props.theme.shadows.xl};
    
    &:hover {
      box-shadow: 0 25px 50px rgba(0,0,0,0.15);
    }
  `}
`;

const CardHeader = styled.div`
  padding-bottom: ${props => props.theme.spacing.md};
  border-bottom: 1px solid ${props => props.theme.colors.gray[200]};
  margin-bottom: ${props => props.theme.spacing.md};
`;

const CardTitle = styled.h3`
  font-size: ${props => props.theme.typography.fontSizes.xl};
  color: ${props => props.theme.colors.dark};
  margin: 0;
  font-weight: ${props => props.theme.typography.fontWeights.semibold};
`;

const CardContent = styled.div`
  color: ${props => props.theme.colors.gray[700]};
  line-height: 1.6;
`;

// Usage
function ProductCard({ product, elevated }) {
  return (
    <Card elevated={elevated}>
      <CardHeader>
        <CardTitle>{product.name}</CardTitle>
      </CardHeader>
      <CardContent>
        <p>{product.description}</p>
        <Button variant="primary" size="large">
          Buy Now - ${product.price}
        </Button>
      </CardContent>
    </Card>
  );
}
```

#### Advanced Component Patterns
```javascript
import styled, { css, keyframes } from 'styled-components';

// Keyframes for animations
const fadeIn = keyframes`
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
`;

const pulse = keyframes`
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
`;

// Reusable mixins
const flexCenter = css`
  display: flex;
  justify-content: center;
  align-items: center;
`;

const textEllipsis = css`
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
`;

// Complex component with animations and mixins
const Modal = styled.div`
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  ${flexCenter}
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000;
  animation: ${fadeIn} 0.3s ease-out;
`;

const ModalContent = styled.div`
  background: white;
  border-radius: ${props => props.theme.borderRadius.lg};
  padding: ${props => props.theme.spacing.xl};
  max-width: 500px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: ${props => props.theme.shadows.xl};
  animation: ${fadeIn} 0.3s ease-out 0.1s both;
`;

// Loading spinner component
const Spinner = styled.div`
  width: ${props => props.size || '40px'};
  height: ${props => props.size || '40px'};
  border: 4px solid ${props => props.theme.colors.gray[300]};
  border-top: 4px solid ${props => props.theme.colors.primary};
  border-radius: 50%;
  animation: spin 1s linear infinite;

  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }
`;

// Responsive grid component
const Grid = styled.div`
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: ${props => props.theme.spacing.lg};
  padding: ${props => props.theme.spacing.lg};

  @media (max-width: ${props => props.theme.breakpoints.mobile}) {
    grid-template-columns: 1fr;
    gap: ${props => props.theme.spacing.md};
    padding: ${props => props.theme.spacing.md};
  }
`;

// Tooltip component
const Tooltip = styled.div`
  position: relative;
  display: inline-block;

  &:hover::before {
    content: '${props => props.text}';
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    background: ${props => props.theme.colors.dark};
    color: white;
    padding: ${props => props.theme.spacing.sm} ${props => props.theme.spacing.md};
    border-radius: ${props => props.theme.borderRadius.sm};
    font-size: ${props => props.theme.typography.fontSizes.small};
    white-space: nowrap;
    z-index: 1000;
    box-shadow: ${props => props.theme.shadows.md};
  }

  &:hover::after {
    content: '';
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid transparent;
    border-top-color: ${props => props.theme.colors.dark};
  }
`;

// Usage examples
function App() {
  return (
    <div>
      <Grid>
        <Card>
          <CardHeader>
            <CardTitle>Product 1</CardTitle>
          </CardHeader>
          <CardContent>
            <p>This is a product description</p>
            <Tooltip text="Add to cart">
              <Button>Add to Cart</Button>
            </Tooltip>
          </CardContent>
        </Card>
        
        <Card>
          <CardHeader>
            <CardTitle>Product 2</CardTitle>
          </CardHeader>
          <CardContent>
            <Spinner />
            <p>Loading...</p>
          </CardContent>
        </Card>
      </Grid>
    </div>
  );
}
```

### Theming

#### Multiple Themes
```javascript
// themes.js
export const lightTheme = {
  colors: {
    background: '#ffffff',
    text: '#2c3e50',
    primary: '#3498db',
    secondary: '#2ecc71',
    border: '#ecf0f1'
  },
  // ... other theme properties
};

export const darkTheme = {
  colors: {
    background: '#1a1a1a',
    text: '#ffffff',
    primary: '#3498db',
    secondary: '#2ecc71',
    border: '#333333'
  },
  // ... other theme properties
};

// Theme context component
import React, { createContext, useContext, useState } from 'react';
import { ThemeProvider as StyledThemeProvider } from 'styled-components';

const ThemeContext = createContext();

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};

export const ThemeProvider = ({ children }) => {
  const [isDark, setIsDark] = useState(false);
  const theme = isDark ? darkTheme : lightTheme;

  const toggleTheme = () => setIsDark(!isDark);

  return (
    <ThemeContext.Provider value={{ isDark, toggleTheme }}>
      <StyledThemeProvider theme={theme}>
        {children}
      </StyledThemeProvider>
    </ThemeContext.Provider>
  );
};

// Theme toggle component
const ThemeToggle = styled.button`
  background: ${props => props.theme.colors.primary};
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
`;

function ThemeToggleButton() {
  const { isDark, toggleTheme } = useTheme();
  
  return (
    <ThemeToggle onClick={toggleTheme}>
      Switch to {isDark ? 'Light' : 'Dark'} Mode
    </ThemeToggle>
  );
}

// App with theme provider
function App() {
  return (
    <ThemeProvider>
      <div>
        <ThemeToggleButton />
        <YourAppContent />
      </div>
    </ThemeProvider>
  );
}
```

#### Theme with TypeScript
```typescript
// styled.d.ts
import 'styled-components';

declare module 'styled-components' {
  export interface DefaultTheme {
    colors: {
      primary: string;
      secondary: string;
      danger: string;
      warning: string;
      dark: string;
      light: string;
      gray: {
        100: string;
        200: string;
        300: string;
        400: string;
        500: string;
        600: string;
        700: string;
        800: string;
        900: string;
      };
    };
    spacing: {
      xs: string;
      sm: string;
      md: string;
      lg: string;
      xl: string;
      xxl: string;
    };
    breakpoints: {
      mobile: string;
      tablet: string;
      desktop: string;
      large: string;
    };
    typography: {
      fontSizes: {
        small: string;
        base: string;
        large: string;
        xl: string;
        xxl: string;
        xxxl: string;
      };
      fontWeights: {
        light: number;
        normal: number;
        medium: number;
        semibold: number;
        bold: number;
      };
    };
  }
}

// theme.ts
export const theme: DefaultTheme = {
  colors: {
    // ... colors
  },
  spacing: {
    // ... spacing
  },
  breakpoints: {
    // ... breakpoints
  },
  typography: {
    // ... typography
  }
};

// Typed styled component
import styled from 'styled-components';

interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
}

const Button = styled.button<ButtonProps>`
  background: ${props => {
    switch (props.variant) {
      case 'primary': return props.theme.colors.primary;
      case 'secondary': return props.theme.colors.secondary;
      case 'danger': return props.theme.colors.danger;
      default: return props.theme.colors.gray[500];
    }
  }};
  padding: ${props => {
    switch (props.size) {
      case 'small': return props.theme.spacing.sm;
      case 'large': return props.theme.spacing.lg;
      default: return props.theme.spacing.md;
    }
  }};
  opacity: ${props => props.disabled ? 0.6 : 1};
  // ... other styles
`;
```

### Best Practices

#### Component Organization
```javascript
// components/Button/Button.js
import styled from 'styled-components';

const StyledButton = styled.button`
  // Base styles
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
  
  // Variants
  ${props => props.variant === 'primary' && `
    background: ${props.theme.colors.primary};
    color: white;
    
    &:hover {
      background: #2980b9;
    }
  `}
  
  ${props => props.variant === 'secondary' && `
    background: transparent;
    color: ${props.theme.colors.primary};
    border: 2px solid ${props.theme.colors.primary};
    
    &:hover {
      background: ${props.theme.colors.primary};
      color: white;
    }
  `}
  
  // Sizes
  ${props => props.size === 'small' && `
    padding: 8px 16px;
    font-size: 14px;
  `}
  
  ${props => props.size === 'medium' && `
    padding: 12px 24px;
    font-size: 16px;
  `}
  
  ${props => props.size === 'large' && `
    padding: 16px 32px;
    font-size: 18px;
  `}
  
  // States
  ${props => props.disabled && `
    opacity: 0.6;
    cursor: not-allowed;
    
    &:hover {
      transform: none;
    }
  `}
  
  ${props => props.loading && `
    pointer-events: none;
    opacity: 0.8;
  `}
  
  // Full width
  ${props => props.fullWidth && `
    width: 100%;
  `}
`;

// Component with additional logic
export const Button = ({ 
  children, 
  variant = 'primary', 
  size = 'medium', 
  disabled = false,
  loading = false,
  fullWidth = false,
  ...props 
}) => {
  return (
    <StyledButton
      variant={variant}
      size={size}
      disabled={disabled || loading}
      loading={loading}
      fullWidth={fullWidth}
      {...props}
    >
      {loading ? 'Loading...' : children}
    </StyledButton>
  );
};

// components/Button/index.js
export { Button } from './Button';
```

#### Performance Optimization
```javascript
import styled, { css, createGlobalStyle } from 'styled-components';

// Global styles
export const GlobalStyle = createGlobalStyle`
  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }
  
  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', sans-serif;
    line-height: 1.6;
    color: ${props => props.theme.colors.text};
    background: ${props => props.theme.colors.background};
  }
  
  a {
    color: inherit;
    text-decoration: none;
  }
  
  button {
    font-family: inherit;
  }
`;

// Optimized components with shouldComponentUpdate
const MemoizedComponent = React.memo(styled.div`
  // styles
`);

// CSS helper for dynamic styles
const dynamicStyles = css`
  color: ${props => props.color};
  background: ${props => props.background};
`;

const OptimizedButton = styled.button`
  // Static styles
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  
  // Dynamic styles
  ${dynamicStyles}
`;

// Use attrs for static attributes
const Input = styled.input.attrs(props => ({
  type: props.type || 'text',
  placeholder: props.placeholder || 'Enter text...'
}))`
  width: 100%;
  padding: 12px;
  border: 1px solid ${props => props.theme.colors.gray[300]};
  border-radius: 4px;
  font-size: 16px;
  
  &:focus {
    outline: none;
    border-color: ${props => props.theme.colors.primary};
    box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.1);
  }
`;
```

## Emotion

### Core Concepts

#### Installation
```bash
# Core emotion
npm install @emotion/react @emotion/styled

# Or with styled API (similar to styled-components)
npm install @emotion/styled @emotion/css

# Server-side rendering
npm install @emotion/server

# TypeScript
npm install @types/@emotion/react @types/@emotion/styled
```

#### Basic Setup
```javascript
// App.js
import React from 'react';
import { css } from '@emotion/react';
import styled from '@emotion/styled';

// Basic styled component
const Button = styled.button`
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s ease;

  &:hover {
    background: #2980b9;
  }
`;

// CSS prop usage
const containerStyles = css`
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
`;

function App() {
  return (
    <div css={containerStyles}>
      <Button>Click Me</Button>
    </div>
  );
}

export default App;
```

### Basic Usage

#### Creating Styled Components
```javascript
import styled from '@emotion/styled';
import { css } from '@emotion/react';

// Basic elements
const Container = styled.div`
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
`;

const Title = styled.h1`
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 1rem;
  text-align: center;
`;

// Extending components
const PrimaryButton = styled.button`
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
`;

const SecondaryButton = styled(PrimaryButton)`
  background: transparent;
  color: #3498db;
  border: 2px solid #3498db;

  &:hover {
    background: #3498db;
    color: white;
  }
`;

// CSS prop usage
const cardStyles = css`
  background: white;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
`;

function Card({ children }) {
  return (
    <div css={cardStyles}>
      {children}
    </div>
  );
}
```

#### Props-Based Styling
```javascript
import styled from '@emotion/styled';
import { css } from '@emotion/react';

// Dynamic styling with props
const Button = styled.button`
  background: ${props => {
    switch (props.variant) {
      case 'primary': return '#3498db';
      case 'secondary': return '#2ecc71';
      case 'danger': return '#e74c3c';
      default: return '#95a5a6';
    }
  }};
  color: white;
  padding: ${props => {
    switch (props.size) {
      case 'small': return '8px 16px';
      case 'large': return '16px 32px';
      default: return '12px 24px';
    }
  }};
  border: none;
  border-radius: 6px;
  font-size: ${props => props.size === 'large' ? '18px' : '16px'};
  cursor: pointer;
  opacity: ${props => props.disabled ? 0.6 : 1};
  pointer-events: ${props => props.disabled ? 'none' : 'auto'};
  transition: all 0.3s ease;

  &:hover {
    transform: ${props => props.disabled ? 'none' : 'translateY(-2px)'};
    box-shadow: ${props => props.disabled ? 'none' : '0 4px 12px rgba(0,0,0,0.15)'};
  }
`;

// CSS prop with dynamic styles
const getDynamicStyles = (props) => css`
  background: ${props.background || '#3498db'};
  color: ${props.color || 'white'};
  padding: ${props.padding || '12px 24px'};
`;

function DynamicComponent(props) {
  return (
    <div css={getDynamicStyles(props)}>
      Dynamic styles with Emotion
    </div>
  );
}
```

### Advanced Patterns

#### Theming System
```javascript
// theme.js
export const theme = {
  colors: {
    primary: '#3498db',
    secondary: '#2ecc71',
    danger: '#e74c3c',
    warning: '#f39c12',
    dark: '#2c3e50',
    light: '#ecf0f1',
    gray: {
      100: '#f8f9fa',
      200: '#e9ecef',
      300: '#dee2e6',
      400: '#ced4da',
      500: '#adb5bd',
      600: '#6c757d',
      700: '#495057',
      800: '#343a40',
      900: '#212529'
    }
  },
  spacing: {
    xs: '4px',
    sm: '8px',
    md: '16px',
    lg: '24px',
    xl: '32px',
    xxl: '48px'
  },
  breakpoints: {
    mobile: '576px',
    tablet: '768px',
    desktop: '992px',
    large: '1200px'
  },
  typography: {
    fontSizes: {
      small: '14px',
      base: '16px',
      large: '18px',
      xl: '20px',
      xxl: '24px',
      xxxl: '32px'
    },
    fontWeights: {
      light: 300,
      normal: 400,
      medium: 500,
      semibold: 600,
      bold: 700
    }
  }
};

// App.js
import React from 'react';
import { ThemeProvider } from '@emotion/react';
import { theme } from './theme';

function App() {
  return (
    <ThemeProvider theme={theme}>
      <YourApp />
    </ThemeProvider>
  );
}
```

#### Themed Components
```javascript
import styled from '@emotion/styled';
import { css } from '@emotion/react';

// Using theme in components
const Button = styled.button`
  background: ${props => props.theme.colors.primary};
  color: white;
  padding: ${props => props.theme.spacing.md} ${props => props.theme.spacing.lg};
  border: none;
  border-radius: 6px;
  font-size: ${props => props.theme.typography.fontSizes.base};
  font-weight: ${props => props.theme.typography.fontWeights.semibold};
  cursor: pointer;
  transition: all 0.3s ease;

  &:hover {
    background: ${props => props.theme.colors.dark};
    transform: translateY(-1px);
  }

  // Variant styles using css blocks
  ${props => props.variant === 'secondary' && css`
    background: transparent;
    color: ${props.theme.colors.primary};
    border: 2px solid ${props.theme.colors.primary};

    &:hover {
      background: ${props.theme.colors.primary};
      color: white;
    }
  `}

  ${props => props.variant === 'danger' && css`
    background: ${props.theme.colors.danger};
    
    &:hover {
      background: #c0392b;
    }
  `}
`;

// Card component with responsive design
const Card = styled.div`
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  padding: ${props => props.theme.spacing.xl};
  border: 1px solid ${props => props.theme.colors.gray[200]};
  transition: all 0.3s ease;

  &:hover {
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
    transform: translateY(-2px);
  }

  // Responsive design
  @media (max-width: ${props => props.theme.breakpoints.mobile}) {
    padding: ${props => props.theme.spacing.lg};
    margin: ${props => props.theme.spacing.md};
  }
`;

// Complex component with composition
const Flex = styled.div`
  display: flex;
  gap: ${props => props.gap || props.theme.spacing.md};
  align-items: ${props => props.align || 'center'};
  justify-content: ${props => props.justify || 'flex-start'};
  flex-direction: ${props => props.direction || 'row'};
  
  ${props => props.wrap && css`
    flex-wrap: wrap;
  `}
  
  ${props => props.column && css`
    flex-direction: column;
  `}
`;

// Usage
function ProductCard({ product }) {
  return (
    <Card>
      <Flex direction="column" gap="16px">
        <h3>{product.name}</h3>
        <p>{product.description}</p>
        <Flex justify="space-between" align="center">
          <span>${product.price}</span>
          <Button variant="primary">Add to Cart</Button>
        </Flex>
      </Flex>
    </Card>
  );
}
```

#### Advanced Component Patterns
```javascript
import styled from '@emotion/styled';
import { css, keyframes } from '@emotion/react';

// Keyframes for animations
const fadeIn = keyframes`
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
`;

const spin = keyframes`
  to {
    transform: rotate(360deg);
  }
`;

// Reusable style mixins
const flexCenter = css`
  display: flex;
  justify-content: center;
  align-items: center;
`;

const textEllipsis = css`
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
`;

// Modal component
const Modal = styled.div`
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  ${flexCenter}
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000;
  animation: ${fadeIn} 0.3s ease-out;
`;

const ModalContent = styled.div`
  background: white;
  border-radius: 8px;
  padding: ${props => props.theme.spacing.xl};
  max-width: 500px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 20px 25px rgba(0, 0, 0, 0.1);
  animation: ${fadeIn} 0.3s ease-out 0.1s both;
`;

// Loading spinner
const Spinner = styled.div`
  width: ${props => props.size || '40px'};
  height: ${props => props.size || '40px'};
  border: 4px solid ${props => props.theme.colors.gray[300]};
  border-top: 4px solid ${props => props.theme.colors.primary};
  border-radius: 50%;
  animation: ${spin} 1s linear infinite;
`;

// Grid system
const Grid = styled.div`
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: ${props => props.theme.spacing.lg};
  padding: ${props => props.theme.spacing.lg};

  @media (max-width: ${props => props.theme.breakpoints.mobile}) {
    grid-template-columns: 1fr;
    gap: ${props => props.theme.spacing.md};
    padding: ${props => props.theme.spacing.md};
  }
`;

// Tooltip with CSS prop
const tooltipStyles = (props) => css`
  position: relative;
  display: inline-block;

  &:hover::before {
    content: '${props.text}';
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    background: ${props.theme.colors.dark};
    color: white;
    padding: ${props.theme.spacing.sm} ${props.theme.spacing.md};
    border-radius: 4px;
    font-size: ${props.theme.typography.fontSizes.small};
    white-space: nowrap;
    z-index: 1000;
  }

  &:hover::after {
    content: '';
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid transparent;
    border-top-color: ${props.theme.colors.dark};
  }
`;

function Tooltip({ text, children }) {
  return (
    <div css={tooltipStyles({ text })}>
      {children}
    </div>
  );
}
```

### Theming

#### Multiple Themes with Emotion
```javascript
// themes.js
export const lightTheme = {
  colors: {
    background: '#ffffff',
    text: '#2c3e50',
    primary: '#3498db',
    secondary: '#2ecc71',
    border: '#ecf0f1'
  },
  // ... other theme properties
};

export const darkTheme = {
  colors: {
    background: '#1a1a1a',
    text: '#ffffff',
    primary: '#3498db',
    secondary: '#2ecc71',
    border: '#333333'
  },
  // ... other theme properties
};

// Theme context
import React, { createContext, useContext, useState } from 'react';
import { ThemeProvider as EmotionThemeProvider } from '@emotion/react';

const ThemeContext = createContext();

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};

export const ThemeProvider = ({ children }) => {
  const [isDark, setIsDark] = useState(false);
  const theme = isDark ? darkTheme : lightTheme;

  const toggleTheme = () => setIsDark(!isDark);

  return (
    <ThemeContext.Provider value={{ isDark, toggleTheme }}>
      <EmotionThemeProvider theme={theme}>
        {children}
      </EmotionThemeProvider>
    </ThemeContext.Provider>
  );
};

// Theme toggle component
const ThemeToggle = styled.button`
  background: ${props => props.theme.colors.primary};
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
`;

function ThemeToggleButton() {
  const { isDark, toggleTheme } = useTheme();
  
  return (
    <ThemeToggle onClick={toggleTheme}>
      Switch to {isDark ? 'Light' : 'Dark'} Mode
    </ThemeToggle>
  );
}
```

#### Emotion with TypeScript
```typescript
// emotion.d.ts
import '@emotion/react';

declare module '@emotion/react' {
  export interface Theme {
    colors: {
      primary: string;
      secondary: string;
      danger: string;
      warning: string;
      dark: string;
      light: string;
      gray: {
        100: string;
        200: string;
        300: string;
        400: string;
        500: string;
        600: string;
        700: string;
        800: string;
        900: string;
      };
    };
    spacing: {
      xs: string;
      sm: string;
      md: string;
      lg: string;
      xl: string;
      xxl: string;
    };
    breakpoints: {
      mobile: string;
      tablet: string;
      desktop: string;
      large: string;
    };
  }
}

// theme.ts
export const theme: Theme = {
  colors: {
    // ... colors
  },
  spacing: {
    // ... spacing
  },
  breakpoints: {
    // ... breakpoints
  }
};

// Typed styled component
import styled from '@emotion/styled';

interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
}

const Button = styled.button<ButtonProps>`
  background: ${props => {
    switch (props.variant) {
      case 'primary': return props.theme.colors.primary;
      case 'secondary': return props.theme.colors.secondary;
      case 'danger': return props.theme.colors.danger;
      default: return props.theme.colors.gray[500];
    }
  }};
  padding: ${props => {
    switch (props.size) {
      case 'small': return props.theme.spacing.sm;
      case 'large': return props.theme.spacing.lg;
      default: return props.theme.spacing.md;
    }
  }};
  opacity: ${props => props.disabled ? 0.6 : 1};
  // ... other styles
`;

// CSS prop with TypeScript
import { css } from '@emotion/react';

interface ContainerProps {
  centered?: boolean;
  padding?: string;
}

const containerStyles = (props: ContainerProps) => css`
  max-width: 1200px;
  margin: ${props.centered ? '0 auto' : '0'};
  padding: ${props.padding || '20px'};
`;

function Container({ centered, padding, children }: React.PropsWithChildren<ContainerProps>) {
  return (
    <div css={containerStyles({ centered, padding })}>
      {children}
    </div>
  );
}
```

### Best Practices

#### Performance Optimization
```javascript
import styled from '@emotion/styled';
import { css, Global, keyframes } from '@emotion/react';

// Global styles
export const GlobalStyles = () => (
  <Global
    styles={css`
      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
      }
      
      body {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
        line-height: 1.6;
        color: ${props => props.theme.colors.text};
        background: ${props => props.theme.colors.background};
      }
    `}
  />
);

// Optimized components with React.memo
const MemoizedComponent = React.memo(styled.div`
  // styles
`);

// Use css prop for dynamic styles to avoid creating new styled components
const dynamicStyles = (props) => css`
  color: ${props.color};
  background: ${props.background};
  padding: ${props.theme.spacing.md};
`;

function DynamicComponent(props) {
  return (
    <div css={dynamicStyles(props)}>
      Dynamic content
    </div>
  );
}

// Class names for conditional styling
const baseButtonStyles = css`
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
`;

const primaryStyles = css`
  background: #3498db;
  color: white;
  
  &:hover {
    background: #2980b9;
  }
`;

const secondaryStyles = css`
  background: transparent;
  color: #3498db;
  border: 2px solid #3498db;
  
  &:hover {
    background: #3498db;
    color: white;
  }
`;

function Button({ variant = 'primary', ...props }) {
  return (
    <button
      css={[baseButtonStyles, variant === 'primary' ? primaryStyles : secondaryStyles]}
      {...props}
    />
  );
}
```

#### Component Organization
```javascript
// components/Button/Button.js
import styled from '@emotion/styled';
import { css } from '@emotion/react';

const StyledButton = styled.button`
  // Base styles
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
  
  // Variants
  ${props => props.variant === 'primary' && css`
    background: ${props.theme.colors.primary};
    color: white;
    
    &:hover {
      background: #2980b9;
    }
  `}
  
  ${props => props.variant === 'secondary' && css`
    background: transparent;
    color: ${props.theme.colors.primary};
    border: 2px solid ${props.theme.colors.primary};
    
    &:hover {
      background: ${props.theme.colors.primary};
      color: white;
    }
  `}
  
  // Sizes
  ${props => props.size === 'small' && css`
    padding: 8px 16px;
    font-size: 14px;
  `}
  
  ${props => props.size === 'medium' && css`
    padding: 12px 24px;
    font-size: 16px;
  `}
  
  ${props => props.size === 'large' && css`
    padding: 16px 32px;
    font-size: 18px;
  `}
  
  // States
  ${props => props.disabled && css`
    opacity: 0.6;
    cursor: not-allowed;
    
    &:hover {
      transform: none;
    }
  `}
  
  ${props => props.loading && css`
    pointer-events: none;
    opacity: 0.8;
  `}
  
  // Full width
  ${props => props.fullWidth && css`
    width: 100%;
  `}
`;

export const Button = ({ 
  children, 
  variant = 'primary', 
  size = 'medium', 
  disabled = false,
  loading = false,
  fullWidth = false,
  ...props 
}) => {
  return (
    <StyledButton
      variant={variant}
      size={size}
      disabled={disabled || loading}
      loading={loading}
      fullWidth={fullWidth}
      {...props}
    >
      {loading ? 'Loading...' : children}
    </StyledButton>
  );
};

// components/Button/index.js
export { Button } from './Button';
```

## Comparison & Migration

### Styled Components vs Emotion

| Feature | Styled Components | Emotion |
|---------|-------------------|---------|
| **Bundle Size** | ~16KB | ~11KB |
| **Performance** | Good | Excellent |
| **Syntax** | Template literals | Template literals + CSS prop |
| **Server Rendering** | Built-in | Built-in |
| **Theming** | ThemeProvider | ThemeProvider |
| **TypeScript** | Excellent | Excellent |
| **Popularity** | Higher | Growing |

### Migration from Styled Components to Emotion
```javascript
// Styled Components (before)
import styled from 'styled-components';

const Button = styled.button`
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
`;

// Emotion (after)
import styled from '@emotion/styled';

const Button = styled.button`
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
`;

// Styled Components theming
import { ThemeProvider } from 'styled-components';

// Emotion theming  
import { ThemeProvider } from '@emotion/react';
```

### Migration from CSS Modules to CSS-in-JS
```javascript
// CSS Modules (before)
import styles from './Button.module.css';

function Button({ children }) {
  return (
    <button className={styles.button}>
      {children}
    </button>
  );
}

// CSS-in-JS (after) - Styled Components
import styled from 'styled-components';

const Button = styled.button`
  // styles from Button.module.css
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
`;

// CSS-in-JS (after) - Emotion with CSS prop
import { css } from '@emotion/react';

const buttonStyles = css`
  background: #3498db;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
`;

function Button({ children }) {
  return (
    <button css={buttonStyles}>
      {children}
    </button>
  );
}
```

## Performance Optimization

### Optimization Techniques
```javascript
import React from 'react';
import styled from 'styled-components';
// or import styled from '@emotion/styled';

// 1. Use React.memo for expensive components
const ExpensiveComponent = React.memo(styled.div`
  // complex styles
`);

// 2. Avoid inline styles in template literals
// Bad: Creates new function on every render
const BadComponent = styled.div`
  color: ${props => props.theme.colors.text};
  background: ${props => props.isActive ? 'blue' : 'white'};
`;

// Good: Use conditional styling with css blocks
const GoodComponent = styled.div`
  color: ${props => props.theme.colors.text};
  
  ${props => props.isActive && `
    background: blue;
  `}
`;

// 3. Use shouldForwardProp to avoid passing unnecessary props to DOM
const Input = styled('input', {
  shouldForwardProp: (prop) => 
    !['isValid', 'hasError'].includes(prop)
})`
  border: 1px solid ${props => 
    props.hasError ? 'red' : 
    props.isValid ? 'green' : 'gray'
  };
`;

// 4. Code splitting for large style components
const HeavyStyles = React.lazy(() => 
  import('./HeavyStyles').then(module => ({
    default: module.HeavyComponent
  }))
);

// 5. Use CSS variables for dynamic theming
const ThemedComponent = styled.div`
  background: var(--background);
  color: var(--text);
  
  ${props => props.theme === 'dark' && `
    --background: #1a1a1a;
    --text: white;
  `}
  
  ${props => props.theme === 'light' && `
    --background: white;
    --text: black;
  `}
`;
```

### Bundle Size Optimization
```javascript
// Use babel plugin for styled-components
// .babelrc
{
  "plugins": [
    ["styled-components", { 
      "ssr": true, 
      "displayName": true, 
      "preprocess": false 
    }]
  ]
}

// Use babel plugin for emotion
{
  "plugins": [
    ["@emotion", { 
      "sourceMap": true, 
      "autoLabel": "dev-only" 
    }]
  ]
}

// Tree shaking with named exports
import { styled, css, keyframes } from 'styled-components';
// instead of
import styled from 'styled-components';

// Critical CSS extraction
import { ServerStyleSheet } from 'styled-components';
// or
import { extractCritical } from '@emotion/server';
```

## Testing & Debugging

### Testing Strategies
```javascript
// __tests__/Button.test.js
import React from 'react';
import { render, screen } from '@testing-library/react';
import { ThemeProvider } from 'styled-components';
import { Button } from '../components/Button';
import { theme } from '../theme';

// Test with theme provider
const renderWithTheme = (component) => {
  return render(
    <ThemeProvider theme={theme}>
      {component}
    </ThemeProvider>
  );
};

test('renders button with correct styles', () => {
  renderWithTheme(<Button>Click me</Button>);
  
  const button = screen.getByRole('button', { name: /click me/i });
  expect(button).toHaveStyle(`
    background: ${theme.colors.primary};
    color: white;
  `);
});

// Testing different variants
test('renders secondary button with correct styles', () => {
  renderWithTheme(<Button variant="secondary">Secondary</Button>);
  
  const button = screen.getByRole('button');
  expect(button).toHaveStyle(`
    background: transparent;
    color: ${theme.colors.primary};
    border: 2px solid ${theme.colors.primary};
  `);
});

// Snapshot testing
test('button snapshot', () => {
  const { container } = renderWithTheme(<Button>Test</Button>);
  expect(container.firstChild).toMatchSnapshot();
});
```

### Debugging Techniques
```javascript
// 1. Add display names for better debugging
const Button = styled.button`
  // styles
`;
Button.displayName = 'Button';

// 2. Use babel plugins for better dev tools
// styled-components babel config
{
  "plugins": [
    ["styled-components", { 
      "displayName": true,
      "fileName": true 
    }]
  ]
}

// 3. Debug with stylelint
const DebugComponent = styled.div`
  /* stylelint-disable-next-line color-named */
  color: red; // This will show a warning
`;

// 4. Use React DevTools
// Install React Developer Tools browser extension

// 5. Log theme and props for debugging
const DebuggableComponent = styled.div`
  background: ${props => {
    console.log('Theme:', props.theme);
    console.log('Props:', props);
    return props.theme.colors.primary;
  }};
`;

// 6. Use data attributes for testing
const TestableComponent = styled.div.attrs(props => ({
  'data-testid': 'test-component'
}))`
  // styles
`;
```

## Real-World Examples

### Design System Components
```javascript
// components/DesignSystem/Button.js
import styled from 'styled-components';
import { css } from 'styled-components';

const buttonSizes = {
  small: css`
    padding: 8px 16px;
    font-size: 14px;
    border-radius: 4px;
  `,
  medium: css`
    padding: 12px 24px;
    font-size: 16px;
    border-radius: 6px;
  `,
  large: css`
    padding: 16px 32px;
    font-size: 18px;
    border-radius: 8px;
  `
};

const buttonVariants = {
  primary: css`
    background: ${props => props.theme.colors.primary};
    color: white;
    border: none;
    
    &:hover:not(:disabled) {
      background: #2980b9;
    }
  `,
  secondary: css`
    background: transparent;
    color: ${props => props.theme.colors.primary};
    border: 2px solid ${props => props.theme.colors.primary};
    
    &:hover:not(:disabled) {
      background: ${props => props.theme.colors.primary};
      color: white;
    }
  `,
  ghost: css`
    background: transparent;
    color: ${props => props.theme.colors.text};
    border: none;
    
    &:hover:not(:disabled) {
      background: ${props => props.theme.colors.gray[100]};
    }
  `
};

const StyledButton = styled.button`
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  text-decoration: none;
  border: none;
  font-family: inherit;
  
  /* Size */
  ${props => buttonSizes[props.size]}
  
  /* Variant */
  ${props => buttonVariants[props.variant]}
  
  /* States */
  &:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }
  
  &:focus {
    outline: none;
    box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.3);
  }
  
  /* Full width */
  ${props => props.fullWidth && css`
    width: 100%;
  `}
  
  /* Loading state */
  ${props => props.loading && css`
    pointer-events: none;
    opacity: 0.8;
  `}
`;

export const Button = ({
  children,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  loading = false,
  fullWidth = false,
  ...props
}) => {
  return (
    <StyledButton
      variant={variant}
      size={size}
      disabled={disabled || loading}
      loading={loading}
      fullWidth={fullWidth}
      {...props}
    >
      {loading && <Spinner size="16px" />}
      {children}
    </StyledButton>
  );
};

Button.defaultProps = {
  variant: 'primary',
  size: 'medium',
  disabled: false,
  loading: false,
  fullWidth: false
};
```

### Complete Dashboard Layout
```javascript
// components/Dashboard/Dashboard.js
import styled from 'styled-components';
import { Button } from '../DesignSystem/Button';

const DashboardContainer = styled.div`
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr;
  min-height: 100vh;
  background: ${props => props.theme.colors.gray[50]};
`;

const Sidebar = styled.aside`
  grid-column: 1;
  grid-row: 1 / -1;
  background: white;
  border-right: 1px solid ${props => props.theme.colors.gray[200]};
  padding: ${props => props.theme.spacing.lg};
`;

const Header = styled.header`
  grid-column: 2;
  grid-row: 1;
  background: white;
  border-bottom: 1px solid ${props => props.theme.colors.gray[200]};
  padding: ${props => props.theme.spacing.lg};
  display: flex;
  align-items: center;
  justify-content: space-between;
`;

const Main = styled.main`
  grid-column: 2;
  grid-row: 2;
  padding: ${props => props.theme.spacing.xl};
  overflow-y: auto;
`;

const CardGrid = styled.div`
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: ${props => props.theme.spacing.lg};
  margin-bottom: ${props => props.theme.spacing.xl};
`;

const StatCard = styled.div`
  background: white;
  border-radius: 8px;
  padding: ${props => props.theme.spacing.xl};
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 1px solid ${props => props.theme.colors.gray[200]};
`;

const StatValue = styled.div`
  font-size: 2rem;
  font-weight: 700;
  color: ${props => props.theme.colors.primary};
  margin-bottom: ${props => props.theme.spacing.sm};
`;

const StatLabel = styled.div`
  color: ${props => props.theme.colors.gray[600]};
  font-size: 0.875rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
`;

export const Dashboard = () => {
  return (
    <DashboardContainer>
      <Sidebar>
        <h2>Dashboard</h2>
        {/* Sidebar navigation */}
      </Sidebar>
      
      <Header>
        <h1>Welcome back, John!</h1>
        <Button variant="primary">New Project</Button>
      </Header>
      
      <Main>
        <CardGrid>
          <StatCard>
            <StatValue>1,234</StatValue>
            <StatLabel>Total Users</StatLabel>
          </StatCard>
          
          <StatCard>
            <StatValue>$12,456</StatValue>
            <StatLabel>Revenue</StatLabel>
          </StatCard>
          
          <StatCard>
            <StatValue>89%</StatValue>
            <StatLabel>Conversion Rate</StatLabel>
          </StatCard>
        </CardGrid>
        
        {/* More dashboard content */}
      </Main>
    </DashboardContainer>
  );
};
```

This comprehensive guide covers CSS-in-JS with Styled Components and Emotion from basic concepts to advanced patterns, including performance optimization, testing, and real-world examples. Both libraries offer powerful styling solutions for modern React applications with excellent developer experience and performance characteristics.
# Design Systems Complete Guide: Building Consistent Component Libraries

## Table of Contents
- [Introduction to Design Systems](#introduction-to-design-systems)
- [Planning Your Design System](#planning-your-design-system)
- [Foundations](#foundations)
- [Component Architecture](#component-architecture)
- [Documentation & Storybook](#documentation--storybook)
- [Development Workflow](#development-workflow)
- [Advanced Patterns](#advanced-patterns)
- [Testing & Quality](#testing--quality)
- [Distribution & Maintenance](#distribution--maintenance)
- [Real-World Example](#real-world-example)

## Introduction to Design Systems

### What is a Design System?
A design system is a collection of reusable components, guided by clear standards, that can be assembled together to build any number of applications.

### Why Build a Design System?
- **Consistency**: Unified look and feel across products
- **Efficiency**: Reusable components speed up development
- **Maintainability**: Single source of truth for UI patterns
- **Scalability**: Easy to scale across teams and products
- **Quality**: Standardized patterns reduce bugs

### Key Components of a Design System
1. **Design Tokens** - Colors, typography, spacing
2. **Components** - Reusable UI elements
3. **Patterns** - Common UI combinations
4. **Guidelines** - Usage and best practices
5. **Tools** - Design and development utilities

## Planning Your Design System

### Assessment Phase
```javascript
// design-system-assessment.js
class DesignSystemAssessment {
  constructor() {
    this.currentState = {
      designDebt: 0,
      consistencyScore: 0,
      componentReuse: 0,
      teamAdoption: 0
    };
  }

  assessCurrentState() {
    // Analyze existing components
    const componentAnalysis = this.analyzeComponents();
    const designTokenAnalysis = this.analyzeDesignTokens();
    const teamFeedback = this.collectTeamFeedback();
    
    return {
      componentAnalysis,
      designTokenAnalysis,
      teamFeedback,
      recommendations: this.generateRecommendations()
    };
  }

  analyzeComponents() {
    return {
      totalComponents: this.countComponents(),
      duplicateComponents: this.findDuplicates(),
      inconsistentPatterns: this.findInconsistencies(),
      accessibilityScore: this.auditAccessibility()
    };
  }

  generateRecommendations() {
    return {
      priorityComponents: this.identifyPriorityComponents(),
      foundationWork: this.planFoundationWork(),
      migrationStrategy: this.createMigrationPlan(),
      timeline: this.estimateTimeline()
    };
  }
}
```

### Defining Your Scope
```javascript
// design-system-scope.js
export const DesignSystemScope = {
  // Core foundations
  foundations: {
    colors: true,
    typography: true,
    spacing: true,
    breakpoints: true,
    shadows: true,
    borderRadius: true
  },

  // Component categories
  components: {
    // Layout
    layout: ['Container', 'Grid', 'Flex', 'Box'],
    
    // Navigation
    navigation: ['Button', 'Link', 'Breadcrumb', 'Pagination', 'Tabs'],
    
    // Forms
    forms: [
      'Input', 'Textarea', 'Select', 'Checkbox', 
      'Radio', 'Switch', 'Form', 'Label'
    ],
    
    // Feedback
    feedback: [
      'Alert', 'Toast', 'Spinner', 'Progress', 
      'Skeleton', 'Tooltip', 'Modal'
    ],
    
    // Data Display
    data: [
      'Table', 'Card', 'List', 'Badge', 
      'Avatar', 'Icon', 'Image'
    ],
    
    // Overlays
    overlays: ['Modal', 'Drawer', 'Popover', 'Dropdown']
  },

  // Patterns
  patterns: {
    forms: ['Login Form', 'Search Form', 'Filters'],
    layouts: ['Dashboard', 'Settings', 'Product Detail'],
    navigation: ['Top Navigation', 'Sidebar', 'Breadcrumbs']
  },

  // Target platforms
  platforms: {
    web: true,
    mobile: false, // Future expansion
    desktop: false  // Future expansion
  }
};
```

## Foundations

### Design Tokens
```javascript
// tokens/design-tokens.js
export const designTokens = {
  // Colors
  colors: {
    // Primary
    primary: {
      50: '#f0f9ff',
      100: '#e0f2fe',
      200: '#bae6fd',
      300: '#7dd3fc',
      400: '#38bdf8',
      500: '#0ea5e9',
      600: '#0284c7',
      700: '#0369a1',
      800: '#075985',
      900: '#0c4a6e'
    },

    // Neutral
    neutral: {
      50: '#fafafa',
      100: '#f4f4f5',
      200: '#e4e4e7',
      300: '#d4d4d8',
      400: '#a1a1aa',
      500: '#71717a',
      600: '#52525b',
      700: '#3f3f46',
      800: '#27272a',
      900: '#18181b'
    },

    // Semantic
    semantic: {
      success: {
        50: '#f0fdf4',
        500: '#22c55e',
        900: '#14532d'
      },
      warning: {
        50: '#fffbeb',
        500: '#f59e0b',
        900: '#78350f'
      },
      error: {
        50: '#fef2f2',
        500: '#ef4444',
        900: '#7f1d1d'
      }
    },

    // Background
    background: {
      light: '#ffffff',
      dark: '#18181b'
    },

    // Text
    text: {
      light: {
        primary: '#18181b',
        secondary: '#52525b',
        disabled: '#a1a1aa'
      },
      dark: {
        primary: '#fafafa',
        secondary: '#a1a1aa',
        disabled: '#52525b'
      }
    }
  },

  // Typography
  typography: {
    fontFamily: {
      sans: ['Inter', 'system-ui', 'sans-serif'],
      mono: ['JetBrains Mono', 'monospace']
    },
    
    fontSize: {
      xs: '0.75rem',    // 12px
      sm: '0.875rem',   // 14px
      base: '1rem',     // 16px
      lg: '1.125rem',   // 18px
      xl: '1.25rem',    // 20px
      '2xl': '1.5rem',  // 24px
      '3xl': '1.875rem', // 30px
      '4xl': '2.25rem',  // 36px
      '5xl': '3rem'      // 48px
    },

    fontWeight: {
      light: 300,
      normal: 400,
      medium: 500,
      semibold: 600,
      bold: 700
    },

    lineHeight: {
      tight: 1.25,
      normal: 1.5,
      relaxed: 1.75
    }
  },

  // Spacing
  spacing: {
    0: '0',
    1: '0.25rem',  // 4px
    2: '0.5rem',   // 8px
    3: '0.75rem',  // 12px
    4: '1rem',     // 16px
    5: '1.25rem',  // 20px
    6: '1.5rem',   // 24px
    8: '2rem',     // 32px
    10: '2.5rem',  // 40px
    12: '3rem',    // 48px
    16: '4rem',    // 64px
    20: '5rem',    // 80px
    24: '6rem'     // 96px
  },

  // Breakpoints
  breakpoints: {
    sm: '640px',
    md: '768px',
    lg: '1024px',
    xl: '1280px',
    '2xl': '1536px'
  },

  // Shadows
  shadows: {
    sm: '0 1px 2px 0 rgb(0 0 0 / 0.05)',
    base: '0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)',
    md: '0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)',
    lg: '0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)',
    xl: '0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)'
  },

  // Border Radius
  borderRadius: {
    sm: '0.25rem',  // 4px
    base: '0.375rem', // 6px
    md: '0.5rem',   // 8px
    lg: '0.75rem',  // 12px
    xl: '1rem',     // 16px
    '2xl': '1.5rem', // 24px
    full: '9999px'
  },

  // Z-index
  zIndex: {
    hide: -1,
    auto: 'auto',
    base: 0,
    docked: 10,
    dropdown: 1000,
    sticky: 1100,
    banner: 1200,
    overlay: 1300,
    modal: 1400,
    popover: 1500,
    skipLink: 1600,
    toast: 1700,
    tooltip: 1800
  }
};
```

### Theme Provider
```javascript
// providers/ThemeProvider.jsx
import React, { createContext, useContext, useState } from 'react';
import { ThemeProvider as StyledThemeProvider } from 'styled-components';
import { designTokens } from '../tokens/design-tokens';

// Create theme variants
const themeVariants = {
  light: {
    ...designTokens,
    colors: {
      ...designTokens.colors,
      background: {
        primary: designTokens.colors.background.light,
        secondary: designTokens.colors.neutral[100],
        tertiary: designTokens.colors.neutral[200]
      },
      text: designTokens.colors.text.light
    }
  },
  dark: {
    ...designTokens,
    colors: {
      ...designTokens.colors,
      background: {
        primary: designTokens.colors.background.dark,
        secondary: designTokens.colors.neutral[800],
        tertiary: designTokens.colors.neutral[700]
      },
      text: designTokens.colors.text.dark
    }
  }
};

const ThemeContext = createContext();

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};

export const ThemeProvider = ({ children }) => {
  const [themeMode, setThemeMode] = useState('light');
  const [direction, setDirection] = useState('ltr'); // 'ltr' or 'rtl'

  const theme = {
    ...themeVariants[themeMode],
    direction,
    mode: themeMode
  };

  const toggleTheme = () => {
    setThemeMode(prev => prev === 'light' ? 'dark' : 'light');
  };

  const setDirection = (dir) => {
    setDirection(dir);
  };

  const value = {
    theme,
    themeMode,
    direction,
    toggleTheme,
    setDirection,
    setThemeMode
  };

  return (
    <ThemeContext.Provider value={value}>
      <StyledThemeProvider theme={theme}>
        <div dir={direction}>
          {children}
        </div>
      </StyledThemeProvider>
    </ThemeContext.Provider>
  );
};
```

### Utility Functions
```javascript
// utils/styled-utils.js
import { css } from 'styled-components';

// Spacing utilities
export const spacing = (value) => ({ theme }) => {
  return theme.spacing[value] || value;
};

// Color utilities
export const color = (path) => ({ theme }) => {
  const paths = path.split('.');
  return paths.reduce((obj, key) => obj?.[key], theme.colors) || path;
};

// Breakpoint utilities
export const breakpoint = (size) => ({ theme }) => {
  return theme.breakpoints[size] || size;
};

// Responsive utility
export const responsive = (property, values) => ({ theme }) => {
  if (typeof values === 'object') {
    return Object.keys(values).map(breakpoint => {
      const value = values[breakpoint];
      const bp = theme.breakpoints[breakpoint] || breakpoint;
      
      if (breakpoint === 'base') {
        return `${property}: ${value};`;
      }
      
      return `
        @media (min-width: ${bp}) {
          ${property}: ${value};
        }
      `;
    }).join('');
  }
  
  return `${property}: ${values};`;
};

// Typography mixin
export const typography = (variant) => ({ theme }) => {
  const variants = {
    heading1: css`
      font-size: ${theme.typography.fontSize['3xl']};
      font-weight: ${theme.typography.fontWeight.bold};
      line-height: ${theme.typography.lineHeight.tight};
    `,
    heading2: css`
      font-size: ${theme.typography.fontSize['2xl']};
      font-weight: ${theme.typography.fontWeight.bold};
      line-height: ${theme.typography.lineHeight.tight};
    `,
    body1: css`
      font-size: ${theme.typography.fontSize.base};
      font-weight: ${theme.typography.fontWeight.normal};
      line-height: ${theme.typography.lineHeight.normal};
    `,
    body2: css`
      font-size: ${theme.typography.fontSize.sm};
      font-weight: ${theme.typography.fontWeight.normal};
      line-height: ${theme.typography.lineHeight.normal};
    `,
    caption: css`
      font-size: ${theme.typography.fontSize.xs};
      font-weight: ${theme.typography.fontWeight.normal};
      line-height: ${theme.typography.lineHeight.normal};
      text-transform: uppercase;
      letter-spacing: 0.05em;
    `
  };

  return variants[variant] || variants.body1;
};

// Focus visible utility (accessibility)
export const focusVisible = css`
  &:focus-visible {
    outline: 2px solid ${color('primary.500')};
    outline-offset: 2px;
  }
`;

// Screen reader only utility
export const srOnly = css`
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
`;

// Animation utilities
export const fadeIn = css`
  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(10px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  animation: fadeIn 0.3s ease-out;
`;
```

## Component Architecture

### Base Component Pattern
```javascript
// components/Base/BaseComponent.jsx
import React from 'react';
import PropTypes from 'prop-types';
import styled from 'styled-components';
import { spacing, color, focusVisible } from '../../utils/styled-utils';

const StyledBase = styled.div`
  // Base styles that all components should have
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  
  // Focus management for accessibility
  ${focusVisible}
  
  // Disabled state
  ${props => props.disabled && `
    opacity: 0.6;
    pointer-events: none;
    user-select: none;
  `}
`;

export const BaseComponent = React.forwardRef(({
  as = 'div',
  children,
  disabled = false,
  className,
  'data-testid': testId,
  ...props
}, ref) => {
  return (
    <StyledBase
      as={as}
      ref={ref}
      disabled={disabled}
      className={className}
      data-testid={testId}
      {...props}
    >
      {children}
    </StyledBase>
  );
});

BaseComponent.propTypes = {
  as: PropTypes.elementType,
  children: PropTypes.node,
  disabled: PropTypes.bool,
  className: PropTypes.string,
  'data-testid': PropTypes.string
};

BaseComponent.displayName = 'BaseComponent';
```

### Button Component
```javascript
// components/Button/Button.jsx
import React from 'react';
import PropTypes from 'prop-types';
import styled, { css } from 'styled-components';
import { BaseComponent } from '../Base/BaseComponent';
import { spacing, color, focusVisible } from '../../utils/styled-utils';

// Button variants
const buttonVariants = {
  primary: css`
    background: ${color('primary.500')};
    color: white;
    border: 1px solid ${color('primary.500')};

    &:hover:not(:disabled) {
      background: ${color('primary.600')};
      border-color: ${color('primary.600')};
    }

    &:active:not(:disabled) {
      background: ${color('primary.700')};
      border-color: ${color('primary.700')};
    }
  `,

  secondary: css`
    background: transparent;
    color: ${color('primary.500')};
    border: 1px solid ${color('primary.500')};

    &:hover:not(:disabled) {
      background: ${color('primary.50')};
    }

    &:active:not(:disabled) {
      background: ${color('primary.100')};
    }
  `,

  ghost: css`
    background: transparent;
    color: ${color('neutral.600')};
    border: 1px solid transparent;

    &:hover:not(:disabled) {
      background: ${color('neutral.100')};
      color: ${color('neutral.700')};
    }

    &:active:not(:disabled) {
      background: ${color('neutral.200')};
    }
  `,

  danger: css`
    background: ${color('semantic.error.500')};
    color: white;
    border: 1px solid ${color('semantic.error.500')};

    &:hover:not(:disabled) {
      background: ${color('semantic.error.600')};
      border-color: ${color('semantic.error.600')};
    }

    &:active:not(:disabled) {
      background: ${color('semantic.error.700')};
      border-color: ${color('semantic.error.700')};
    }
  `
};

// Button sizes
const buttonSizes = {
  sm: css`
    padding: ${spacing(2)} ${spacing(3)};
    font-size: ${({ theme }) => theme.typography.fontSize.sm};
    height: 32px;
  `,

  md: css`
    padding: ${spacing(2)} ${spacing(4)};
    font-size: ${({ theme }) => theme.typography.fontSize.base};
    height: 40px;
  `,

  lg: css`
    padding: ${spacing(3)} ${spacing(6)};
    font-size: ${({ theme }) => theme.typography.fontSize.lg};
    height: 48px;
  `
};

const StyledButton = styled(BaseComponent)`
  // Base button styles
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: ${spacing(2)};
  border-radius: ${({ theme }) => theme.borderRadius.base};
  font-weight: ${({ theme }) => theme.typography.fontWeight.medium};
  text-decoration: none;
  cursor: pointer;
  transition: all 0.2s ease;
  user-select: none;
  white-space: nowrap;
  width: ${props => props.fullWidth ? '100%' : 'auto'};

  // Focus styles
  ${focusVisible}

  // Variant styles
  ${props => buttonVariants[props.variant]}

  // Size styles
  ${props => buttonSizes[props.size]}

  // Disabled state
  &:disabled {
    opacity: 0.6;
    cursor: not-allowed;
    transform: none;
  }

  // Loading state
  ${props => props.loading && `
    pointer-events: none;
    opacity: 0.8;
  `}

  // Icon only button
  ${props => props.iconOnly && css`
    padding: ${spacing(2)};
    width: ${props.size === 'sm' ? '32px' : 
            props.size === 'md' ? '40px' : '48px'};
  `}
`;

// Loading spinner component
const Spinner = styled.div`
  width: 16px;
  height: 16px;
  border: 2px solid transparent;
  border-top: 2px solid currentColor;
  border-radius: 50%;
  animation: spin 1s linear infinite;

  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }
`;

export const Button = React.forwardRef(({
  children,
  variant = 'primary',
  size = 'md',
  loading = false,
  disabled = false,
  fullWidth = false,
  iconOnly = false,
  leftIcon,
  rightIcon,
  ...props
}, ref) => {
  return (
    <StyledButton
      ref={ref}
      as="button"
      variant={variant}
      size={size}
      loading={loading}
      disabled={disabled || loading}
      fullWidth={fullWidth}
      iconOnly={iconOnly}
      {...props}
    >
      {loading && <Spinner />}
      {!loading && leftIcon}
      {children}
      {!loading && rightIcon}
    </StyledButton>
  );
});

Button.propTypes = {
  children: PropTypes.node.isRequired,
  variant: PropTypes.oneOf(['primary', 'secondary', 'ghost', 'danger']),
  size: PropTypes.oneOf(['sm', 'md', 'lg']),
  loading: PropTypes.bool,
  disabled: PropTypes.bool,
  fullWidth: PropTypes.bool,
  iconOnly: PropTypes.bool,
  leftIcon: PropTypes.element,
  rightIcon: PropTypes.element
};

Button.displayName = 'Button';
```

### Input Component
```javascript
// components/Input/Input.jsx
import React from 'react';
import PropTypes from 'prop-types';
import styled, { css } from 'styled-components';
import { BaseComponent } from '../Base/BaseComponent';
import { spacing, color, focusVisible } from '../../utils/styled-utils';

const InputWrapper = styled.div`
  display: flex;
  flex-direction: column;
  gap: ${spacing(1)};
  width: ${props => props.fullWidth ? '100%' : 'auto'};
`;

const Label = styled.label`
  font-size: ${({ theme }) => theme.typography.fontSize.sm};
  font-weight: ${({ theme }) => theme.typography.fontWeight.medium};
  color: ${color('neutral.700')};
  margin-bottom: ${spacing(1)};
`;

const StyledInput = styled(BaseComponent)`
  // Base input styles
  width: 100%;
  padding: ${spacing(2)} ${spacing(3)};
  border: 1px solid ${color('neutral.300')};
  border-radius: ${({ theme }) => theme.borderRadius.base};
  background: white;
  font-size: ${({ theme }) => theme.typography.fontSize.base};
  transition: all 0.2s ease;
  min-height: 40px;

  // Placeholder
  &::placeholder {
    color: ${color('neutral.400')};
  }

  // Focus state
  &:focus {
    border-color: ${color('primary.500')};
    box-shadow: 0 0 0 3px ${color('primary.100')};
  }

  ${focusVisible}

  // Error state
  ${props => props.hasError && css`
    border-color: ${color('semantic.error.500')};
    
    &:focus {
      border-color: ${color('semantic.error.500')};
      box-shadow: 0 0 0 3px ${color('semantic.error.100')};
    }
  `}

  // Disabled state
  &:disabled {
    background: ${color('neutral.100')};
    color: ${color('neutral.500')};
    cursor: not-allowed;
    
    &::placeholder {
      color: ${color('neutral.400')};
    }
  }

  // Sizes
  ${props => props.size === 'sm' && css`
    padding: ${spacing(1)} ${spacing(2)};
    min-height: 32px;
    font-size: ${({ theme }) => theme.typography.fontSize.sm};
  `}

  ${props => props.size === 'lg' && css`
    padding: ${spacing(3)} ${spacing(4)};
    min-height: 48px;
    font-size: ${({ theme }) => theme.typography.fontSize.lg};
  `}
`;

const ErrorMessage = styled.span`
  color: ${color('semantic.error.500')};
  font-size: ${({ theme }) => theme.typography.fontSize.sm};
  margin-top: ${spacing(1)};
`;

const HelpText = styled.span`
  color: ${color('neutral.500')};
  font-size: ${({ theme }) => theme.typography.fontSize.sm};
  margin-top: ${spacing(1)};
`;

export const Input = React.forwardRef(({
  label,
  error,
  helpText,
  size = 'md',
  fullWidth = false,
  required = false,
  ...props
}, ref) => {
  const inputId = props.id || `input-${Math.random().toString(36).substr(2, 9)}`;
  const errorId = error ? `${inputId}-error` : undefined;
  const helpId = helpText ? `${inputId}-help` : undefined;

  return (
    <InputWrapper fullWidth={fullWidth}>
      {label && (
        <Label htmlFor={inputId}>
          {label}
          {required && <span aria-hidden="true"> *</span>}
        </Label>
      )}
      
      <StyledInput
        ref={ref}
        as="input"
        id={inputId}
        size={size}
        hasError={!!error}
        aria-invalid={!!error}
        aria-required={required}
        aria-describedby={[errorId, helpId].filter(Boolean).join(' ') || undefined}
        {...props}
      />
      
      {error && (
        <ErrorMessage id={errorId} role="alert">
          {error}
        </ErrorMessage>
      )}
      
      {helpText && !error && (
        <HelpText id={helpId}>
          {helpText}
        </HelpText>
      )}
    </InputWrapper>
  );
});

Input.propTypes = {
  label: PropTypes.string,
  error: PropTypes.string,
  helpText: PropTypes.string,
  size: PropTypes.oneOf(['sm', 'md', 'lg']),
  fullWidth: PropTypes.bool,
  required: PropTypes.bool
};

Input.displayName = 'Input';
```

### Card Component
```javascript
// components/Card/Card.jsx
import React from 'react';
import PropTypes from 'prop-types';
import styled, { css } from 'styled-components';
import { BaseComponent } from '../Base/BaseComponent';
import { spacing, color } from '../../utils/styled-utils';

const StyledCard = styled(BaseComponent)`
  // Base card styles
  background: white;
  border-radius: ${({ theme }) => theme.borderRadius.lg};
  box-shadow: ${({ theme }) => theme.shadows.base};
  border: 1px solid ${color('neutral.200')};
  overflow: hidden;
  transition: all 0.3s ease;

  // Variants
  ${props => props.variant === 'elevated' && css`
    box-shadow: ${({ theme }) => theme.shadows.lg};
    
    &:hover {
      box-shadow: ${({ theme }) => theme.shadows.xl};
    }
  `}

  ${props => props.variant === 'outlined' && css`
    box-shadow: none;
    border: 1px solid ${color('neutral.300')};
  `}

  ${props => props.variant === 'filled' && css`
    box-shadow: none;
    border: none;
    background: ${color('neutral.50')};
  `}

  // Interactive card
  ${props => props.interactive && css`
    cursor: pointer;
    
    &:hover {
      transform: translateY(-2px);
      box-shadow: ${({ theme }) => theme.shadows.lg};
    }
    
    &:active {
      transform: translateY(0);
    }
  `}

  // Sizes
  ${props => props.size === 'sm' && css`
    padding: ${spacing(4)};
  `}

  ${props => props.size === 'md' && css`
    padding: ${spacing(6)};
  `}

  ${props => props.size === 'lg' && css`
    padding: ${spacing(8)};
  `}
`;

const CardHeader = styled.div`
  padding-bottom: ${spacing(4)};
  margin-bottom: ${spacing(4)};
  border-bottom: 1px solid ${color('neutral.200')};
`;

const CardFooter = styled.div`
  padding-top: ${spacing(4)};
  margin-top: ${spacing(4)};
  border-top: 1px solid ${color('neutral.200')};
  display: flex;
  justify-content: ${props => props.align === 'start' ? 'flex-start' : 
                          props.align === 'center' ? 'center' : 'flex-end'};
  gap: ${spacing(2)};
`;

export const Card = React.forwardRef(({
  children,
  variant = 'elevated',
  size = 'md',
  interactive = false,
  ...props
}, ref) => {
  return (
    <StyledCard
      ref={ref}
      variant={variant}
      size={size}
      interactive={interactive}
      {...props}
    >
      {children}
    </StyledCard>
  );
});

Card.propTypes = {
  children: PropTypes.node.isRequired,
  variant: PropTypes.oneOf(['elevated', 'outlined', 'filled']),
  size: PropTypes.oneOf(['sm', 'md', 'lg']),
  interactive: PropTypes.bool
};

Card.Header = CardHeader;
Card.Footer = CardFooter;

Card.displayName = 'Card';
```

## Documentation & Storybook

### Storybook Configuration
```javascript
// .storybook/main.js
module.exports = {
  stories: [
    '../components/**/*.stories.mdx',
    '../components/**/*.stories.@(js|jsx|ts|tsx)'
  ],
  addons: [
    '@storybook/addon-essentials',
    '@storybook/addon-a11y',
    '@storybook/addon-interactions',
    'storybook-addon-designs',
    '@storybook/addon-measure',
    '@storybook/addon-outline'
  ],
  framework: {
    name: '@storybook/react-webpack5',
    options: {}
  },
  typescript: {
    check: false,
    checkOptions: {},
    reactDocgen: 'react-docgen-typescript',
    reactDocgenTypescriptOptions: {
      shouldExtractLiteralValuesFromEnum: true,
      propFilter: (prop) => (prop.parent ? !/node_modules/.test(prop.parent.fileName) : true),
    },
  },
  webpackFinal: async (config) => {
    // Add SVGR loader
    const fileLoaderRule = config.module.rules.find(rule => rule.test.test('.svg'));
    fileLoaderRule.exclude = /\.svg$/;
    
    config.module.rules.push({
      test: /\.svg$/,
      use: ['@svgr/webpack'],
    });

    return config;
  },
};
```

### Button Stories
```javascript
// components/Button/Button.stories.jsx
import React from 'react';
import { Button } from './Button';
import { ThemeProvider } from '../../providers/ThemeProvider';

export default {
  title: 'Components/Button',
  component: Button,
  parameters: {
    layout: 'centered',
    docs: {
      description: {
        component: 'Buttons allow users to perform actions and make choices with a single tap.'
      }
    },
    design: {
      type: 'figma',
      url: 'https://www.figma.com/file/...'
    }
  },
  argTypes: {
    variant: {
      control: { type: 'select' },
      options: ['primary', 'secondary', 'ghost', 'danger'],
      description: 'The visual style of the button'
    },
    size: {
      control: { type: 'select' },
      options: ['sm', 'md', 'lg'],
      description: 'The size of the button'
    },
    disabled: {
      control: { type: 'boolean' },
      description: 'Whether the button is disabled'
    },
    loading: {
      control: { type: 'boolean' },
      description: 'Whether the button is in a loading state'
    },
    fullWidth: {
      control: { type: 'boolean' },
      description: 'Whether the button should take the full width of its container'
    },
    onClick: { action: 'clicked' }
  },
  decorators: [
    (Story) => (
      <ThemeProvider>
        <Story />
      </ThemeProvider>
    )
  ]
};

// Base template
const Template = (args) => <Button {...args} />;

// Stories
export const Primary = Template.bind({});
Primary.args = {
  children: 'Primary Button',
  variant: 'primary'
};

export const Secondary = Template.bind({});
Secondary.args = {
  children: 'Secondary Button',
  variant: 'secondary'
};

export const Ghost = Template.bind({});
Ghost.args = {
  children: 'Ghost Button',
  variant: 'ghost'
};

export const Danger = Template.bind({});
Danger.args = {
  children: 'Danger Button',
  variant: 'danger'
};

// Size variants
export const Small = Template.bind({});
Small.args = {
  children: 'Small Button',
  size: 'sm'
};

export const Large = Template.bind({});
Large.args = {
  children: 'Large Button',
  size: 'lg'
};

// States
export const Disabled = Template.bind({});
Disabled.args = {
  children: 'Disabled Button',
  disabled: true
};

export const Loading = Template.bind({});
Loading.args = {
  children: 'Loading Button',
  loading: true
};

// With icons
export const WithIcons = () => (
  <div style={{ display: 'flex', gap: '16px', flexWrap: 'wrap' }}>
    <Button leftIcon={<span>←</span>}>
      Back
    </Button>
    <Button rightIcon={<span>→</span>}>
      Next
    </Button>
    <Button loading>
      Saving...
    </Button>
  </div>
);

// Full width
export const FullWidth = Template.bind({});
FullWidth.args = {
  children: 'Full Width Button',
  fullWidth: true
};

// Interactive examples
export const ButtonGroup = () => (
  <div style={{ display: 'flex', gap: '8px' }}>
    <Button variant="primary">Save</Button>
    <Button variant="secondary">Cancel</Button>
    <Button variant="ghost">Delete</Button>
  </div>
);
```

### Design Tokens Documentation
```javascript
// stories/DesignTokens.stories.jsx
import React from 'react';
import { designTokens } from '../tokens/design-tokens';

export default {
  title: 'Foundations/Design Tokens',
  parameters: {
    layout: 'fullscreen',
  },
};

// Color palette display component
const ColorSwatch = ({ color, name, value }) => (
  <div style={{ 
    display: 'flex', 
    alignItems: 'center', 
    gap: '16px', 
    padding: '16px',
    borderBottom: '1px solid #eee'
  }}>
    <div 
      style={{
        width: '60px',
        height: '60px',
        backgroundColor: value,
        border: '1px solid #ddd',
        borderRadius: '8px'
      }}
    />
    <div>
      <div style={{ fontWeight: 'bold', marginBottom: '4px' }}>{name}</div>
      <div style={{ color: '#666', fontSize: '14px' }}>{value}</div>
    </div>
  </div>
);

export const Colors = () => {
  const renderColorScale = (scaleName, colors) => (
    <div style={{ marginBottom: '32px' }}>
      <h3 style={{ marginBottom: '16px' }}>{scaleName}</h3>
      <div style={{ 
        display: 'grid', 
        gridTemplateColumns: 'repeat(auto-fit, minmax(200px, 1fr))',
        border: '1px solid #eee',
        borderRadius: '8px',
        overflow: 'hidden'
      }}>
        {Object.entries(colors).map(([key, value]) => (
          <ColorSwatch
            key={key}
            name={`${scaleName} ${key}`}
            value={value}
          />
        ))}
      </div>
    </div>
  );

  return (
    <div style={{ padding: '24px' }}>
      <h1>Color Palette</h1>
      
      {renderColorScale('Primary', designTokens.colors.primary)}
      {renderColorScale('Neutral', designTokens.colors.neutral)}
      {renderColorScale('Success', designTokens.colors.semantic.success)}
      {renderColorScale('Warning', designTokens.colors.semantic.warning)}
      {renderColorScale('Error', designTokens.colors.semantic.error)}
    </div>
  );
};

// Typography display
export const Typography = () => (
  <div style={{ padding: '24px' }}>
    <h1>Typography</h1>
    
    <div style={{ display: 'flex', flexDirection: 'column', gap: '24px' }}>
      {Object.entries(designTokens.typography.fontSize).map(([name, size]) => (
        <div key={name}>
          <div style={{ 
            fontSize: size,
            fontWeight: designTokens.typography.fontWeight.bold,
            marginBottom: '8px'
          }}>
            {name} - {size}
          </div>
          <div style={{ 
            fontSize: size,
            color: '#666'
          }}>
            The quick brown fox jumps over the lazy dog
          </div>
        </div>
      ))}
    </div>
  </div>
);
```

## Development Workflow

### Component Development Workflow
```javascript
// scripts/component-generator.js
#!/usr/bin/env node

const fs = require('fs');
const path = require('path');

const componentName = process.argv[2];

if (!componentName) {
  console.error('Please provide a component name');
  process.exit(1);
}

const componentDir = path.join(__dirname, '../components', componentName);

if (fs.existsSync(componentDir)) {
  console.error(`Component ${componentName} already exists`);
  process.exit(1);
}

// Create component directory
fs.mkdirSync(componentDir, { recursive: true });

// Component template
const componentTemplate = `import React from 'react';
import PropTypes from 'prop-types';
import styled from 'styled-components';
import { BaseComponent } from '../Base/BaseComponent';

const Styled${componentName} = styled(BaseComponent)\`
  // Add your styles here
\`;

export const ${componentName} = React.forwardRef(({
  children,
  ...props
}, ref) => {
  return (
    <Styled${componentName} ref={ref} {...props}>
      {children}
    </Styled${componentName}>
  );
});

${componentName}.propTypes = {
  children: PropTypes.node
};

${componentName}.displayName = '${componentName}';
`;

// Stories template
const storiesTemplate = `import React from 'react';
import { ${componentName} } from './${componentName}';

export default {
  title: 'Components/${componentName}',
  component: ${componentName},
  parameters: {
    layout: 'centered',
  },
};

const Template = (args) => <${componentName} {...args} />;

export const Default = Template.bind({});
Default.args = {
  children: '${componentName} Content',
};
`;

// Index file
const indexTemplate = `export { ${componentName} } from './${componentName}';
`;

// Write files
fs.writeFileSync(path.join(componentDir, `${componentName}.jsx`), componentTemplate);
fs.writeFileSync(path.join(componentDir, `${componentName}.stories.jsx`), storiesTemplate);
fs.writeFileSync(path.join(componentDir, 'index.js'), indexTemplate);

console.log(`✅ Component ${componentName} created successfully!`);
```

### Build System
```javascript
// rollup.config.js
import { defineConfig } from 'rollup';
import { babel } from '@rollup/plugin-babel';
import { nodeResolve } from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';
import external from 'rollup-plugin-peer-deps-external';
import { terser } from 'rollup-plugin-terser';
import packageJson from './package.json';

export default defineConfig([
  // CommonJS build
  {
    input: 'components/index.js',
    output: {
      file: packageJson.main,
      format: 'cjs',
      exports: 'named',
      sourcemap: true
    },
    plugins: [
      external(),
      nodeResolve(),
      commonjs(),
      babel({
        babelHelpers: 'bundled',
        exclude: 'node_modules/**',
        presets: ['@babel/preset-react']
      }),
      terser()
    ]
  },
  
  // ES modules build
  {
    input: 'components/index.js',
    output: {
      file: packageJson.module,
      format: 'esm',
      exports: 'named',
      sourcemap: true
    },
    plugins: [
      external(),
      nodeResolve(),
      commonjs(),
      babel({
        babelHelpers: 'bundled',
        exclude: 'node_modules/**',
        presets: ['@babel/preset-react']
      }),
      terser()
    ]
  }
]);
```

### Package Configuration
```json
{
  "name": "@your-org/design-system",
  "version": "1.0.0",
  "description": "A consistent design system for your organization",
  "main": "dist/index.js",
  "module": "dist/index.esm.js",
  "types": "dist/index.d.ts",
  "files": [
    "dist",
    "README.md"
  ],
  "scripts": {
    "build": "rollup -c",
    "dev": "rollup -c -w",
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build",
    "test": "jest",
    "test:watch": "jest --watch",
    "lint": "eslint components/**/*.{js,jsx}",
    "lint:fix": "eslint components/**/*.{js,jsx} --fix",
    "generate-component": "node scripts/component-generator.js"
  },
  "peerDependencies": {
    "react": ">=16.8.0",
    "react-dom": ">=16.8.0",
    "styled-components": ">=5.0.0"
  },
  "devDependencies": {
    "@babel/core": "^7.20.0",
    "@babel/preset-react": "^7.18.0",
    "@rollup/plugin-babel": "^6.0.0",
    "@rollup/plugin-commonjs": "^24.0.0",
    "@rollup/plugin-node-resolve": "^15.0.0",
    "@storybook/react": "^7.0.0",
    "eslint": "^8.30.0",
    "jest": "^29.0.0",
    "rollup": "^3.0.0",
    "rollup-plugin-peer-deps-external": "^2.2.4",
    "rollup-plugin-terser": "^7.0.0"
  },
  "keywords": [
    "design-system",
    "components",
    "ui",
    "react"
  ],
  "author": "Your Organization",
  "license": "MIT"
}
```

## Advanced Patterns

### Compound Components
```javascript
// components/Form/Form.jsx
import React, { createContext, useContext } from 'react';
import PropTypes from 'prop-types';
import styled from 'styled-components';
import { spacing, color } from '../../utils/styled-utils';

const FormContext = createContext();

const useForm = () => {
  const context = useContext(FormContext);
  if (!context) {
    throw new Error('Form components must be used within a Form');
  }
  return context;
};

const StyledForm = styled.form`
  display: flex;
  flex-direction: column;
  gap: ${spacing(4)};
`;

export const Form = ({ 
  children, 
  onSubmit, 
  disabled = false,
  ...props 
}) => {
  const contextValue = {
    disabled
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    if (!disabled && onSubmit) {
      onSubmit(event);
    }
  };

  return (
    <FormContext.Provider value={contextValue}>
      <StyledForm onSubmit={handleSubmit} {...props}>
        {children}
      </StyledForm>
    </FormContext.Provider>
  );
};

// Form Field compound component
const FieldWrapper = styled.div`
  display: flex;
  flex-direction: column;
  gap: ${spacing(2)};
`;

const FieldLabel = styled.label`
  font-size: ${({ theme }) => theme.typography.fontSize.sm};
  font-weight: ${({ theme }) => theme.typography.fontWeight.medium};
  color: ${color('neutral.700')};
`;

const FieldError = styled.span`
  color: ${color('semantic.error.500')};
  font-size: ${({ theme }) => theme.typography.fontSize.sm};
`;

const FieldHelp = styled.span`
  color: ${color('neutral.500')};
  font-size: ${({ theme }) => theme.typography.fontSize.sm};
`;

Form.Field = ({ 
  label, 
  error, 
  helpText, 
  required, 
  children, 
  ...props 
}) => {
  const { disabled } = useForm();
  const fieldId = props.id || `field-${Math.random().toString(36).substr(2, 9)}`;

  return (
    <FieldWrapper {...props}>
      {label && (
        <FieldLabel htmlFor={fieldId}>
          {label}
          {required && <span aria-hidden="true"> *</span>}
        </FieldLabel>
      )}
      
      {React.cloneElement(children, {
        id: fieldId,
        disabled: disabled || children.props.disabled,
        'aria-describedby': helpText ? `${fieldId}-help` : undefined,
        'aria-invalid': !!error
      })}
      
      {error && (
        <FieldError role="alert">
          {error}
        </FieldError>
      )}
      
      {helpText && !error && (
        <FieldHelp id={`${fieldId}-help`}>
          {helpText}
        </FieldHelp>
      )}
    </FieldWrapper>
  );
};

Form.propTypes = {
  children: PropTypes.node.isRequired,
  onSubmit: PropTypes.func,
  disabled: PropTypes.bool
};

Form.Field.propTypes = {
  label: PropTypes.string,
  error: PropTypes.string,
  helpText: PropTypes.string,
  required: PropTypes.bool,
  children: PropTypes.element.isRequired
};
```

### Higher-Order Components
```javascript
// hoc/withValidation.jsx
import React from 'react';

export const withValidation = (WrappedComponent) => {
  return React.forwardRef(({ 
    validate, 
    onValidation, 
    ...props 
  }, ref) => {
    const [error, setError] = React.useState('');
    const [isValid, setIsValid] = React.useState(false);

    const handleValidation = (value) => {
      if (validate) {
        const validationResult = validate(value);
        
        if (typeof validationResult === 'string') {
          setError(validationResult);
          setIsValid(false);
        } else if (validationResult === false) {
          setError('Invalid value');
          setIsValid(false);
        } else {
          setError('');
          setIsValid(true);
        }
        
        onValidation?.({
          isValid: !validationResult,
          error: typeof validationResult === 'string' ? validationResult : ''
        });
      }
    };

    return (
      <WrappedComponent
        ref={ref}
        {...props}
        error={error}
        isValid={isValid}
        onValidation={handleValidation}
      />
    );
  });
};

// Usage example
const ValidatedInput = withValidation(Input);

// Validation functions
export const validators = {
  required: (message = 'This field is required') => (value) => 
    !value ? message : true,

  email: (message = 'Please enter a valid email') => (value) => 
    !/^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$/.test(value) ? message : true,

  minLength: (min, message) => (value) =>
    value.length < min ? message || `Must be at least ${min} characters` : true,

  maxLength: (max, message) => (value) =>
    value.length > max ? message || `Must be less than ${max} characters` : true,

  pattern: (regex, message = 'Invalid format') => (value) =>
    !regex.test(value) ? message : true
};

// Composable validation
export const composeValidators = (...validators) => (value) => {
  for (const validator of validators) {
    const result = validator(value);
    if (result !== true) {
      return result;
    }
  }
  return true;
};
```

## Testing & Quality

### Component Testing
```javascript
// components/Button/Button.test.jsx
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import { ThemeProvider } from '../../providers/ThemeProvider';
import { Button } from './Button';

const renderWithTheme = (component) => {
  return render(
    <ThemeProvider>
      {component}
    </ThemeProvider>
  );
};

describe('Button', () => {
  test('renders with correct text', () => {
    renderWithTheme(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument();
  });

  test('handles click events', () => {
    const handleClick = jest.fn();
    renderWithTheme(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  test('renders with different variants', () => {
    const { rerender } = renderWithTheme(<Button variant="primary">Primary</Button>);
    expect(screen.getByRole('button')).toHaveStyle({ backgroundColor: expect.any(String) });

    rerender(<ThemeProvider><Button variant="secondary">Secondary</Button></ThemeProvider>);
    expect(screen.getByRole('button')).toHaveStyle({ backgroundColor: 'transparent' });
  });

  test('is disabled when disabled prop is true', () => {
    renderWithTheme(<Button disabled>Disabled</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  test('shows loading state', () => {
    renderWithTheme(<Button loading>Loading</Button>);
    expect(screen.getByRole('button')).toHaveAttribute('disabled');
    expect(screen.getByText('Loading')).toBeInTheDocument();
  });

  test('renders with icons', () => {
    renderWithTheme(
      <Button leftIcon={<span data-testid="left-icon">←</span>}>
        With Icon
      </Button>
    );
    expect(screen.getByTestId('left-icon')).toBeInTheDocument();
  });

  test('forwards ref correctly', () => {
    const ref = React.createRef();
    renderWithTheme(<Button ref={ref}>Ref</Button>);
    expect(ref.current).toBeInstanceOf(HTMLButtonElement);
  });
});
```

### Accessibility Testing
```javascript
// utils/test-utils.js
import { render } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';
import { ThemeProvider } from '../providers/ThemeProvider';

expect.extend(toHaveNoViolations);

export const renderWithTheme = (ui, options) => {
  return render(ui, { 
    wrapper: ThemeProvider, 
    ...options 
  });
};

export const testAccessibility = async (ui) => {
  const { container } = renderWithTheme(ui);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
};

// components/Button/Button.a11y.test.jsx
import React from 'react';
import { testAccessibility } from '../../../utils/test-utils';
import { Button } from './Button';

describe('Button Accessibility', () => {
  test('should have no accessibility violations', async () => {
    await testAccessibility(<Button>Accessible button</Button>);
  });

  test('should be accessible when disabled', async () => {
    await testAccessibility(<Button disabled>Disabled button</Button>);
  });

  test('should be accessible when loading', async () => {
    await testAccessibility(<Button loading>Loading button</Button>);
  });
});
```

### Visual Regression Testing
```javascript
// .storybook/test-runner.js
const { injectAxe, checkA11y } = require('@storybook/addon-a11y');
const { toMatchImageSnapshot } = require('jest-image-snapshot');

expect.extend({ toMatchImageSnapshot });

module.exports = {
  async preRender(page) {
    await injectAxe(page);
  },
  async postRender(page, context) {
    await checkA11y(page, '#root', {
      detailedReport: true,
      detailedReportOptions: {
        html: true,
      },
    });

    // Visual testing
    const image = await page.screenshot();
    expect(image).toMatchImageSnapshot({
      failureThreshold: 0.02,
      failureThresholdType: 'percent',
    });
  },
};
```

## Distribution & Maintenance

### Versioning Strategy
```javascript
// scripts/version-check.js
const fs = require('fs');
const { execSync } = require('child_process');

class VersionManager {
  constructor() {
    this.packageJson = JSON.parse(fs.readFileSync('./package.json', 'utf8'));
    this.changelog = this.readChangelog();
  }

  readChangelog() {
    try {
      return fs.readFileSync('./CHANGELOG.md', 'utf8');
    } catch {
      return '';
    }
  }

  getNextVersion(type = 'patch') {
    const currentVersion = this.packageJson.version;
    const [major, minor, patch] = currentVersion.split('.').map(Number);

    switch (type) {
      case 'major':
        return `${major + 1}.0.0`;
      case 'minor':
        return `${major}.${minor + 1}.0`;
      case 'patch':
      default:
        return `${major}.${minor}.${patch + 1}`;
    }
  }

  validateChanges() {
    const changes = execSync('git status --porcelain').toString();
    
    if (changes) {
      throw new Error('There are uncommitted changes. Please commit or stash them first.');
    }

    // Check if tests pass
    try {
      execSync('npm test', { stdio: 'inherit' });
    } catch {
      throw new Error('Tests are failing. Please fix them before releasing.');
    }

    // Check if build works
    try {
      execSync('npm run build', { stdio: 'inherit' });
    } catch {
      throw new Error('Build is failing. Please fix it before releasing.');
    }
  }

  async createRelease(type = 'patch') {
    this.validateChanges();
    
    const nextVersion = this.getNextVersion(type);
    console.log(`Creating release ${nextVersion}...`);

    // Update package.json
    this.packageJson.version = nextVersion;
    fs.writeFileSync('./package.json', JSON.stringify(this.packageJson, null, 2));

    // Create git tag
    execSync(`git add package.json`);
    execSync(`git commit -m "release: v${nextVersion}"`);
    execSync(`git tag v${nextVersion}`);

    console.log(`✅ Release ${nextVersion} created successfully!`);
    console.log('Run "git push --follow-tags" to publish the release.');
  }
}

module.exports = { VersionManager };
```

### Changelog Management
```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New `DataTable` component with sorting and pagination
- `useTheme` hook for consuming theme values

### Changed
- Improved accessibility for `Button` component
- Updated color tokens for better contrast ratios

### Fixed
- Fixed `Input` component focus styles in Safari
- Resolved TypeScript types for compound components

## [1.2.0] - 2023-11-15

### Added
- Dark theme support
- RTL layout support
- New `Card` component variants

### Changed
- **Breaking**: Updated spacing scale to use 4px base
- **Breaking**: Renamed `color` prop to `variant` in Button

### Migration Guide
To migrate from 1.1.0 to 1.2.0:

1. Update Button component usage:
   ```jsx
   // Before
   <Button color="primary">
   
   // After  
   <Button variant="primary">
   ```

2. Update spacing values:
   ```jsx
   // Before
   margin: '16px'
   
   // After
   margin: '4' // 16px in new scale
   ```
```

## Real-World Example

### Complete Design System Implementation
```javascript
// components/index.js
// Foundations
export { designTokens } from '../tokens/design-tokens';
export { ThemeProvider, useTheme } from '../providers/ThemeProvider';

// Layout
export { Box } from './Box/Box';
export { Flex } from './Flex/Flex';
export { Grid } from './Grid/Grid';
export { Container } from './Container/Container';

// Forms
export { Button } from './Button/Button';
export { Input } from './Input/Input';
export { Textarea } from './Textarea/Textarea';
export { Select } from './Select/Select';
export { Checkbox } from './Checkbox/Checkbox';
export { Radio } from './Radio/Radio';
export { Switch } from './Switch/Switch';
export { Form } from './Form/Form';

// Data Display
export { Card } from './Card/Card';
export { Table } from './Table/Table';
export { Badge } from './Badge/Badge';
export { Avatar } from './Avatar/Avatar';
export { Icon } from './Icon/Icon';

// Feedback
export { Alert } from './Alert/Alert';
export { Toast } from './Toast/Toast';
export { Spinner } from './Spinner/Spinner';
export { Skeleton } from './Skeleton/Skeleton';
export { Progress } from './Progress/Progress';

// Overlays
export { Modal } from './Modal/Modal';
export { Drawer } from './Drawer/Drawer';
export { Tooltip } from './Tooltip/Tooltip';
export { Popover } from './Popover/Popover';

// Navigation
export { Tabs } from './Tabs/Tabs';
export { Breadcrumb } from './Breadcrumb/Breadcrumb';
export { Pagination } from './Pagination/Pagination';

// Typography
export { Text } from './Text/Text';
export { Heading } from './Heading/Heading';

// Utilities
export {
  spacing,
  color,
  breakpoint,
  responsive,
  typography,
  focusVisible,
  srOnly
} from '../utils/styled-utils';
```

### Usage Example
```javascript
// App.jsx
import React from 'react';
import {
  ThemeProvider,
  Container,
  Heading,
  Text,
  Button,
  Card,
  Flex,
  Input,
  Form
} from '@your-org/design-system';

function App() {
  const handleSubmit = (data) => {
    console.log('Form submitted:', data);
  };

  return (
    <ThemeProvider>
      <Container>
        <Heading as="h1" size="3xl" marginBottom="6">
          Welcome to Our Design System
        </Heading>
        
        <Text size="lg" color="neutral.600" marginBottom="8">
          Build consistent, accessible, and beautiful user interfaces.
        </Text>

        <Flex gap="6" wrap="wrap">
          <Card variant="elevated" size="md" style={{ flex: '1 1 300px' }}>
            <Card.Header>
              <Heading as="h3" size="lg">
                Get Started
              </Heading>
            </Card.Header>
            
            <Text marginBottom="4">
              Learn how to use our design system in your projects.
            </Text>
            
            <Button variant="primary" fullWidth>
              View Documentation
            </Button>
          </Card>

          <Card variant="elevated" size="md" style={{ flex: '1 1 300px' }}>
            <Card.Header>
              <Heading as="h3" size="lg">
                Contact Us
              </Heading>
            </Card.Header>
            
            <Form onSubmit={handleSubmit}>
              <Form.Field label="Email" required>
                <Input type="email" placeholder="your@email.com" />
              </Form.Field>
              
              <Form.Field label="Message" required>
                <Textarea placeholder="Your message..." rows={4} />
              </Form.Field>
              
              <Flex gap="3" marginTop="4">
                <Button type="submit" variant="primary">
                  Send Message
                </Button>
                <Button type="button" variant="ghost">
                  Cancel
                </Button>
              </Flex>
            </Form>
          </Card>
        </Flex>
      </Container>
    </ThemeProvider>
  );
}

export default App;
```

This comprehensive guide covers building a design system from planning and foundations to component development, documentation, testing, and distribution. The approach emphasizes consistency, accessibility, and maintainability while providing a solid foundation for scaling across teams and products.
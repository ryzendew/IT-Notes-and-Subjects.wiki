# Build Tools Guide: Webpack, Vite, Parcel

## Table of Contents
- [Introduction to Build Tools](#introduction-to-build-tools)
- [Webpack](#webpack)
- [Vite](#vite)
- [Parcel](#parcel)
- [Comparison & Use Cases](#comparison--use-cases)
- [Advanced Concepts](#advanced-concepts)

## Introduction to Build Tools

### What are Build Tools?
Build tools are essential development utilities that transform, bundle, and optimize your source code for production deployment.

**Key Functions:**
- **Bundling**: Combine multiple files into optimized bundles
- **Transpilation**: Convert modern JavaScript/TypeScript to browser-compatible code
- **Minification**: Reduce file size by removing unnecessary characters
- **Asset Processing**: Handle CSS, images, fonts, and other resources
- **Development Server**: Provide hot reloading and local development environment

## Webpack

### Beginner Level

#### Installation & Basic Setup

```bash
# Create project directory
mkdir webpack-demo
cd webpack-demo

# Initialize package.json
npm init -y

# Install webpack
npm install --save-dev webpack webpack-cli webpack-dev-server
```

#### Basic Project Structure
```
webpack-demo/
├── src/
│   ├── index.js
│   ├── utils.js
│   └── styles.css
├── dist/
├── package.json
└── webpack.config.js
```

#### Simple Configuration

**webpack.config.js:**
```javascript
const path = require('path');

module.exports = {
  // Entry point
  entry: './src/index.js',
  
  // Output configuration
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
    clean: true, // Clean dist folder before each build
  },
  
  // Development mode
  mode: 'development',
  
  // Development server
  devServer: {
    static: './dist',
    port: 3000,
    open: true,
    hot: true,
  },
};
```

**src/index.js:**
```javascript
import { greet } from './utils.js';
import './styles.css';

console.log(greet('Webpack'));
document.body.innerHTML = `<h1>${greet('Webpack')}</h1>`;
```

**src/utils.js:**
```javascript
export function greet(name) {
  return `Hello, ${name}!`;
}
```

**src/styles.css:**
```css
body {
  font-family: Arial, sans-serif;
  background: #f0f0f0;
  margin: 0;
  padding: 20px;
}

h1 {
  color: #333;
}
```

#### Loaders - Handling Different File Types

```bash
npm install --save-dev css-loader style-loader
```

**Updated webpack.config.js:**
```javascript
module.exports = {
  // ... previous config
  
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ['style-loader', 'css-loader'],
      },
      {
        test: /\.(png|svg|jpg|jpeg|gif)$/i,
        type: 'asset/resource',
      },
    ],
  },
};
```

### Intermediate Level

#### Multiple Entry Points & Code Splitting

**webpack.config.js:**
```javascript
module.exports = {
  entry: {
    main: './src/index.js',
    admin: './src/admin.js',
  },
  
  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
  },
  
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      },
    },
  },
};
```

#### Environment-Specific Configurations

**webpack.common.js:**
```javascript
const path = require('path');

module.exports = {
  entry: './src/index.js',
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ['style-loader', 'css-loader'],
      },
    ],
  },
};
```

**webpack.dev.js:**
```javascript
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'development',
  devtool: 'inline-source-map',
  devServer: {
    static: './dist',
  },
});
```

**webpack.prod.js:**
```javascript
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'production',
  devtool: 'source-map',
});
```

#### Package.json Scripts
```json
{
  "scripts": {
    "dev": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js",
    "build:dev": "webpack --config webpack.dev.js"
  }
}
```

### Advanced Level

#### Custom Loaders

**src/loaders/markdown-loader.js:**
```javascript
const marked = require('marked');

module.exports = function(source) {
  const html = marked.parse(source);
  return `export default ${JSON.stringify(html)}`;
};
```

#### Plugin Development

**src/plugins/banner-plugin.js:**
```javascript
class BannerPlugin {
  constructor(options) {
    this.banner = options.banner || '';
  }

  apply(compiler) {
    compiler.hooks.emit.tapAsync('BannerPlugin', (compilation, callback) => {
      for (const chunk of compilation.chunks) {
        for (const file of chunk.files) {
          compilation.assets[file] = {
            source: () => this.banner + compilation.assets[file].source(),
            size: () => this.banner.length + compilation.assets[file].size(),
          };
        }
      }
      callback();
    });
  }
}

module.exports = BannerPlugin;
```

#### Performance Optimization

**webpack.optimized.js:**
```javascript
module.exports = {
  optimization: {
    usedExports: true,
    minimize: true,
    sideEffects: false,
    runtimeChunk: 'single',
    moduleIds: 'deterministic',
  },
  
  performance: {
    hints: 'warning',
    maxEntrypointSize: 512000,
    maxAssetSize: 512000,
  },
};
```

## Vite

### Beginner Level

#### Installation & Setup

```bash
# Create new project
npm create vite@latest my-vite-app -- --template vanilla
cd my-vite-app

# Install dependencies
npm install
```

#### Basic Project Structure
```
my-vite-app/
├── src/
│   ├── main.js
│   ├── style.css
│   └── counter.js
├── index.html
├── package.json
└── vite.config.js
```

#### Simple Configuration

**vite.config.js:**
```javascript
import { defineConfig } from 'vite';

export default defineConfig({
  // Base public path
  base: '/',
  
  // Development server configuration
  server: {
    port: 3000,
    open: true,
  },
  
  // Build configuration
  build: {
    outDir: 'dist',
    sourcemap: true,
  },
});
```

**index.html:**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vite App</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

**src/main.js:**
```javascript
import './style.css';
import { setupCounter } from './counter.js';

document.querySelector('#app').innerHTML = `
  <div>
    <h1>Hello Vite!</h1>
    <div class="card">
      <button id="counter" type="button"></button>
    </div>
  </div>
`;

setupCounter(document.querySelector('#counter'));
```

### Intermediate Level

#### Framework Integration

**React Setup:**
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
```

**vite.config.js for React:**
```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
  },
  build: {
    target: 'esnext',
  },
});
```

#### Environment Variables

**.env:**
```env
VITE_API_URL=https://api.example.com
VITE_APP_TITLE=My Vite App
```

**Using Environment Variables:**
```javascript
console.log(import.meta.env.VITE_API_URL);
console.log(import.meta.env.VITE_APP_TITLE);
```

#### CSS Preprocessors

```bash
npm install --save-dev sass
```

**vite.config.js:**
```javascript
export default defineConfig({
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "./src/styles/variables.scss";`
      }
    }
  }
});
```

### Advanced Level

#### Custom Plugins

**src/plugins/custom-plugin.js:**
```javascript
export default function customPlugin() {
  return {
    name: 'custom-plugin',
    
    // Transform index.html
    transformIndexHtml(html) {
      return html.replace(
        '<title>',
        '<title>Custom Plugin - '
      );
    },
    
    // Configure development server
    configureServer(server) {
      server.middlewares.use((req, res, next) => {
        console.log(`Request: ${req.url}`);
        next();
      });
    },
    
    // Handle build process
    buildStart() {
      console.log('Build started...');
    },
  };
}
```

#### Advanced Configuration

**vite.advanced.config.js:**
```javascript
import { defineConfig } from 'vite';
import customPlugin from './src/plugins/custom-plugin.js';

export default defineConfig({
  plugins: [customPlugin()],
  
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          utils: ['lodash', 'axios'],
        },
      },
    },
    chunkSizeWarningLimit: 1000,
  },
  
  optimizeDeps: {
    include: ['heavy-dependency'],
  },
  
  experimental: {
    renderBuiltUrl(filename, { hostType }) {
      if (hostType === 'js') {
        return { runtime: `window.assetPath(${JSON.stringify(filename)})` };
      }
    },
  },
});
```

## Parcel

### Beginner Level

#### Zero Configuration Setup

```bash
# Create project
mkdir parcel-demo
cd parcel-demo

# Initialize
npm init -y

# Install Parcel
npm install --save-dev parcel

# Create basic files
mkdir src
touch src/index.html src/index.js src/style.css
```

#### Basic Project Structure
```
parcel-demo/
├── src/
│   ├── index.html
│   ├── index.js
│   └── style.css
├── package.json
└── .parcelrc
```

**src/index.html:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Parcel Demo</title>
    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <div id="app"></div>
    <script type="module" src="./index.js"></script>
</body>
</html>
```

**src/index.js:**
```javascript
import { createApp } from './app.js';

createApp(document.getElementById('app'));
```

**src/app.js:**
```javascript
export function createApp(container) {
  container.innerHTML = `
    <h1>Hello Parcel!</h1>
    <p>Zero configuration bundling</p>
  `;
}
```

#### Package.json Scripts
```json
{
  "scripts": {
    "dev": "parcel src/index.html",
    "build": "parcel build src/index.html",
    "watch": "parcel watch src/index.html"
  }
}
```

### Intermediate Level

#### Custom Configuration

**.parcelrc:**
```json
{
  "extends": "@parcel/config-default",
  "transformers": {
    "*.svg": ["@parcel/transformer-svg-react"]
  },
  "runtimes": ["...", "@parcel/runtime-react-refresh"]
}
```

#### Asset Handling

**Using Images:**
```javascript
import logo from './logo.png';

function createHeader() {
  const img = document.createElement('img');
  img.src = logo;
  img.alt = 'Logo';
  return img;
}
```

**CSS Modules:**
```css
/* style.module.css */
.button {
  background: blue;
  color: white;
}
```

```javascript
import styles from './style.module.css';

button.className = styles.button;
```

### Advanced Level

#### Custom Plugins

**parcel-plugin-custom.js:**
```javascript
const { Transformer } = require('@parcel/plugin');

module.exports = new Transformer({
  async transform({ asset }) {
    if (asset.type === 'js') {
      let code = await asset.getCode();
      
      // Add custom transformation
      code = code.replace(/console\.log/g, '// console.log');
      
      asset.setCode(code);
    }
    
    return [asset];
  }
});
```

#### Performance Optimization

**Advanced Build Configuration:**
```json
{
  "scripts": {
    "build:optimized": "parcel build src/index.html --no-source-maps --no-cache --detailed-report"
  }
}
```

## Comparison & Use Cases

### Feature Comparison

| Feature | Webpack | Vite | Parcel |
|---------|---------|------|--------|
| **Configuration** | Extensive | Minimal | Zero-config |
| **Build Speed** | Slow | Very Fast | Fast |
| **HMR** | Good | Excellent | Good |
| **Plugin Ecosystem** | Extensive | Growing | Good |
| **Learning Curve** | Steep | Moderate | Easy |
| **Production Bundle** | Excellent | Excellent | Good |

### When to Use Each Tool

#### Choose Webpack When:
- You need maximum customization
- Working with complex, legacy projects
- Enterprise-level applications
- Need extensive plugin ecosystem

#### Choose Vite When:
- Starting new projects
- Need fast development server
- Working with modern frameworks
- Want minimal configuration

#### Choose Parcel When:
- Quick prototyping
- Simple projects
- Zero configuration preferred
- Learning web development

## Advanced Concepts

### Module Federation (Webpack 5)

**webpack.config.js (Host):**
```javascript
const ModuleFederationPlugin = require('webpack/lib/container/ModuleFederationPlugin');

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'host',
      remotes: {
        app1: 'app1@http://localhost:3001/remoteEntry.js',
      },
    }),
  ],
};
```

### Tree Shaking Analysis

**webpack-bundle-analyzer:**
```javascript
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin()
  ]
};
```

### Caching Strategies

**Webpack Caching:**
```javascript
module.exports = {
  cache: {
    type: 'filesystem',
    buildDependencies: {
      config: [__filename],
    },
  },
};
```

**Vite Caching:**
```javascript
export default defineConfig({
  cacheDir: '.vite',
  optimizeDeps: {
    include: ['react', 'react-dom'],
  },
});
```

## Migration Guide

### Webpack to Vite Migration

**1. Update package.json:**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "devDependencies": {
    "vite": "^4.0.0"
  }
}
```

**2. Create vite.config.js:**
```javascript
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    // Add framework-specific plugins
  ],
  resolve: {
    alias: {
      // Map webpack aliases
    }
  }
});
```

## Best Practices

### Performance Optimization

1. **Code Splitting:**
```javascript
// Dynamic imports
const HeavyComponent = lazy(() => import('./HeavyComponent'));
```

2. **Asset Optimization:**
```javascript
// Webpack
module.exports = {
  module: {
    rules: [
      {
        test: /\.(png|jpg|jpeg)$/i,
        type: 'asset',
        parser: {
          dataUrlCondition: {
            maxSize: 8 * 1024, // 8kb
          },
        },
      },
    ],
  },
};
```

3. **Bundle Analysis:**
```bash
# Webpack
npx webpack-bundle-analyzer dist/main.js

# Vite
npx vite-bundle-analyzer dist
```

### Development Workflow

1. **Hot Module Replacement:**
```javascript
// Vite
if (import.meta.hot) {
  import.meta.hot.accept('./module.js', (newModule) => {
    // Update application
  });
}
```

2. **Environment-Specific Configs:**
```javascript
// Conditional configuration
export default defineConfig(({ command, mode }) => {
  if (command === 'serve') {
    return devConfig;
  } else {
    return prodConfig;
  }
});
```

This guide provides a comprehensive overview from beginner to advanced concepts for all three major build tools. Each section includes practical examples and real-world use cases to help developers choose and master the right tool for their projects.
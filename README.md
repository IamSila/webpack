
# Webpack Project Boilerplate

A modern, minimal Webpack setup for building scalable front-end applications with ES6, SCSS, and optimized production builds.


## 📦 Overview

This project demonstrates how to configure and use **Webpack** from scratch for a modern JavaScript workflow.  
It includes:

- Modular **JavaScript (ES6+)** bundling
- **SCSS/SASS** and **CSS** loading
- **Image and asset optimization**
- **Development server** with hot reloading
- **Production optimization** (minification, hashing)
- Support for **Babel** transpilation


## 🗂️ Folder Structure

webpack-boilerplate/
│
├── 📁 src/
│   ├── app.js          # Entry point
│   ├── styles.scss       # Global styles
│   │
├── 📁 deploy/               # Auto-generated build output
│
├── webpack.config.js     # Webpack configuration
├── .babelrc              # Babel configuration
├── package.json
└── README.md


## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/webpack.git
   cd webpack
````

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run in development mode**

   ```bash
   npm run dev
   ```

   > Starts the dev server at [http://localhost:8080](http://localhost:8080)

4. **Build for production**

   ```bash
   npm run build
   ```

   > Outputs optimized assets to the `/deploy` folder.

---

## 🧩 Webpack Configuration Breakdown

### 🔹 Entry

Specifies where Webpack starts bundling:

```js
entry: './src/app.js',
```

### 🔹 Output

Defines where bundled files go:

```js
output: {
  path: path.resolve(__dirname, 'deploy'),
  filename: 'bundle.[contenthash].js',
  clean: true
}
```

### 🔹 Loaders

Used to transform files (e.g., SCSS → CSS, ES6 → JS):

```js
module: {
  rules: [
    {
      test: /\.js$/,
      exclude: /node_modules/,
      use: 'babel-loader',
    },
    {
      test: /\.scss$/,
      use: [MiniCssExtractPlugin.loader, 'css-loader', 'sass-loader'],
    },
    {
      test: /\.(png|jpg|jpeg|gif|svg)$/i,
      type: 'asset/resource',
    },
  ],
},
```

### 🔹 Plugins

Extend Webpack’s functionality:

```js
plugins: [
  new HtmlWebpackPlugin({
    template: './src/index.html',
    minify: false,
  }),
  new MiniCssExtractPlugin({
    filename: 'styles.[contenthash].css',
  }),
],
```

### 🔹 Dev Server

Enable hot reloading and serve files locally:

```js
devServer: {
  static: './dist',
  open: true,
  hot: true,
  port: 8080,
},
```


## 🚀 Scripts (from `package.json`)

| Command         | Description                      |
| --------------- | -------------------------------- |
| `npm run dev`   | Run dev server with live reload  |
| `npm run build` | Build production bundle          |
| `npm run clean` | Remove `/dist` folder (optional) |


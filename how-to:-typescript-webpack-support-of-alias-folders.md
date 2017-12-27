## Typescript: cannot find module "pages"

1. update the @ionic/app-config/config/webpack.conf.js
1. in dev_conf, prod_conf

```javascript
...
resolve: {
extensions: ['.ts', '.js', '.json'],
  modules: [path.resolve('node_modules')],
  alias: {
    pages: path.resolve(__dirname, "../../../../src/pages"),
    providers: path.resolve(__dirname, "../../../../src/providers"),
     components: path.resolve(__dirname, "../../../../src/components"),
      app: path.resolve(__dirname, "../../../../src/app"),
       models: path.resolve(__dirname, "../../../../src/models"),
        misc: path.resolve(__dirname, "../../../../src/misc")  
        }
    },
  module: {
    loaders: [
```
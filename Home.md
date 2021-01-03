# Installation

**Krabs** can be installed on any Next.js/Express.js based repository, as it acts as middleware for every Express.js request.

# Using create-next-app

Let's create a new project using `create-next-app`:

```bash
npx create-next-app my-app && cd my-app
```

Now let's install Krabs and Express.js, as it will be our custom webserver for our Next.js-based websites:

```bash
yarn add express krabs
```

Create a new file called `index.js` inside the root of your project and fill it as follows:

```js
const express = require('express');
const next = require('next');
const krabs = require('krabs').default;
const krabs = require('./src/index');
const dev = process.env.NODE_ENV !== 'production';
const app = next({ dev });

async function main() {
  try {
    await app.prepare();

    const handle = app.getRequestHandler();
    const server = express();

    server
      .get('*', (req, res) => krabs(req, res, handle, app))
      .listen(3000, () => console.log('server ready'));

  } catch (err) {
    console.log(err.stack);
  }
}

main();
```

We can now write down some multi-tenant settings for our Krabs middleware. We can do so by creating a new file called `.krabs.js` inside our root folder or passing the configuration as a JavaScript object as the fourth argument to the `krabs` function.
We will proceed by creating a `.krabs.js` file, which will look as follows:

```js
module.exports = {
  tenants: [
    {
      name: 'website-1',
      domains: [
        {
          dev: 'local.website-1.com',
          stage: 'stage.website-1.com',
          prod: 'website-1.com',
        },
      ],
    },
    {
      name: 'website-2',
      domains: [
        {
          dev: 'local.website-2.com',
          stage: 'stage.website-2.com',
          prod: 'website-2.com',
        },
      ],
    },
    {
      name: 'website-3',
      domains: [
        {
          dev: 'local.website-3.com',
          stage: 'stage.website-3.com',
          prod: 'website-3.com',
        },
      ],
    },
  ],
};
```

As you can see, every tenant has a `name` property. We will create a new subfolder inside our `pages/` directory for each tenant:

```txt
- pages/
  - api/
  - _app.js
  - index.js
  - website-1
    - index.js
  - website-2
    - index.js
  - website-3
    - index.js
```

Krabs will route every request to one of your tenant's domains to its corresponding subfolder inside the `pages/` directory.
Now let's boot the server by typing:

```bash
node index.js
```

going to http://local.website-1.com, http://local.website-2.com, http://local.website-3.com, you should see the content of your different `index.js` files!*

*Remember to map those addresses in your hosts file!
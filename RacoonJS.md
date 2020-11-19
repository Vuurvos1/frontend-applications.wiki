# 🦝 Racoon JS

## Templating

```js
/**
 * @param {string} html - tempalte string
 * @param {object} options - object containing custom variables
 * @return {string} - New html for in the body
 */
function tempalteing(html, options) {
  const regex1 = RegExp('{{.*?}}', 'g');

  let match;
  while ((match = regex1.exec(html)) !== null) {
    html = html.replace(
      match[0],
      options[match[0].replace(/[{}]/g, '').trim()]
    );
  }

  return html;
}
```

Using this function is easy. First, we create a template where we can use `{{ }}` to implement variables inside our HTML

```html
<header>
  <h1>This is my 1st template</h1>

  <h2>{{ name }} is {{ emotie }}</h2>
</header>

<main></main>

<footer></footer>
```

Using the template in code

```js
// first we fetch the template
const template = await (await fetch(`./components/main.racoon`)).text();

// variables to add in the template
const option = {
  name: 'Mike',
  emotie: 'blij',
};

// format the template and add it to the body
document.querySelector('body').innerHTML = parse(x, option);
```

## Components

Components can be made using Web Components something that is quite well [supported across browsers](https://caniuse.com/?search=web%20components)

```js
// Create a new HTML element
class MyFeel extends HTMLElement {
  constructor() {
    super();
    this.shadow = this.attachShadow({ mode: 'open' });
  }

  get name() {
    return this.getAttribute('name');
  }

  static get observedAttributes() {
    return ['name'];
  }

  attributeChagedCallback(prop, oldVal, newVal) {
    if (prop === 'name') {
      this.render();
    }
  }

  connectedCallback() {
    this.render();
  }

  // Render elements on page
  render() {
    this.shadow.innerHTML += `<p>${this.name} is cool 😎</p>`;
  }
}

customElements.define('my-feel', MyFeel);
```

Now we can use the component we created above in our HTML, the `my-feel` element will be rendered like `<p>Mike is cool 😎</p>`. Logic inside these components could be expanded upon to also support other features like looping over data

```html
<main>
  <!-- This will be the custom component we created with the code from above -->
  <my-feel name="Mike"></my-feel>
</main>

<script type="module" src="js/index.js"></script>
```

## Conclusion

For now, this project will be a bit to complex and I do not have the experience to properly create a framework from scratch within two weeks so I will continue with an existing framework like Svelte. Maybe building my framework will be a project for another day

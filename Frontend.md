## HTML5

## CCS3

## Web Components
```js
const template = document.createElement('template');
template.innerHTML = `
    <button type="button" class="buy">buy</button>
`;
customElements.define('buy-button', class extends HTMLElement {
    constructor() { // no attributes allowed
        super();    // mandatory
        // create private state
        this._id = Date.now();
        this._buttonListener = e => console.log('Clicked')
    }
    connectedCallback() {
        // create DOM
        this.appendChild(template.content.cloneNode(true));
        // initialize elements
        this._button = this.querySelector('.buy');
        // register listeners
        this._button.addEventListener('click', this._buttonListener);
    }
    disconnectedCallback() {
        // unregister listeners (clean up)
        this._button.removeEventListener('click', this._buttonListener);
    }
    set text(text) {
        // you can set the text like:
        // document.querySelector('buy-button').text = 'get it!';
        this._button.innerHTML = text;
    }
    // public & private methods
    _buyAction() {
        console.log('Buy button clicked');
        this.dispatchEvent(new CustomEvent('buy:clicked', 
            {detail: {buttonId: this._id}, bubbles: true}));
    }
});
```

## References 
- [Reactive Frontend with Svelte](https://m.youtube.com/watch?v=AdNJ3fydeao)
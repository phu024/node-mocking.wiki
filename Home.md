# Node.js Service Mocking Wiki

## Introduction

Service mocking is a technique used in software development to simulate the behavior of external services or dependencies during testing and development. This wiki details the implementation of a demo project from the "Introduction to Node.js" (LFW111) course that explores service mocking concepts.

## Project Overview

The node-mocking project demonstrates how to build a client-side application that can interact with mock services. It provides a foundation for learning how to develop and test applications that depend on external services without requiring those services to be available during development.

## Technical Architecture

### Client-Side Implementation

The frontend is built using vanilla JavaScript and modern web standards:

1. **HTML Structure** (index.html):
   - Basic HTML page with a blue background (`#49dbff`)
   - "Fetch Products" button in the navigation bar
   - Empty `<div>` container for product display
   - HTML template defining the structure for each product item

2. **JavaScript Logic** (app.js):
   - Defines a custom web component (`<product-item>`) for consistent product display
   - Contains a hard-coded product dataset (to be replaced with mock service data later)
   - Implements the `populateProducts()` function that creates and populates product items
   - Sets up an event listener for the "Fetch Products" button

3. **Web Component Implementation**:
   - Uses the Custom Elements API to define reusable product items
   - Leverages Shadow DOM for style encapsulation
   - Utilizes HTML templates and slots for flexible content projection

### Data Flow

1. User clicks the "Fetch Products" button
2. Event listener triggers the `populateProducts()` function
3. Function clears any existing products from the display
4. For each product in the data array:
   - Creates a new `<product-item>` element
   - Creates span elements for the product name, price, and description
   - Sets the appropriate slot attribute on each span
   - Appends the spans to the product item
   - Adds the product item to the products container

### Shadow DOM Structure

Each product item uses a shadow DOM with:
- A styled `<details>` element for expandable/collapsible display
- A `<summary>` element containing the product name and price
- A paragraph element containing the product description
- CSS styling for consistent presentation

## Setup and Deployment

### Prerequisites

- Node.js installed on your system
- Global installation of the `serve` package

### Installation Steps

1. Create the project directory:
   ```bash
   mkdir node-mocking && cd node-mocking
   ```

2. Install the serve package globally:
   ```bash
   npm install -g serve
   ```

3. Create the static directory:
   ```bash
   mkdir static
   ```

4. Create the index.html and app.js files in the static directory with their respective contents

### Running the Application

1. Start the file server:
   ```bash
   serve -p 5050 static
   ```

2. Open a web browser and navigate to http://localhost:5050

3. Click the "Fetch Products" button to populate the product display

## Technical Details

### Custom Element Definition

```javascript
customElements.define('product-item', class Item extends HTMLElement {
    constructor() {
        super()
        const itemTmpl = document.querySelector('#item').content
        this.attachShadow({ mode: 'open' }).appendChild(itemTmpl.cloneNode(true))
    }
})
```

This code:
1. Defines a new custom element called `product-item`
2. Extends the HTMLElement class
3. Creates a shadow DOM in open mode
4. Clones the template content and attaches it to the shadow DOM

### Product Data Structure

Each product object contains:
- `id`: Unique product identifier (e.g., 'A1')
- `name`: Product name (e.g., 'Vacuum Cleaner')
- `rrp`: Recommended retail price (e.g., '99.99')
- `info`: Product description (e.g., 'The worst vacuum in the world.')

## Future Extensions

This foundation will be extended in upcoming sections to:
1. Replace hardcoded data with data from mock services
2. Implement different types of mock services
3. Demonstrate integration patterns between client and server
4. Explore testing strategies using mock services

Similar code found with 1 license type
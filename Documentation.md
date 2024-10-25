# svelte-bundle

A command-line tool for bundling Svelte components into standalone HTML files with optional Tailwind CSS support.

## Installation

```bash
# Install globally
npm install -g svelte-bundle

# Or use with npx
npx svelte-bundle
```

## Usage

Basic usage:
```bash
svelte-bundle -i <input-file.svelte> [options]
```

### Options

| Option | Description |
|--------|-------------|
| `-i, --input <path>` | **Required.** Path to the input Svelte file |
| `-o, --output <path>` | Output directory (defaults to current directory) |
| `--tw` | Enable Tailwind CSS processing |
| `--tw-config <path>` | Path to custom Tailwind config file (requires --tw) |
| `-f, --force` | Force overwrite without asking |
| `-v, --version` | Display version number |
| `-h, --help` | Display help information |

### Examples

Basic usage (without Tailwind):
```bash
svelte-bundle -i src/App.svelte
```

Output to specific directory:
```bash
svelte-bundle -i src/App.svelte -o dist/
```

Enable Tailwind CSS with default configuration:
```bash
svelte-bundle -i src/App.svelte --tw
```

Use custom Tailwind configuration:
```bash
svelte-bundle -i src/App.svelte --tw --tw-config tailwind.config.js
```

Force overwrite existing files:
```bash
svelte-bundle -i src/App.svelte -o dist/ -f
```

## Features

- Server-side rendering (SSR) for better SEO
- Hydration for client-side interactivity
- Optional Tailwind CSS support
- CSS minification
- JavaScript minification
- Single file output
- No build configuration required
- Works with Svelte components out of the box

## Input File Example

```svelte
<script>
  let count = 0;
</script>

<main class="container mx-auto p-4">
  <h1 class="text-2xl font-bold mb-4">Counter: {count}</h1>
  <button 
    on:click={() => count++}
    class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
  >
    Increment
  </button>
</main>

<style>
  /* Component-specific styles here */
  h1 {
    color: #333;
  }
</style>
```

## Output

The tool generates a single HTML file that includes:
- Minified HTML
- Inlined, minified CSS (including Tailwind if enabled)
- Minified JavaScript
- Hydration support for client-side interactivity

Example output structure:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>Static Svelte App</title>
    <style>/* Minified CSS here */</style>
</head>
<body>
    <div id="app"><!-- SSR content here --></div>
    <script>/* Minified JS here */</script>
</body>
</html>
```

## Using with Tailwind CSS

1. Enable Tailwind processing:
```bash
svelte-bundle -i src/App.svelte --tw
```

2. Custom Tailwind configuration:
Create a `tailwind.config.js`:
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#ff3e00',
      },
    },
  },
  plugins: [],
}
```

Use the custom config:
```bash
svelte-bundle -i src/App.svelte --tw --tw-config tailwind.config.js
```

## Development

### Prerequisites
- Node.js ≥ 18
- npm ≥ 7

### Setup
```bash
# Clone the repository
git clone https://github.com/uhteddy/svelte-bundle.git

# Install dependencies
cd svelte-bundle
npm install

# Run tests
npm test
```

### Running Tests
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For bugs and feature requests, please [open an issue](https://github.com/uhteddy/svelte-bundle/issues).
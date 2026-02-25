# 📦 Packages

A collection of reusable JavaScript packages for my projects.

## Available Packages

### [textdb](./textdb/)

A simple client for [TextDB](https://textdb.dev) - a free JSON storage API. Perfect for storing small amounts of data like todos, settings, or leaderboards.

```javascript
import { setup, save, load } from './textdb/textdbV1.js';

// Initialize - gets ID from URL or creates new one
const { id, data } = await setup();

// Save data
await save({ todos: [], lastUpdated: new Date().toISOString() });

// Load data
const data = await load();
```

**Features:**
- Automatic ID generation and URL management
- Simple save/load API
- Works in any ES module environment
- Free cloud storage via textdb.dev

**Used in:**
- [Game Store](https://github.com/merinm488/game-store) - Cloud scoreboards for all games

---

## Structure

```
packages/
├── textdb/
│   └── textdbV1.js    # TextDB client library
└── README.md          # This file
```

## Usage

Import packages using relative paths:

```javascript
// From a sibling directory
import { setup, save, load } from '../packages/textdb/textdbV1.js';

// From a nested directory (like game_store)
import { setup, save, load } from '../../packages/textdb/textdbV1.js';
```

## Adding a New Package

1. Create a new folder in `packages/`
2. Add your library code
3. Create a `README.md` for the package
4. Update this README with package details

---

Made with ❤️ for reusable code

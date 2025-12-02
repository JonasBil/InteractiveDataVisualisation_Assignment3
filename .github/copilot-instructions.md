# Copilot Instructions - Street Names Gender Visualization

## Project Overview
Interactive map visualization showing gender representation in European street names. Users can select up to 2 cities and see streets named after people, with female-named streets highlighted. Built with Svelte 5 + Vite.

## Tech Stack & Architecture
- **Svelte 5.39.5** (uses new runes API: `$state`, `$derived`, `$effect`)
- **Vite 7.1.7** for build tooling
- **SveltePlot 0.5.0** for optional data visualizations
- **d3-scale 4.0.2** for scale utilities
- Large dataset in `src/data.json` (50MB+, ~160k rows, not editable in VS Code)

## Critical Patterns

### Svelte 5 Runes (MANDATORY)
**Do NOT use Svelte 4 syntax.** This project requires Svelte 5's runes API:
```javascript
// ✅ Correct (Svelte 5)
let selectedCities = $state([]);
const femaleStreets = $derived(data.filter(d => d.gender === 'female'));
$effect(() => console.log(selectedCities));

// ❌ Wrong (Svelte 4 - DO NOT USE)
let selectedCities = [];
$: femaleStreets = data.filter(d => d.gender === 'female');
$: console.log(selectedCities);
```

### Component Structure
- Single-file component: `App.svelte` contains `<script>`, `<main>`, and `<style>` blocks
- Entry point: `src/index.js` uses `mount(App, { target })` (Svelte 5 syntax, not `new App()`)
- Data import pattern: `data.js` re-exports `data.json` to work around Vite JSON import limitations
- Scoped styles: CSS in `<style>` blocks is component-scoped automatically

### Data Schema
Each row in `data.json` represents a street with these key fields:
- `gisco_id`: Geographic identifier for the city
- `lau_name`: City name (e.g., "Wien", "Municipiul Sibiu")
- `country`: 2-letter country code
- `street_name`: Name of the street
- `person`: 1.0 if named after a person, 0.0 otherwise
- `gender`: "male", "female", or null
- `label`: Name of person/thing street is named after
- `description`, `occupation_label`, `wikipedia`, `picture_embed`: Rich metadata about the person
- `date_of_birth`, `date_of_death`, `place_of_birth_label`, etc.

**Data characteristics:**
- ~160k total records
- Streets where `person === 1.0` and `gender === "female"` should be highlighted
- Multiple cities across Europe (Wien, Sibiu, etc.)
- Many streets have null/missing gender data (not named after people)

## Development Workflow

### Commands
```bash
npm run dev      # Start Vite dev server (http://localhost:5173)
npm run build    # Production build to dist/
npm run preview  # Preview production build
```

### Feature Requirements
1. **City Selection**: Allow users to select up to 2 cities from dropdown/search
2. **Map Visualization**: Display street map for each selected city
3. **Gender Highlighting**: Female-named streets (where `gender === "female"` && `person === 1.0`) should be visually distinct
4. **Street Details**: Clicking a street shows details panel with:
   - Person's name (`label`)
   - Description, occupation
   - Birth/death dates and places
   - Wikipedia link
   - Picture if available (`picture_embed`)

### Implementation Approach
1. Filter data by `$derived()` based on selected cities
2. Group streets by city for side-by-side comparison
3. Consider using SVG for map rendering or a mapping library
4. Use contrasting colors for female vs male/unknown streets
5. Handle null/missing data gracefully

### Common Patterns
- **City filtering**: `data.filter(d => selectedCities.includes(d.lau_name))`
- **Female streets**: `data.filter(d => d.person === 1.0 && d.gender === 'female')`
- **Unique cities**: `[...new Set(data.map(d => d.lau_name))]`
- **Detail modal**: Use conditional rendering with `{#if selectedStreet}...{/if}`

## Key Files
- `src/App.svelte` - Main application (currently skeleton, ready for implementation)
- `src/data.js` - Data export wrapper
- `src/data.json` - ~160k street records (50MB+, inaccessible in VS Code editor)
- `src/index.js` - Application entry point
- `app.css` - Global styles
- `vite.config.js` - Minimal config with Svelte plugin

## Notes
- Dataset too large to view in VS Code - query structure via terminal if needed
- Focus on streets where `person === 1.0` (named after people)
- Gender is "female", "male", or null (not a person/unknown)
- Rich metadata available: Wikipedia links, images, biographical data
- Academic project for VUB Geography - Interactive Data Visualization course

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the Scheduler Card for Home Assistant's Lovelace UI - a custom card that allows users to create and manage time-based schedules for their smart home devices. The card works in conjunction with the [scheduler-component](https://github.com/nielsfaber/scheduler-component) integration.

## Commands

### Development Commands

```bash
# Install dependencies
npm install

# Build the project (runs lint, format, and rollup)
npm run build

# Development mode with watch
npm start

# Individual commands
npm run lint      # ESLint with auto-fix
npm run format    # Prettier formatting
npm run rollup    # Build distribution file
```

## Architecture

### Core Structure

- **Entry Point**: `src/scheduler-card.ts` - Main card component extending LitElement
- **Editor**: `src/scheduler-card-editor.ts` - Card configuration editor
- **Schedule Editor**: `src/editor/scheduler-editor.ts` - Main schedule creation/editing interface
  - `scheduler-editor-entity.ts` - Entity and action selection
  - `scheduler-editor-time.ts` - Time and day configuration  
  - `scheduler-editor-options.ts` - Additional options (conditions, periods, names)

### Key Components (`src/components/`)

- **time-picker.ts**: Time selection with sunrise/sunset support
- **timeslot-editor.ts**: Visual editor for time schemes with draggable markers
- **variable-picker.ts**: Action variable configuration (numeric/list/text)
- **button-group.ts**: Reusable button group component
- **my-relative-time.ts**: Displays relative time until next schedule trigger

### Data Processing (`src/data/`)

- **actions/**: Action computation, comparison, and display logic
- **entities/**: Entity filtering and feature detection
- **date-time/**: Date/time formatting and calculations
- **variables/**: Variable merging and computation
- **websockets.ts**: Communication with Home Assistant backend

### Standard Configuration (`src/standard-configuration/`)

Provides default configurations for common entity types:
- Action definitions for different domains
- Icons for entities, actions, and states
- Variable configurations for common attributes

### Localization

- **Languages**: 22+ languages supported in `src/localize/languages/`
- **Validation**: GitHub Actions workflow validates translations

## Build System

- **Bundler**: Rollup with TypeScript support
- **Output**: Single IIFE bundle at `dist/scheduler-card.js`
- **Dependencies**: Lit for web components, custom-card-helpers for HA integration

## TypeScript Configuration

- Target: ES2017
- Strict mode enabled
- Experimental decorators for Lit elements
- Module resolution: Node

## Key Types (`src/types.ts`)

- `Schedule`: Main schedule data structure
- `Action`: Service call with optional variables
- `Timeslot`: Time range with actions and conditions
- `Variable`: Action parameters (Level, List, Text types)
- `Condition`: Entity state conditions for schedules

## Testing Approach

The project uses GitHub Actions for validation:
- HACS validation for Home Assistant compatibility
- Language file validation with Python scripts

## Important Patterns

1. **Entity Filtering**: Uses include/exclude patterns with wildcard support
2. **Action Matching**: Compares actions by service + service_data
3. **Schedule Discovery**: Automatically finds existing schedules even if entities are removed
4. **Time Schemes**: Complex schedules with multiple timeslots throughout the day
5. **Condition System**: State-based conditions that must pass before action execution

## Common Development Tasks

### Adding a New Language

1. Create new JSON file in `src/localize/languages/`
2. Use `en.json` as template
3. Update language list in README
4. Run validation: `python3 .github/workflows/check.py`

### Adding Standard Configuration for New Entity Type

1. Add domain to `src/standard-configuration/standardActions.ts`
2. Define icons in `src/standard-configuration/standardIcon.ts`
3. Add any special variables in `src/standard-configuration/variables.ts`

### Debugging

- Version badge appears in browser console
- Check for aggressive caching issues with force refresh (CTRL+F5)
- Entity states and features logged during development mode

## Home Assistant Compatibility

- Recent fix in v3.2.15 for compatibility with HA 2025.5+
- Uses HA websocket API for backend communication
- Integrates with HA's theme system for styling

## Recent Updates

### Temperature Limit Improvements
- Increased default maximum temperature from 35°C to 80°C (95°F to 176°F) to support water heaters and geysers
- Added specialized `waterHeaterTemperatureVariable` function for water_heater entities
- Temperature limits are now prioritized: custom config > entity attributes > defaults
- Supports alternative attribute names for compatibility with different integrations
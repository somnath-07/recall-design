# AGENTS.md

## Project Goal

Build an MVP desktop app called Design Recall.

Design Recall is a Windows-first, local-first AI design inspiration library. It helps product designers save visual references from the web, manually describe the use case, auto-generate design metadata, and retrieve the right inspiration later using natural language search.

## Tech Stack

Use:

* Tauri v2
* React
* TypeScript
* Tailwind CSS
* shadcn/ui where useful
* SQLite
* Drizzle ORM if practical
* Local filesystem image storage
* Ollama-compatible local AI integration
* Local embeddings support, designed for nomic-embed-text via Ollama
* No paid APIs in MVP
* No cloud database
* No authentication
* Windows-first implementation

## MVP Scope

Build only the MVP. Do not overbuild.

Required screens:

1. Gallery
2. Add Inspiration
3. Inspiration Detail
4. AI Search
5. Settings

Required functionality:

1. Add inspiration manually with:

   * title
   * source URL
   * source type
   * screenshot/image upload
   * visual tag
   * use case
   * notes
   * project/client
   * optional manual tags

2. Store all data locally using SQLite.

3. Store images locally in an app data folder.

4. Display inspiration cards in a visual grid.

5. Filter by:

   * visual tag
   * use case
   * source type
   * project/client
   * manual tags

6. Natural language search:

   * user enters design intent, for example:
     "I need a premium SaaS hero with dashboard visual and dark theme"
   * app searches saved inspirations using a hybrid approach:

     * keyword search over title, notes, use case, tags, AI description
     * semantic search when embeddings exist
   * return ranked results with short reason why each match is relevant

7. AI indexing:

   * allow user to click "Generate AI Metadata"
   * use local Ollama endpoint if available
   * generate:

     * AI description
     * suggested tags
     * layout type
     * visual style
     * components detected
     * when to use this
   * gracefully fallback if Ollama is not running

8. Settings screen:

   * Ollama base URL
   * embedding model name
   * chat/vision model name
   * image storage path
   * database location
   * test connection button

Do not build browser extension in this first task unless the core app is complete.

## Browser Extension Later

Prepare architecture so a browser extension can later send data into the app, but do not build the extension yet.

Future capture payload should look like:

```json
{
  "title": "string",
  "url": "string",
  "sourceType": "twitter",
  "screenshotPath": "string",
  "note": "string",
  "useCase": "string",
  "visualTag": "string"
}
```

## Data Model

Create a local schema that supports:

### inspirations

* id
* title
* url
* source_type
* image_path
* visual_tag
* use_case
* project
* notes
* ai_description
* ai_tags
* layout_type
* visual_style
* components
* when_to_use
* embedding
* created_at
* updated_at

### tags

* id
* name

### inspiration_tags

* inspiration_id
* tag_id

## UX Principles

The app should feel like a clean designer tool.

Prioritize:

* fast saving
* visual gallery
* simple search
* useful metadata
* minimal UI
* dark/light friendly design
* keyboard-friendly interactions

Avoid:

* complex onboarding
* cloud sync
* team features
* accounts
* payment
* unnecessary animations
* over-engineered architecture

## Commands

Add clear commands in package.json for:

* dev
* build
* lint
* typecheck

Before finishing, run:

* npm install
* npm run typecheck
* npm run lint if configured
* npm run build if possible

If any command cannot run in the current environment, explain why and document the local command the user should run.

## Documentation Required

Create or update README.md with:

1. What the app does
2. Tech stack
3. Local setup for Windows
4. Ollama setup
5. Recommended models
6. How to run the app
7. How to add inspirations
8. How AI search works
9. Current limitations
10. Next steps

## Output Expectations

When done, summarize:

* files created
* features implemented
* commands run
* anything not completed
* exact local steps to run on Windows
# AGENTS.md

## Project Goal

Build an MVP desktop app called Design Recall.

Design Recall is a Windows-first, local-first AI design inspiration library. It helps product designers save visual references from the web, manually describe the use case, auto-generate design metadata, and retrieve the right inspiration later using natural language search.

## Tech Stack

Use:

* Tauri v2
* React
* TypeScript
* Tailwind CSS
* shadcn/ui where useful
* SQLite
* Drizzle ORM if practical
* Local filesystem image storage
* Ollama-compatible local AI integration
* Local embeddings support, designed for nomic-embed-text via Ollama
* No paid APIs in MVP
* No cloud database
* No authentication
* Windows-first implementation

## MVP Scope

Build only the MVP. Do not overbuild.

Required screens:

1. Gallery
2. Add Inspiration
3. Inspiration Detail
4. AI Search
5. Settings

Required functionality:

1. Add inspiration manually with:

   * title
   * source URL
   * source type
   * screenshot/image upload
   * visual tag
   * use case
   * notes
   * project/client
   * optional manual tags

2. Store all data locally using SQLite.

3. Store images locally in an app data folder.

4. Display inspiration cards in a visual grid.

5. Filter by:

   * visual tag
   * use case
   * source type
   * project/client
   * manual tags

6. Natural language search:

   * user enters design intent, for example:
     "I need a premium SaaS hero with dashboard visual and dark theme"
   * app searches saved inspirations using a hybrid approach:

     * keyword search over title, notes, use case, tags, AI description
     * semantic search when embeddings exist
   * return ranked results with short reason why each match is relevant

7. AI indexing:

   * allow user to click "Generate AI Metadata"
   * use local Ollama endpoint if available
   * generate:

     * AI description
     * suggested tags
     * layout type
     * visual style
     * components detected
     * when to use this
   * gracefully fallback if Ollama is not running

8. Settings screen:

   * Ollama base URL
   * embedding model name
   * chat/vision model name
   * image storage path
   * database location
   * test connection button

Do not build browser extension in this first task unless the core app is complete.

## Browser Extension Later

Prepare architecture so a browser extension can later send data into the app, but do not build the extension yet.

Future capture payload should look like:

```json
{
  "title": "string",
  "url": "string",
  "sourceType": "twitter",
  "screenshotPath": "string",
  "note": "string",
  "useCase": "string",
  "visualTag": "string"
}
```

## Data Model

Create a local schema that supports:

### inspirations

* id
* title
* url
* source_type
* image_path
* visual_tag
* use_case
* project
* notes
* ai_description
* ai_tags
* layout_type
* visual_style
* components
* when_to_use
* embedding
* created_at
* updated_at

### tags

* id
* name

### inspiration_tags

* inspiration_id
* tag_id

## UX Principles

The app should feel like a clean designer tool.

Prioritize:

* fast saving
* visual gallery
* simple search
* useful metadata
* minimal UI
* dark/light friendly design
* keyboard-friendly interactions

Avoid:

* complex onboarding
* cloud sync
* team features
* accounts
* payment
* unnecessary animations
* over-engineered architecture

## Commands

Add clear commands in package.json for:

* dev
* build
* lint
* typecheck

Before finishing, run:

* npm install
* npm run typecheck
* npm run lint if configured
* npm run build if possible

If any command cannot run in the current environment, explain why and document the local command the user should run.

## Documentation Required

Create or update README.md with:

1. What the app does
2. Tech stack
3. Local setup for Windows
4. Ollama setup
5. Recommended models
6. How to run the app
7. How to add inspirations
8. How AI search works
9. Current limitations
10. Next steps

## Output Expectations

When done, summarize:

* files created
* features implemented
* commands run# AGENTS.md

## Project Goal

Build an MVP desktop app called Design Recall.

Design Recall is a Windows-first, local-first AI design inspiration library. It helps product designers save visual references from the web, manually describe the use case, auto-generate design metadata, and retrieve the right inspiration later using natural language search.

## Tech Stack

Use:

* Tauri v2
* React
* TypeScript
* Tailwind CSS
* shadcn/ui where useful
* SQLite
* Drizzle ORM if practical
* Local filesystem image storage
* Ollama-compatible local AI integration
* Local embeddings support, designed for nomic-embed-text via Ollama
* No paid APIs in MVP
* No cloud database
* No authentication
* Windows-first implementation

## MVP Scope

Build only the MVP. Do not overbuild.

Required screens:

1. Gallery
2. Add Inspiration
3. Inspiration Detail
4. AI Search
5. Settings

Required functionality:

1. Add inspiration manually with:

   * title
   * source URL
   * source type
   * screenshot/image upload
   * visual tag
   * use case
   * notes
   * project/client
   * optional manual tags

2. Store all data locally using SQLite.

3. Store images locally in an app data folder.

4. Display inspiration cards in a visual grid.

5. Filter by:

   * visual tag
   * use case
   * source type
   * project/client
   * manual tags

6. Natural language search:

   * user enters design intent, for example:
     "I need a premium SaaS hero with dashboard visual and dark theme"
   * app searches saved inspirations using a hybrid approach:

     * keyword search over title, notes, use case, tags, AI description
     * semantic search when embeddings exist
   * return ranked results with short reason why each match is relevant

7. AI indexing:

   * allow user to click "Generate AI Metadata"
   * use local Ollama endpoint if available
   * generate:

     * AI description
     * suggested tags
     * layout type
     * visual style
     * components detected
     * when to use this
   * gracefully fallback if Ollama is not running

8. Settings screen:

   * Ollama base URL
   * embedding model name
   * chat/vision model name
   * image storage path
   * database location
   * test connection button

Do not build browser extension in this first task unless the core app is complete.

## Browser Extension Later

Prepare architecture so a browser extension can later send data into the app, but do not build the extension yet.

Future capture payload should look like:

```json
{
  "title": "string",
  "url": "string",
  "sourceType": "twitter",
  "screenshotPath": "string",
  "note": "string",
  "useCase": "string",
  "visualTag": "string"
}
```

## Data Model

Create a local schema that supports:

### inspirations

* id
* title
* url
* source_type
* image_path
* visual_tag
* use_case
* project
* notes
* ai_description
* ai_tags
* layout_type
* visual_style
* components
* when_to_use
* embedding
* created_at
* updated_at

### tags

* id
* name

### inspiration_tags

* inspiration_id
* tag_id

## UX Principles

The app should feel like a clean designer tool.

Prioritize:

* fast saving
* visual gallery
* simple search
* useful metadata
* minimal UI
* dark/light friendly design
* keyboard-friendly interactions

Avoid:

* complex onboarding
* cloud sync
* team features
* accounts
* payment
* unnecessary animations
* over-engineered architecture

## Commands

Add clear commands in package.json for:

* dev
* build
* lint
* typecheck

Before finishing, run:

* npm install
* npm run typecheck
* npm run lint if configured
* npm run build if possible

If any command cannot run in the current environment, explain why and document the local command the user should run.

## Documentation Required

Create or update README.md with:

1. What the app does
2. Tech stack
3. Local setup for Windows
4. Ollama setup
5. Recommended models
6. How to run the app
7. How to add inspirations
8. How AI search works
9. Current limitations
10. Next steps

## Output Expectations

When done, summarize:

* files created
* features implemented
* commands run
* anything not completed
* exact local steps to run on Windows

* anything not completed
* exact local steps to run on Windows

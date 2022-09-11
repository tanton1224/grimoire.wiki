# API Routes
This app uses the following API routes to dynamically update the page with info from the backend. 

## Decks 
* A user can get all created decks, get a specific deck by its id, create a new one, and update and delete their current decks.
  * ```GET /api/decks```
  * ```GET /api/decks/<deck_id>```
  * ```POST /api/decks```
  * ```PUT /api/decks/<deck_id>```
  * ```DELETE /api/decks/<deck_id>```

## Spellcards
* A user can get all created spellcards, get a specific spellcard by its id, create a new one, and update and delete their current spellcards.
  * ```GET /api/spellcards```
  * ```GET /api/spellcards/<spell_id>```
  * ```POST /api/spellcards```
  * ```PUT /api/spellcards/<spell_id>```
  * ```DELETE /api/spellcards/<spell_id>```
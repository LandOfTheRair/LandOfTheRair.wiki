# Frontend

## New components

`client/src/app/containers` - Figure out which container you're adding to (either `game` or `lobby`), then make a new component (either copy/paste/rename or `npx ng g component client/src/app/containers/<container>/component`), and start editing. Make sure the component is referenced in the module file where other components are. Make sure you edit the relevant component file to add the new one in there.

## New Features

If the feature is map related, it should be added to the `map` component, probably in the `phaserstates/logic.ts`, depending on the feature.

If the feature is not map related and the feature is not intuitive where it belongs, please reach out.

## Style Changes

Any styles relating to game components can be found in the `game.scss` file.

# Backend

## New Command

A command in the context of LotR is anything the client sends to the server via the `command` action. Examples include `echo`, `!say`, `@yell` and others (note: not all of these commands might exist). You will need to add your command to the relevant subfolder (if there isn't one, reach out!), then the `index.ts` file. From there, it should be auto-registered and ready to roll.

## New Action

An action in the context of LotR is anything that the client and server interact with. So, logging in is an action, for example. In `server/src/actions` you can find some folders. Probably, your action will fit into one of these categories but if it doesn't, reach out! Lots of code is there for example. You will also likely need to make some new `GameServerEvent` and `GameServerResponse` entries. Possibly, the client might need to be modified depending on the action. Remember to add it to the `index.ts` file.

## New Helper

Adding a new helper requires that you add one to the `server/src/helpers` area. Possibly, you might find a subfolder that fits your helper (it should be categorized somehow). Remember to add it to the `index.ts` file. You will also need to go to `core/Game.ts` and add it to the constructor, then again to the `initOrder` array below it.

## New Spell

* Add a macro entry in the modkit.
* Add a skill entry in `server/helpers/game/skills` (this links the macro to the game)
* Add a spell entry in `server/helpers/game/spells` (this links the spell to the game)
* Add a spell entry in `server/helpers/game/effects` (if needed; this links the spell effect to the game)

## New Entity

Adding a new entity is a bit of a process. You need to add it to the `server/src/models` folder, then to the `index.ts` file afterwards. The entity will then need to be attached to something else (probably account for shared data, or player for non-shared), which means the `accountDB.ts` file is where most hydrating/deflating logic will go.

**NOTE**: There is no logic in models. They are only data storage. All logic is done in helpers.

## New Player Class

1. Add a new class in core->settings
1. Add the new class to the BaseClass enum in game
1. Make sure all instances of the BaseClass enum usage in game cover the new class
1. Add a new trait tree for the class
1. Update all auto generated content

## Synced Data

Right now, there isn't any docs on syncing data to the client. It's WIP.

# Shared Code

**WARNING**: Shared code is not lint checked, and must not have any meaningful logic - ie, it cannot modify anything client side nor server side.

**Importing Shared Code**: To import shared code, do not pull it in directly from the `shared` folder. On the client side, import it from `src/interfaces`. On the server side, import it from `src/interfaces`.

## Interfaces / Enums / Constants

Add them to the `shared/interfaces` folder in their relevant area. If there needs to be a new file, make sure `index.ts` picks it up.

**NOTE**: There is no logic in models. They are only data storage. All logic is done in helpers.

## Functions

See warning above. Functions must not modify anything client or server side. These functions should be specifically useful to both client and server without much meaningful input. As an example, the XP calculator is available to both sides because copy/pasting this logic to be available in the client would be tedious to upkeep.

# Tests

Please. Tests for the data would be appreciated, and some of the old ones can be ported. Unit tests would also be appreciated.

# Not Documented?

Reach out, and I'll document anything that isn't represented here.
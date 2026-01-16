# Copilot Instructions for Soc Ops (Bingo Game)

## Development Checklist (MANDATORY)
Before committing changes, verify:
- [ ] `npm run lint` passes with no errors
- [ ] `npm run build` completes successfully
- [ ] `npm test` all tests pass

## Project Overview
Social bingo game for in-person mixers. React + TypeScript + Vite, auto-deploys to GitHub Pages on `main` push.

## Architecture
- **State**: `useBingoGame` hook manages game logic, localStorage persistence (key: `bingo-game-state`)
- **Logic**: Immutable operations in `bingoLogic.ts` (generateBoard, toggleSquare, checkBingo)
- **UI**: StartScreen → GameScreen → BingoBoard (5x5 grid) → BingoSquare
- **Data**: 24 questions in `data/questions.ts` + FREE SPACE at center (index 12)

## Key Patterns
- **Immutable Updates**: All state changes return new arrays/objects
- **localStorage Validation**: Version checking + type guards in `useBingoGame`
- **Fisher-Yates Shuffle**: Questions randomized on board generation
- **Win Detection**: 5 marked squares in row/column/diagonal

## Code Conventions
- Props interfaces inline above component, destructured in signature
- Board always 25 squares (5x5), center = FREE SPACE
- Tailwind v4: `@theme` directive (not config file), opacity as `bg-black/50`
- Avoid generic AI aesthetics—use distinctive typography, cohesive colors, targeted motion

## Common Tasks
- **Add Question**: Edit `data/questions.ts` array (auto-shuffles)
- **Adjust Board Size**: Update `bingoLogic.ts` CENTER_INDEX, `BingoBoard.tsx` grid-cols, tests
- **Debug State**: Check `showBingoModal`, `winningLine`, `winningSquareIds` (Set)

**Base Path**: Vite detects GitHub Pages via `VITE_REPO_NAME` env var → `/my-awesome-bingo/`

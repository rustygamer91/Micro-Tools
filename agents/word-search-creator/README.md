# Word Search Creator

A small utility that generates word search puzzles from word lists for Amazon KDP publishing. Takes a theme or custom word list and outputs puzzles in a CSV format that works with Book Bolt and spreadsheet tools.

Creating word search interiors by hand is slow and repetitive. This agent handles the grunt work—validating words, preventing duplicates, and formatting output—so you can focus on themes and book quality instead of manual puzzle construction.

## What it solves

- Eliminates manual puzzle creation in Excel or Book Bolt
- Prevents duplicate words and formatting errors
- Reduces puzzle book creation time from hours to minutes
- Outputs consistent CSV format ready for import

## How it works

1. Provide a theme (inspiration, nature, animals, sports, food, geography) or a custom word list
2. Specify number of puzzles and words per puzzle
3. Agent validates words meet KDP requirements (max 3-word phrases, ≤20 characters)
4. Generates puzzles ensuring no duplicates within each puzzle
5. Outputs CSV with one word per row, blank rows between puzzles

## Stack

- Cursor IDE
- GPT-5.1 Thinking
- CSV-based puzzle template (compatible with Book Bolt / spreadsheet tools)

## Links

- Code on GitHub: https://github.com/rustygamer91/word-search-creator
- Live page: https://www.aayushjain.space/agents/word-search-creator


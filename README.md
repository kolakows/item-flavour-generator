PoE2 Item Description Generator — Project Plan
Overview
Build an internal tool that generates flavorful item descriptions for Path of Exile 2-style items. The tool takes structured item data (type, stats, rarity, tags) and produces descriptions matching PoE's distinctive voice. Includes a UI for designers to review, edit, and export generated content.
Target stack

Language: Python 3.10+
Package manager: uv
Project structure: Modular folder structure separating data, generation, and UI components
Data: pandas, pydantic
LLM: ollama with Ministral 3B (3B params, includes visual capabilities), using instructor for structured outputs
UI: Streamlit for v1
Storage: In-memory with JSON import/export


Phase 1: Data acquisition and exploration
Task 1.1: Set up project structure

Initialize git repo (done with uv init)
Set up modular folder structure:
  - src/data_pipeline/ - data acquisition and processing
  - src/generation/ - LLM integration and generation logic
  - src/ui/ - Streamlit app components
  - data/raw/ - raw PoE2 data
  - data/processed/ - cleaned JSON data
  - tests/
Add initial dependencies with uv

Task 1.2: Acquire PoE2 data

Research available PoE2 data sources (RePoE2, community exports, wiki)
Download or scrape item data
Store raw data in data/raw/

Task 1.3: Explore and document the data

Create exploration notebook
Identify available fields: item types, base stats, modifiers, tags, rarity tiers
Catalog existing flavor text and descriptions for style reference


Phase 2: Data modeling and pipeline
Task 2.1: Define data schemas

Create pydantic models for:

BaseItem (name, type, base stats)
ItemModifier (affix name, values, tags)
UniqueItem (extends BaseItem with flavor text, lore)
GeneratedDescription (output schema)


Ensure schemas support validation and serialization

Task 2.2: Build data ingestion pipeline

Write parser for raw PoE2 data format
Transform into pydantic models
Output clean dataset to data/processed/ as JSON

Task 2.3: Build style reference corpus

Extract existing PoE2 flavor texts and descriptions
Categorize by item type, rarity, tone
Store as reference for prompt engineering


Phase 3: Generation pipeline
Task 3.1: Set up LLM infrastructure

Install and configure ollama with Ministral 3B
Create wrapper class for LLM calls (configuration in code for now)
Write basic test to verify generation works

Task 3.2: Design prompt templates

Study PoE2 description patterns and voice
Create prompt template that includes:

System context (you are a PoE2 item description writer)
Style guidelines extracted from analysis
Few-shot examples from real items
Structured input (item data as JSON)
Output format specification


Store templates in src/prompts/

Task 3.3: Implement structured output with instructor

Define output schema matching GeneratedDescription
Integrate instructor with your LLM wrapper
Ensure outputs validate against schema

Task 3.4: Build generation service

Create function: generate_description(item: BaseItem, n_variants: int) -> List[GeneratedDescription]
Support generating multiple variants for a single item
Add controls: temperature, style variants, length constraints


Phase 4: User interface
Task 4.1: Build basic Streamlit app structure

Create main app file
Set up navigation: Browse Items, Generate, Review, Export
Load item data from JSON into memory

Task 4.2: Implement item browser

Display paginated list of items from loaded data
Filter by type, rarity, tags
Show item details: stats, existing description (if any), metadata

Task 4.3: Implement generation interface

Select an item to generate descriptions for
Configure generation parameters (number of variants, style, length, temperature)
Trigger generation and display multiple variant results side-by-side

Task 4.4: Implement review workflow

Display generated description variants alongside item data
Allow editing in-place
Select preferred variant or mark for export

Task 4.5: Implement export functionality

Export accepted descriptions as JSON
Export as CSV for spreadsheet workflows
Optional: format for direct game import (if format is known)


Phase 5: Iteration and refinement
Task 5.1: Improve prompt engineering

Analyze generation quality across item types
Refine prompts based on results
Add more few-shot examples where needed


Phase 6: Further improvements (optional)
Task 6.1: Quality checks and validation

Add basic heuristics: length limits, forbidden words, repetition detection
Flag outputs that seem off-style
Create regeneration mechanism for failed checks

Task 6.2: Batch processing

Generate descriptions for all items of a type
Progress tracking and cancellation

Task 6.3: Style transfer between games

Adapt the tool to generate BG3-style descriptions for the same items
Demonstrates the system generalizes

Task 6.4: Consistency checking

Flag generated descriptions that contradict existing lore
Check for repeated phrases across generated corpus

Task 6.5: Documentation and demo materials

README with project overview and setup instructions
Document the generation approach and design decisions
Add screenshots/GIFs of the UI
Prepare before/after comparison examples


Suggested order of work

Phase 1 (data) — get this solid before writing any generation code
Phase 2 (modeling) — clean abstractions will save time later
Phase 3 (generation) — prove the core idea works
Phase 4 (UI) — make it usable and complete the workflow
Phase 5 (iteration) — refine prompts based on results
Phase 6 (improvements) — only if time permits


Success criteria

Can ingest PoE2 item data and display it cleanly
Generates descriptions that plausibly match PoE2's voice
Generates multiple variants for comparison
Provides a UI where a designer could realistically review and curate content
Exports usable data
Codebase is clean, modular, and well-structured
## How The UI Works

DragonScout is built atop of a dynamic config system. The scouting interface and analysis utilities are generated using two JSON files. One for match, and one for pit scouting. This approach lets us easily update & maintain the app for each season, and also lets teams customize their scouting config according to their needs through the admin panel.

Each JSON is a list of named pages that each have a list of named components.

DragonScout uses the following components for data collection:

- Stepper/Counter
- Toggle Button
- Dropdown (Single & Multiple Selection)
- Text Field
- Radio Button
- Slider
- Photo Upload

## How to Create Your Own Config

The configuration tab in the admin panel offers an easy way to tailor the scouting interface to your team's needs. We also provide a JSON schema to validate your config against. The easiest way to use a custom config is creating one through the admin panel right after you duplicate the template spreadsheet, before you initialize the spreadsheet or do any scouting.

If you want to change your config after you’ve initialized your spreadsheet through the admin panel or through starting scouting (basically if your spreadsheet has headers), you’ll need to clean the original individual sheets (match, pit, etc.) and reinitialize the spreadsheet. You can rename your old sheets to save your data. However, we don’t recommend changing configs after starting scouting as the app uses your current configuration for headers and analysis. If you really need to, you can consider organizing your old data to match the new headers after reinitialization. 

## Notes

### Unused Properties

When looking at this year's JSONs or the schema you might notice the following fields:

- "subjective" for pages
- "display" for fields
- "pointCalculation" for pages

The first two were used in the release version but have now been deprecated and serve as placeholders, and will be removed in a later version after the 2026 season. The last one will be a part of our scouter accuracy evaluation feature that is currently a work in progress.
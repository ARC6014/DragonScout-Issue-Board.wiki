## Welcome to the DragonScout wiki!

DragonScout is the scouting app developed by ARC#6014

DragonScout was developed as an online-first scouting app. It was initially developed as an internal tool, but we decided to release it to the public for teams like ourselves, that struggle with organization during scouting.

2025 was DragonScouts first public Season. DragonScout has been battle tested and proven to work. In its first year, teams at over 10 events worldwide used DragonScout as their scouting app.

Check out [Quick-Start](https://github.com/ARC6014/DragonScout-Issue-Board/wiki/Quick-Start) to get started in under 10 minutes.

### What DragonScout has to offer:
- Match & Pit scouting with Image uploads
- Our custom scouting pools system synced with a scouting rotation tracking system.
- TBA API integration
- Scouting coverage analysis that identifies missed pits and missed robots during match scouting.
- A fully fledged [admin panel](https://dspanel.arc6014.com/) for scouter tracking & data analysis
- A completely customizable configuration system where scouting interfaces, data fields and analysis functionality are all controlled by a single JSON file
- Offline capabilities (QR Code Scouting)
- Android, IOS and Web Support
- An active developer team ready to provide support on Github and CD.

### Scouting pools

Scouting pools is one of the key features of DragonScout

As the name suggests, it is a system where all scouters are put together in a pool that is linked to with spreadsheet. It enables people using the app and scouting leads on the admin panel to track who is scouting (or preparing to scout) which team. That way, scouting leads can easily coordinate scouting and make sure every robot on the field is going to get scouted. In a way, it is multiplayer Scouting.

### Custom Configs

The configuration tab in the admin panel offers an easy way to tailor the scouting interface to your team's needs. We also provide a JSON schema to validate your config against. The easiest way to use a custom config is creating one through the admin panel right after you duplicate the template spreadsheet, before you initialize the spreadsheet or do any scouting.

If you want to change your config after you’ve initialized your spreadsheet through the admin panel or through starting scouting (basically if your spreadsheet has headers), you’ll need to clean the original individual sheets (match, pit, etc.) and reinitialize the spreadsheet. You can rename your old sheets to save your data. However, we don’t recommend changing configs after starting scouting as the app uses your current configuration for headers and analysis. If you really need to, you can consider organizing your old data to match the new headers after reinitialization. 
# Ashfall Road
Ashfall Road is a browser-based, branching text RPG. Choose a character, equip gear, explore dangerous roads, fight monsters, trade in towns, and pursue multiple endings.

Play
Open index.html directly in a modern browser, or serve the repository with any static web server:

bash
python3 -m http.server 8000
Then visit http://localhost:8000.

Features
Five character classes: Warrior, Mage, Berserker, Rogue, and Spellsword
Leveling, attributes, equipment, consumables, and procedurally generated loot
Turn-based combat with critical hits, dodging, bracing, counterattacks, and enemies with debuffs
Seven towns connected by normal roads and dangerous side routes
Shops, inns, and wizard towers
Character abilities, spell scrolls, and weapon/trinket enchantments
Automatic browser saving, manual saves, and JSON save import/export
Multiple endings, including defeating the Ashfall Wyrm
Accessibility options for reduced motion and larger text
Responsive desktop and mobile-friendly layout
Project Structure
Text
index.html                     Game interface
style.css                      Layout and visual design
game.js                        Core gameplay logic
VERSIONS/                      Archived releases
LICENSE                        MIT License
Saving
Progress is stored in browser localStorage by default. The Settings menu also allows manual saving, save deletion, save import, and save export.

Chrome and Edge can optionally export saves directly into an SAVES directory.

Archived Versions
Previous releases are preserved under VERSIONS/:

VERSIONS/Ashfall Road v1.1.0/
VERSIONS/Ashfall Road v1.5.1/
License
Released under the MIT License.

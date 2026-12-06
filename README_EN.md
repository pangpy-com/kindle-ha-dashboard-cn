# Kindle HA Dashboard CN

Chinese e-paper dashboard templates for [HA-IPaper](https://github.com/o0Zz/ha-ipaper), adapted for an older Kindle KT2. Release candidate 0.1.0; not a standalone add-on. See README.md for detailed setup.

Back up your installation. Install HA-IPaper using upstream instructions, copy the template folder, merge the example menu and template path into your local configuration, and configure entity short IDs in components/_settings.html. Merge the weather sensor example into Home Assistant and substitute your weather entity. Existing helpers and automations are required for heating controls; test using dummy entities first. Use only on a trusted LAN. The optional graph patch sets Beijing time and requires a compatible upstream version. Kindle jailbreak and fullscreen tools are not included.

The offline calendar data is excluded pending provenance and redistribution review; the placeholder macro preserves the interface. Original upstream MIT notice is retained; proposed MIT licensing of new contributions requires author approval. Templates have local smoke tests only, not a full device or HA integration test. Never publish real credentials.

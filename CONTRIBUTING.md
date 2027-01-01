## App Requests

NOTE: Even if your app complies with our rules, we (Universal-Team members) reserve the right to remove your app from our database for any reason at any time.

### Rules

Any app requests must conform to the following rules before they can be added to the database:

1. Do not include any copyrighted content that you don't have the rights to use (i.e. piracy)
   - This includes apps developed with Unity as "Unity for 3DS" can only be legally acquired by signing an NDA that prevents you from developing homebrew with it
   - Loading copyrighted assets externally from the SD card is fine as long as it's not shipped with the application, whether from the script or in the app itself
1. There should be no NSFW content
1. Must have some description of what the app does, whether in the README or in the submitted app description
1. Must have some meaningful functionality (e.g. not just a testing app or a utility that works on outdated ideas)
1. Forks of existing applications must have:
   - Functionality upstream does not provide
   - Proof that upstream is not interested in integrating their features (create a PR upstream before submitting, only if it's rejected or ignored long enough that upstream can be assumed abandoned should you submit a fork)
   - **Either:**
      - Clear distinct branding that will not confuse the average user (different name, logos, etc; **not** "upstream-plus", "upstream (myname)", etc)
      - No compelling reason not to replace the original (ie. upstream is **archived or unmaintained**, fork fixes meaningful bugs or adds meaningful functionality while still doing everything upstream does in a way that won't upset people)
1. App must be for the 3DS or DS (e.g. not a VC inject), with testing on original hardware (testing *only* on emulators such as "Azahar" is insufficient)
1. LLM generated content must be properly declared
   - Any app found to have deliberately misdeclared LLM usage may be removed, if LLM usage changes after submission please just notify us

#### What is "minor" LLM/AI generated content?

You may choose self declare LLM/AI generated content as "minor" if:

- The repository does **not** have any commits attributed to LLM accounts
   - Examples include Claude, Copilot, Cursor, Codex, etc
- LLM/AI generated content is **only text**, no use of generated images, music, etc
- All generated content is small in scale (ie. not vibecoded) to solve specific small problems and the overall project has been mostly done by hand

Apps will be marked "minor" by **self declaration only**, any app reported to
be using LLM generated content without declaration will be simply marked "yes". At the end of the day, all decisions are made on a case by case basis, please be polite.

### Recommendations

These are not strict requirements, but are strongly recommended:

1. The source code should be publicly accessible
1. Use GitHub, GitLab, or Forgejo (Codeberg) Releases for app downloads. This makes update tracking and downloads much easier
   - Bitbucket is also supported but not as well. Other sites can be added if they have a good API for it
1. Have a place for public discussion of your app (e.g GitHub Discussions, GBAtemp, Discord server, etc)
1. If a online service component exists, try to make it open source and allow the URL which the apps connects with to be changed, in case the service goes down

## LLM/AI Agent Policy

- Usage of LLM tools in the process of making apps being submitted to Universal-DB is **okay** so long as it is indicated properly
- Usage of LLM tools to generate code or other assets for Universal-DB **itself** is **prohibited**
- Usage of LLM tools to write descriptions for pull requests or issues is **prohibited**
   - Please just take a second to write it yourself, a sentence or two usually suffices

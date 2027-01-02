# L9 UI Express

Browser screens for business applications made with L9, a Python framework. They draw themselves from the description of the application: a menu, lists, forms, reports. Nothing is programmed.

They come as a skill, a folder of instructions that a coding agent reads. With it an agent, or a person, puts the screens on an L9 application and arranges them. The folder also holds a small page to begin a screen of one's own from, such as large buttons at a machine, and the library by which a page reads and saves through L9.

**L9 itself is not published yet.** Without it there is nothing here to run.

## Install

In the folder of your project, with the L9 release that you use:

```text
mkdir -p .agents
l9 skills install .agents/skills --from https://github.com/IntellectSolutionsCom/l9-ui-express/raw/HEAD/skill.json
```

`.agents/skills` is the folder from which your agent reads its skills; name another if yours has another. L9 takes the version made for its own release, and compares the file with the checksum in the list. Run the same line again after you upgrade L9.

Then ask your agent to put the L9 UI Express screens on your application, or read `GUIDE.md` in the installed folder yourself.

## What is here

| Version | For L9 |
| --- | --- |
| [0.2.0](https://github.com/IntellectSolutionsCom/l9-ui-express/releases/tag/v0.2.0) | 0.57.0 |
| [0.1.0](https://github.com/IntellectSolutionsCom/l9-ui-express/releases/tag/v0.1.0) | 0.56.0 |

`skill.json` is the list by which L9 finds the version for its release. The source is not published here. The screens were tried in Google Chrome only.

An early version: names and behaviour may still change from one to the next.

## Licence

MIT, see [LICENSE](LICENSE); the copyright holder is Intellect Solutions. The packages built into the screens keep their own licences, in `screens/licenses.md` of the installed folder.

---
Updated: 2027-01-02

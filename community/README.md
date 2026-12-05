# Community plugins

Made a plugin for AntiGem? Keep it in **your own GitHub repository** and list it here. This repository only holds a
small file that points at your plugin. AntiGem shows it in the official plugin list as a community plugin, with your
name, and installs it straight from your repository.

Every listing is pinned to one commit of your repository, and the list keeps the SHA-256 of every file. AntiGem refuses
any file that differs, so what people install is exactly what was reviewed. Nothing you push later changes it until a
new version is reviewed and merged.

## List your plugin

1. Put the plugin in a public GitHub repository: a folder with `manifest.json` (`id`, `name`, `version`,
   `description`, and `icon` if you have one) and its files, the same as the official plugins in this repository.
   One repository can hold several plugins in different folders.
2. Push, and copy the full commit id (40 characters) you want to publish.
3. Fork this repository and add **one file**, `community/<id>.json`, where `<id>` is your plugin's `id`:

   ```json
   {
     "id": "my-plugin",
     "owner": "your-github-name",
     "repo": "your-github-name/your-repo",
     "commit": "0123456789abcdef0123456789abcdef01234567",
     "path": "plugins/my-plugin"
   }
   ```

   | Field | What it is |
   | --- | --- |
   | `id` | Your plugin's id: the same as in its `manifest.json` and in the file name. 1-64 letters, digits, `-` or `_`. |
   | `owner` | Your GitHub user name. You open the pull request, and you own the listing from then on. |
   | `repo` | Your repository, `owner/name`. It must be under your account, or an organization you are a public member of. |
   | `commit` | The full commit to publish (not a branch or tag). |
   | `path` | The plugin's folder in your repository, or `""` when the plugin is the whole repository. |

4. Open a pull request with only that file. A check reads your plugin at that commit and reports what it found. Then a
   maintainer reads the code and merges, or asks for changes. Every plugin and every update is reviewed by a person,
   because plugins teach agents what to do and can carry scripts that run on people's phones.

After the merge, `community-plugins.json` is rebuilt and AntiGem shows your plugin in
**Settings → Custom AntiGem Plugins → Repositories → antigem/antigem_plugins**.

## Publish an update

Raise `version` in your `manifest.json`, push, and open a pull request that changes `commit` in your
`community/<id>.json` (and `path` or `repo` if they moved). The check links the changes since the listed commit, so the
review only has to read what changed. People who installed your plugin see the update after the merge.

## Remove your plugin

Open a pull request that deletes your `community/<id>.json`. Copies already installed keep working; it just leaves the
list.

## Rules

- **One owner per listing.** The GitHub user who adds `community/<id>.json` owns it: only they can change or remove
  it, and `owner` never changes.
- **Only your files.** A pull request that lists a plugin may only add, change or remove `community/<id>.json` files
  its author owns. Send any other change in a separate pull request.
- **Unique ids.** An id is used once, by an official plugin or a community one.
- **Every update is reviewed**, and needs a higher `version`.
- **Don't edit `community-plugins.json`.** It is rebuilt after every merge.
- A plugin that breaks these rules, or that does something its description doesn't say, is removed.

The check is `tools/community.py`. You can run it yourself before opening the pull request:
`python3 tools/community.py --check` (Python 3.8+, nothing to install).

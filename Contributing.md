Before you do anything, you need to setup a development environment.
If you haven't used Git before, I'd highly recommend reading [Pro Git](https://git-scm.com/book/en/v2) (it's 100% free and open source)

1. Fork this repository
- [What is a fork?](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)
- [Fork Schooltape](https://github.com/42Willow/schooltape/fork)

2. Clone your fork
- Make sure you have [Git](https://git-scm.com/) installed
- [What is cloning?](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
- Clone Schooltape

```bash
cd /path/to/my/working/directory
git clone https://github.com/<your_username>/schooltape
```

3. Open it up in your favourite IDE or text editor, done!


***

## Code

In this next section, we'll look into how you can make your own plugins, themes, or snippets and then, submit a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests).

### Plugins

1. [Open an issue](https://github.com/42Willow/schooltape/issues/new/choose) describing your plugin to get your idea approved
2. Add your plugin to the [`plugins.json`](https://github.com/42Willow/schooltape/blob/main/src/plugins/plugins.json) file
3. Create your plugin, a good example is [`timetable-labels`](https://github.com/42Willow/schooltape/blob/main/src/plugins/timetable-labels/timetable-labels.js)
4. Submit a PR

### Themes

This project uses [Catppuccin](https://github.com/catppuccin/catppuccin)

1. [Open an issue](https://github.com/42Willow/schooltape/issues/new/choose) describing your change to the template to get your idea approved
2. Make your changes to [`catppuccin-template.hbs`](https://github.com/42Willow/schooltape/blob/main/src/themes/catppuccin-template.hbs)
(Note: We use https://github.com/catppuccin/toolbox/tree/main/whiskers#readme)
3. Run [`gen.py`](https://github.com/42Willow/schooltape/blob/main/src/themes/gen.py)
(Note: At the time of writing, this script needs to be adapted for MacOS)
4. Submit a PR

### Snippets

#### Public Snippets

1. [Open an issue](https://github.com/42Willow/schooltape/issues/new/choose) describing your snippet to get your idea approved
2. Add your plugin to the [`snippets.json`](https://github.com/42Willow/schooltape/blob/main/src/snippets/snippets.json) file
3. Create your snippet
4. Submit a PR

#### Private Snippets

Snippets can also be added manually by the user, allowing users to add them on a per-Schoolbox basis. Create a snippet, following [this format](https://github.com/42Willow/schooltape/blob/main/src/snippets/hidepfp.scss) and then share it with your friends! These snippets are able to be removed by the user after installation.

Make sure to include the `css` comments
- Do not use quotation marks
- Make sure it is spelt correctly
- Leave a trailing newline character
```css
/* Snippet Name: Hide PFP */
/* Description: Hide your profile picture across Schoolbox */

```

## Pull Request

To merge your changes into this repository you can create a pull request (PR).

Here is a handy guide on [what a pull request](https://docs.github.com/articles/about-pull-requests) is and [how to make one](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).

***

## Contributing Guidelines

https://github.com/42Willow/schooltape/blob/main/CONTRIBUTING.md
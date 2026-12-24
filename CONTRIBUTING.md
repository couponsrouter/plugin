# Contributing

Thanks for helping. This repository holds the plugin: the server address, two Skills, one shortcut and the documentation. The website, the server and the codes aren't in here.

## A code or a store

These don't need an issue. Other ways are quicker:

- **A code didn't work.** Tell your assistant that it failed, and it reports it to us. Or [tell us yourself](https://couponsrouter.com/contact/).
- **You know a code we don't have.** [Send it in](https://couponsrouter.com/submit/), if it's public.
- **You run a store or own a code** and want something changed or removed. Write to contact@couponsrouter.com.

## The plugin

[Open an issue](https://github.com/couponsrouter/plugin/issues/new/choose) if an install fails, if your assistant uses the tools badly, or if the documentation is wrong. You can send a small fix as a pull request straight away. For anything bigger, open an issue first.

### Try your change

From your copy of this repository, check the manifests and start Claude Code with your version of the plugin:

```
claude plugin validate .
claude --plugin-dir .
```

For Codex and Gemini CLI, install from your fork instead of `couponsrouter/plugin`. In `.agents/plugins/marketplace.json`, Codex also needs the address of your fork. Don't include that edit in your pull request.

### Before you send it

- Don't put real coupon codes in this repository. Use a made-up one such as `SAMPLE20`.
- Keep each `SKILL.md` under 5,000 characters.
- Leave the version numbers alone. We change them when we release.
- Say which app you tried it in and what you asked.

### What happens next

We work on the plugin in our own project and copy it here for each release. If we take your change, we add it there first. Your pull request may then be closed instead of merged, with a link to the commit that has your change.

Changes you send are under the [MIT license](LICENSE), like the rest of this repository. Please follow the [code of conduct](CODE_OF_CONDUCT.md).

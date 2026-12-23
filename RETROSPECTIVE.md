# GRACE Marketplace: A Project Retrospective

English | [Русский](RETROSPECTIVE.ru.md)

In August, I wrote about GRACE Marketplace 4 [on my Telegram channel](https://t.me/achendemerov/28) and pointed readers to [vv-opencode](https://github.com/osovv/vv-opencode/tree/d1d6d615459c285193c8900b9b2ccd83028b70a4/.grace) to see how I used it myself. I ended the post with "If you haven't tried it yet, now's the time!"

In December, I [ripped GRACE out of vv-opencode](https://github.com/osovv/vv-opencode/pull/118). Now I'm winding down active development of GRACE Marketplace itself.

## How the plugin came about

In February 2026, I read about GRACE on [Vladimir Ivanov's Telegram channel](https://t.me/turboproject). What I liked about his methodology was the idea of helping an agent find its way around a large codebase using a knowledge graph, module contracts, and semantic markup right in the code.

I put together my own implementation based on Vladimir's public materials and tried it on one of my projects. A couple of days later, I already wanted those commands in my other projects. That's how the [Claude Code plugin](https://github.com/osovv/grace-marketplace/commit/821d29c) came about. I published it on GitHub on February 17 and added support for Codex and other agents shortly after.

I haven't taken Vladimir's course and don't have access to his implementation. What follows is about mine.

## What I changed and why

That spring, I wrote a CLI and a linter. I wanted to run one command to find discrepancies between the markup in the source files and the project description. If an agent writes a plan that references a module that doesn't exist, why do I need another agent to catch it?

By summer, I was rethinking how I organized the work itself.

For instance, I had one `development-plan.xml` for the whole project. That worked fine as long as I was building one feature at a time. Once I started designing three to five features in parallel, I needed just as many independent plans. And I'd been trying to use that one file to describe both what I wanted and how the agent should build it.

By then, I already had separate `vv-spec` and `vv-plan` skills in `vv-opencode`. I brought that distinction to GRACE Marketplace 4:

- `GraceChangeSpec` - what I want to change, why, and how I'll decide whether to accept the result.
- `GraceChangePlan` - how the agent intends to make the change and how it'll check that everything works.

Here's [the spec and plan for version 4 itself](https://github.com/osovv/grace-marketplace/tree/4b76e961749433965edda34b0a65aba88a4c9c48/.vvoc/specs/grace4-artifact-model). I used `vv-spec` and `vv-plan` to write those, too.

The part I enjoyed most was figuring out how long a spec should live.

Say I've approved three specs. We've shipped one feature, changed our minds about how to build the second, and never got around to the third. Tomorrow I start a fresh session and ask the agent how the product works. What answer will I get if it goes looking in those three specs?

That's why in version 4 I separated the description of the project's current state from the specs and plans. While we're discussing a change, we leave the graph alone. Once we accept the change, we update the graph to reflect what we actually built. The spec and plan can go in the archive.

If I want to remember why we made a particular decision, I'll happily dig through the archive. To find out how the product works today, I'll start with the product itself, the code, and the tests.

## Why I'm winding down development

I really liked being able to check programmatically whether an agent had done what we'd agreed on. I put a lot of work into formalizing those agreements and writing checks for them.

But more and more often, I'd watch an agent spend turns maintaining GRACE itself. Even for a small change, it had to figure out what to update in the markup, the graph, and the docs, then make sure they all agreed.

Models improved a lot in the ten months I spent on this project. By December, they could find their way around an unfamiliar project pretty well without my markup or graph. I think they need a lot less scaffolding now. What matters more is giving them the right guidance.

I now consider my implementation of GRACE badly outdated. In December, I removed it from two projects I actively work on.

## What I'm keeping

I still want an agent to find its way around a project quickly. These days, if it keeps failing to find the right module, I'm much more interested in why that module is so hard to find and what I can change in the project itself.

That's much of what I work on in [VV Skills](https://github.com/osovv/vv-skills). I review the first implementations closely because agents will copy them later. I try to make sure an agent can check its own work. And when it keeps making the same mistake, I look for what in the project is steering it toward that decision.

Ideally, with each session, the project should need my custom skills a little less.

I expect I'll keep writing specs and plans separately, checking results independently of the agent, and, above all, keeping the history of changes separate from the current state of the system for a long time to come.

## Acknowledgments

Thank you to Vladimir Ivanov for GRACE and for sharing his ideas publicly.

And a special thanks to everyone who tried my plugin on their projects, told other developers about it, opened issues, and sent pull requests. I still get a kick out of seeing you explain to each other how to use something I put together for myself back in February.

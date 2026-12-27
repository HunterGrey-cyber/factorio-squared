# Factorio²

**Building the factory that builds the factory.**

English · [简体中文](README.zh-CN.md)

*Probably the first app written in [Eitri](https://eitri.cc).*

## How it started

This started as a just-for-fun side project, built with AI during the downtime while developing Eitri.

I wanted an AI companion I could actually play Factorio with. Someone I could talk to, build factories with, and occasionally argue with about where the conveyor belts should go.

Then I realized that building an AI to play Factorio is surprisingly similar to playing Factorio itself.

**I was automating automation.**

## Why Factorio²?

First you automate iron plates. Then you automate the belts and inserters you need to make more iron plates. At some point, you start wondering: could you automate the engineer, too?

Half the fun of Factorio is watching a design you came up with finally work. The other half is finding out why the last furnace in the row still isn't getting any coal.

We're bringing that same approach to building the AI. Start with one reliable skill, like placing a furnace. Combine skills to build a smelting line. Then teach the AI to notice when the line stalls, figure out why, and get it running again.

## Our Current Challenges

Our solo goal is to launch a rocket from scratch on an unfamiliar map in vanilla Factorio Freeplay, with achievements enabled and no human intervention. The AI gets only the screen, a keyboard, and a mouse. The game keeps running at 1× while it thinks.

Our co-op goal is a teammate you can tell, “I'll go find oil. Can you double green science production and leave the clearing to the north for me?”

Launching a rocket is just our first milestone. As AI evolves, who knows what new ways to play Factorio we'll discover?

**The factory must grow. So must our ambitions.**

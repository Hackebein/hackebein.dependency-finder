# Hackebein's Dependency Finder

Dependency Finder checks for missing references after Unity imports assets. It looks up unresolved GUIDs and assembly names in the public [VPMM](https://vpmm.dev) catalog.

![Missing packages](Editor/Documentation~/dependency-finder.png)

## Installation

Supports Windows x64 in Unity 2022 and Unity 6.

Add the [Hackebein listing](https://vpmm.dev/hackebein.json) to VCC or ALCOM, then install **Hackebein's Dependency Finder**.

## Usage

When a missing package is found, choose **Open** to see which imported files need it. **Ignore** closes the prompt. You can reopen the review from **Hackebein › Dependency Finder**.

Choose **Install** to add the selected packages to the open Unity project with vrc-get. If a publisher is missing from your package sources, add it in your package manager and try again. Avatars and Worlds dependencies require the corresponding SDK project.

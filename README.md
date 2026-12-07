# Hackebein's Dependency Finder

Dependency Finder checks for missing references. It looks up unresolved GUIDs and assembly names in the public [VPMM](https://vpmm.dev) catalog.

![Missing packages](Editor/Documentation~/dependency-finder.png)

## Installation

Supports only Windows x64.

Add the [Hackebein listing](https://vpm.hackebein.dev/) to VCC or ALCOM, then install **Hackebein's Dependency Finder**.

## Usage

When a missing package is found, choose **Open** to see which imported files need it. **Ignore** closes the prompt. You can reopen the review from **Hackebein › Dependency Finder**.

Choose **Install** to add the selected packages to the open Unity project with [vrc-get](https://github.com/vrc-get/vrc-get).

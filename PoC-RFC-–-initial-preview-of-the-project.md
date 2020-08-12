# Sample Drawer – Proof of Concept and Request for Comments

## Why?

Whenever I tried to play with audio samples, or even IR response files I had a feeling I am getting lost. Even with just a few .wav files – how to name them? Where to keep them? How do I find the one I want to use?

Previously, when I was thinking about this I was looking for an existing tool and didn't find anything that would satisfy my (imaginary?) needs and the last time… I didn't even look, just started making my own.

With some general idea in mind I began hacking some simple proof-of-concept prototype of the Sample Drawer. That took more time than I have anticipated.

## General idea

Sample Drawer allows you to browse and play audio files directly from the filesystem and to import them to a library with any metadata one can imagine. It is supposed to be able to handle thousands of small audio files and make it easy to find the sample one needs at a moment.

There could be ways to batch processing of the samples for future use – like converting file formats, normalization, etc. Some metadata could be extracted/computed from the actual audio.

![screenshot](https://raw.githubusercontent.com/wiki/Jajcus/sampledrawer/images/sampledrawer-screenshot_2020-08-12_14-09-44.png)

The main window is split into six parts:
* Media player – for playback of the currently selected item
* File browser – for browsing local files
* Library items – lists library items matching current query
* Tag list – for restricting search to specific tags
* Workplace – place for temporary collection of samples and for destructive edits (normalization, resampling, pitch shifting, etc.)
* Metadata list – shows know metadata for the selected item(s)

## Current state

It is still a prototype / work in progress. But it is a good time to try it and provide some feedback.

## Installation

Currently this has been designed for and tested only on Ubuntu 20.04 based systems. To run it here:

Install the dependencies:

```
apt update
apt install git pyside2-tools python3-pyside2.qtcore python3-pyside2.qtgui \
            python3-pyside2.qtmultimedia python3-pyside2.qtuitools python3-pyside2.qtwidgets \
            python3-appdirs python3-cffi python3-soundfile make
```

Get the code:
```
git clone https://github.com/Jajcus/sampledrawer.git
```

Build the resources:
```
cd sampledrawer
make
```

Run it:
```
./sampledrawer
```

Installation should not be harder or any other modern Linux distribution. Python older than 3.8 and Qt older than 5.12 might not work, though.
The code was written with cross-platform portability in mind but making it actually work on Windows or Mac will probably require some extra work.

## Request for comments

At this moment I would like to know if what I do makes sense, if I should continue and which way should I go from here.

My main question for you are:
* Do you think you need such a tool?
* If you are already working with many small audio files:
  * What is your current workflow?
  * What kind of meta-data is important for you?
  * How do you find the file you need for a specific project?
* Are there any serious errors in my current idea?
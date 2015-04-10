# VimHub v2

VimHub was originally built as a github issues vim plugin and is now becoming a much bigger project. The goal for this project is to become an interface to github.

## Modules/Components

1. github networking layer
2. apimanager 
3. background processor + cache
4. syntax formatter

# Features

## Pull-Requests

PullRequests should include almost all functionality that the webapp includes. 

* open a pull request
* edit pull-request
* comment on a pull request
* view comments, links, references etc
* merge pull-requests (show status of mergeable pull-requests)

## Issues

* open an issue
* close an issue
* edit information such as milestone, assignee, label etc

## Navigation

Navigating through pullrequests and issues should be straightforward.

* navigator should have meaningful information for a close/open pull request
* sorting mechanisms
* show milestones, navigate within an individual milestone
* open/close milestones from within vimhub navigator
* open an issue
* close an issue (from navigator)

## Milestones

Ability to create, manage and label milestones with any interesting attributes

# Implementation

## API Manager

API manager should be a python managed process that interacts with the github api. There should be a singular class responsible for making authenticated github requests.

API should be somewhat discoverable / updateable. We should have a singular api discovery doc that can map the different actions to different concerns.

Individual app pages should be a class that will access the api manager through these elements. API manager should be responsible for downloading new information and storing it locally for fast cached usage.

Look at realtime api from github https://developer.github.com/v3/activity/events/#list-repository-events ... should be able to subscribe to events from github for different repositories.

`curl https://developer.github.com/v3/repos/jonmorehouse/vimhub/pulls/1 `

## Markdown Parser

By using a python based markdown parser such as: https://github.com/waylan/Python-Markdown we can generate and view markdown files in a very simple manner.

## Background manager + cacher

We should keep a store of all information locally. This should be stored in ~/.vimhub_cache. The process manager should check a store of all interested repositories each time it is instantiated...

Should keep updated_at information easily accessible for diffing against current vimhub buffers

## Syntax Highlighting + AutoComplete

Syntax highlighting should be built in. Autocomplete as well. Autocomplete should be configurable as well.



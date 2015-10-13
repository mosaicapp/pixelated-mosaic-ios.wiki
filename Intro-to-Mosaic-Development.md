# Intro to Mosaic Development
Hey there, Mosaic Dev!

This document is supposed to give you some guidance that will hopefully be helpful for you to get started contributing to Mosaic. We're trying to document all decisions that have been made so far that are important to understand how we approach developing the Mosaic client. If you keep these principles in mind you should be good to go!

## What's Mosaic?
**Mosaic** is an open source iOS client for [Pixelated](https://pixelated-project.org/), a system that makes sending and receiving GPG encrypted emails dead-simple. Mosaic is developed using Swift and is still in a very early phase of development. Our goal is to implement an iOS client for Pixelated, that's easy to use and offers access to the most important features of Pixelated.

### Where to find us?
To get in contact with fellow devs or just hang around and chat you can join our Slack channel. Simply [grab an invite](https://swiftified.herokuapp.com/) and join. 

### How to contribute?
If you want to contribute to Mosaic you can simply send us a pull request. More frequent contributors can be added to the organisation and be granted writing rights.

You can also create new issues on Github if you notice that something is not working as you would expect or if you miss some crucial feature within the app.

Apart from that you could also send us mockups, designs, and assets that you think might fit into the app. So far we will stick with the iOS default design and focus on developing the most essential features first. For better adoption, however, it will be necessary to offer a good User Experience. If you can help us with that, feel free to contribute!

## Coding Guidelines
To ensure that we have a consistent codebase and to make it easy for people to work on our codebase collaboratively we need to establish some basic guidelines about how we develop our app. Please read the next couple of sections carefully if you want to write code for Mosaic and make sure to respect the guidelines. If you disagree with individual decisions feel free to challenge and discuss them with us by opening a Github issue or pinging us on Slack. Some of these guidelines are just written down to have *any* decision to get us started. They are just waiting for someone to bring up a point for taking a different approach. So not everything you read here is cast in stone.

### Git Branching
We are developing everything on master. Nothing else. No feature-branches, no fancy git-flow. Pull request will of course be developed on individual forks. For development over the organisation we just stick with developing everything on master. Read here **TODO: Link to wiki page** about the reasons why.

### Swift Versions, SDK Versions and iOS Versions

|   Resource  |   Version   |
|-------------|-------------|
|Swift Version|Latest Stable|
|iOS SDK      |iOS 9.0      |
|iOS Target Version|8.0     |

### Testing
Describe our approach to testing

#### Continuous Integration, Continuous Delivery
Travis, You break it - you fix it

#### What kind of tests do we have?
Unit Tests with XCTest
Integration Tests with XCTest - using real network calls to pixelated dev system
Acceptance Tests with Quick - BDD style
Testing UI Flows with UI Tests

Maybe write more detailed wiki pages for each

#### Test environments

### Using the Storyboard

### Design
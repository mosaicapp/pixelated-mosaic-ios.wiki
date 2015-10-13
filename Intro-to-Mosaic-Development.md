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
To ensure that we have a consistent codebase and to make it easy for people to work on our codebase collaboratively we need to establish some basic guidelines about how we develop our app. Please read the next couple of sections carefully if you want to write code for Mosaic and make sure to respect the guidelines. 

If you disagree with individual decisions feel free to challenge and discuss them with us by opening a Github issue or pinging us on Slack. Some of these guidelines are highly opinionated and waiting for someone challenge them.

### Git Branching
We are developing everything on master. Nothing else. No feature-branches, no fancy git-flow. Pull request will of course be developed on individual forks. 

Oh, and we're using `git pull --rebase` to have a nice and flat history. Read more about the [[reasons why|Our-Git-Branching-Model]].

### Swift Versions, SDK Versions and iOS Versions

|   Resource  |   Version   |
|-------------|-------------|
|Swift Version|Latest Stable|
|iOS SDK      |iOS 9.0      |
|iOS Target Version|8.0     |

### Testing
We believe that testing is an essential part of developing software. We acknowledge TDD to being a good approach to achieve a clear, testable and maintainable design while at the same time ensuring a good test coverage. We do not want to force a development approach to our contributors. Feel free to not develop in a TDD way. However, make sure that all features that you developed are well-tested. Be prepared for untested code to be rejected or ripped out.

Swift is so far lacking a real Mocking framework which might make testing a little bit more cumbersome on a unit level. We are still convinced that the slight extra effort of mocking your stuff manually (e.g. by providing stubbed or mocked subclasses in your tests) is absolutely worth it. For other levels of testing there are plenty of frameworks around that can help you with writing clear and simple tests.

#### What kind of tests do we have?
Following the schematics of the [test pyramid](http://martinfowler.com/bliki/TestPyramid.html) we have different kinds of tests with different granularity. A rule of thumb is to test your code as "low" as possible. If you can write a *Unit Test* that covers your entire implementation then you don't need an *Integration Test*. 

In general there are three different layers of tests. You can find more details and examples for each of them on the [[testing|Testing]] site.

| Amount | Kind of Test | Library / Testing Framework | Characteristics |
|--------|--------------|-----------------------------|-----------------|
| 80% | Unit Tests | XCTest, Quick, Nimble | Testing functions and methods in isolation, mocking dependencies, persistence and network calls |
| 15% | Integration Tests | XCTest, Quick, Nimble | Testing the interaction between different components, making real network calls to the QA environment, persisting data |
| 5% | Acceptance Tests | XCTest with UITest | Testing user flows and ensuring that the user is able to find their way through the app as intended |

#### Continuous Integration, Continuous Delivery
Continuous Integration ensures that every commit will result in the whole application being build and tested. Continuous Delivery is the logical next step on top of CI, running different stages of tests to ensure that the application is in a releasable state at all time. 

We use [travis-ci](https://travis-ci.org/SwiftMeetupHamburg) to monitor our Github repo and to build and test the app with every commit. Having a green build on travis is our **highest priority**, no discussion. If your commit breaks the build you go and fix it. Otherwise prepare that it will be reverted to the last commit that was green. 

#### Test environments
For integration tests and for manual testing it is beneficial to have a shared test environment. Of course you can simply spin up a pixelated user agent on your local machine as described in the [pixelated-user-agent Readme](https://github.com/pixelated/pixelated-user-agent/blob/master/README.md) instead. If you want to avoid that, you can use the shared test environment **that still needs to be setup :cry:**  

### Using the Storyboard
We decided to roll with the storyboard to create our views. This has been quite a controversial discussion since the storyboard is known to be a pain in the ass sometimes. However, we prefer to have visual guidance, discoverability and a cleaner codebase and are willing to deal with some of the quirks the storyboard has.

Some of the known issues with the Storyboard:
  * **Merge conflicts**: Even if you don't change anything, as long as the Storyboard is open in XCode, XCode often rounds some values resulting in changes within your storyboard .xml file. Be cautious when you prepare your `git commit` and make sure to do a `git diff` on your storyboard file to see if there are really relevant changes. If there are not, simply do a `git checkout` on the storyboard file to revert all the unnecessary changes XCode has made

### Design
For the beginning of the project we are using the default iOS designs. There's nothing custom or fancy yet. This does not at all mean that we don't want to get there or that any effort put into design aspects will be rejected. It just means that our priority is to get some features implemented first. If you have a vision about the design/user experience or even just some tiny aspects about those feel free to implement them. But since there is no clear direction that we want to go this might be thrown away as soon as we are clear about the direction to go.
## What do I mean by rule free?
A container that does not require a setup configuration.

## How do I configure a container to return shared instances?
By implementing the SingleInstance interface

## Why did I do this?
Every container I've come across implements some sort of rule system. A rule system that needs to be loaded each and every time you run your application.
We can tag shared instances of classes without having to have a rule system by labeling classes with an empty, but known, interface.
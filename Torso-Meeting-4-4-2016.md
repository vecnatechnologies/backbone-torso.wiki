# 4/4/2016

## Agenda:
- Child Views https://github.com/vecnatechnologies/backbone-torso/issues/238
- Loading events for empty ids https://github.com/vecnatechnologies/backbone-torso/issues/236
- Release-it https://github.com/vecnatechnologies/backbone-torso/pull/235

## Loading events for empty array

We decided that it should maintain its current behavior of staying consistent (firing load events) even if there are no ids being tracked. From the comment in the issue: "For now I think we shouldn't treat empty arrays as special. The act of marking the array as empty should trigger the same events as passing an array of values in case render is attached to the load-begin and load-complete events. If you are empting the array likely you want it to still re-render to render the empty content."

## Release-it

Let's make a standard and easy way to release. We're choosing release-it (https://github.com/webpro/release-it) that deploys to npm and to github for you.

## Child Views

We had a discussion about #238 and what it would mean to simplify the attachTrackedViews logic. End result, we'd like to see a small demo/conversion comparison to understand what we be improving/saving.
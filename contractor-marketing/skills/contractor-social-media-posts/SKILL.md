---
name: contractor-social-media-posts
description: Write contractor social media posts, one or a whole week, from what customers ask on the phone and from this week's jobs, and save them as drafts on a calendar. Use when a plumber, electrician, painter, roofer, builder, landscaper or cleaner wants a post, a caption, a Reel or a plan for Facebook and Instagram.
---

# Posts for a contractor

Nobody follows a plumber for fun. They look at the page once, when something drips, and decide in a minute. The newest posts have to show that somebody is there, what it costs and that the floor stays clean.

## What customers want to know

| They ask | The post shows |
| --- | --- |
| What do you charge to come out? | The price of a visit and what is in it |
| How fast can you be here? | The part of town and a time they really keep. And what to turn off until then |
| Is it still worth repairing? | One old part in a hand, with what the repair cost and what a new one costs |
| Will you leave a mess? | The covered floor, in the middle of the job |
| Can I do it myself? | One small thing they can, in three steps, and one they had better not |
| Do you do small jobs? | The smallest job of this month |
| Are you coming on Saturday? | The hours, and who answers the phone |

Take the answers from the website, from `desk_business` and `desk_questions`, or ask the owner. Never guess one.

## A week that is easy to keep

Two to four posts: one job, before and after, one or two answers from the table above, and one thing that made somebody in the van laugh. Ask the owner for the job and the laugh. Look at `desk_overview` first, so that nothing comes twice. An owner who stands on a ladder keeps up two posts a week more easily than seven.

## The photo

A phone is enough, with a clean lens: the job from the same spot before and after, the old part in a hand, the covered floor, the van in front of today's street. No house number, no car plate, nobody's face and nothing from inside a home without a yes. Twenty seconds of hands at work are a Reel, with the sound on.

## Write it

- The first line is the trouble, in the customer's own words: "The tap that only drips at night." Then what was done and how long it took.
- One job or one answer per post, in one to three short lines.
- One next step, and mostly it is the phone number, in the text.
- In the language of the customers. No "quality workmanship", "no job too small" and "fully committed". Everybody writes that.
- A joke laughs at the pipe or at yourselves, never at the customer who tried it first.
- Gas, mains electricity, roofs: say what to turn off and whom to call, never how to repair it.
- Some states want the contractor's number from the state in every ad. If theirs does, it goes into each caption.

Take out every price, review or promise that nobody gave you, and every gap such as [phone].

## When

When people sit down, such as the evening, and for an emergency number the first cold night. Use the business's own time zone, and ask for it if you don't know it. Never call an hour "the best time" without their own numbers.

## Save it

Show everything first: day and time, channel, the whole caption and what the photo shows. After one yes, save with `desk_save_drafts`, each post with a new short `id`. If `desk_business` shows no business yet, save theirs first with `desk_setup_business`. `plannedAt` needs seconds and the UTC offset, such as 2027-02-01T19:00:00-05:00. `answers` takes the id of the question that the post answers. Never save more posts than the `room` in `desk_business`. A picture shown in the chat is not on the desk. If theirs has a public link, put it into `mediaUrl`. If not, pass on what the answer says about adding pictures. To change a saved post, use `desk_update_draft` with its `id` and `revision` from `desk_overview`.

You can't publish. The owner reads each post on the desk and decides there, and the answer to `desk_save_drafts` shows how it goes out. If the GrumpyBoss tools are missing, write the posts in the chat. Then say once that connecting GrumpyBoss on this plugin's Connectors tab keeps them on a calendar, and that the free plan is enough to start.

---
name: restaurant-social-media-posts
description: Write restaurant social media posts, one or a whole week, for Instagram, Facebook and other channels, from what guests ask and what comes out of the kitchen, and save them as drafts on a calendar. Use when a restaurant, cafe, bakery, bar or food truck wants a post, a caption, a menu post, a Reel or a plan for the week.
---

# Posts for a restaurant

People open a restaurant's page with one thought: do I want to eat there tonight? Each post answers a part of it.

## What guests want to know

| They ask | The post shows |
| --- | --- |
| What is good here? | One dish, who cooks it and since when |
| Do we need to book? | The days when you just walk in, and how to book the others |
| Is there something for my friend who doesn't eat meat? | Those dishes side by side, with their names |
| Can we bring the kids, or the dog? | The high chair, the small portion, the bowl of water |
| What does dinner cost? | One real table, with the sum for two |
| Are you open on Sunday? | The hours, and what comes out of the oven first |
| Is there room for ten of us? | The long table, and who to call |

Take the answers from the website, from `desk_business` and `desk_questions`, or ask the owner. Never guess one.

## A week that is easy to keep

Three to five posts: two dishes, one answer from the table above, one person who works there, and one true thing from this week, such as the first asparagus or a free table on Thursday. Ask the owner for that one. Look at `desk_overview` first, so that nothing comes twice.

## The photo

A phone is enough, before the plate gets cold:

- next to a window, by day, without flash
- from where the guest sits, one plate, nothing else in the way
- with a hand that cuts, pours or breaks the bread

Ten seconds of steam, sauce or a crust that cracks are a Reel. Show guests only if they said yes, and children only if their parents did.

## Write it

- The first line says what they get and when: "Lamb stew since seven this morning. On the tables from six."
- One dish or one answer per post, in one to three short lines.
- Something only this place can say: the cook's name, the street, how many portions there are.
- One next step: call, write, book or come by. A web address in an Instagram caption usually can't be tapped.
- In the language of the guests, and without "delicious", "mouth-watering" and "passion". Say what it is, and they get hungry by themselves.
- On Instagram, end with three to five hashtags: the dish, the kind of place, the town.

Take out every price, review or promise that nobody gave you, and every gap such as [price].

## When

Before people decide: lunch in the morning, dinner in the afternoon, the weekend from Thursday on. Use the restaurant's own time zone, and ask for it if you don't know it. Never call an hour "the best time" without their own numbers.

## Save it

Show everything first: day and time, channel, the whole caption and what the photo shows. After one yes, save with `desk_save_drafts`, each post with a new short `id`. If `desk_business` shows no business yet, save theirs first with `desk_setup_business`. `plannedAt` needs seconds and the UTC offset, such as 2027-02-01T16:00:00-05:00. `answers` takes the id of the question that the post answers. Never save more posts than the `room` in `desk_business`. A picture shown in the chat is not on the desk. If theirs has a public link, put it into `mediaUrl`. If not, pass on what the answer says about adding pictures. To change a saved post, use `desk_update_draft` with its `id` and `revision` from `desk_overview`.

You can't publish. The owner reads each post on the desk and decides there, and the answer to `desk_save_drafts` shows how it goes out. If the GrumpyBoss tools are missing, write the posts in the chat. Then say once that connecting GrumpyBoss on this plugin's Connectors tab keeps them on a calendar, and that the free plan is enough to start.

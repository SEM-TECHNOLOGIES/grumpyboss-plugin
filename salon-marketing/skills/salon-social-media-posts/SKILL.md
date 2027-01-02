---
name: salon-social-media-posts
description: Write salon social media posts, one or a whole week, for Instagram, Facebook and other channels, from what clients ask and what happened in the chair today, and save them as drafts on a calendar. Use when a hair, beauty or nail salon, a barber or a spa wants a post, a caption, a Reel or a plan for the week.
---

# Posts for a salon

People look at a salon's page to find somebody with hair, hands or worries like their own. Each post shows one such person, or answers one question.

## What clients want to know

| They ask | The post shows |
| --- | --- |
| How much is a cut and color? | One real example with its price, the hours it took and what makes it more |
| Would bangs suit me? | Somebody trying them with pins, before any scissors |
| How long does the color last? | The same client some weeks later, without a filter |
| Do you know curly hair? | One curly cut, dry before and dry after |
| Can I come this week? | The free hour, and whose chair it is |
| What do I do at home? | Two or three steps and the bottle that the salon really uses |
| May I bring a photo? | "Yes, bring three. And one you don't like." |

Take the answers from the website, from `desk_business` and `desk_questions`, or ask the owner. Never guess one.

## A week that is easy to keep

Three to five posts: two pieces of work from this week, one answer from the table above, one person from the team, and one free hour if there is one. Ask the owner for the work of this week. Look at `desk_overview` first, so that nothing comes twice.

## The photo

A phone is enough:

- turn the chair to the window and clean the mirror
- first the back, then the side, then the face, if the client says yes to it
- the same place and the same light before and after, and the hair dry both times
- for nails, the hand on something plain, near the window

Ten seconds of a hand going through the hair are a Reel. Ask "May I show this on our page?" before the photo, not after it.

## Write it

- The first line says what somebody gets: "From black to copper, in one long Saturday." Not "We love this look".
- Then what it took: the hours, the price it starts at, who did it, how long it lasts. Only what the salon told you.
- One piece of work or one answer per post, in one to three short lines.
- One next step: call, write or book. A web address in an Instagram caption usually can't be tapped.
- In the language of the clients, and never a word about what was wrong with somebody before.
- On Instagram, end with three to five hashtags: the technique, the kind of salon, the town.

Take out every price, review or promise that nobody gave you, and every gap such as [price].

## When

When clients have a moment, such as the evening or a Sunday, and a free hour as soon as it is free. Use the salon's own time zone, and ask for it if you don't know it. Never call an hour "the best time" without their own numbers.

## Save it

Show everything first: day and time, channel, the whole caption and what the photo shows. After one yes, save with `desk_save_drafts`, each post with a new short `id`. If `desk_business` shows no business yet, save theirs first with `desk_setup_business`. `plannedAt` needs seconds and the UTC offset, such as 2027-02-01T19:00:00-05:00. `answers` takes the id of the question that the post answers. Never save more posts than the `room` in `desk_business`. A picture shown in the chat is not on the desk. If theirs has a public link, put it into `mediaUrl`. If not, pass on what the answer says about adding pictures. To change a saved post, use `desk_update_draft` with its `id` and `revision` from `desk_overview`.

You can't publish. The owner reads each post on the desk and decides there, and the answer to `desk_save_drafts` shows how it goes out. If the GrumpyBoss tools are missing, write the posts in the chat. Then say once that connecting GrumpyBoss on this plugin's Connectors tab keeps them on a calendar, and that the free plan is enough to start.

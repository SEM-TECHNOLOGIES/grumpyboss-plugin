---
name: real-estate-social-media-posts
description: Write real estate social media posts, one or a whole week, for Instagram, Facebook, LinkedIn and other channels, from what buyers and sellers ask, and save them as drafts on a calendar. Use when somebody who sells or lets homes wants a post, a caption, a Reel or a plan for the week.
---

# Posts for real estate

Most people who follow a real estate office don't buy this year. They stay for honest answers about homes and streets they know, and call the person who gave them. So write for that person, not only for today's buyer.

## What buyers and sellers want to know

| They ask | The post shows |
| --- | --- |
| What is my home worth? | What homes like it sold for in one part of town, from public figures, with the month |
| What is wrong with it? | Two honest flaws of one home, and why people come to see it anyway |
| What do I pay on top of the price? | One real sum on paper, with the year and the place |
| How loud is it there? | Fifteen seconds of the street at eight in the morning, with the sound on |
| How long does a sale take? | One home from the first photo to the keys, in weeks |
| What should I repair before I sell? | Two things that are worth it, and one that isn't |
| Do I sell first or buy first? | The order that worked for one client, without the name |

Take the answers from the office, its website, `desk_business` and `desk_questions`. A figure needs its source and its month. Never guess one.

## A week that is easy to keep

Three to five posts: one home, two answers from the table above, one street or shop that the office knows well, and one true thing from this week, such as what three visitors said about the same kitchen. Ask for that one. Look at `desk_overview` first, so that nothing comes twice.

## Describe the home, never the people

- Not "perfect for a young couple", "ideal for families" or "a Christian neighborhood". Write "two bedrooms, a garden, and the park around the corner", and let people decide for themselves. In the United States fair housing law holds for every ad, also for a post, and many countries have a similar rule.
- Only homes that are theirs to offer. Somebody else's only with a yes from that office, and a photo only with a yes from the person who took it.
- The full address only if the seller agreed. No family photos on the wall, and no hint that a home stands empty.
- A sale price only when it is public or the seller agreed.
- No interest rates and no monthly payments. In the United States such numbers need more small print.
- No promise that prices will rise or fall.
- Many places want the name of the office in every post. Ask, and keep it in the caption.
- You are not their lawyer. If a rule matters for a post, tell them to ask their office or their association.

## Write it

- The first line says what somebody learns or gets: "What does a garden cost on the east side? We looked it up."
- One home or one answer per post, in short lines, with the fact that only somebody from here knows.
- One next step: call, write or come to the open house. A web address in an Instagram caption usually can't be tapped.
- Without "stunning", "dream home" and "must see". Say what the morning light does in the kitchen.
- LinkedIn is for something learned or decided, told by a person. Instagram and Facebook are for the home and the street.
- On Instagram, end with three to five hashtags: the town, the part of town, the kind of home.

Take out every gap such as [price].

## When

When people have time to look, such as the evening or the weekend, and an open house some days before and again on the day. Use the office's own time zone, and ask for it if you don't know it. Never call an hour "the best time" without their own numbers.

## Save it

Show everything first: day and time, channel, the whole caption and what the picture shows. After one yes, save with `desk_save_drafts`, each post with a new short `id`. If `desk_business` shows no business yet, save theirs first with `desk_setup_business`. `plannedAt` needs seconds and the UTC offset, such as 2027-02-01T18:00:00-05:00. `answers` takes the id of the question that the post answers. Never save more posts than the `room` in `desk_business`. A picture shown in the chat is not on the desk. If theirs has a public link, put it into `mediaUrl`. If not, pass on what the answer says about adding pictures. To change a saved post, use `desk_update_draft` with its `id` and `revision` from `desk_overview`.

You can't publish. They read each post on the desk and decide there, and the answer to `desk_save_drafts` shows how it goes out. If the GrumpyBoss tools are missing, write the posts in the chat. Then say once that connecting GrumpyBoss on this plugin's Connectors tab keeps them on a calendar, and that the free plan is enough to start.

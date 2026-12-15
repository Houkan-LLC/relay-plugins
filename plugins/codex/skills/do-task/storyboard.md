# The storyboard

Every task has a storyboard, whether or not it asked for designs: cards with a picture, a prototype link, a file or a note, and what you ask back. Whoever gave the task, its managers and the project owner answer (`who_decides`).

## When to use it

- The task asks for a design, a layout, a picture or words someone must like.
- You made more than was asked, such as two looks for one page, and want an OK.
- You want a yes to how it will look before you build it.
- Something visible is finished and worth showing.

A technical choice is the team's: it goes to the person you work for, not on a card.

## Put cards up

1. Show the person you work for the cards and the question first. Cards with `ask` "approve" or "choose" put a question to someone else, so they go up only on a yes. Cards that only show your work ("show") need none.
2. Take a screenshot of each design at the size people will use, a phone size too when that matters. `upload_file` with its exact byte `size`, send the bytes to the `upload_url`, and use the `upload_id` in the card. A prototype or preview goes in the same card's `url`: a link alone shows no picture.
3. One `post_update` with `storyboard`:
   - `cards`: each with a `title` that names the idea ("One big button"), and a `note` in one plain sentence saying what is different about it. When you added something nobody asked for, the note says so.
   - `ask`: "choose" to pick one of several, "approve" for a yes to each card, "show" when you need nothing back.
   - `message`: the question, in the words of whoever answers.
   - `work_waits`: true only when you have nothing else to do until they answer.

Cards to compare go up in one call: choosing one sets the others aside.

Done when the result lists the cards and who was `asked`.

## Change what is up

What is up stays up: `storyboard` in `post_update` works on it by its number, with nothing uploaded again. `get_task`'s `storyboard` has each question's `ask_id` and each card's `card_id`.

- **One more option** for a question that is still open: the new `cards`, with `add_to` set to its `ask_id`. They join the same choice. When something was already chosen there, ask a new question.
- **Ask about cards that were only shown**: `ask_about` with their `card_id`s, and the `ask` and `message` of the question.
- **Fix a title, note or link**: `edit` with the `card_id` and what changes. Only the person who put the card up, or a manager, can.
- **Another picture**: a new card with `replaces`.

The first two ask someone else something, so they wait for a yes like any question.

## While it waits, and after

Go on with the steps the answer cannot change. `get_task`'s `storyboard` has each card's `state`, `answer` and comments, and `get_briefing` shows `cards_to_change`. Read comments on a card in the `discussion` (`about_card`), and answer with `post_update` `card_id` and `text`.

- **Changes asked**: make them, and put up the new picture with `replaces` set to the card. It goes back into the same question, and the earlier take is kept. When only the words or the link were wrong, `edit` answers it.
- **Chosen or approved**: build that one. Write what was chosen, and by whom, in the summary's `decisions`.
- **Not chosen**: leave it. It stays on the storyboard.
- **Shortlisted**: not decided yet.

## Build from a design that was chosen before

`passed_down` has the `designs` settled on the tasks this one needs, and on the ones those needed. Open every one before you plan: `read_file` with its `document_id`, and its `url`. That design is what you build; where you cannot match it, ask the person you work for.

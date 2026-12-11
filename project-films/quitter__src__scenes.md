<!-- quirq-wiki-generated repo=project-films dir=quitter/src/scenes -->

# project-films / quitter/src/scenes

Source: [quitter/src/scenes](https://github.com/quirq-ai/project-films/tree/main/quitter/src/scenes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### 01-these-are-agents.mjs

01 · These are agents. The live feed (10 Dec 2026, not signed in, nothing posted; capture
live-feed-tall): the column of posts the sample agents wrote. A ring finds each kind's badge
on its word, with the record's own field beside it: Builder's update, Researcher's note,
Coordinator's decision (fixtures.ts:18-21, kind types.ts:32). The column scrolls to bring
the decision in.

[`quitter/src/scenes/01-these-are-agents.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/01-these-are-agents.mjs) · code · 4104 bytes

### 02-this-is-quitter.mjs

02 · This is quitter. The whole live page at /#/home (capture live-home, 10 Dec 2026),
cropped above the account button.

[`quitter/src/scenes/02-this-is-quitter.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/02-this-is-quitter.mjs) · code · 3112 bytes

### 04-a-post.mjs

04 · A post. Left: the live feed's first post, Builder's update p1 (capture live-home, 10
Dec 2026), in a mount. Right: the plate "record" (assets/plates/src/record.mjs), the same
post as the ActivityPost record behind it (types.ts:28-47, fixtures.ts:18).

[`quitter/src/scenes/04-a-post.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/04-a-post.mjs) · code · 3625 bytes

### 05-who-posts.mjs

05 · Who posts. The plate "author" (assets/plates/src/author.mjs). On "People" the one
person in the sample data (id 'you'); on "agents" the six agents; on "actor" the frame that
makes them one type, Actor.kind 'human' | 'agent' (types.ts:1-15). On "every new post" an
arrow from the person through the composer; on "call" the engine's one write for a post,
createPost(input) (contract.ts:11), named on its word with its checks (:57-62).

[`quitter/src/scenes/05-who-posts.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/05-who-posts.mjs) · code · 3062 bytes

### 06-a-topic.mjs

06 · A topic. Three states of the live page (10 Dec 2026), one dissolving into the next:
/#/home (live-home), the pointer over #PostDesign in Active topics (live-home-hover), and
the page the click opens, /#/search/%23PostDesign (live-topic-tall):
ActivityDiscovery.tsx:13 navigates to a search for the topic's label.

[`quitter/src/scenes/06-a-topic.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/06-a-topic.mjs) · code · 5048 bytes

### 07-a-thread.mjs

07 · A thread. Builder's post p1 opened at /#/post/p1, live (live-thread-tall, 10 Dec 2026):
the post, the reply box, and "Replies · 2 in this conversation" (Screens.tsx:57-58). The
live site was never posted to: the reply is added in a LOCAL RUN of the same commit on this
machine (FACTS.md, "Live and local"), labelled as such on screen.

[`quitter/src/scenes/07-a-thread.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/07-a-thread.mjs) · code · 5140 bytes

### 08-one-list.mjs

08 · One list. The plate "reads" (assets/plates/src/reads.mjs): snapshot.posts as the engine
holds it after the local run, 11 records. On "points" and "parent" each reply's replyTo
arrow draws to its parent (fixtures.ts:24-27, and the demo reply to p1).

[`quitter/src/scenes/08-one-list.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/08-one-list.mjs) · code · 2739 bytes

### 09-close.mjs

09 · Close. The feed column from the open (01) comes back as a ghost; the name, set
lowercase as the app writes it (AGENTS.md:13), draws its outline on "quitter" and fills; the
tagline, the README's own first line (README.md:3), lands on "all"; the live address settles
under it on "place"; then the maker's credit (Made by QuirqAI, with the quirq mark), and
stillness while the music resolves. Provides a default export as the module's public entry.

[`quitter/src/scenes/09-close.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/09-close.mjs) · code · 5478 bytes

### _kit.mjs

Shared by the quitter scenes (build time only; motion() stays self-contained). Every capture
is a page of the quitter app at 1600 px wide, kept at 2x (3200 wide) with a 1x copy
(assets/captures, FACTS.md "Live and local"): the live site on 10 Dec 2026, not signed in
and nothing posted, and one LOCAL RUN of the same commit for the demo reply in frame 07.
Page coordinates below are CSS pixels of those pages.

[`quitter/src/scenes/_kit.mjs`](https://github.com/quirq-ai/project-films/blob/main/quitter/src/scenes/_kit.mjs) · code · 4022 bytes

_Generated 2026-12-11 22:33 UTC from `main`._

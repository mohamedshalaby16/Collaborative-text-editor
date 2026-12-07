# Collaborative Plain Text Editor (CRDT)

A real-time collaborative text editor in Java. Multiple people edit the same document at the same time, over a network, and every client converges on identical text — without a central lock, an operational-transform server, or a "last write wins" rule that silently destroys someone's typing.

> **Demo:** _add a short GIF here of two editor windows typing into the same document._

---

## The problem

When two users type at the same position simultaneously, a naive editor has to pick a winner, and whichever client applies the operations in a different order ends up with different text. The usual fix is Operational Transformation, which requires a central server to linearise every edit and is notoriously difficult to get right.

This project solves it with a **CRDT** (Conflict-free Replicated Data Type) instead: operations are designed so that applying them in *any* order produces the same result. Concurrency stops being a race to resolve and becomes a property of the data structure.

## How it works

**Characters are tree nodes, not array positions.** Every character gets a globally unique ID of `(userId, clock)` and a reference to the character it was inserted after. Because identity never depends on an index, a remote insert can never shift the position of a character someone else is editing.

**Ordering is deterministic.** When several characters share the same parent, siblings are sorted by `clock`, and ties are broken by `userId`. Every client runs that same comparison, so every client produces the same tree and the same text — regardless of the order the operations arrived in.

**Deletion uses tombstones.** A deleted character is flagged, not removed. Removing it would invalidate the parent references of anything inserted after it, and a late-arriving concurrent insert would be orphaned. The tombstone stays as an anchor and is skipped during traversal.

**Two CRDT layers.** A `BlockCRDT` orders blocks (paragraphs); each block owns its own `CharacterCRDT`. Splitting it this way keeps character trees shallow and makes block-level operations cheap.

**Text is produced by traversal.** A DFS walk over the tree, skipping tombstones, reconstructs the document.

### Concurrency example

Two users insert `B` and `C` after `A` at the same moment:

```
    A
   / \
  B   C
```

Neither client has seen the other's operation yet. Both sort the siblings by `(clock, userId)`, both arrive at the same order, and both render `ABC` — or both render `ACB`. Which one doesn't matter. That they agree is the entire point.

## Beyond the core CRDT

- **WebSocket server with sessions** — each document is an isolated session; operations are broadcast only to clients in that session.
- **Editor and viewer join codes** — two separate codes per document give read-write or read-only access.
- **Late-joiner replay** — the session keeps an ordered operation history and replays it to any client that connects mid-session, so they receive the full document rather than an empty one.
- **Presence** — remote cursors are tracked per user and painted in the editor.
- **Persistence** — sessions are stored in MongoDB; documents can be imported from and exported to plain text files.
- **Formatting** — bold/italic flags carried on character nodes.

## Stack

Java · custom tree-based CRDT · WebSockets · Swing · MongoDB · Gson

## Running it

```bash
# 1. start the server
java -cp out:lib/* server.ServerMain

# 2. start a client (run this more than once to collaborate)
java -cp out:lib/* launcher.ClientLauncher
```

Create a document in the first client, then join from the second using the editor or viewer code it prints.

## What I'd do differently

- **The sibling list is a sorted `ArrayList`.** Insert is O(n) per sibling group, which is fine at document scale but would need a balanced structure or an RGA-style flat representation to handle very large documents.
- **Tombstones are never collected.** A long-lived document grows forever. Production CRDTs run a garbage-collection pass once all peers have acknowledged a version.
- **History replay is unbounded** — a periodic state snapshot would beat replaying every operation ever sent.

## My contribution

Four-person team project for an Advanced Programming Techniques course. **I built the editor front end** — the Swing client that turns the CRDT into something a person can actually type into.

That turned out to be the subtlest part of the system, for one reason: **the CRDT addresses characters by ID, and a text component addresses them by integer offset.** Every interaction has to cross that boundary.

- When the local user types at caret position 47, the UI has to resolve which character ID that offset sits after — skipping tombstones, which occupy no visual space but do occupy the tree — before it can build the operation.
- When a remote operation arrives, the document is mutated underneath a user who is still typing. Re-rendering naively sends their caret jumping, which feels broken even though the text is correct. Remote edits have to be applied while the local caret is held at the right *logical* position, not the right numeric one.
- Remote cursors are painted as an overlay on the text component, tracked per user and updated as their operations arrive.

Also built the session join flow (editor and viewer codes), the read-only viewer mode, the formatting controls, and file import/export.

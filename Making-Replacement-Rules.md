Once you have defined all your symbols, you need to make replacement rules. The first step of this is defining chains of symbols as input -- in Figure 4 of the [paper this generator is based on](https://pdfs.semanticscholar.org/5716/8efaa56e7ee7742444a56c683e77738146cb.pdf), you can see various rules listed to the left of each black arrow.

This input consists of a chain of 1-2 symbols -- in theory, you should be able to do more, but I've never tested it. For sets of 2 symbols, you can see that the symbols are connected by a single line (a loosely-coupled connection) or two parallel lines (a tightly-coupled connection).

Loose connections simply mean that the symbol on the left is guaranteed to be accessible before you reach the symbol on the right -- it could be the room directly before, or it could be on the other side of the dungeon, or attached directly to the dungeon entrance. The only guarantee is that the symbol on the left will have already been generated and placed by the time you get to the symbol on the right.

Tight connections make a different guarantee: the symbol on the right *will* be placed in the space as a direct neighbor of the symbol on the left. This is useful for guaranteeing that loot crates get placed after bosses and the like. It's *less* useful for placing keys and locks -- unless you're doing a tutorial for how keys and locks work, you should use a loose connection.

Replacement rules are determined using a state machine. As an example:

Start (not accepted) -> NULL (accepted) will match a single node, "Start". Start may have children, but we don't care -- the state directly after Start is accepted, so we don't even do any processing.

Chain (not accepted) -> Gate (not accepted) -> NULL (accepted) will match the input of Chain followed directly by a loosely-coupled Gate symbol. Chain by itself won't be matched, nor would a Chain symbol that's tightly-coupled to a Gate symbol.
# weird documentation generation

yes! the name is correct. I called it weird because.. it is peculiar.

_is it really a documentation generation?_ kind-of. its really just so documentation is in a structured manner (such as in lua), so it means i can apply any sort of transformations to it.

## usage

(you would have expected me to use the tool to document this!)

- `wdg.reference(<table>)`: returns the inner table, but reinforces expectations of a reference. reference should contain title, and a contents table which should be a table of strings.
- `wdg.collection(<table>)`: returns the inner table, but reinforces expectations of a collection, which should have a title, _can_ have a summary, and must have either/and a table of children collections and references.
- `wdg.build(<collection>)`: outputs html (no root tag though).
- `wdg.esc(<text>)`: escapes html text to (ideal when maintaining code)

ideally, you can make functions such as `code(...)` that wraps the text in a code tag.

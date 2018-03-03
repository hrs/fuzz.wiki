## Example: A Unicode Snippet Inserter

Sometimes I need to type Unicode characters. I can never remember the keybindings, so I used `fuzz` to create a snippet inserter. I've bound this script to a key combination in my window manager, so I can just hit that key combo, type a couple characters to select a snippet, then hit <kbd>Enter</kbd> to have that snippet typed at my cursor.

This relies on `rofi` (though `dmenu` would be fine, too) and [`xdotool`][].

[`xdotool`]: https://www.semicomplete.com/projects/xdotool

```ruby
#!/usr/bin/env ruby

require "fuzz"

class Snippet
  attr_reader :description, :text

  def initialize(text, description)
    @text = text
    @description = text + ") " + description
  end

  def to_s
    description
  end
end

snippets = [
  # Mathematical symbols and Unicode
  Snippet.new("→", "right arrow"),
  Snippet.new("∧", "logical and"),
  Snippet.new("∨", "logical or"),
  Snippet.new("¬", "logical not"),
  Snippet.new("≈", "approximately"),
  Snippet.new("≠", "not equal"),
  Snippet.new("⊦", "turnstile / assertion"),
  Snippet.new("⊧", "models"),
  Snippet.new("∃", "exists"),
  Snippet.new("∀", "forall"),
  Snippet.new("∈", "in / element of"),
  Snippet.new("⊂", "subset of"),
  Snippet.new("⊃", "superset of"),
  Snippet.new("∪", "set union"),
  Snippet.new("∩", "set intersection"),
  Snippet.new("↦", "maps to"),
  Snippet.new("⟂", "bottom"),

  # Some Greek letters
  Snippet.new("π", "Greek letter pi"),
  Snippet.new("λ", "Greek letter lambda"),
  Snippet.new("τ", "Greek letter tau"),

  # Other handy nonsense
  Snippet.new("ಠ_ಠ", "look of disapproval"),
  Snippet.new("¢", "cent"),
  Snippet.new("°", "degree"),
  Snippet.new("§", "section"),
]

chosen_snippet = Fuzz::Selector.new(
  snippets,
  cache: Fuzz::Cache.new("~/.cache/fuzz/snippets"),
  picker: Fuzz::RofiPicker.new,
).pick

`xdotool type "#{ chosen_snippet.text }"`
```
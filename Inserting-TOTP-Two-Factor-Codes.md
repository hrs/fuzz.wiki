The six-digit two-factor codes you get on your phone are based on TOTP (RFC 6238), a standard protocol. You don't actually need a phone to generate them; as long as you have the initial token (usually encoded in the QR code your phone scans), you can generate codes. It's *extremely* convenient to be able to insert one-time codes without your phone.

This one requires some intricate setup. You'll need:

* Somewhere secure and script-friendly to keep your tokens. I use [`pass`][], which leverages GPG for encryption. I keep my tokens in the `~/.password-store/tokens/` directory, named according to their associated service.
* [`zbarimg`][], for reading tokens from screenshots of QR codes,
* [`oathtool`][], for generating one-time codes, and
* [`xdotool`][], for typing in the generated code.

[`pass`]: https://www.passwordstore.org/
[`zbarimg`]: https://github.com/ZBar/ZBar
[`oathtool`]: http://www.nongnu.org/oath-toolkit/
[`xdotool`]: https://www.semicomplete.com/projects/xdotool

Note that by doing this you're effectively using your GPG key as your second factor instead of your phone. This doesn't seem *too* crazy to me, but I'm no security expert. Caveat scriptor.

## The Script

```ruby
#!/usr/bin/env ruby

require "fuzz"

TOKENS_DIRECTORY = File.expand_path("~/.password-store/tokens")

class Token
  def initialize(token_directory_path)
    @path = token_directory_path
  end

  def to_s
    path.split("/").last.split(".").first
  end

  def totp_code
    `oathtool --totp -b $(pass tokens/#{ to_s } | head -1)`.strip
  end

  private

  attr_reader :path
end

def tokens
  Dir.glob("#{ TOKENS_DIRECTORY }/*").map { |path| Token.new(path) }
end

chosen_token = Fuzz::Selector.new(tokens).pick

`xdotool type #{ chosen_token.totp_code }`
```
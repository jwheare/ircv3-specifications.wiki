| feature | rfc1459+tags | ircstrings | json |
|-----------------|-----------------------------------------------------------|--------------------------------------|-----------------------------------|
| **Parsing** | seemingly simple parsing rules with complex edge cases | simple parsing rules | well-defined, readily available parsers |
| **Verbosity** | compact | compact | verbose |
| **Data types** | string only | string only (potentially extensible) | range of data types |
| **String escaping** | many reserved in strings ( (whitespace), :, \r, \n and @) | no reserved characters in strings | defined escaping rules in strings |
| **Length prefixed** | potentially per line | per fragment | potentially per line |

TODO more pros/cons

## rfc1459+tags
```
@time=2011-10-19T16:40:51.620Z;account=account :nick!~user@example.com PRIVMSG #offtopic :hi there.\r\n
```

# ircstrings
https://gist.github.com/kaniini/cfbde75b3c9c9a03657ebb30cb18904a
```
29@time=2011-10-19T16:40:51.620Z,15@account=account,22:nick!~user@example.com,7:PRIVMSG,9:#offtopic,8:hi there.
```

## json
(`tags`, `prefix`, `command`, `args` are used as examples, this format is not formally defined yet)
```json
{
  "tags": {
    "time": "2011-10-19T16:40:51.620Z",
    "account": "account"
  },
  "prefix": "nick!~user@example.com",
  "command": "PRIVMSG",
  "args": [
    "#offtopic",
    "hi there"
  ]
}
```

# Compatibility considerations

Even though a format may support more complex data types, message arguments and tag key/values will need to be representable as strings to maintain backwards compatibility with the existing rfc1459+tags format. That said, other parts of the message framing may take advantage of complex types.

# More Examples

TODO
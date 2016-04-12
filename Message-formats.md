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

# Example limitations of the current protocol

https://github.com/ircv3/ircv3-specifications/issues/219#issue-132964628
>
Metadata lists (RPL_KEYVALUE) are incredibly verbose with significant amounts of metadata. Ideally, listing metadata should come in as few a set of messages as possible (it’s flawed in other ways, but think of RPL_NAMEREPLY and friends) to limit bandwidth use.
Comment: May need a new transport protocol or limitations on keys/values. Perhaps we just accept this as a limitation of the protocol and move on with life.

* Specification having to define comma separated list of key-value pairs for the cap value:

https://github.com/ircv3/ircv3-specifications/blob/master/core/sts-3.3.md#details
>
When enabled, the capability has a REQUIRED value: a comma (`,`) separated list of tokens. Each token is a key which may have a value attached. If there is a value attached, the value is separated from the key by a =. That is, `<key>[=<value>][,<key2>[=<value2>][,<keyN>[=<valueN>]]]`. Keys specified in this document MUST only occur at most once.

* Caps have to be negotiated to introduce new fields to existing messages:

https://github.com/ircv3/ircv3-specifications/blob/master/extensions/extended-join-3.1.md

> When enabled, the JOIN message will designate the account name of the user when they join a channel.

* Similar as above, problems making a relatively simple change to an existing message:

https://github.com/ircv3/ircv3-specifications/pull/206

* Can't modify the format of an existing ISUPPORT token without caps:

https://github.com/ircv3/ircv3-specifications/pull/250#issuecomment-197229534

Excerpt (conclusion), please read the entire discussion starting with the linked commented above for context.

> Clients released before this specification can't figure out "which version is which" because they expect a single integer as the value of the ISUPPORT token.
